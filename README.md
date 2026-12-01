# 小巴老師商業攝影

正式網站：https://business.8-ways.com/

建置：`npm run build`。部署目錄只用 `dist/`。檢查：`npm run check`。

作品來源：`content/brand-portfolio/YYYY-MM-DD 中文案件/article.md`，JSON frontmatter 與 Markdown 內文；公開網址取自 slug，維持 `/works/slug/`。每案的 WebP 與縮圖放在該資料夾 `photos/`，不含原始檔。

網站、分類與指南：`content/brand-data/site.json`；影片逐支縮圖及分類：`content/brand-data/videos.json`。影片一律點選才播放、同時一支並可關閉。

不公開：內容來源、腳本、報告、原始素材與 Git。舊資料保留在版本庫作遷移參考，不作公開部署。

## LINE 聯絡入口

所有網站加好友、預約及詢價按鈕統一使用官方帳號 `@281uducw`：`https://line.me/R/ti/p/@281uducw`。不得恢復個人 LINE ID 或舊的個人加好友連結。電話連結與 LINE 分享文章功能維持原用途。


## Facebook 歷年故事

入口 `/stories/`。建置器 `scripts/build-facebook-stories.mjs` 使用明確選定並授權公開的快取 `assets/data/facebook-stories-compiled.json` 產生靜態 HTML、分頁、索引、sitemap 與文章底部隨機二至三則故事推薦。照片／影片是 `assets/facebook-stories/` 的網站用副本，原始備份及 Markdown 整理來源留在本機網站整合資料夾，不部署。

日期是原 Facebook 發文日，不推定拍攝日期；方案資訊另連到服務介紹與洽詢入口。原文與新增整理文字分開。個人 Facebook 帳號不在這次公開範圍。新增故事須先更新本機逐篇來源，再重建公開快取。執行 `npm run build` 可從乾淨 Git 版本重建已選定的公開故事。

縮圖須經視覺核對並登記於 `assets/data/facebook-story-thumbnail-review.json`；未核定或不適合的小圖不顯示，不以其他故事的照片補位。縮圖完整顯示直橫構圖；原文、照片與影片仍保留在文章中。

全站故事入口與推薦：主選單及頁尾導覽保留故事總覽；所有一般公開頁面（含首頁、分類、影片、指南、關於與聯絡）在 footer 上方顯示二至三則隨機故事卡，含核定縮圖、標題與摘要，排除當前文章與重複。私人、管理、noindex、404 頁不加入。
