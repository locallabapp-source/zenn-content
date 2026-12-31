---
title: "TypeScript の fetch を壊れにくくする5つの設計: タイムアウトから冪等性まで"
emoji: "📝"
type: "tech"
topics: ["claude", "ai", "openrouter"]
published: true
---


外部 API を呼ぶコードは、`await fetch(url)` の1行で書けます。しかし本番環境では、応答が返ってこない、一時的に 503 になる、レート制限で 429 が返る、といったことが起こります。

そこで「失敗したら3回リトライ」と足すだけでは、混雑している相手にさらに負荷をかけたり、同じ注文を二重に作ったりするおそれがあります。

この記事では、次の5つを順に整理し、最後に1つの関数にまとめます。

1. タイムアウトを2段階で設定する
2. リトライする失敗を選ぶ
3. 指数バックオフにジッターを加える
4. `Retry-After` を尊重する
5. 冪等性を確認してから再送する

対象は Node.js 20 系の後半以降です（`AbortSignal.any()` を使います）。

## 前提: fetch は HTTP エラーで例外を投げない

`fetch` の Promise は、404 や 500 が返っても解決されます。reject されるのは、ネットワークエラーや中断などの場合です。

```ts
const res = await fetch("https://example.com/api/items");

if (!res.ok) {
  // 4xx / 5xx はここで扱う
  throw new Error(`HTTP ${res.status}`);
}
```

つまりリトライ処理では、「例外」と「ステータスコード」の両方を見る必要があります。

## 1. タイムアウトを2段階で設定する

`AbortSignal.timeout()` を使うと、タイムアウトを短く書けます。

```ts
const res = await fetch(url, {
  signal: AbortSignal.timeout(5_000),
});
```

時間切れになると、`name` が `TimeoutError` の例外で中断されます。このシグナルはレスポンス本文の読み取りにも効くため、`res.json()` の途中で中断される場合もあります。

リトライを入れる場合は、次の2つを分けて考えます。

| 種類 | 役割 |
|---|---|
| 試行ごとのタイムアウト | 1回の呼び出しが固まるのを防ぐ |
| 全体のデッドライン | リトライと待機を含めた上限を決める |

試行ごとに5秒、最大4回なら、待機を除いても最悪20秒です。呼び出し元が10秒しか待てないなら、残りの処理は無駄になります。

2つのシグナルは `AbortSignal.any()` で合成できます。

```ts
const total = AbortSignal.timeout(10_000);

// 試行のたびに作り直す
const signal = AbortSignal.any([total, AbortSignal.timeout(3_000)]);
```

## 2. リトライする失敗を選ぶ

すべての失敗が、再送で直るわけではありません。

| 結果 | 再送 | 理由 |
|---|---|---|
| ネットワークエラー、タイムアウト | 候補 | 一時的な障害の可能性がある |
| 408 Request Timeout | 候補 | サーバが受信を待ちきれなかった |
| 429 Too Many Requests | 候補 | 時間を置けば通る可能性がある |
| 500 / 502 / 503 / 504 | 候補 | サーバや中継の一時的な不調の可能性がある |
| 400 / 401 / 403 / 404 / 422 | しない | リクエストや権限を直す必要がある |

これは出発点となる目安です。API によっては、429 が「月間の利用枠を使い切った」ことを表すなど、待っても回復しない場合があります。相手のドキュメントにあるエラーコードも確認してください。

## 3. 指数バックオフにジッターを加える

指数バックオフは、待ち時間を 0.5秒、1秒、2秒のように伸ばす方法です。

ただし、多数のクライアントが同時に失敗すると、全員が同じタイミングで再送します。そこで待ち時間に乱数（ジッター）を加え、再送を分散させます。

```ts
function backoffMs(attempt: number, base = 500, cap = 8_000): number {
  const ceiling = Math.min(cap, base * 2 ** (attempt - 1));
  return Math.random() * ceiling;
}
```

これは 0 から上限値までの乱数を使う「Full Jitter」と呼ばれる方式です。

| 失敗した回数 | 待ち時間の範囲 |
|---|---|
| 1回目 | 0〜0.5秒 |
| 2回目 | 0〜1秒 |
| 3回目 | 0〜2秒 |
| 5回目以降 | 0〜8秒 |

