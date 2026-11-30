# 妖怪診断

7 つの質問に答えると「あなたを妖怪に例えると何になるか」を診断し、結果を X でシェアできる Next.js アプリです。

## 開発

```bash
npm install
npm run dev     # http://localhost:3000
npm test        # Vitest（watch モード。1 回だけなら npx vitest run）
npm run lint
npm run build
```

## 環境変数

| 名前 | 用途 | 未設定時 |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | シェア URL・OGP 画像の絶対 URL（`metadataBase`） | `http://localhost:3000` |

本番では必ず設定してください。未設定だとシェアされるリンクと OGP 画像の URL が localhost を指します。

## 構成

```
app/
  page.tsx                          トップ（診断の入口）
  quiz/page.tsx                     質問画面（components/Quiz を表示）
  result/[yokaiId]/page.tsx         結果ページ（6 匹分を静的生成）
  result/[yokaiId]/opengraph-image  結果ごとの OGP 画像
components/
  Quiz.tsx                          回答の状態管理と結果ページへの遷移
  ShareButtons.tsx                  X シェア・URL コピー
lib/
  yokai/                            妖怪・質問データと診断ロジック（diagnose）
  share.ts / og.ts / site.ts        シェア URL・OGP 文言・サイト URL
proxy.ts                            未定義の妖怪 ID を本物の 404 にする
```

診断ロジックとデータは `lib/yokai/` に閉じていて、UI からは `diagnose(questions, answers, yokaiOrder)` だけを呼びます。同点のときは `YOKAI` 配列で先に定義された妖怪が選ばれます。

## OGP 画像のフォント

OGP 画像には、使う文字だけを含む Noto Sans JP Bold のサブセット（`assets/og/`）を使っています。妖怪の名前・キャッチコピー・OGP の見出しを変えたら、フォントを作り直してください（ネットワーク接続が必要です）。

```bash
npm run og:font
```

足りない文字があると `lib/og.test.ts` が失敗するので、作り直し忘れはテストで気づけます。
