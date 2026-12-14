# 橙色的品源｜個人主頁

[![Automatic build](../../actions/workflows/build.yml/badge.svg)](../../actions/workflows/build.yml)
[![pages-build-deployment](../../actions/workflows/pages/pages-build-deployment/badge.svg)](../../actions/workflows/pages/pages-build-deployment)

這是「橙色的品源」的官方個人主頁，整理 YouTube、Instagram、Facebook 與 Threads 等平台連結，方便觀眾與合作夥伴快速找到官方帳號。

**網站：** https://yake2434.github.io/BusinessCard/

## 關於橙色的品源

「橙色的品源」是陳品源經營的影像創作品牌，透過影片與攝影記錄台灣的土地信仰、廟會、宗教民俗、庄頭故事與鄉村生活。

除了宗教民俗，也會分享路邊小祠、旅遊景點、環島健行、在地美食與生活日常，帶大家從生活現場認識台灣。

## 官方平台

- YouTube：https://www.youtube.com/@yake2434
- Instagram：https://www.instagram.com/yake2434
- Facebook：https://www.facebook.com/yake2434
- Threads：https://www.threads.net/@yake2434

## 拍攝與合作邀請

可透過 Instagram、Facebook 私訊，或寄信至yake2434@gmail.com

## 網站內容

本網站包含：

- 「橙色的品源」品牌介紹
- YouTube、Instagram、Facebook 與 Threads 官方連結
- 可見的「關於橙色的品源」與常見問題
- SEO meta、canonical 與 Open Graph／Twitter Card
- `Person`、`WebSite`、`ProfilePage` 與 `FAQPage` 結構化資料
- 供搜尋引擎使用的 `sitemap.xml`
- 供 AI 工具理解網站內容的 `llms.txt`

## 專案結構

```text
.
├── config.yml                  # 網站名稱、介紹與官方連結設定
├── llms.txt                    # AI 工具可讀取的網站說明
├── scaffold.rb                 # 產生靜態網站的程式
├── themes/
│   └── default/
│       ├── index.html          # 首頁模板
│       ├── styles.css          # 首頁樣式
│       ├── llms.txt            # 部署到網站的 AI 說明檔
│       ├── sitemap.xml         # 搜尋引擎網站地圖
│       └── robots.txt          # 搜尋引擎爬取說明
└── .github/workflows/
    └── build.yml               # GitHub Actions 自動部署設定
```

## 部署方式

本專案透過 GitHub Actions 自動建置，並部署到 GitHub Pages。

推送到 `main` 分支後，GitHub Actions 會執行建置流程，將 `themes/default/` 的內容產生為網站檔案，再發布到 `gh-pages` 分支。

因此，需要公開在網站上的檔案應放在 `themes/default/`。例如 Google Search Console 驗證檔應放在：

```text
themes/default/google<驗證碼>.html
```

只放在專案根目錄的檔案不會自動出現在 GitHub Pages 網站上。

## 技術來源

本專案基於 [linkyee](https://github.com/ZhgChgLi/linkyee) 建立，感謝原作者 ZhgChgLi 提供開源專案。

本專案依 MIT License 授權使用，詳見 [LICENSE](LICENSE)。
