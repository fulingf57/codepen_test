# codepen_test

## 每日觀心書（index.html）

寫日記 → Claude 分類到感恩／發現幸福／身／語／意／背後禮物／todo → 逐條調整 → 一鍵複製貼到 LINE。

- 一行一條，整句歸同一類，不切開。AI 只回傳句子編號與分類，條目文字由程式從原文取出，不會被改寫。
- 分好的句子就定案，之後只整理新增的句子。AI 只在第一次整理、且沒有背後禮物時擬一句建議，按「採用」才會放進日記。
- 需在 claude.ai artifact 中開啟才有自動分類與雲端保存（capabilities：`sample`、`db`、`user`、`downloads`）。直接用瀏覽器開啟時，只能手動分類，資料存在該瀏覽器。
- 資料路徑：`data/users/<id>/diary/entries/<YYYY-MM-DD>`，設定在 `data/users/<id>/settings`。
- 下載格式：CSV（一條一列）、純文字、JSON（完整備份）。
