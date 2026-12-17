---
title: "Rust + axum 0.7 で 308 Permanent Redirect を実装する 5 つのパターンと落とし穴"
emoji: "📝"
type: "tech"
topics: ["claude", "ai", "openrouter"]
published: true
---


サイトのリニューアルやドメイン統一で、リダイレクトを書く機会は意外と多いです。Rust の axum では `Redirect::permanent` 1 行で書けますが、実運用ではクエリ文字列の引き継ぎ、ホスト正規化、末尾スラッシュ、オープンリダイレクトの防止など、気をつける点がいくつもあります。

この記事では axum 0.7 系で 308 を返す 5 パターンと、`tower::ServiceExt::oneshot` を使ったテスト方法をまとめます。

## TL;DR

- axum の `Redirect::permanent` は **308**、`Redirect::temporary` は **307**、`Redirect::to` は **303** を返す
- POST などのメソッドを維持したい恒久移転は 301 ではなく **308** が安全
- クエリ文字列は `OriginalUri` から自前で引き継ぐ
- `Location` を組み立てるときは **先頭 `//` によるオープンリダイレクト**に注意する
- 308 はブラウザに強くキャッシュされるので、本番投入前に 307 で検証する

## 前提と環境

- Rust 1.75 以降
- axum 0.7(MIT)、tokio(MIT)、tower(MIT)

```toml
[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }

[dev-dependencies]
tower = { version = "0.4", features = ["util"] }
```

axum 0.8 ではパスパラメータの記法が `:slug` から `{slug}` に変わりました。この記事のコードは 0.7 の記法です。

## 301 / 302 / 303 / 307 / 308 の違い

| ステータス | 恒久/一時 | メソッド維持 | axum の API |
|---|---|---|---|
| 301 | 恒久 | 保証なし(POST が GET に変わることがある) | 標準 API なし |
| 302 | 一時 | 保証なし | 標準 API なし |
| 303 | 一時 | GET に変更 | `Redirect::to` |
| 307 | 一時 | 維持 | `Redirect::temporary` |
| 308 | 恒久 | 維持 | `Redirect::permanent` |

308 は RFC 7538 で定義され、現在は RFC 9110 に統合されています。恒久移転でありながらリクエストメソッドとボディを維持するのが特徴です。API エンドポイントの移転で `POST` が `GET` に化ける事故を避けられます。Google は検索インデックス上、301 と同様に 308 を恒久移転として扱うと公式ドキュメントに記載しています。

```mermaid
flowchart TD
  A[リダイレクトしたい] --> B{恒久的?}
  B -- はい --> C{メソッド維持が必要?}
  C -- はい --> D[308 permanent]
  C -- いいえ/不問 --> D
  B -- いいえ --> E{POST後に結果ページへ?}
  E -- はい --> F[303 to]
  E -- いいえ --> G[307 temporary]
```

## パターン 1: 固定パスへの恒久移転

最もシンプルなパターンです。

```rust
use axum::{response::Redirect, routing::get, Router};

async fn old_about() -> Redirect {
    Redirect::permanent("/about")
}

pub fn app() -> Router {
    Router::new()
        .route("/company", get(old_about))
        .route("/about", get(|| async { "about" }))
}
```

## パターン 2: パスの接頭辞を付け替える(クエリも維持)

`/blog/*` を `/articles/*` へ移す場合です。`Path` エクストラクタを使うとデコード済みの値が渡されるため、再エンコードが必要になります。生のパスを置換するほうが安全です。

```rust
use axum::{extract::OriginalUri, response::Redirect};

async fn legacy_blog(OriginalUri(uri): OriginalUri) -> Redirect {
    let path = uri.path().replacen("/blog/", "/articles/", 1);
    let target = match uri.query() {
        Some(q) => format!("{path}?{q}"),
        None => path,
    };
    Redirect::permanent(&target)
}
```

```rust
// ルーティング(0.7 のワイルドカード記法)
.route("/blog/*rest", get(legacy_blog))
```

`utm_source` などの計測用パラメータが落ちると、マーケティング指標に影響します。クエリの引き継ぎは忘れがちなので、テストで必ず確認してください。

## パターン 3: www あり → なしのホスト正規化(ミドルウェア)

`axum::middleware::from_fn` で全ルートに適用します。`Host` ヘッダーの値をそのまま `Location` に埋めるのは避け、**期待するホスト名と完全一致を確認**します。

```rust
use axum::{
    extract::Request,
    http::header,
    middleware::{self, Next},
    response::{IntoResponse, Redirect, Response},
    Router,
};

async fn canonical_host(req: Request, next: Next) -> Response {
    let host = req
        .headers()
        .get(header::HOST)
        .and_then(|h| h.to_str().ok())
        .unwrap_or("");

    if host == "www.example.com" {
        let pq = req
            .uri()
            .path_and_query()
            .map(|p| p.as_str())
            .unwrap_or("/");
        return Redirect::permanent(&format!("https://example.com{pq}")).into_response();
    }
    next.run(req).await
}

pub fn with_canonical(router: Router) -> Router {
    router.layer(middleware::from_fn(canonical_host))
}
```

