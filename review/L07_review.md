# L07複習｜不用背稿，能連成故事嗎？

[回32頁導覽](../simpsons-report/L07_full_deck_walkthrough.md) · [L08](../simpsons-report/L08_pre_report_review.md) · [回首頁](../README.md)

這是自評與參考回答，不代填本人分工、實測數字或理解通過。

## 5個核心出口

| 任務 | 合格的說法包含 |
|---|---|
| 兩分鐘架構 | 特徵、多尺度融合、RepConv、IDetect與候選後處理 |
| 一分鐘訓練 | 預測、loss、梯度、更新；三項損失與權重 |
| 一分鐘SE | GAP摘要、FC係數、乘回原特徵、形狀及成本 |
| 一分鐘評估 | 三種門檻、AP與操作點、選模版本 |
| 一分鐘限制 | 公平比較、資料獨立性、seed與Test歷史 |

時間是練習目標，不是已計時紀錄。

## 問答先試再展開

<details><summary>為何不能只說「P3小、P4中、P5大」？</summary>

那是尺度傾向。應說空間解析度與位置資訊，沒有硬性物件大小界線，也不代表三個模型。

</details>

<details><summary>為何改cls後不直接拿total loss比好壞？</summary>

係數改了，評分目標改變；需要一致驗證條件比較，而非不同加權總數直接排名。

</details>

<details><summary>SE內部壓到16，是否少了240個特徵通道？</summary>

16是係數網路中間維度；主特徵保留，SE最終仍輸出原通道數。

</details>

<details><summary>為何同一個案例可能有不同計數？</summary>

不同操作點與配對規則可產生不同讀法，應先固定並說明規則；不能挑有利結果。

</details>

<details><summary>你能從一張背影漏抓圖證明原因嗎？</summary>

只能說觀察到該情境；未隔離因素時，機制原因保留為推論。

</details>

<details><summary>不知道實測數字時怎麼回答？</summary>

回原簡報相應頁確認資料與評估條件，不用教材算例補成專案結果。

</details>

## 三個待補項，自己填

1. 最不熟的頁碼與概念：待填。
2. 我實際參與工作的一個例子：待本人填。
3. 我想請助理再白話解釋的地方：待回饋。

完整案例與結果讀法先看[L06](../foundations/L06_metrics_selection.md)，避免只背採用／不採用。
