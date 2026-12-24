# 享發呆官方網站

享發呆是台中南區的紓筋、采耳與頭浴服務品牌，本專案為其官方網站原始碼。對外公開的首頁是單頁靜態頁面，重點在於快速呈現品牌形象、服務項目、營業資訊、交通方式與預約入口，讓使用者可直接透過 LINE 官方帳號完成聯繫與預約。`/plan/` 目錄另外放置不公開索引的內部企劃頁面。

## 專案背景

本網站定位為品牌門面與轉單入口，內容量小、更新頻率低，因此採用低維護成本、載入快速、可直接部署的靜態架構。現階段首頁內容聚焦在以下幾類資訊：

1. 品牌主視覺與介紹文案
2. 服務方案與價目
3. 顧客評論、店址、營業時間與聯絡方式
4. 導流至 LINE 官方帳號與 Instagram

這樣的架構適合小型商家或個人品牌，能在不引入複雜後端系統的前提下，維持穩定公開頁面與基本行銷追蹤能力。

## 技術概要

本專案目前是純靜態網站，沒有前端框架、打包流程或後端服務。

### 核心技術

1. HTML5：頁面結構與內容編排
2. CSS：各頁樣式內嵌於該頁的 style 區塊
3. Firebase Hosting：負責網站靜態內容部署與對外提供
4. GitHub Actions：推送到 master 後自動部署到 Firebase Hosting
5. Google Analytics 4：透過 gtag.js 進行流量追蹤
6. Google Tag Manager：集中管理追蹤碼
7. JSON-LD 結構化資料：提供 HealthAndBeautyBusiness 商家資訊、服務價目與常見問題給搜尋引擎
8. Web App Manifest：提供網站圖示與基礎 PWA 顯示資訊

### 技術抉擇

1. 部署平台選用 Firebase Hosting：Firebase 提供的免費網域 `zoneoutnap.web.app` 名稱簡潔，適合直接印在名片、文宣與社群連結上，因此沒有使用 Cloudflare。日後若要改平台，需同步更換所有已流通的網址（文宣、QR Code、Google 商家、社群簡介）。
2. 不使用前端框架與打包工具：內容以文案與圖片為主，純 HTML 即可滿足需求，也省去建置流程的維護成本。

### 架構特性

1. 首頁為單頁式網站，主要內容集中於 public/index.html
2. 樣式直接寫在各頁的 style 區塊中，沒有共用樣式檔
3. 圖片資源混合使用本地檔案與 LINE CDN 連結
4. 以外部連結完成預約、導航與社群導流
5. 沒有資料庫、後端 API、會員系統或 CMS
6. 文案以上層資料夾的 `../02_應用產出/文案庫/享發呆正式文案庫.md` 為唯一來源，網站文字修改前先對照該檔

## 專案結構

```text
.
├── .github/workflows/           # GitHub Actions 自動部署設定
│   ├── firebase-hosting-merge.yml
│   └── firebase-hosting-pull-request.yml
├── .firebaserc                  # Firebase 專案代號（zoneoutnap）
├── firebase.json
├── AGENTS.md                    # AI 協作規則（與 CLAUDE.md 內容相同）
├── CLAUDE.md                    # AI 協作規則
├── README.md
└── public
    ├── index.html               # 首頁（主要內容、樣式、JSON-LD）
    ├── 404.html
    ├── robots.txt
    ├── sitemap.xml
    ├── site.webmanifest
    ├── cover.jpg                # 社群分享圖 1200 x 630
    ├── logo.png
    ├── qrcode.svg               # LINE 官方帳號 QR Code
    ├── favicon.ico
    ├── favicon-16x16.png
    ├── favicon-32x32.png
    ├── apple-touch-icon.png
    ├── android-chrome-192x192.png
    ├── android-chrome-512x512.png
    └── plan/                    # 內部企劃頁面（noindex）
        ├── shooting.html        # 2027 行銷活動總覽大表手機版（討論用）
        ├── css/
        ├── js/
        └── images/
```

### 重要檔案說明

1. public/index.html
   網站首頁，包含所有首頁內容、樣式與 JSON-LD 結構化資料。
2. public/404.html
   Firebase Hosting 找不到頁面時顯示的錯誤頁，提供返回首頁與 LINE 預約連結。
3. public/plan/
   內部企劃頁面目錄，網址為 `https://zoneoutnap.web.app/plan/檔名.html`。頁面須加上 `<meta name="robots" content="noindex, nofollow">`，且不列入 sitemap.xml。共用資源分別放在 css/、js/、images/。
4. public/site.webmanifest
   定義網站在行動裝置加入主畫面時使用的圖示與顯示模式。
5. public/robots.txt
   允許爬蟲存取全站，並附上 sitemap 位置。內部頁面靠 noindex 排除索引，不在 robots.txt 封鎖，避免爬蟲讀不到 noindex 標記。
6. public/sitemap.xml
   列出公開 URL（目前僅首頁）。lastmod 由部署流程自動改為部署當天日期。
7. firebase.json
   Firebase Hosting 設定檔，指定公開目錄為 public，並忽略 `.` 開頭的檔案（如 `.gitkeep`）。
8. CLAUDE.md / AGENTS.md
   AI 協作時的正式用字、醫療療效禁用詞與一致性規則，兩份內容相同，修改時需一起更新。

## 首頁內容組成

首頁目前包含以下模組：

1. 品牌標誌、主標題與品牌介紹文案
2. 營業時間、諮詢專線、LINE QR Code 與頁內導覽
3. 服務介紹卡橫向捲動展示區
4. 文字價目表（組合專案、招牌單點、加價購大補帖）
5. 客人怎麼說（引用 Google 評論）
6. 交通方式與 Google Maps 導航
7. 常見問題（與 JSON-LD FAQPage 逐字相同）
8. 優惠與活動、享發呆好夥伴（ECHO Tailored Look）
9. 營業資訊
10. 底部固定導覽列，提供 Instagram 與 LINE 預約入口