リバースプロキシの背後では、`X-Forwarded-Host` を信頼してよいかを必ず設計してください。信頼できないヘッダーから `Location` を生成すると、ホストヘッダーインジェクションの原因になります。

## パターン 4: 末尾スラッシュの除去とオープンリダイレクト対策

`/docs/` を `/docs` に寄せるミドルウェアです。素朴に書くと危険な箇所があります。

```rust
use axum::{
    extract::Request,
    middleware::Next,
    response::{IntoResponse, Redirect, Response},
};

async fn strip_trailing_slash(req: Request, next: Next) -> Response {
    let path = req.uri().path();
    if path.len() > 1 && path.ends_with('/') {
        // "//evil.example/" を "//evil.example" にすると
        // Location がスキーム相対 URL になり外部へ飛ばされる
        let trimmed = path.trim_end_matches('/').trim_start_matches('/');
        let mut target = format!("/{trimmed}");
        if let Some(q) = req.uri().query() {
            target.push('?');
            target.push_str(q);
        }
        return Redirect::permanent(&target).into_response();
    }
    next.run(req).await
}
```

`Location: //evil.example` は、ブラウザには `https://evil.example` として解釈されます。`trim_start_matches('/')` で先頭のスラッシュを落としてから `/` を 1 つだけ付け直すことで、これを防いでいます。リダイレクト先にユーザー入力が混ざる実装では、必ず「先頭が単一の `/` であること」を確認してください。

## パターン 5: `oneshot` でサーバーを起動せずにテスト

`tower::ServiceExt::oneshot` を使うと、ポートを開かずにルーターへ直接リクエストを流せます。

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use axum::{
        body::Body,
        http::{header, Request, StatusCode},
    };
    use tower::ServiceExt;

    fn router() -> Router {
        Router::new().route("/blog/*rest", get(legacy_blog))
    }

    #[tokio::test]
    async fn blog_redirects_with_query() {
        let res = router()
            .oneshot(
                Request::builder()
                    .uri("/blog/hello?utm_source=x")
                    .body(Body::empty())
                    .unwrap(),
            )
            .await
            .unwrap();

        assert_eq!(res.status(), StatusCode::PERMANENT_REDIRECT);
        assert_eq!(
            res.headers()[header::LOCATION],
            "/articles/hello?utm_source=x"
        );
    }
}
```

ステータスが `308` であること、`Location` にクエリが残っていること、先頭が `//` のケースで外部に飛ばないことを、最低限テストに入れておくと安心です。

## 落とし穴: 308 はブラウザに長期キャッシュされる

恒久リダイレクトはブラウザが積極的にキャッシュします。設定ミスのまま公開すると、**サーバー側を直してもユーザーのブラウザには古いリダイレクトが残り続けます**。

- まず `Redirect::temporary`(307)で本番検証する
- 問題がなければ `permanent`(308)に切り替える
- 確認は `curl -sI https://example.com/old-path` で `HTTP/1.1 308` と `location:` を見る
- ブラウザで確認するときはシークレットウィンドウを使うか、DevTools の「キャッシュを無効化」を有効にする

## SEO の観点での補足

- リダイレクトチェーン(A→B→C)は避け、旧 URL から最終 URL へ**1 回で**飛ばす
- 正規ホスト(www の有無、https)は 1 つに統一する
- 移転後もしばらくは旧 URL のリダイレクトを残す

サイト移転後の見え方が気になる場合は、AI 検索での引用状況も含めて確認すると改善点を見つけやすくなります。

## まとめ

- axum の `Redirect::permanent` は 308 を返し、メソッドを維持した恒久移転ができる
- クエリ文字列は `OriginalUri` から自前で引き継ぐ
- ホスト名は固定値と照合し、パスは先頭 `//` を潰してオープンリダイレクトを防ぐ
- `oneshot` を使えば、サーバーを起動せずにステータスと `Location` を検証できる
- 本番では 307 で試してから 308 に切り替える

## 参考リンク

- axum 公式ドキュメント(docs.rs/axum): `axum::response::Redirect`、`axum::middleware::from_fn`
- RFC 7538: The Hypertext Transfer Protocol Status Code 308 (Permanent Redirect)
- RFC 9110: HTTP Semantics(Redirection 3xx)
- Google 検索セントラル: リダイレクトと Google 検索
- ライセンス: axum / tokio / tower はいずれも MIT License

---

✍️ 本記事の著者: **合同会社ジモラボ**

ジモラボは、八王子を拠点に AI を活用した SaaS を多数開発しています。

- 🌐 公式サイト: https://locallab.jp
- 🔍 AI SEO 最適化 SaaS: [lookupai.jp](https://lookupai.jp)
- 📺 YouTube: [@locallab_llc](https://www.youtube.com/@locallab_llc)
- ✉️ お問い合わせ: info@locallab.jp
