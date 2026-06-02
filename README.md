# AETHER · FM

個人 AI 說書電台 — 一個以 Claude Code 驅動的 PWA 廣播介面。

## 檔案結構

```
index.html          # 主要 UI（PWA Shell）
daily.json          # 每日節目資料（天氣、旁白、節目表、音樂）
manifest.json       # PWA 安裝設定
sw.js               # Service Worker（離線快取）
vercel.json         # Vercel 部署設定
scripts/
  fetch-data.js     # 查詢天氣的輔助腳本（Claude Code 使用）
```

## 更新節目表

用 Claude Code 編輯 `daily.json`，或執行天氣查詢腳本：

```bash
node scripts/fetch-data.js --city Taipei
```
