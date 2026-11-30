# 共通基礎教材

[回首頁](../README.md) · [學習進度](../PROGRESS.md)

教材供專案報告與原論文導讀共用；報告特有配置、資料與成績分開處理。

| 課次 | 主題 | 理解狀態 |
|---|---|---|
| [L01](L01_detection_data_training.md) | 物件偵測、資料、座標與模型學習 | 使用者11/29自述已理解，未逐題核驗 |
| [L02](L02_cnn_multiscale.md) | CNN、特徵圖、通道與多尺度架構 | 已討論概念，未逐題核驗 |
| [L03](L03_loss_focal.md) | 三項損失、權重與Focal Loss | 教材已提供，待回答 |
| [L04](L04_architecture_reading.md) | 損失回想、YOLOv7架構與尺寸讀圖 | 教材已提供，待回答 |
| [L05](L05_se_attention.md) | SE通道注意力、係數與參數 | 教材已提供，待回答 |

目前先讀L06，配合L07／L08準備報告。[L01複習](../review/L01_review.md)保留供按需回看，不要求先重做；[L02複習](../review/L02_review.md)保留供架構手算與自評。

[L03複習](../review/L03_review.md)可練三種損失、加權與Focal。[L04看圖複習](../review/L04_review.md)對應本階段。[L05複習](../review/L05_review.md)對應本階段。[L06評估教材](L06_metrics_selection.md)與[L06複習](../review/L06_review.md)已提供。

## 各課問題與澄清

| 課次 | 歸檔入口 | 紀錄性質 |
|---|---|---|
| L01 | [六組易混淆事項](L01_detection_data_training.md#l01-clarifications) | 既有教材歸納，非個人逐題提問 |
| L02 | [八組實際提問](L02_cnn_multiscale.md#l02-qa) | 本對話提問摘要及後續澄清 |
| L03 | [六組易混淆事項](L03_loss_focal.md#l03-clarifications) | 既有教材歸納，非個人逐題提問 |
| L04 | [六組實際問答](L04_architecture_reading.md#l04-faq) | SE位置、採樣、IDetect、候選與SPPCSPC |
| L05 | [四組實際提問](L05_se_attention.md#l05-user-qa)；[預設澄清](L05_se_attention.md#l05-clarifications) | 實際問題：係數計算、矩陣來源、摘要瓶頸、用途；預設澄清另列 |

歸檔日期2026-11-30。共通知識留在所屬課次；跨課必要條件互相連結。沒有將教材解說或參考答案當成使用者檢核結果。

## 新提供教材

- [L05-B：訓練設定速讀](L05B_training_settings.md)，約10分鐘補充。
- [L06：評估、選模與案例](L06_metrics_selection.md)，約50分鐘。
- [L07：32頁概念導覽](../simpsons-report/L07_full_deck_walkthrough.md)，約50分鐘。
- [L08：報告前回想](../simpsons-report/L08_pre_report_review.md)，約30分鐘；[手機口袋卡](../review/L08_pocket_card.md)。

提供不等於理解檢核通過，仍依實際回答及計時記錄。
