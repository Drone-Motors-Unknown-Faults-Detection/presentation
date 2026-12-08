# 口試提詞機

畢業專題「Deep learning based approaches for drone motors unknown faults detection」口試用的講稿網頁。每頁對應一張投影片，用按鈕或鍵盤切換。

## 使用方式

| 操作 | 按鍵 |
| --- | --- |
| 下一頁 | → / PageDown / 空白鍵 / Enter（簡報筆通常送 PageDown） |
| 上一頁 | ← / PageUp / Backspace |
| 開始／暫停計時 | T |
| 字體放大／縮小 | + / - |
| 只看重點（關鍵字模式） | K |
| 預測提問（可搜尋） | Q，Esc 離開搜尋 |
| 手機 | 點下方按鈕（「下一頁」在左側，方便左手拇指操作）；滑動只會捲動講稿，不會換頁 |

- 頁碼與投影片右下角一致：封面、摘要、Outline 之後從 P1 開始。
- 網址帶 `#p=10` 可直接跳到第 10 個頁面（從 0 起算）。
- 計時顏色：綠色＝在該頁目標時間內，黃色＝超時 20 秒內，紅色＝超過 20 秒。

## 修改講稿

講稿內容都在 `public/script.json`：`pages` 是每頁講稿，`qa` 是預測提問。改完推上 GitHub 即可重新部署。

## 部署到 Cloudflare Workers

這是純靜態網站，`wrangler.jsonc` 只設定靜態資源目錄 `public/`，不需要 Worker 程式碼。

**方法一：Cloudflare 自動部署（建議）**

1. Cloudflare Dashboard → Workers & Pages → Create → Import a repository
2. 選這個 repo，Build command 留空，Deploy command 用預設的 `npx wrangler deploy`
3. 之後每次 push 到 `main` 都會自動重新部署

**方法二：本機指令**

```bash
npx wrangler login
npx wrangler deploy
```

## 注意

這個 repo 是公開的，部署後網址任何人都能開啟。若不想公開講稿，可在 Cloudflare 對這個 Worker 開啟 Access（Zero Trust）登入保護。
