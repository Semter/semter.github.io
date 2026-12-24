# 呂思辰（Si-Chen Lu）個人網站

呂思辰（Si-Chen Lu）的中英雙語學術風格個人網站，以 [AcademicPages](https://github.com/academicpages/academicpages.github.io)（MIT License，見 `LICENSE`）為基礎。

- 正式網址：https://semter.github.io
- 部署：GitHub Pages（GitHub Actions），repo `Semter/semter.github.io`，分支 `main`

## 頁面

| 中文 | 英文 | 檔案 |
|---|---|---|
| 首頁 `/` | `/en/` | `_pages/home.md`、`_pages/en-home.md` |
| 專案 `/projects/` | `/en/projects/` | `_pages/projects.md`、`_pages/en-projects.md` |
| 關於 `/about/` | `/en/about/` | `_pages/about-zh.md`、`_pages/en-about.md` |
| CV `/cv/` | `/en/cv/` | `_pages/cv-zh.md`、`_pages/en-cv.md` |
| 聯絡 `/contact/` | `/en/contact/` | `_pages/contact-zh.md`、`_pages/en-contact.md` |
| 404 `/404.html` | — | `_pages/404.md` |

- 語言切換：`_includes/masthead.html` 依 `page.lang` 與 `page.translation_url` 產生對應語言連結。
- 導覽：`_data/navigation.yml`（中文）、`_data/navigation_en.yml`（英文）。
- 側欄作者資料：`_config.yml` 的 `author`（中文頁）與 `author_en`（英文頁）。
- 專案條目：`_projects/`（中文）、`_projects_en/`（英文），目前為空；Projects 頁與首頁在沒有專案時顯示「專案頁整理中。」／「Project pages are being prepared.」。專案 front matter 設 `published: false` 時不會輸出。

## 用 Pages CMS 編輯內容

1. 前往 https://app.pagescms.org ，用 GitHub 登入並選擇 `Semter/semter.github.io`。
2. 左側選單可編輯中英文各頁、專案條目與網站設定（`_config.yml`）。
3. 按儲存後會直接 commit 到 `main`，GitHub Actions 會自動重新建置並部署，通常一兩分鐘內上線。

後台欄位由根目錄的 `.pages.yml` 定義。`.pages.yml` 與 `package-lock.json` 已列入 `_config.yml` 的 `exclude`，不會出現在網站輸出中。

## 本機建置

需要 Ruby（含 Bundler）與 Node.js。

```bash
bundle install
npm install
npm run build:js          # 產生 assets/js/main.min.js
JEKYLL_ENV=production bundle exec jekyll build   # 輸出到 _site/
bundle exec jekyll serve  # 本機預覽 http://127.0.0.1:4000
```

## 部署

推送到 `main` 會觸發 `.github/workflows/jekyll.yml`：安裝 Node 與 Ruby、壓縮 JS、以 production 模式執行 Jekyll 建置，並部署到 GitHub Pages。Repo 的 Settings → Pages → Build and deployment → Source 需設為 **GitHub Actions**。
