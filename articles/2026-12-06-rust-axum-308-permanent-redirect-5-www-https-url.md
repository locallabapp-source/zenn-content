---
title: "Rust + axum で 308 Permanent Redirect を 5 パターンで実装する(www 統一・HTTPS 強制・旧 URL 移行・末尾スラッシュ・テスト)"
emoji: "📝"
type: "tech"
topics: ["claude", "ai", "openrouter"]
published: true
---


## TL;DR

- axum では `Redirect::permanent()` が **308 Permanent Redirect** を返す。`Redirect::to()` は 303、`Redirect::temporary()` は 307。
- 301 ではなく 308 を選ぶ利点は、**メソッドとボディが変わらない**こと(POST が GET に化けない)。
- この記事では次の 5 パターンを、コピペで動く最小コードで実装する。
  1. 単一ルートの恒久移転
  2. パラメータ付き旧 URL の移行
  3. `www` → apex(正規ホスト)統一
  4. プロキシ配下での HTTPS 強制
  5. 末尾スラッシュ正規化
- 実装にはハマりどころが 2 つある。`Redirect` は不正な値で **panic** する。末尾スラッシュ処理は **オープンリダイレクト**を作りやすい。どちらも対策コードを示す。
- 検証は `tower::ServiceExt::oneshot` でサーバーを起動せずに行う。

動作確認の前提は次のとおり。

| 項目 | バージョン | ライセンス |
|---|---|---|
| Rust | 1.75 以降 | MIT / Apache-2.0 |
| axum | 0.7 系 | MIT |
| tokio | 1.x | MIT |
| tower | 0.5 | MIT |

## 背景:なぜ 301 ではなく 308 か

リダイレクトのステータスコードは、**恒久/一時**と**メソッド変更の可否**の 2 軸で整理できる。

| コード | 恒久/一時 | メソッド維持 | axum の API |
|---|---|---|---|
| 301 Moved Permanently | 恒久 | 保証なし(歴史的に POST→GET になりうる) | `Redirect::to` 系の `with_status_code` 等で自作 |
| 302 Found | 一時 | 保証なし | 同上 |
| 303 See Other | 一時 | GET に変更 | `Redirect::to()` |
| 307 Temporary Redirect | 一時 | **維持** | `Redirect::temporary()` |
| 308 Permanent Redirect | 恒久 | **維持** | `Redirect::permanent()` |

308 は RFC 7538 で定義され、現在は RFC 9110(HTTP Semantics)に統合されている。301 は仕様上「クライアントがメソッドを GET に変えてもよい」という曖昧さを持つ。API エンドポイントや Webhook の URL を移転するなら、**メソッドが保証される 308** が安全である。

SEO 面では、Google Search Central のドキュメントで 301 と 308 はどちらも「恒久的なリダイレクト」のシグナルとして扱われると説明されている。ブラウザで閲覧するページの移転でも 308 を使って問題ない。

```mermaid
flowchart LR
    A[リクエスト] --> B{ホストは正規?}
    B -- いいえ --> R1[308 → 正規ホスト]
    B -- はい --> C{HTTPS?}
    C -- いいえ --> R2[308 → https]
    C -- はい --> D{ルートに一致?}
    D -- はい --> H[ハンドラ]
    D -- いいえ --> E{末尾スラッシュ?}
    E -- はい --> R3[308 → スラッシュなし]
    E -- いいえ --> N[404]
```

この記事の実装は、上の流れをそのままコードにしたものである。

## セットアップ

```toml
[package]
name = "redirect-demo"
version = "0.1.0"
edition = "2021"

[dependencies]
axum = "0.7"
tokio = { version = "1", features = ["full"] }

[dev-dependencies]
tower = { version = "0.5", features = ["util"] }
```

## パターン 1:単一ルートの恒久移転

最も単純なケースとして、`/about` を `/company` に移転する。

```rust
use axum::{response::Redirect, routing::get, Router};

async fn old_about() -> Redirect {
    Redirect::permanent("/company")
}

async fn company() -> &'static str {
    "company page"
}

fn routes() -> Router {
    Router::new()
        .route("/about", get(old_about))
        .route("/company", get(company))
}
```

`get` だけを登録すると、POST は 405 になる。メソッドを問わず移転したい API では `any` を使う。

