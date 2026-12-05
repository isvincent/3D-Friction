# 摩擦力生活小鎮 Friction Town

互動式 3D 物理教學網站，透過一座可以旋轉瀏覽的小鎮模型，帶學生認識「摩擦力」。以 [Three.js](https://threejs.org/) 建構場景、GSAP 處理動畫、Tone.js 提供音效，純前端、零後端、零建置流程，單一 `index.html` 即可完整運作，並已設定為可安裝的 PWA（漸進式網頁應用程式）。

🔗 **線上演示**：部署到 GitHub Pages 後，網址會是
`https://<你的 GitHub 帳號>.github.io/<repository 名稱>/`

## 功能特色

- **全景小鎮**：可拖曳旋轉、滾輪縮放的 3D 場景，點擊街上的人物會有互動提示。
- **① 推箱子**：調整推力與箱子質量、地面材質，觀察靜摩擦力如何撐住箱子、超過臨界值後轉為動摩擦力。
- **② 汽車煞車**：調整車速、路面狀況、是否開啟 ABS、是否分心駕駛，比較反應距離與煞車距離。
- **③ 溜滑梯**：調整滑梯角度與接觸面材質，判斷是否會下滑，並計算下滑加速度與底部速度。
- 即時儀表、公式面板、力的向量箭頭、聲音回饋，皆針對國中/高中物理摩擦力單元設計。

## RWD（響應式設計）

- `viewport` 設定含 `viewport-fit=cover`，搭配 `env(safe-area-inset-*)`，正確避開手機瀏海與底部手勢列。
- 版面在桌機為「上方站點列 + 右側控制面板」雙欄佈局；寬度 ≤ 760px 時自動改為上方列 + 底部抽屜面板，並可收合／展開。
- 另外針對 ≤ 420px 的小尺寸手機、以及短邊橫向（landscape、高度 ≤ 480px）的狀況，個別調整字級、間距與面板高度。
- 觸控裝置（`pointer: coarse`）的按鈕與卡片最小觸控高度固定為 44px，符合行動裝置可點擊性建議。
- 支援 `prefers-reduced-motion`，降低動畫以照顧對動態效果敏感的使用者。

## PWA（漸進式網頁應用程式）

- `manifest.json`：定義 App 名稱、圖示、顏色主題、`standalone` 顯示模式，使用者可「加到主畫面」當作獨立 App 開啟。
- `sw.js`：Service Worker，首次載入後離線快取頁面本體與圖示（cache-first），並以 network-first 策略快取 three.js／GSAP／Tone.js 等 CDN 資源，離線或網路不穩時仍可開啟已瀏覽過的內容。
- `icons/`：各尺寸應用程式圖示（含 maskable 與 Apple Touch Icon），用於主畫面捷徑、工具列與分享卡片。
- `<meta name="theme-color">`、`apple-mobile-web-app-*` 等標籤，讓加到主畫面後的外觀更貼近原生 App。

> 注意：PWA 的 Service Worker 必須在 **HTTPS**（或 `localhost`）環境下才會啟用，GitHub Pages 預設即為 HTTPS，可直接使用。

## 檔案結構

```
.
├── index.html                   # 首頁（唯一的頁面，內含全部 UI、3D 場景與互動邏輯）
├── manifest.json                 # PWA 設定檔
├── sw.js                         # Service Worker（離線快取）
├── icons/
│   ├── favicon.ico               # 瀏覽器分頁圖示
│   ├── icon-192.png              # PWA 圖示 192×192
│   ├── icon-512.png              # PWA 圖示 512×512
│   ├── icon-maskable-512.png     # PWA maskable 圖示（安全區域留白）
│   └── apple-touch-icon.png      # iOS 加到主畫面圖示 180×180
└── README.md                     # 本說明文件
```

## 技術棧

| 項目 | 用途 |
|---|---|
| [Three.js](https://threejs.org/) 0.160（CDN importmap） | 3D 場景、模型、燈光與互動 |
| [GSAP](https://gsap.com/) 3.12 | 補間動畫 |
| [Tone.js](https://tonejs.github.io/) 14.8 | 程式化音效 |
| 原生 HTML / CSS / JavaScript（ES Module） | 介面、狀態管理、物理計算 |

本專案不需要 npm、Webpack、Vite 等建置工具，所有函式庫皆透過 CDN 載入，下載整個資料夾即可直接以瀏覽器開啟（或部署到任何靜態網站主機）。

## 在本機執行

直接用瀏覽器開啟 `index.html` 也可以看到畫面，但 Service Worker／`fetch` 在 `file://` 協定下無法註冊，建議用一個簡單的本機伺服器：

```powershell
# 進入專案資料夾後執行（需已安裝 Python）
python -m http.server 8080
```

然後在瀏覽器開啟 `http://localhost:8080`。

## 部署到 GitHub Pages

1. 在 GitHub 建立一個新的 repository（例如 `friction-town`），把本資料夾所有檔案（`index.html`、`manifest.json`、`sw.js`、`icons/`、`README.md`）上傳或推送上去。
2. 進入該 repository 的 **Settings → Pages**。
3. 「Source」選擇 `Deploy from a branch`，Branch 選擇 `main`（或你推送的分支）、資料夾選擇 `/ (root)`，按下 **Save**。
4. 等待約 1 分鐘，GitHub 會提供一個網址：`https://<帳號>.github.io/<repository 名稱>/`，即可在手機與電腦瀏覽器開啟，並可「加到主畫面」安裝成 App。

### 使用 Git 指令上傳（範例）

```powershell
git init
git add .
git commit -m "Add friction town interactive 3D lesson with RWD and PWA"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<repository 名稱>.git
git push -u origin main
```

## 瀏覽器支援

需支援 WebGL 2 與 ES Module 的現代瀏覽器：Chrome、Edge、Safari、Firefox 近兩年版本皆可正常使用（桌機與手機）。

## 授權

本教材可自由用於課堂教學與學習用途。摩擦係數為教學示範用的典型參考值，非精確物理量測數據。
