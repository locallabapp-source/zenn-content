---
title: "Rust + axum 0.7 で 308 Permanent Redirect を最短実装する:5 種ステータスの使い分けと落とし穴 6 選"
emoji: "📝"
type: "tech"
topics: ["claude", "ai", "openrouter"]
published: true
---


## TL;DR

- axum では `Redirect::permanent("/new")` の **1 行**で 308 Permanent Redirect を返せる
- `Redirect::to` は 303、`Redirect::temporary` は 307、`Redirect::permanent` は 308 を返す。**301/302 を直接返す API は標準では無い**
- 308 と 301 の違いは「**HTTP メソッドを維持するか**」。POST などを含む API の恒久移転では 308 が安全
- 実運用で踏みやすい落とし穴は 6 つある(`Redirect` が無効なヘッダ値で panic する、`//` で始まるパスによる open redirect など)。本記事では対策コードも示す
- 動作確認は `curl -I` と `tower::ServiceExt::oneshot` で完結する

対象読者は、Rust の基本文法と tokio の `async/await` を理解していて、axum で Web サーバを書き始めた中級者です。

## 背景:なぜ今あらためてリダイレクトか

サイトのリニューアルや API のバージョンアップ、ドメイン統合(`www` → apex)、末尾スラッシュの統一など、リダイレクトは運用が続く限り必ず必要になります。

しかも「とりあえず 301 を返しておく」という雑な実装は、次のような事故につながります。

- POST のリダイレクト先で、ブラウザが勝手に GET へ変換してボディが消える
- 恒久リダイレクトがブラウザにキャッシュされ、設定ミスから戻せなくなる
- 検索エンジンへの評価の引き継ぎが期待どおりにならない
- 外部入力をそのまま `Location` に入れて open redirect 脆弱性になる