```rust
use axum::routing::any;

Router::new().route("/api/v1/hook", any(|| async { Redirect::permanent("/api/v2/hook") }));
```

308 ならクライアントは **同じメソッド・同じボディで再送**するため、Webhook の URL 変更でもペイロードが失われない。ただし、リダイレクトに追従しない Webhook 送信側も存在する。送信側の仕様は事前に確認しておく。

## パターン 2:パラメータ付き旧 URL の移行

`/blog/:slug` を `/articles/:slug` に移す例である。ここに **panic の落とし穴**がある。

`Redirect::permanent(&str)` は内部で文字列を `HeaderValue` に変換し、変換に失敗すると `expect` で panic する。`Path<String>` は URL デコード済みの値を返すため、`%0D%0A`(改行)を含むパスが来ると、不正なヘッダ値になって panic しうる。ホワイトリスト検証を必ず挟む。

```rust
use axum::{extract::Path, http::StatusCode, response::{IntoResponse, Redirect, Response}};

fn is_valid_slug(s: &str) -> bool {
    !s.is_empty()
        && s.len() <= 128
        && s.bytes().all(|b| b.is_ascii_alphanumeric() || b == b'-' || b == b'_')
}

async fn old_blog(Path(slug): Path<String>) -> Response {
    if !is_valid_slug(&slug) {
        return StatusCode::NOT_FOUND.into_response();
    }
    Redirect::permanent(&format!("/articles/{slug}")).into_response()
}
```

ルート登録は次のとおり。

```rust
Router::new().route("/blog/:slug", get(old_blog))
```

なお axum 0.8 以降はパスパラメータの記法が `/{slug}` に変わっている。0.8 に上げる場合は書き換えが必要である。日本語スラッグを使っているサイトでは、`is_valid_slug` を Unicode 対応にするか、再エンコードする方針を決めておく。

## パターン 3:www → apex(正規ホスト)統一

`www.example.com` と `example.com` が両方生きていると、検索エンジンからは別サイトとして評価が分散しうる。ミドルウェアで正規ホストに寄せる。

```rust
use axum::{
    extract::Request,
    http::header,
    middleware::Next,
    response::{IntoResponse, Redirect, Response},
};

const CANONICAL_HOST: &str = "example.com";

fn host_of(req: &Request) -> Option<String> {
    let raw = req.headers().get(header::HOST)?.to_str().ok()?;
    // ポート番号を除去して小文字化
    Some(raw.split(':').next().unwrap_or(raw).to_ascii_lowercase())
}

async fn canonical_host(req: Request, next: Next) -> Response {
    if let Some(host) = host_of(&req) {
        if host == format!("www.{CANONICAL_HOST}") {
            let pq = req
                .uri()
                .path_and_query()
                .map(|pq| pq.as_str())
                .unwrap_or("/");
            return Redirect::permanent(&format!("https://{CANONICAL_HOST}{pq}")).into_response();
        }
    }
    next.run(req).await
}
```

ポイントは 3 つある。

- **パスとクエリを必ず引き継ぐ**。`path_and_query` を使うと `?utm_source=...` なども保持される。
- Host ヘッダは大文字小文字が混在しうるので `to_ascii_lowercase()` で正規化する。
- 移転先は `https://` を明示する。ここで `http://` に飛ばすとリダイレクトが 2 回になる。

## パターン 4:プロキシ配下での HTTPS 強制

Traefik、nginx、ロードバランサなどの背後で動かすと、アプリが見るのは常に平文 HTTP になる。この場合は `X-Forwarded-Proto` ヘッダで判定する。

```rust
async fn force_https(req: Request, next: Next) -> Response {
    let proto = req
        .headers()
        .get("x-forwarded-proto")
        .and_then(|v| v.to_str().ok())
        .unwrap_or("https");

    if proto.eq_ignore_ascii_case("http") {
        if let Some(host) = host_of(&req) {
            let pq = req
                .uri()
                .path_and_query()
                .map(|pq| pq.as_str())
                .unwrap_or("/");
            return Redirect::permanent(&format!("https://{host}{pq}")).into_response();
        }
    }
    next.run(req).await
}
```

注意点は次の 3 つである。

