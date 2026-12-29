---
title: "fetch のリトライ設計 5 原則:指数バックオフとジッターを TypeScript で実装する"
emoji: "📝"
type: "tech"
topics: ["claude", "ai", "openrouter"]
published: true
---


「失敗したら 3 回まで再試行する」は、1 行で書ける仕様です。しかし実装を誤ると、障害中のサーバーへさらに負荷をかけたり、同じ注文を二重に登録したりします。

この記事では、HTTP リトライの設計を次の 5 原則に整理し、外部ライブラリなしの TypeScript で実装します。

1. 再送しても安全なリクエストだけをリトライする
2. 一時的な失敗だけをリトライする
3. 指数バックオフにジッターを加える
4. サーバーの `Retry-After` を尊重する
5. 回数・時間・総量に上限を設ける

対象は Node.js 20.3 以降です(`AbortSignal.any()` を使うため)。

## 全体の判断フロー

```mermaid
flowchart TD
    A[リクエスト送信] --> B{成功?}
    B -- Yes --> Z[レスポンスを返す]
    B -- No --> C{再送して安全?}
    C -- No --> X[失敗を返す]
    C -- Yes --> D{一時的な失敗?}
    D -- No --> X
    D -- Yes --> E{試行回数が残っている?}
    E -- No --> X
    E -- Yes --> F[待機]
    F --> A
```

ポイントは、「どう待つか」より先に「そもそも再送してよいか」を判断することです。

## 原則 1:再送して安全なリクエストだけをリトライする

タイムアウトは「サーバーが処理しなかった」ことを意味しません。処理は完了し、レスポンスだけが届かなかった可能性があります。

そこで基準になるのが**冪等性**です。同じリクエストを複数回送っても、サーバーに意図される効果が 1 回の場合と同じ、という性質を指します。[RFC 9110 の 9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2) では次のように整理されています。

| メソッド | 冪等 | 自動リトライの方針 |
|---|---|---|
| GET / HEAD / OPTIONS / TRACE | はい | 対象にできる |
| PUT / DELETE | はい | 対象にできる |
| POST | いいえ | 原則しない |
| PATCH | いいえ | 原則しない |

