---
title: "axum で HTTP リダイレクトを 5 パターン実装する: 308 から canonical host 統一まで"
emoji: "📝"
type: "tech"
topics: ["claude", "ai", "openrouter"]
published: true
---


## TL;DR

- axum の `Redirect` には `to` (303) / `temporary` (307) / `permanent` (308) の 3 つのコンストラクタがある。**301 / 302 は標準では出せない**ので、必要なら自前でレスポンスを組み立てる。
- 実務で使うリダイレクトは、次の 5 パターンでほぼカバーできる。
  1. 固定パスの恒久移転
  2. パラメータ付きパスの移転
  3. `www` から apex ドメインへの統一
  4. HTTP から HTTPS への強制 (リバースプロキシ配下)
  5. POST 後の画面遷移 (PRG パターン)
- テストは `tower::ServiceExt::oneshot` を使えば、サーバーを起動せずにステータスコードと `Location` ヘッダーを検証できる。

対象バージョンは axum 0.8 系、Rust 2021 edition 以降です。axum / tokio / tower はいずれも MIT ライセンスです。

## 1. リダイレクトのステータスコードを整理する

まず、どのコードをいつ使うかを表にします。

| コード | 意味 | 恒久/一時 | メソッド保持 | 主な用途 |
|---|---|---|---|---|
| 301 | Moved Permanently | 恒久 | 保証なし (POST が GET になることがある) | 古い恒久移転 |
| 302 | Found | 一時 | 保証なし | 古い一時移転 |
| 303 | See Other | 一時 | 必ず GET に変わる | POST 後の画面遷移 |
| 307 | Temporary Redirect | 一時 | 保持される | API の一時的な転送 |
| 308 | Permanent Redirect | 恒久 | 保持される | 恒久移転 (新規実装の第一候補) |

301 / 302 は歴史的経緯で、ブラウザが POST を GET に書き換える実装が広まりました。メソッドを保持したいなら 307 / 308、GET に変えたいなら 303 と、意図を明示できるコードを選ぶのが現代的です。

SEO 面では、Google は 301 と 308 のどちらも「恒久的な移転」のシグナルとして扱うと公式ドキュメントに記載しています。新規に書くコードで 308 を選んでも、検索評価の引き継ぎで不利になることは基本的にありません。

axum の `Redirect` との対応は次のとおりです。

```mermaid
graph LR
  A["Redirect::to"] --> B["303 See Other"]
  C["Redirect::temporary"] --> D["307 Temporary Redirect"]
  E["Redirect::permanent"] --> F["308 Permanent Redirect"]
```

`to` が 303 を返す点は名前から想像しにくいので注意してください。

## 2. セットアップ

```toml
# Cargo.toml
[package]
name = "redirect-demo"
version = "0.1.0"
edition = "2021"

[dependencies]
axum = "0.8"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }

[dev-dependencies]
tower = { version = "0.5", features = ["util"] }
```

## 3. パターン 1: 固定パスの恒久移転 (308)

`/blog` を `/articles` に移したケースです。

```rust
use axum::{response::Redirect, routing::get, Router};

async fn old_blog() -> Redirect {
    Redirect::permanent("/articles")
}

async fn articles() -> &'static str {
    "articles index"
}

fn app() -> Router {
    Router::new()
        .route("/blog", get(old_blog))
        .route("/articles", get(articles))
}

#[tokio::main]
async fn main() {
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000")
        .await
        .unwrap();
    axum::serve(listener, app()).await.unwrap();
}
```

`curl -i http://localhost:3000/blog` を実行すると、次のレスポンスが返ります。

```text
HTTP/1.1 308 Permanent Redirect
location: /articles
```

## 4. パターン 2: パラメータ付きパスの移転

`/blog/{slug}` を `/articles/{slug}` に移します。axum 0.8 からパスパラメータの記法が `:slug` から `{slug}` に変わっています。0.7 以前では `:slug` と書いてください。

```rust
use axum::{extract::Path, response::Redirect, routing::get, Router};

async fn old_post(Path(slug): Path<String>) -> Redirect {
    Redirect::permanent(&format!("/articles/{slug}"))
}

fn app() -> Router {
    Router::new()
        .route("/blog/{slug}", get(old_post))
        .route("/articles/{slug}", get(|| async { "article" }))
}
```

`Path` は percent-decode 済みの値を返します。そのため `slug` に日本語や記号が入っていると、`Location` ヘッダーに不正な文字が混ざる可能性があります。公開サービスでは、次のような対策を入れておくと安全です。