1. **`X-Forwarded-Proto` は信頼できるプロキシが付与した場合のみ有効**。アプリが直接インターネットに公開されていると、クライアントが偽装できる。偽装されても被害は限定的(リダイレクトされるだけ)だが、設計として意識しておく。
2. Host ヘッダをそのままリダイレクト先に使うと、**Host ヘッダインジェクション**の懸念がある。本番では許可ホストのリストと照合するのが望ましい。
3. 可能ならリダイレクトはプロキシ層(エッジ)で行い、アプリ側は二重の保険と位置づける。

ホスト許可リストによる強化版は次のとおり。

```rust
const ALLOWED_HOSTS: &[&str] = &["example.com"];

fn is_allowed(host: &str) -> bool {
    ALLOWED_HOSTS.contains(&host)
}
```

`force_https` の中で `is_allowed(&host)` を確認し、許可リスト外なら 400 を返す。

## パターン 5:末尾スラッシュ正規化(オープンリダイレクトに注意)

`/pricing/` を `/pricing` に寄せる。`tower-http` の `NormalizePath` は URI を**内部で書き換える**だけでリダイレクトしない。外部に見える URL を一本化したいなら、自前でリダイレクトを返す。

`Router::layer` で付けたミドルウェアは、ルートが一致した後にしか動かない。そこで **`fallback`** を使い、一致しなかったパスだけを処理する。

```rust
use axum::http::{StatusCode, Uri};

async fn fallback(uri: Uri) -> Response {
    let path = uri.path();

    if path.len() > 1 && path.ends_with('/') {
        // 先頭の連続スラッシュを 1 つにまとめる(重要)
        let trimmed = path.trim_end_matches('/');
        let normalized = format!("/{}", trimmed.trim_start_matches('/'));

        let target = match uri.query() {
            Some(q) => format!("{normalized}?{q}"),
            None => normalized,
        };
        return Redirect::permanent(&target).into_response();
    }

    StatusCode::NOT_FOUND.into_response()
}
```

`trim_start_matches('/')` が重要なガードになっている。これがないと、`//evil.example/` というパスで次のようになる。

- `trim_end_matches('/')` の結果は `//evil.example`
- `Location: //evil.example` は **プロトコル相対 URL** として解釈され、外部サイトへ飛ばされる

これは典型的な**オープンリダイレクト**である。リダイレクト先を組み立てるときは、次の点を確認する。

- ユーザー入力由来の文字列が `//` や `/\` で始まっていないか
- スキーム(`https:` など)を含んでいないか
- 可能な限り固定プレフィックス(`/articles/` など)を付けているか

## 全体を組み立てる

```rust
use axum::{middleware, routing::get, Router};

pub fn app() -> Router {
    Router::new()
        .route("/about", get(old_about))
        .route("/company", get(company))
        .route("/blog/:slug", get(old_blog))
        .route("/pricing", get(|| async { "pricing" }))
        .fallback(fallback)
        .layer(middleware::from_fn(force_https))
        .layer(middleware::from_fn(canonical_host))
}

#[tokio::main]
async fn main() {
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app()).await.unwrap();
}
```

`.layer()` は**後に書いたものが外側**になる。上の例では `canonical_host` が最初に実行され、次に `force_https` が実行される。ホスト統一を先にしておくと、`www` + HTTP のアクセスが `https://example.com/...` へ **1 回のリダイレクトで**到達する。順序を逆にすると 2 回に増える。

## テスト:サーバーを起動せずに検証する

`tower::ServiceExt::oneshot` を使うと、ポートを開かずに `Router` へ直接リクエストを流せる。

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use axum::{
        body::Body,
        http::{header, Request, StatusCode},
    };
    use tower::ServiceExt;

    async fn get_status_and_location(uri: &str, headers: &[(&str, &str)]) -> (StatusCode, Option<String>) {
        let mut builder = Request::builder().uri(uri);
        for (k, v) in headers {
            builder = builder.header(*k, *v);
        }
        let res = app().oneshot(builder.body(Body::empty()).unwrap()).await.unwrap();
        let loc = res
            .headers()
            .get(header::LOCATION)
            .map(|v| v.to_str().unwrap().to_string());
        (res.status(), loc)
    }

    #[tokio::test]
    async fn single_route_is_308() {
        let (s, l) = get_status_and_location("/about", &[]).await;
        assert_eq!(s, StatusCode::PERMANENT_REDIRECT);
        assert_eq!