## 4. Retry-After を尊重する

429 や 503 には、`Retry-After` ヘッダーが付くことがあります。値の形式は「秒数」と「HTTP 日付」の2種類です。

```ts
function retryAfterMs(res: Response): number | null {
  const value = res.headers.get("retry-after")?.trim();
  if (!value) return null;

  if (/^\d+$/.test(value)) return Number(value) * 1000;

  const date = Date.parse(value);
  return Number.isNaN(date) ? null : Math.max(0, date - Date.now());
}
```

指定された時間が長すぎる場合に、勝手に短く切り詰めて再送するのは避けます。その場では諦めて呼び出し元に結果を返し、必要ならジョブキューなどで後から実行するほうが安全です。

## 5. 冪等性を確認してから再送する

最も注意したいのがここです。**タイムアウトは「処理されなかった」ことを意味しません。**

```text
クライアント                 サーバ
    |---- POST /orders ------->|
    |                          | 注文を作成（成功）
    |      X<--- 201 ----------| 応答が届かない
    |  タイムアウト             |
    |---- POST /orders ------->|
    |                          | 注文をもう1件作成
```

何度実行しても意図した効果が変わらない性質を、冪等性と呼びます。RFC 9110 では、GET、HEAD、OPTIONS、TRACE、PUT、DELETE が冪等なメソッドとされています。POST と PATCH は、冪等であるとは保証されていません。

POST を安全に再送する代表的な方法が、冪等キーです。

```ts
const idempotencyKey = crypto.randomUUID(); // 操作ごとに1回だけ生成

await resilientFetch("https://example.com/api/orders", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Idempotency-Key": idempotencyKey,
  },
  body: JSON.stringify({ itemId: "item-1", quantity: 1 }),
});
```

ポイントは2つあります。

- 同じ操作の再送では、同じキーを使う
- **サーバ側がキーに対応している場合にだけ有効**

ヘッダーを付けるだけでは、二重実行は防げません。ヘッダー名や保持期間は API ごとに確認してください。

## まとめて実装する

5つを組み合わせると、次のようになります。学習用の最小例です。

```ts
import { setTimeout as sleep } from "node:timers/promises";

const IDEMPOTENT = new Set(["GET", "HEAD", "OPTIONS", "PUT", "DELETE"]);
const RETRYABLE = new Set([408, 429, 500, 502, 503, 504]);

type RetryOptions = {
  maxAttempts?: number; // 初回を含む
  attemptTimeoutMs?: number;
  totalTimeoutMs?: number;
  maxDelayMs?: number;
};

function backoffMs(attempt: number, cap: number): number {
  return Math.random() * Math.min(cap, 500 * 2 ** (attempt - 1));
}

function retryAfterMs(res: Response): number | null {
  const value = res.headers.get("retry-after")?.trim();
  if (!value) return null;
  if (/^\d+$/.test(value)) return Number(value) * 1000;
  const date = Date.parse(value);
  return Number.isNaN(date) ? null : Math.max(0, date - Date.now());
}

export async function resilientFetch(
  url: string,
  init: RequestInit = {},
  options: RetryOptions = {},
): Promise<Response> {
  const {
    maxAttempts = 4,
    attemptTimeoutMs = 3_000,
    totalTimeoutMs = 10_000,
    maxDelayMs = 8_000,
  } = options;

  const method = (init.method ?? "GET").toUpperCase();
  const headers = new Headers(init.headers);
  const canRetry = IDEMPOTENT.has(method) || headers.has("idempotency-key");

  const deadline = Date.now() + totalTimeoutMs;
  const total = AbortSignal.timeout(totalTimeoutMs);
  const outer = init.signal ? AbortSignal.any([init.signal, total]) : total;

  new URL(url); // 不正な URL はリトライ前に失敗させる

  for (let attempt = 1; ; attempt++) {
    const isLast = !canRetry || attempt >= maxAttempts;
    const signal = AbortSignal.any([
      outer,
      AbortSignal.timeout(attemptTimeoutMs),
    ]);
    let delay: number;

    try {
      const res = await fetch(url, { ...init, headers, signal });
      if (isLast || !RETRYABLE.has(res.status)) return res;

      const serverDelay = retryAfterMs(res);
      delay = serverDelay ?? backoffMs(attempt, maxDelayMs);

      // 待てない長さなら、最後のレスポンスを返す
      if (delay > maxDelayMs || Date.now() + delay >= deadline) return res;

      await res.body?.cancel(); // 使わない本文を破棄する
    } catch (error) {
      if (outer.aborted || isLast) throw error;
      delay = backoffMs(attempt, maxDelayMs);
    }

    await sleep(delay, undefined, { signal: outer });
  }
}
```