## 內部企劃頁面

| 網址 | 檔案 | 用途 |
| ---- | ---- | ---- |
| /plan/shooting.html | public/plan/shooting.html | 2027 行銷活動總覽大表手機版（討論用，確認後刪除） |

## 第三方服務與外部依賴

目前網站整合了多個外部服務，維護時應一併注意：

1. Google Analytics
   使用 GA4 追蹤碼 G-DX8VYT6MJC。
2. Google Tag Manager
   使用容器 ID GTM-KTRS5654。
3. justfont
   用於載入 tearsfont 字型與英文字型設定。
4. LINE 官方帳號
   作為主要預約與時段查詢入口。
5. Instagram
   作為品牌活動與社群更新導流。
6. Google Maps
   作為店址導航入口。
7. Google 評論
   首頁「看更多 Google 評論」連結導向 Google 商家評論頁。
8. 外部圖片來源
   服務介紹卡與步行路線圖來自 LINE CDN，若來源失效，首頁顯示也會受影響。
9. Google Fonts
   僅 /plan/ 內部頁面使用（Noto Sans TC、Noto Serif TC、Cormorant Infant），首頁不載入。

## 部署方式

網站以 Firebase Hosting 靜態部署，Firebase 專案代號為 `zoneoutnap`。

### Firebase Hosting 設定

firebase.json 內容如下：

```json
{
  "hosting": {
	 "public": "public",
	 "ignore": [
		"firebase.json",
		"**/.*",
		"**/node_modules/**"
	 ]
  }
}
```

這表示實際對外提供的內容只會來自 public 目錄。

### 自動部署（GitHub Actions）

`.github/workflows/` 內有兩支由 Firebase CLI 產生的流程：

| 流程 | 觸發時機 | 動作 |
| ---- | -------- | ---- |
| firebase-hosting-merge.yml | 推送到 master | 將 sitemap.xml 的 lastmod 改為部署當天日期（台北時區），再部署到正式站（live） |
| firebase-hosting-pull-request.yml | 開啟或更新 Pull Request | 部署到預覽頻道，並在 PR 留下預覽網址 |

兩支流程都使用 GitHub Secrets 的 `FIREBASE_SERVICE_ACCOUNT_ZONEOUTNAP` 取得部署權限。

> 推送到 master 就會直接上線，推送前請先在本機確認內容。

### 一般更新流程

1. 修改 public 內的頁面或靜態資源
2. 在本機瀏覽器檢查畫面、連結與文案是否正確
3. 推送到 master，由 GitHub Actions 自動部署；或開 Pull Request 先看預覽網址

需要從本機手動部署時（需先安裝 Firebase CLI 並登入）：

```bash
firebase deploy --only hosting
```

手動部署不會更新 sitemap.xml 的 lastmod。

## 本機維護建議

由於目前沒有建置工具，維護上建議遵守以下原則：

1. 首頁內容修改集中在 public/index.html，避免散落多處造成版本不一致
2. 若要更換圖片，優先改用專案內部靜態檔案，降低外部 CDN 失效風險
3. 若要新增追蹤工具，先確認是否可由 GTM 管理，避免首頁重複嵌入過多腳本
4. 新增內部頁面放在 public/plan/，加上 noindex 且不列入 sitemap.xml，並更新本文件的「內部企劃頁面」表格
5. 若頁面內容持續增加，建議逐步拆分 CSS 與結構，降低單檔維護成本

## SEO 與可見性設計

目前網站已具備基本搜尋引擎與社群分享資訊：

1. canonical URL
2. meta description（已含品牌、服務與預約關鍵詞）
3. robots meta（index/follow）
4. Open Graph title、description、url、image（站內 cover.jpg，1200 x 630）、site_name、locale
5. Twitter Card（summary_large_image）
6. HealthAndBeautyBusiness 結構化資料（@graph，含地址、商家座標、營業時間、價格區間）
7. FAQPage 結構化資料
8. OfferCatalog 服務清單結構化資料
9. 行動裝置 viewport、theme-color 設定
10. 品牌 favicon 與完整 web manifest
11. robots.txt（允許爬蟲 + sitemap 位置）
12. sitemap.xml（lastmod 由部署流程自動更新）
13. 內部頁面以 noindex, nofollow 排除索引

每次服務項目或價格調整時，頁面價目表、服務卡圖說與 alt、JSON-LD OfferCatalog 要一起更新；FAQ 修改時 JSON-LD FAQPage 也要同步（詳見 CLAUDE.md 一致性規則）。

## 已知維運特性

1. 網站為純前端靜態頁，更新速度快，但所有內容都需手動修改 HTML
2. 首頁 CSS 與 HTML 耦合度高，小改動通常很直接，但大改版成本較高
3. 部分內容直接依賴外部平台連結，需定期檢查是否有效
4. 404 頁與首頁風格目前並未完全一致，可視需求後續調整
5. 文案異動需先更新上層資料夾的文案庫，再改網站，兩邊才不會脫節

## 適合的後續擴充方向

1. 將 CSS 從 index.html 拆出為獨立樣式檔
2. 將文案、服務項目與聯絡資訊抽離成可維護資料區塊
3. 服務介紹卡與步行路線圖改存站內，降低 LINE CDN 失效風險

## 維護結論

這個專案的核心價值在於簡單、穩定與易部署。只要持續維護 public/index.html 的內容正確性、外部連結可用性，以及 GitHub Actions 自動部署流程穩定，便能支撐目前品牌官網需求。
