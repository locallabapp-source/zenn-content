---
title: "Cache-Control 設計で迷わない 5 パターン：RFC 9111 から整理する HTTP キャッシュ"
emoji: "📝"
type: "tech"
topics: ["claude", "ai", "openrouter"]
published: true
---


「デプロイしたのに画面が古いまま」「`no-cache` を付けたのにキャッシュされている」「CDN を入れたら他人向けの表示が出ないか不安」。HTTP キャッシュの悩みは、ディレクティブの意味と **どのキャッシュに効くのか** を整理するとかなり減らせます。

この記事では、Web アプリのレスポンスを 5 種類に分け、それぞれの `Cache-Control` の考え方をまとめます。

## TL;DR

- ハッシュ付き静的ファイルは `max-age=31536000, immutable`
- HTML は `no-cache` と `ETag` で毎回確認し、個人向けは `private`、機密情報は `no-store`
- 少し古くてもよい公開データは `stale-while-revalidate` を検討する

## 前提：キャッシュは 1 か所ではない

```mermaid
flowchart LR
    B["ブラウザ<br/>(private cache)"] --> C["CDN / プロキシ<br/>(shared cache)"]
    C --> O["オリジンサーバー"]
```

**private cache** は 1 人の利用者専用、**shared cache** は複数の利用者で共有するキャッシュです。同じヘッダーでも、どちらに効くかが異なります。

| ディレクティブ | 意味 |
| --- | --- |
| `max-age=N` | N 秒間は新鮮とみなす |
| `s-maxage=N` | shared cache 向けの有効期間。`max-age` より優先 |
| `no-cache` | 保存してよいが、再利用の前に毎回検証する |
| `no-store` | 保存しない |
| `private` | shared cache には保存させない |
| `public` | shared cache を含めて保存してよい |
| `must-revalidate` | 期限切れ後は、検証せずに再利用しない |

特に間違えやすいのが `no-cache` です。名前に反して「キャッシュするな」ではありません。保存を禁じたい場合は `no-store` を使います。

もう一つの注意点は、**何も指定しないことが「キャッシュなし」を意味しない** ことです。明示的な期限がないレスポンスは、条件を満たすとキャッシュ側の推定（ヒューリスティック）で再利用される場合があります。`Last-Modified` からの経過時間の 10% を目安にする方法が代表例です。

## パターン 1：ハッシュ付き静的ファイル

```http
Cache-Control: public, max-age=31536000, immutable
```

`app.3f9a1c2b.js` のように、内容が変わるとファイル名も変わるアセット向けです。

同じ URL の中身が変わらないので、1 年間キャッシュしても更新に困りません。新しい版は新しい URL として配信されます。`immutable` は、有効期間内は内容が変わらないことを伝え、再読み込み時の無駄な再検証を避けるための指定です（対応状況はブラウザによって異なります）。

逆に、`/logo.png` や `/main.js` のような **固定名のファイルには使わないでください**。差し替えても、利用者の手元に古いものが残り続ける可能性があります。

## パターン 2：HTML

```http
Cache-Control: no-cache
ETag: "abc123"
```

HTML は、新しいハッシュ付きアセットを指し示す入口です。ここが古いままだと、デプロイしても新しい画面に切り替わりません。

`no-cache` なら、保存したうえで毎回サーバーに確認します。

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant S as サーバー
    B->>S: GET /
    S-->>B: 200 OK + ETag "abc123"
    B->>S: GET / (If-None-Match "abc123")
    S-->>B: 304 Not Modified（本文なし）
```

内容が同じなら `304` が返り、本文の転送を省けます。通信の往復は発生しますが、鮮度と転送量のバランスが取りやすい設定です。

なお、これはログイン状態によらず同じ内容を返す HTML を想定しています。利用者ごとに内容が変わる HTML は、次のパターン 3 か 5 で扱います。

## パターン 3：利用者ごとに異なるレスポンス

```http
Cache-Control: private, no-cache
```

マイページや通知一覧のように、人によって内容が変わるレスポンス向けです。`private` で shared cache への保存を防ぎ、`no-cache` でブラウザにも再利用前の検証を求めます。

ここで覚えておきたいのは、**リクエストに Cookie が付いているだけでは、仕様上 shared cache への保存は禁止されない** ことです。`Authorization` ヘッダー付きのリクエストには保存の制限がありますが、Cookie セッションは別扱いです。CDN ごとの既定動作に頼らず、オリジン側で `private` を明示しましょう。

また、`private` はアクセス制御や暗号化の機能ではありません。ブラウザには保存されるため、共用端末に残したくない情報はパターン 5 を使います。

## パターン 4：少し古くてもよい公開データ

```http
Cache-Control: public, max-age=60, stale-while-revalidate=300
```

お知らせ一覧や公開ランキングなど、数分の遅れを許容できるデータ向けです。

- 0〜60 秒：キャッシュをそのまま返す
- 60〜360 秒：古いキャッシュを返しつつ、裏で再検証できる
- それ以降：再検証してから返す

利用者を待たせにくい一方、最大で 6 分ほど前のデータが表示される可能性があります。在庫数や残高など、古い値が判断ミスにつながるものには向きません。

注意したいのは `s-maxage` との組み合わせです。RFC 9111 では、`s-maxage` は shared cache に対して「期限切れ後は検証なしで再利用しない」という意味も持ちます。そのため、CDN で期限切れのレスポンスを返せなくなる場合があります。

ブラウザと CDN で期間を分けたい場合は、利用中の CDN が対応していれば `CDN-Cache-Control`（RFC 9213）も選択肢です。

```http
Cache-Control: max-age=0, must-revalidate
CDN-Cache-Control: max-age=60, stale-while-revalidate=300
```

`stale-while-revalidate` の扱いは実装差があるため、導入前に CDN の公式ドキュメントを確認してください。

## パターン 5：保存させたくないレスポンス

```http
Cache-Control: no-store
```

個人情報の詳細、決済関連の画面、一度だけ表示するトークンなどに使います。

安全そうだからと全レスポンスに付けると、毎回全量を取得することになります。ブラウザの「戻る」を高速化する bfcache に影響する場合もあるため、対象を絞るのがおすすめです。

また、`no-store` を後から付けても、すでに保存されたキャッシュが消えるとは限りません。CDN に残っている場合は、パージも必要です。

## 実装例 1：nginx で SPA を配信する

ビルド成果物のうち、`/assets/` 配下がすべてハッシュ付きファイル名である構成を想定します。

```nginx
server {
    listen 8080;
    root /usr/share/nginx/html;

    # ハッシュ付きアセット
    location /assets/ {
        try_files $uri =404;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # HTML と SPA のフォールバック
    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache";
    }
}
```

ポイントは 3 つあります。

1. `/assets/` は、ファイルがなければ `404` にします。`index.html` へフォールバックすると、JS の URL に HTML が返り、それが長期キャッシュされる事故につながります。
2. `add_header` は、`always` を付けなければ `404` などには付きません。この例では、この挙動が長期キャッシュの防止に役立ちます。
3. `location` 内に `add_header` を書くと、既定では上位階層の `add_header` が引き継がれません。セキュリティヘッダーを `server` で指定している場合は、消えていないか確認してください。

`location /` には画像などの固定名ファイルも含まれますが、`no-cache` なので差し替えは反映されます。

## 実装例 2：Node.js で ETag を扱う

仕組みを確認するための、依存パッケージなしの最小例です。

```javascript
// server.mjs
import { createServer } from "node:http";
import { createHash } from "node:crypto";