使う側では、最後に `res.ok` を確認します。

```ts
const res = await resilientFetch("https://example.com/api/items");
if (!res.ok) throw new Error(`HTTP ${res.status}`);
const items = await res.json();
```

この例には、次の制限があります。

- `body` に `ReadableStream` を渡す場合は、そのまま再送できません
- 成功後の本文読み取り中に起きたエラーは、リトライしません
- 引数は URL 文字列だけで、`Request` オブジェクトには対応していません

### 動作を確かめる

2回失敗してから成功するサーバを立てると、再送の様子を観察できます。

```ts
import { createServer } from "node:http";

let count = 0;

createServer((_req, res) => {
  count++;
  console.log(`request #${count}`);

  if (count <= 2) {
    res.writeHead(503, { "Retry-After": "1" }).end();
    return;
  }
  res.writeHead(200).end("ok");
}).listen(3000);
```

`http://localhost:3000` を GET と POST で呼び分けると、冪等性による挙動の違いも確認できます。サーバを再起動すると、カウントは戻ります。

## 運用で気をつけたい2点

### リトライを重ねない

画面、API サーバ、SDK の3層がそれぞれ最大4回試行すると、最下層への呼び出しは最悪で 4 × 4 × 4 = 64回になります。

どの層がリトライを担当するかを決め、利用中の SDK に自動リトライがあるかも確認しましょう。

### 回数を記録する

リトライで成功すると、障害の兆候が見えにくくなります。試行回数、ステータスコード、所要時間を記録しておくと、相手の不調に気づきやすくなります。URL のクエリや認証ヘッダーは、ログに残さないように注意してください。

## ライブラリを使う選択肢

自作せず、OSS を使う方法もあります。

| ライブラリ | 特徴 | ライセンス |
|---|---|---|
| [ky](https://github.com/sindresorhus/ky) | fetch ベースの HTTP クライアント | MIT |
| [p-retry](https://github.com/sindresorhus/p-retry) | 任意の非同期処理をリトライ | MIT |
| [cockatiel](https://github.com/connor4312/cockatiel) | リトライやサーキットブレーカーなど | MIT |

導入時は、既定の対象メソッド、`Retry-After` の扱い、タイムアウトが「試行ごと」か「全体」かを確認してください。

## まとめ

- タイムアウトは、試行ごとと全体の2段階にする
- 再送で回復しそうな失敗だけをリトライする
- 指数バックオフにはジッターを加える
- `Retry-After` より早く再送しない
- POST は、冪等性の仕組みを確認してから再送する

リトライは成功率を上げる一方、相手への負荷と二重実行のリスクも増やします。まずは、手元のコードの `fetch` にタイムアウトがあるかを確認してみてください。

## 参考リンク

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)（冪等なメソッド、Retry-After）
- [RFC 6585: Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585)（429）
- [MDN: AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal)
- [Node.js: Timers](https://nodejs.org/api/timers.html)
- [AWS: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Stripe API: Idempotent requests](https://docs.stripe.com/api/idempotent_requests)

---

✍️ 本記事の著者: **合同会社ジモラボ**

ジモラボは、八王子を拠点に AI を活用した SaaS を多数開発しています。

- 🌐 公式サイト: https://locallab.jp
- 🔍 AI SEO 最適化 SaaS: [lookupai.jp](https://lookupai.jp)
- 📺 YouTube: [@locallab_llc](https://www.youtube.com/@locallab_llc)
- ✉️ お問い合わせ: info@locallab.jp