- `slug` を `[a-z0-9-]` に制限して検証する。
- あるいは `percent-encoding` クレートで再エンコードする。

## 5. パターン 3: `www` から apex ドメインへの統一

SEO では、`www.example.com` と `example.com` の両方で同じコンテンツが見える状態を避け、どちらかに統一するのが定石です。ミドルウェアとして実装すると、全ルートに一括で効きます。

```rust
use axum::{
    extract::Request,
    http::header,
    middleware::{self, Next},
    response::{IntoResponse, Redirect, Response},
    routing::get,
    Router,
};

const CANONICAL_ORIGIN: &str = "https://example.com";

async fn canonical_host(req: Request, next: Next) -> Response {
    let host = req
        .headers()
        .get(header::HOST)
        .and_then(|v| v.to_str().ok())
        .unwrap_or("");

    if host == "www.example.com" {
        let pq = req
            .uri()
            .path_and_query()
            .map(|p| p.as_str())
            .unwrap_or("/");
        return Redirect::permanent(&format!("{CANONICAL_ORIGIN}{pq}")).into_response();
    }

    next.run(req).await
}

fn app() -> Router {
    Router::new()
        .route("/", get(|| async { "home" }))
        .layer(middleware::from_fn(canonical_host))
}
```

ポイントは 3 つあります。

1. **リダイレクト先は定数で固定する。** `Host` ヘッダーはクライアントが自由に書き換えられます。そこからリダイレクト先を組み立てると、オープンリダイレクトの原因になります。
2. **`path_and_query` を引き継ぐ。** クエリ文字列を落とすと、広告パラメータや検索条件が消えます。
3. **`Router::layer` はそのルーターに登録済みのルートにだけ効く。** 後から `.route(...)` を足す場合は、`layer` を最後に呼んでください。

## 6. パターン 4: HTTP から HTTPS への強制 (プロキシ配下)

ロードバランサーやリバースプロキシが TLS を終端する構成では、アプリ自身は常に HTTP で受けます。この場合は、プロキシが付ける `X-Forwarded-Proto` ヘッダーで判定します。

```rust
use axum::{
    extract::Request,
    middleware::Next,
    response::{IntoResponse, Redirect, Response},
};

async fn force_https(req: Request, next: Next) -> Response {
    let is_http = req
        .headers()
        .get("x-forwarded-proto")
        .and_then(|v| v.to_str().ok())
        == Some("http");

    if is_http {
        let pq = req
            .uri()
            .path_and_query()
            .map(|p| p.as_str())
            .unwrap_or("/");
        return Redirect::permanent(&format!("https://example.com{pq}")).into_response();
    }

    next.run(req).await
}
```

注意点は次の 3 つです。

- ヘルスチェックのエンドポイントは、プロキシから HTTP で直接叩かれることがあります。リダイレクトの対象外にしてください。
- `X-Forwarded-Proto` はクライアントからも送れます。信頼できるプロキシが必ず上書きする構成であることを前提にしてください。
- パターン 3 と 4 を両方入れる場合は、リダイレクトが 2 段にならないよう、1 つのミドルウェアで最終 URL を一度に決めると良いです。

## 7. パターン 5: POST 後の画面遷移 (PRG パターン)

フォーム送信後にそのまま HTML を返すと、ブラウザの再読み込みで二重送信が起きます。これを防ぐのが Post/Redirect/Get パターンです。ここでは **303 を使う** のが意図に合います。

```rust
use axum::{response::Redirect, routing::{get, post}, Form, Router};
use serde::Deserialize;

#[derive(Deserialize)]
struct Contact {
    message: String,
}

async fn submit(Form(c): Form<Contact>) -> Redirect {
    // ここで保存処理などを行う
    let _ = c.message;
    Redirect::to("/thanks")
}

fn app() -> Router {
    Router::new()
        .route("/contact", post(submit))
        .route("/thanks", get(|| async { "thanks" }))
}
```

`serde` の追加が必要です。

```toml
serde = { version = "1", features = ["derive"] }
```

`Redirect::to` は 303 を返すため、ブラウザは必ず GET で `/thanks` に遷移します。307 / 308 を使うと POST がそのまま再送されてしまうので、この用途では避けてください。

## 8. テストする

