# 雅思英文練習室

個人用的雅思（兼顧多益）英文練習網站，純靜態網頁，不需要伺服器。

## 功能

- **背單字**：字卡加間隔複習（簡化版 SM-2），四級評分，可調每天新字數量，瀏覽器內建語音發音
- **練文法**：7 個雅思寫作常見文法主題，即時中文解析，錯題本
- **閱讀短文**：雅思學術風格短文，點字查義、加入單字庫、TRUE / FALSE / NOT GIVEN 題
- **學習進度**：連續天數、熟練單字、文法正確率、12 週練習紀錄

學習進度目前存在瀏覽器的 localStorage。放在 Claude 練習室版本時會改用 Claude 帳號同步。

## 檔案結構

- `index.html`：整個網站（HTML、CSS、JavaScript）
- `data/vocab-batch1.json`：300 個單字
- `data/grammar-batch1.json`：15 題文法
- `data/reading-batch1.json`：3 篇閱讀短文與題目
- `data/reading-lookup.json`：短文用的查字表

## 本機預覽

```
python3 -m http.server 8000
```

然後打開 http://localhost:8000

## 資料來源與授權

- 單字釋義與音標：[ECDICT](https://github.com/skywind3000/ECDICT)，MIT License。中文以 OpenCC 轉為台灣繁體
- 閱讀短文與文法題：本專案原創
- 外部資源（British Council、IELTS 官方、Linguapress 等）只提供連結，不收錄內容