私たちは AI 検索向けの最適化 SaaS([lookupai.jp](https://lookupai.jp))の開発でも URL 正規化を扱いますが、検索エンジンにも AI クローラにも「正規 URL はどれか」を一意に伝える土台は、結局 HTTP ステータスとヘッダの正しい運用です。

## リダイレクトステータス 5 種の整理

まず仕様(RFC 9110)上の違いを表にまとめます。

| ステータス | 名称 | 恒久/一時 | メソッド維持 | axum の API |
|---|---|---|---|---|
| 301 | Moved Permanently | 恒久 | 保証なし(POST→GET に変わりうる) | 標準 API なし |
| 302 | Found | 一時 | 保証なし | 標準 API なし |
| 303 | See Other | 一時 | GET に変更する | `Redirect::to` |
| 307 | Temporary Redirect | 一時 | **維持** | `Redirect::temporary` |
| 308 | Permanent Redirect | 恒久 | **維持** | `Redirect::permanent` |

使い分けの目安は次のとおりです。

```mermaid
flowchart TD
    A[リダイレクトしたい] --> B{恒久的な移転?}
    B -- はい --> C{POST など GET 以外も来る?}
    C -- はい --> D[308 Permanent]
    C -- いいえ・GET のみ --> E[301 または 308]
    B -- いいえ --> F{フォーム送信後の結果画面へ?}
    F -- はい --> G[303 See Other]
    F -- いいえ --> H[307 Temporary]
```

- **フォーム POST 後の画面遷移(PRG パターン)** は 303
- **メンテナンスや A/B テストなど一時的な転送** は 307
- **URL 構造の恒久変更** は 308

### 308 を選ぶ理由

301 は仕様上、メソッドの変更が許容されています。歴史的経緯でほとんどのブラウザは POST を GET に変えて再送します。API エンドポイントの恒久移転(`/api/v1/orders` → `/api/v2/orders` など)で 301 を使うと、クライアントによって挙動が割れます。308 は「メソッドとボディを変えずに新 URL へ再送せよ」と明示するため、動作が揃います。

SEO 面では、Google は 301 と 308 を同様に恒久移転のシグナルとして扱うと公式ドキュメントに記載があります(出典は末尾の参考リンク)。したがって「GET のみのページ」でも 308 を使って問題ありません。ただし古いクライアントや一部ツールでは 308 の扱いが弱い場合があるため、利用者層に応じて判断してください。

## 環境と依存関係

本記事の動作確認前提は次のとおりです。バージョンは執筆時点の想定で、実際には最新を確認してください。

- Rust stable(edition 2021)
- axum 0.7 系(MIT License)
- tokio 1.x(MIT License)
- tower 0.5 系(MIT License)
- tower-http 0.6 系(MIT License)

```toml
[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }
tower = { version = "0.5", features = ["util"] }
tower-http = { version = "0.6", features = ["normalize-path"] }
```

なお axum 0.8 ではパスパラメータの記法が `/:id` から `/{id}` に変わっています。0.8 を使う場合は読み替えてください。

## 最短実装:1 行で 308

最小構成は次のとおりです。

```rust
use axum::{response::Redirect, routing::get, Router};

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/old", get(|| async { Redirect::permanent("/new") }))
        .route("/new", get(|| async { "new page" }));

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

起動して `curl` で確認します。

```bash
curl -i http://127.0.0.1:3000/old
```

期待されるレスポンスは次のとおりです(一部省略)。

```text
HTTP/1.1 308 Permanent Redirect
location: /new
content-length: 0
```

`Redirect` は `IntoResponse` を実装しているため、ハンドラの戻り値にそのまま返せます。これが「最短」の正体です。

## 実用パターン 3 選

### パターン 1:メソッド非依存で旧パスを丸ごと転送

`get` ではなく `any` で受けると、POST など全メソッドを 308 で新パスへ誘導できます。

```rust
use axum::{response::Redirect, routing::any, Router};

fn legacy_routes() -> Router {
    Router::new().route(
        "/api/v1/orders",
        any(|| async { Redirect::permanent("/api/v2/orders") }),
    )
}
```

308 なら、クライアントが仕様どおり実装されていれば POST ボディごと新 URL へ再送されます。

### パターン 2:動的セグメントを引き継ぐ(入力検証つき)

`/blog/:slug` を `/articles/:slug` へ移す例です。ここで **外部入力を `Location` に入れる** ことになるため、検証が必須です(落とし穴 2 で詳述)。

```rust
use axum::{
    extract::Path,
    http::StatusCode,
    response::{IntoResponse, Redirect, Response},
    routing::get,
    Router,
};

fn is_safe_slug(s: &str) -> bool {
    !s.is_empty()
        && s.len() <= 100
        && s.chars()
            .all(|c| c.is_ascii_alphanumeric() || c == '-' || c == '_')
}

async fn blog_to_articles(Path(slug): Path<String>) -> Response {
    if !is_safe_slug(&slug) {
        return StatusCode::NOT_FOUND.into_response();
    }
    Redirect::permanent(&format!("/articles/{slug}")).into_response()
}

fn routes() -> Router {
    Router::new().route("/blog/:slug", get(blog_to_articles))
}
```

日本語スラッグを扱う場合は、許可文字を広げるのではなく、`percent-encoding` クレートなどで明示的にエンコードしてから結合してください。

### パターン 3:www → apex の正規化ミドルウェア

ホスト名の正規化は `axum::middleware::from_fn` で書けます。**Host ヘッダをそのまま信用しない**のがポイントです。

```rust
use axum::{
    extract::Request,
    http::header,
    middleware::Next,
    response::{IntoResponse, Redirect, Response},
};

const CANONICAL_HOST: &str = "example.com";

pub async fn canonical_host(req: Request, next: Next) -> Response {
    let host = req
        .headers()
        .get(header::HOST)
        .and_then(|v| v.to_str().ok())
        .unwrap_or("");

    // ポート番号を除いて比較
    let host_no_port = host.split(':').next().unwrap_or("");

    if host_no_port == format!("www.{CANONICAL_HOST}") {
        let pq = req
            .uri()
            .path_and_query()
            .map(|p| p.as_str())
            .unwrap_or("/");
        // 移動先ホストは定数。Host ヘッダの値を直接埋め込まない
        let location = format!("https://{CANONICAL_HOST}{pq}");
        return Redirect::permanent(&location).into_response();
    }

    next.run(req).await
}
```

適用は次のとおりです。

```rust
use axum::{middleware, routing::get, Router};

let app = Router::new()
    .route("/", get(|| async { "hello" }))
    .layer(middleware::from_fn(canonical_host));
```

リバースプロキシ配下では `Host` が書き換わっていることがあります。その場合は `X-Forwarded-Host` / `X-Forwarded-Proto` を、**信頼できるプロキシ経由であることを前提に**参照してください。

## 末尾スラッシュの扱い:rewrite と redirect を区別する

`tower-http` の `NormalizePathLayer` は、末尾スラッシュを **内部的に書き換えて** ルーティングする仕組みです。クライアントにリダイレクトを返すわけではありません。また、ルーティングの前に適用する必要があるため、`Router::layer` ではなくルータ全体を包みます。

```rust
use axum::{extract::Request, Router, ServiceExt};
use tower::Layer;
use tower_http::normalize_path::NormalizePathLayer;

#[tokio::main]
async fn main() {
    let router = Router::new().route("/foo", axum::routing::get(|| async { "foo" }));

    let app = NormalizePathLayer::trim_trailing_slash().layer(router);

    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000")
        .await
        .unwrap();
    axum::serve(listener, ServiceExt::<Request>::into_make_service(app))
        .await
        .unwrap();
}
```

この構成では `/foo/` も `/foo` も同じレスポンス(200)を返します。つまり **同一コンテンツが 2 つの URL で配信される** ことになり、SEO 上は重複 URL です。正規 URL を 1 つに寄せたい場合は、次のように自前で 308 を返すほうが意図が明確です。

```rust
use axum::{
    extract::Request,
    middleware::Next,
    response::{IntoResponse, Redirect, Response},
};

pub async fn trim_trailing_slash(req: Request, next: Next) -> Response {
    let path = req.uri().path();

    if path.len() > 1 && path.ends_with('/') {
        // 連続スラッシュを除去して protocol-relative URL (//evil.com) を防ぐ
        let trimmed = path.trim_end_matches('/');
        let trimmed = format!("/{}", trimmed.trim_start_matches('/'));

        let location = match req.uri().query() {
            Some(q) => format!("{trimmed}?{q}"),
            None => trimmed,
        };
        return Redirect::permanent(&location).into_response();
    }

    next.run(req).await
}
```

この `trim_start_matches('/')` が落とし穴 3 の対策です。

## テスト:tower の oneshot で HTTP を張らずに検証

リダイレクトは壊れても気づきにくいため、テストを書いておくと安心です。`Router` は `tower::Service` なので、`oneshot` でリクエストを 1 件流せます。

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use axum::{
        body::Body,
        http::{header, Request, StatusCode},
        middleware,
        routing::get,
        Router,
    };
    use tower::ServiceExt;

    fn app() -> Router {
        Router::new()
            .route("/foo", get(|| async { "ok" }))
            .layer(middleware::from_fn(trim_trailing_slash))
    }

    #[tokio::test]
    async fn trailing_slash_is_308() {
        let res = app()
            .oneshot(Request::get("/foo/?a=1").body(Body::empty()).unwrap())
            .await
            .unwrap();

        assert_eq!(res.status(), StatusCode::PERMANENT_REDIRECT);
        assert_eq!(res.headers()[header::LOCATION], "/foo?a=1");
    }

    #[tokio::test]
    async fn double_slash_does_not_leak_host() {
        let res = app()
            .oneshot(Request::get("//evil.example//").body(Body::empty()).unwrap())
            .await
            .unwrap();

        let loc = res.headers()[header::LOCATION].to_str().unwrap();
        assert!(!loc.starts_with("//"));
    }
}
```

`StatusCode::PERMANENT_REDIRECT` は 308 の定数です。

## 落とし穴 6 選

### 1. 恒久リダイレクトはブラウザに強くキャッシュされる

301/308 はブラウザが長期間キャッシュすることがあります。**設定ミスのまま公開すると、利用者側で戻せません**。新規ルールは次の手順で入れると安全です。

1. まず 307 で公開し、挙動とログを確認する
2. 問題なければ 308 に切り替える
3. 必要なら `Cache-Control` を併用する

### 2.