`tower::ServiceExt::oneshot` を使えば、ポートを開かずにルーターへ直接リクエストを渡せます。

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use axum::{
        body::Body,
        http::{header, Request, StatusCode},
    };
    use tower::ServiceExt;

    #[tokio::test]
    async fn old_post_redirects_with_308() {
        let res = app()
            .oneshot(
                Request::builder()
                    .uri("/blog/hello")
                    .body(Body::empty())
                    .unwrap(),
            )
            .await
            .unwrap();

        assert_eq!(res.status(), StatusCode::PERMANENT_REDIRECT);
        assert_eq!(res.headers()[header::LOCATION], "/articles/hello");
    }

    #[tokio::test]
    async fn www_is_redirected_with_query() {
        let res = app()
            .oneshot(
                Request::builder()
                    .uri("/?utm=x")
                    .header(header::HOST, "www.example.com")
                    .body(Body::empty())
                    .unwrap(),
            )
            .await
            .unwrap();

        assert_eq!(res.status(), StatusCode::PERMANENT_REDIRECT);
        assert_eq!(res.headers()[header::LOCATION], "https://example.com/?utm=x");
    }
}
```

検証する観点は次の 3 つです。

- ステータスコードが意図したものか。
- `Location` ヘッダーが期待どおりか。
- クエリ文字列が保持されているか。

リダイレクトのテストは書くのが簡単で、本番での事故 (無限ループ、パラメータ欠落) を防ぐ効果が大きいです。

## 9. よくある落とし穴

**1. リダイレクトループ**
`www` から apex、apex から HTTPS、と複数のルールを重ねると、条件の組み合わせ次第でループします。「最終 URL を 1 回で決める」設計にして、テストで `Location` の先をもう一度叩き、リダイレクトが起きないことを確認します。

**2. 恒久リダイレクトのキャッシュ**
308 / 301 はブラウザに長期間キャッシュされます。誤ったルールを公開すると、修正後も一部のユーザーに古い転送が残ります。公開初期は 307 で運用し、確定してから 308 に切り替えるのが安全です。

**3. 末尾スラッシュの正規化**
`/foo` と `/foo/` の統一は、リダイレクトではなくリクエスト書き換えで済ませる方法もあります。`tower-http` の `NormalizePathLayer` がそれです。ただしこの Layer は `Router::layer` ではなく、Router 全体をラップして使う必要があります。詳細は `tower-http` の公式ドキュメントを参照してください。

**4. オープンリダイレクト**
`?next=` のようなクエリで遷移先を受ける場合、`https://evil.example` や `//evil.example` を許してはいけません。次のように、自サイト内の相対パスだけを許可してください。

```rust
fn is_safe_path(p: &str) -> bool {
    p.starts_with('/') && !p.starts_with("//") && !p.contains('\\')
}
```

## 10. まとめ

| やりたいこと | 使うもの |
|---|---|
| 恒久移転 | `Redirect::permanent` (308) |
| 一時転送 | `Redirect::temporary` (307) |
| POST 後の遷移 | `Redirect::to` (303) |
| ドメイン / スキーム統一 | `middleware::from_fn` + 固定の canonical origin |
| 検証 | `tower::ServiceExt::oneshot` |

- 新規実装では 301 / 302 ではなく、意図が明確な 303 / 307 / 308 を選ぶ。
- リダイレクト先を組み立てるときは、`Host` などクライアント由来の値を信用しない。
- 恒久リダイレクトは、ルールを確定させてから 308 にする。

SEO を意識したサイト移転では、リダイレクト設計が検索流入の維持を左右します。AI 検索時代にサイトがどう参照されるかを確認したい場合は、後述の lookupai も参考にしてみてください。

## 参考リンク

- axum 公式ドキュメント (`axum::response::Redirect`): https://docs.rs/axum/latest/axum/response/struct.Redirect.html
- axum リポジトリ (MIT): https://github.com/tokio-rs/axum
- tower-http (MIT): https://github.com/tower-rs/tower-http
- MDN: HTTP リダイレクト: https://developer.mozilla.org/ja/docs/Web/HTTP/Redirections
- Google 検索セントラル: リダイレクトと Google 検索: https://developers.google.com/search/docs/crawling-indexing/301-redirects

---

✍️ 本記事の著者: **合同会社ジモラボ**

ジモラボは、八王子を拠点に AI を活用した SaaS を多数開発しています。

- 🌐 公式サイト: https://locallab.jp
- 🔍 AI SEO 最適化 SaaS: [lookupai.jp](https://lookupai.jp)
- 📺 YouTube: [@locallab_llc](https://www.youtube.com/@locallab_llc)
- ✉️ お問い合わせ: info@locallab.jp