const body = "<!doctype html><title>demo</title><h1>Hello</h1>";
const etag = `"${createHash("sha256").update(body).digest("base64url")}"`;

createServer((req, res) => {
  const headers = { "Cache-Control": "no-cache", ETag: etag };

  // If-None-Match は弱い比較を行うため、W/ を除いて照合する
  const matched = (req.headers["if-none-match"] ?? "")
    .split(",")
    .map((v) => v.trim().replace(/^W\//, ""))
    .some((v) => v === etag || v === "*");

  if (matched) {
    res.writeHead(304, headers);
    res.end();
    return;
  }

  res.writeHead(200, {
    ...headers,
    "Content-Type": "text/html; charset=utf-8",
  });
  res.end(body);
}).listen(3000);
```

この例はパスやメソッドを区別していません。実際のアプリでは、フレームワークや配信サーバーの ETag 機能を使うのが基本です。

## 動作確認

まずヘッダーを確認します。

```bash
curl -sD - -o /dev/null http://localhost:3000/
```

返ってきた `ETag` を指定して、もう一度リクエストします。

```bash
curl -sD - -o /dev/null \
  -H 'If-None-Match: "ここに ETag の値"' \
  http://localhost:3000/
```

`304 Not Modified` が返れば、再検証が機能しています。CDN を使う場合は、`Age` ヘッダーや CDN 固有のキャッシュ状態ヘッダーも確認しましょう。

## 見落としやすい Vary

同じ URL でも、リクエストヘッダーによって内容を変える場合は `Vary` が必要です。

```http
Vary: Accept-Encoding, Accept-Language
```

これがないと、日本語版のレスポンスが英語を求める利用者に返る、といったことが起こり得ます。一方、`Vary: User-Agent` のように値の種類が多いヘッダーを指定すると、ヒット率が大きく下がります。CDN によって `Vary` の対応範囲が異なる点にも注意が必要です。

## まとめ

| レスポンス | 推奨の出発点 |
| --- | --- |
| ハッシュ付きアセット | `public, max-age=31536000, immutable` |
| 共通の HTML | `no-cache` + `ETag` |
| 利用者ごとの内容 | `private, no-cache` |
| 遅れを許容できる公開データ | `public, max-age=60, stale-while-revalidate=300` |
| 保存させたくない情報 | `no-store` |

設計するときは、次の順に考えると整理しやすくなります。

1. 保存してよいか
2. 複数の利用者で共有してよいか
3. 何秒までなら古くてもよいか
4. 更新時に URL が変わるか

表示速度の改善は、利用者の体験だけでなく、サイトの検索対策を見直すきっかけにもなります。AI 時代の SEO に関心のある方は、当社の [lookupai.jp](https://lookupai.jp) もご覧ください。

## 参考リンク

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
- [RFC 8246: HTTP Immutable Responses](https://www.rfc-editor.org/rfc/rfc8246)
- [RFC 9213: Targeted HTTP Cache Control](https://www.rfc-editor.org/rfc/rfc9213)
- [MDN: Cache-Control](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Cache-Control)
- [nginx: ngx_http_headers_module](https://nginx.org/en/docs/http/ngx_http_headers_module.html)

本記事で使用した OSS のライセンスは、[nginx が 2-clause BSD License](https://nginx.org/LICENSE)、[Node.js が MIT License](https://github.com/nodejs/node/blob/main/LICENSE)（同梱される依存ライブラリは各ライセンス）です。

---

✍️ 本記事の著者: **合同会社ジモラボ**

ジモラボは、八王子を拠点に AI を活用した SaaS を多数開発しています。

- 🌐 公式サイト: https://locallab.jp
- 🔍 AI SEO 最適化 SaaS: [lookupai.jp](https://lookupai.jp)
- 📺 YouTube: [@locallab_llc](https://www.youtube.com/@locallab_llc)
- ✉️ お問い合わせ: info@locallab.jp
