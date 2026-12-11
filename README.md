# 雅思英文練習室

個人用的雅思（兼顧多益）英文練習網站，純靜態網頁，不需要伺服器。

## 功能

全站內容分兩級：**B2 基礎**（雅思 6 分左右）和 **C1 進階**（瞄準雅思 7 分）。

- **背單字**：每日進度（間隔複習，認識 → 選擇題 → 拼字）與隨機練習（無限出題，常錯的字多出）。B2 300 字、C1 584 字，可選新字程度（混合／只出 C1／只出 B2）
- **練文法**：B2 10 個主題、C1 7 個主題（倒裝、分詞構句、進階假設語氣、強調句、讓步對比、名詞化、學術語氣），題庫加自動出題，錯多多出
- **改錯題**：每句四個底線只有一處錯，分 B2 / C1 兩級
- **閱讀短文**：B2 暖身短文與 C1 學術長文，TRUE / FALSE / NOT GIVEN、選擇題、填空題，建議時間與計時，點字查義
- **學習進度**：連續天數、各級單字與文法進度、12 週練習紀錄

學習進度存在瀏覽器的 localStorage。放在 Claude 練習室版本時會改用 Claude 帳號同步。

## 檔案結構

- `index.html`：整個網站（HTML、CSS、JavaScript）
- `data/vocab-batch1.json`、`vocab-batch2.json`：B2 300 字、C1 584 字
- `data/grammar-batch1/2/3.json`：文法題庫（batch3 為 C1）
- `data/fix-batch1/2.json`：改錯題（batch2 為 C1）
- `data/reading-batch1/2.json`：閱讀文章與題目（batch2 為 C1）
- `data/reading-lookup.json`：文章用的查字表

## 本機預覽

```
python3 -m http.server 8000
```

然後打開 http://localhost:8000

## 資料來源與授權

- 單字釋義與音標：[ECDICT](https://github.com/skywind3000/ECDICT)，MIT License。中文以 OpenCC 轉為台灣繁體
- 閱讀短文與文法題：本專案原創
- 外部資源（British Council、IELTS 官方、Linguapress 等）只提供連結，不收錄內容
