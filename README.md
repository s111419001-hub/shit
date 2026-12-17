# Café Note｜不限時咖啡廳地圖

台灣不限時、有插座、適合讀書工作的文青咖啡廳探索地圖與遊牧社群筆記。

## 頁面

| 頁面 | 檔案 | 說明 |
| --- | --- | --- |
| 首頁 | `index.html` | 網站入口 |
| 咖啡廳地圖 | `map.html` | Leaflet 地圖探索 |
| 互動區 | `community.html` | 社群筆記與留言（Firestore 即時同步） |
| 準備清單 | `guide.html` | 出門工作前的準備清單 |
| 網站導覽 | `sitemap.html` | 全站導覽 |

## 技術

- React 19 + Vite 8（多頁面設定）
- Tailwind CSS 4
- Leaflet 地圖
- Firebase Firestore（社群貼文與留言）
- Motion 動畫、lucide-react 圖示

## 專案結構

```
.
├── index.html / map.html / community.html / guide.html / sitemap.html
├── css/                     # 各頁樣式（template.css + 頁面 css）
├── js/                      # 各頁 React 入口（home.js、map.js …）
├── images/                  # 圖片，build 時會複製到 dist/images
├── firebase-applet-config.json
├── firebase-blueprint.json  # Firestore 資料結構說明
├── firestore.rules          # Firestore 安全規則
├── firebase.json / .firebaserc
└── vite.config.ts
```

## 本機執行

需要 [Bun](https://bun.sh)（或 Node.js 20+）。

```bash
bun install        # 或 npm install
bun run dev        # 或 npm run dev，開在 http://localhost:3000
```

建置正式版：

```bash
bun run build      # 輸出到 dist/
bun run preview
```

## 部署到 GitHub Pages

1. 把專案推上 GitHub 的 `main` 分支。
2. 到 repo 的 **Settings → Pages → Build and deployment**，Source 選 **GitHub Actions**。
3. 之後每次 push 到 `main`，`.github/workflows/deploy.yml` 會自動建置並發佈。

Workflow 會自動設定網址子路徑：repo 叫 `cafe-note` 時，網站在 `https://<帳號>.github.io/cafe-note/`；若 repo 名稱是 `<帳號>.github.io`，則在根路徑。

> 如果 JS 裡的頁面連結寫死成 `/map.html` 這種絕對路徑，在子路徑下會連錯。請改用 `import.meta.env.BASE_URL + 'map.html'`，或改成相對路徑 `map.html`。

## Firestore 規則

規則檔已對應到具名資料庫，可用 Firebase CLI 部署：

```bash
npm i -g firebase-tools
firebase login
firebase deploy --only firestore:rules
```

## 關於 Firebase 設定檔

`firebase-applet-config.json` 裡的 `apiKey` 是 Firebase Web 用的公開識別碼，放進公開 repo 是正常的；資料安全由 `firestore.rules` 控制。建議到 Google Cloud Console 為這把 key 設定 **HTTP referrer 限制**（只允許你的網域與 `localhost`）。

## 環境變數

`.env.example` 是 AI Studio 範本。目前的 `vite.config.ts` 沒有把 `GEMINI_API_KEY` 注入前端，所以純前端建置不需要它。真正的 `.env` / `.env.local` 已被 `.gitignore` 排除，不會被上傳。