POST を再送したい場合は、`Idempotency-Key` ヘッダーのような重複排除の仕組みを使います。[Stripe の API](https://docs.stripe.com/api/idempotent_requests) などが対応しています。

注意点は、**ヘッダーを付けるだけでは安全にならない**ことです。サーバー側がキーを保存し、重複を排除して初めて機能します。また、再送時は同じキーを使う必要があります。

## 原則 2:一時的な失敗だけをリトライする

時間をおけば結果が変わりうる失敗だけが対象です。

| 結果 | 意味 | リトライ |
|---|---|---|
| 408 | Request Timeout | する |
| 429 | Too Many Requests | 待ってからする |
| 500 / 502 / 503 / 504 | サーバーや中継点の失敗 | する |
| 400 / 401 / 403 / 404 / 422 | リクエストや権限などの問題 | しない |
| 接続エラー・タイムアウト | 応答が得られない | する |
| 呼び出し元によるキャンセル | 意図的な中断 | しない |

これは一般的な出発点です。500 が恒久的なバグを示すこともあるため、接続先 API の仕様に合わせて調整してください。

## 原則 3:指数バックオフにジッターを加える

固定間隔のリトライでは、同時に失敗した多数のクライアントが、同じタイミングで再び押し寄せます。

指数バックオフは待ち時間を倍々に延ばします。ただし、それだけでは全クライアントの再送タイミングが揃ったままです。そこで**ジッター(ランダムな揺らぎ)**を加えます。代表的な方式は次の 4 つです。

| 方式 | 待ち時間 | 特徴 |
|---|---|---|
| ジッターなし | `exp` | 再送が集中しやすい |
| Full Jitter | `random(0, exp)` | 単純で、よく分散する |
| Equal Jitter | `exp/2 + random(0, exp/2)` | 最低限の待ち時間を確保する |
| Decorrelated Jitter | `min(cap, random(base, prev * 3))` | 前回の待ち時間をもとに決める |

`exp` は `min(cap, base * 2^n)`、`n` は 0 から数えるリトライ番号です。比較の詳細は AWS Architecture Blog の [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) が参考になります。

今回は Full Jitter を採用します。`base = 500ms`、`cap = 8000ms` の場合は次のとおりです。

| リトライ | 待ち時間の範囲 | 平均 |
|---|---|---|
| 1 回目 | 0〜500ms | 約 250ms |
| 2 回目 | 0〜1,000ms | 約 500ms |
| 3 回目 | 0〜2,000ms | 約 1,000ms |
| 4 回目 | 0〜4,000ms | 約 2,000ms |
| 5 回目 | 0〜8,000ms | 約 4,000ms |

## 原則 4:Retry-After を尊重する

429 や 503 には、`Retry-After` ヘッダーが付くことがあります。形式は 2 種類です([RFC 9110 の 10.2.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3))。

```http
Retry-After: 120
Retry-After: Wed, 21 Oct 2026 07:28:00 GMT
```

秒数だけを想定すると、日付形式で `NaN` になります。両方を解釈しましょう。

また、指定が 120 秒なのに `cap` の 8 秒へ切り詰めて再送すると、サーバーの指示を無視することになります。今回の実装では、**待てる上限を超える場合はリトライせず、レスポンスを呼び出し元へ返します**。

## 実装

```ts:fetch-with-retry.ts
import { setTimeout as sleep } from "node:timers/promises";

const RETRYABLE_STATUS = new Set([408, 429, 500, 502, 503, 504]);
const IDEMPOTENT = new Set(["GET", "HEAD", "OPTIONS", "PUT", "DELETE"]);

export type RetryOptions = {
  maxAttempts?: number; // 初回を含む総試行回数
  baseMs?: number;
  capMs?: number;
  timeoutMs?: number; // 1 試行あたり
};

export function parseRetryAfter(value: string | null): number | undefined {
  if (value === null) return undefined;
  if (/^\d+$/.test(value)) return Number(value) * 1000;
  const date = Date.parse(value);
  return Number.isNaN(date) ? undefined : Math.max(0, date - Date.now());
}

export function fullJitter(retry: number, baseMs: number, capMs: number): number {
  return Math.random() * Math.min(capMs, baseMs * 2 ** retry);
}

export async function fetchWithRetry(
  input: string | URL,
  init: RequestInit = {},
  { maxAttempts = 4, baseMs = 500, capMs = 8000, timeoutMs = 5000 }: RetryOptions = {},
): Promise<Response> {
  // 不正な URL などは、リトライせずここで失敗させる
  const request = new Request(input, init);
  const retryable =
    IDEMPOTENT.has(request.method) || request.headers.has("idempotency-key");

  for (let attempt = 1; ; attempt++) {
    const isLast = !retryable || attempt >= maxAttempts;
    let waitMs = fullJitter(attempt - 1, baseMs, capMs);

    try {
      const response = await fetch(request.clone(), {
        signal: AbortSignal.any([request.signal, AbortSignal.timeout(timeoutMs)]),
      });

      if (isLast || !RETRYABLE_STATUS.has(response.status)) return response;

      const retryAfter = parseRetryAfter(response.headers.get("retry-after"));
      if (retryAfter !== undefined) {
        if (retryAfter > capMs) return response;
        // 指定時間は必ず待ち、少しだけ揺らす
        waitMs = retryAfter + Math.random() * baseMs;
      }
      // 使わないレスポンス本文は破棄する
      await response.body?.cancel();
    } catch (error) {
      if (request.signal.aborted || isLast) throw error;
    }

    await sleep(waitMs, undefined, { signal: request.signal });
  }
}
```

実装上の注意点は 3 つあります。

- **本文の再利用**:リクエスト本文は一度読むと再利用できないため、試行ごとに `clone()` しています。大きなデータの送信では、メモリ使用量に注意してください。
- **HTTP エラーは例外にならない**:`fetch` は 4xx や 5xx でも resolve します。呼び出し側で `response.ok` を確認してください。
- **タイムアウトの範囲**:`timeoutMs` の signal は、返されたレスポンスの本文読み取りにも適用されます。大きなダウンロードには専用の設計が必要です。なお、本文読み取り中の失敗はこの関数ではリトライしません。

## 原則 5:回数・時間・総量に上限を設ける

### 全体の締め切りを決める

上の既定値では、1 試行 5 秒を 4 回、その間の待機が最大で合計 3.5 秒なので、おおよそ 23.5 秒かかる可能性があります。`Retry-After` に従う場合は、さらに長くなります。

画面の応答を待つ処理などでは、全体の締め切りを呼び出し側から渡します。

```ts
const response = await fetchWithRetry("https://api.example.com/items", {
  signal: AbortSignal.timeout(10_000), // 待機を含めて 10 秒
});
```

### 多段リトライを避ける

見落としやすいのが、階層ごとのリトライの掛け算です。

```mermaid
flowchart LR
    U[クライアント<br>最大4回] --> A[API<br>最大4回] --> S[サービス<br>最大4回] --> D[(依存先)]
```

3 つの階層がそれぞれ最大 4 回試行すると、依存先への呼び出しは最悪で **4 × 4 × 4 = 64 回**になります。リトライする階層は、できるだけ 1 つに決めましょう。SDK が内部でリトライしていないかも確認が必要です。

### リトライの総量を抑える

リクエスト単位の上限だけでは、広範囲の障害時に全体の負荷が何倍にもなります。Google の SRE 本の [Handling Overload](https://sre.google/sre-book/handling-overload/) では、リクエストごとの試行回数の制限に加え、クライアント全体でのリトライ比率を制限する「リトライバジェット」が紹介されています。上のコードには含まれないため、大量の通信を扱う場合は追加を検討してください。

## テストで確認する

最初の 2 回だけ 503 を返すローカルサーバーを立てると、挙動を確認できます。

```ts:fetch-with-retry.test.ts
import assert from "node:assert/strict";
import { once } from "node:events";
import { createServer } from "node:http";
import type { AddressInfo } from "node:net";
import test from "node:test";
import { fetchWithRetry } from "./fetch-with-retry";

for (const [method, expectedStatus, expectedCount] of [
  ["GET", 200, 3],
  ["POST", 503, 1],
] as const) {
  test(`${method} の試行回数は ${expectedCount}`, async (t) => {
    let count = 0;
    const server = createServer((_req, res) => {
      res.statusCode = ++count <= 2 ? 503 : 200;
      res.end();
    });
    server.listen(0, "127.0.0.1");
    await once(server, "listening");
    t.after(() => server.close());

    const { port } = server.address() as AddressInfo;
    const response = await fetchWithRetry(
      `http://127.0.0.1:${port}`,
      { method },
      { baseMs: 1 },
    );

    assert.equal(response.status, expectedStatus);
    assert.equal(count, expectedCount);
  });
}
```

```bash
npx tsx --test fetch-with-retry.test.ts
```

実行環境の [Node.js](https://github.com/nodejs/node/blob/main/LICENSE) と、テストに使う [tsx](https://github.com/privatenumber/tsx/blob/master/LICENSE) は、いずれも MIT License で公開されています(Node.js に同梱される依存物には個別のライセンスがあります)。導入する際は、接続先の仕様に合わせてテストケースを追加してください。

## まとめ

| 原則 | 確認すること |
|---|---|
| 安全性 | 再送で二重処理が起きないか |
| 対象 | 時間をおけば直る可能性がある失敗か |
| 間隔 | 指数バックオフとジッターがあるか |
| サーバーの指示 | `Retry-After` より早く再送していないか |
| 上限 | 回数・全体の時間・総量を制御しているか |

リトライは成功率を上げる手段ですが、負荷を増やす操作でもあります。まずは、利用中の HTTP クライアントや SDK が「何を、何回、どの間隔で再送するのか」を確認するところから始めてみてください。

---

✍️ 本記事の著者: **合同会社ジモラボ**

ジモラボは、八王子を拠点に AI を活用した SaaS を多数開発しています。

- 🌐 公式サイト: https://locallab.jp
- 🔍 AI SEO 最適化 SaaS: [lookupai.jp](https://lookupai.jp)
- 📺 YouTube: [@locallab_llc](https://www.youtube.com/@locallab_llc)
- ✉️ お問い合わせ: info@locallab.jp
