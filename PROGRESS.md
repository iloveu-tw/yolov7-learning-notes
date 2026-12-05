# 學習進度

[回首頁](README.md) · [L06](foundations/L06_metrics_selection.md) · [L07](simpsons-report/L07_full_deck_walkthrough.md) · [L08](simpsons-report/L08_pre_report_review.md) · [v3排程](SCHEDULE.md)

更新日期：2026-12-05。

| 課次 | 教材狀態 | 理解狀態 | 實際口說／時間 |
|---|---|---|---|
| [L01：偵測、資料與訓練](foundations/L01_detection_data_training.md) | 已提供 | 使用者於11/29回報「第一階段已理解」；未逐題核驗 | 尚未記錄 |
| [L02：CNN、通道與多尺度](foundations/L02_cnn_multiscale.md) | 教材、四張圖與算例已提供 | 已有概念提問與解說；未逐題核驗 | 尚未記錄 |
| [L03：損失、權重與Focal](foundations/L03_loss_focal.md) | 教材、三圖、手算、講稿已提供 | 待本課回答或短講 | 尚未記錄 |
| [L04：損失回想與架構讀圖](foundations/L04_architecture_reading.md) | 兩張PNG、局部連線圖、教材、講稿與六組問答已提供 | 待三題回答或看圖短講 | 尚未記錄 |
| [L05：SE通道注意力](foundations/L05_se_attention.md) | 兩張圖、手算、參數推導與講稿已提供 | 待三題回答或短講 | 尚未記錄 |
| [L05-B：訓練設定速讀](foundations/L05B_training_settings.md) | 約10分鐘補充已提供 | 待回饋，包含於L05預算 | 尚未記錄 |
| [L06：評估、選模與案例](foundations/L06_metrics_selection.md) | 教材、圖、算例、複習與講稿已提供 | 待回答 | 尚未記錄 |
| [L07：32頁簡報導覽](simpsons-report/L07_full_deck_walkthrough.md) | 逐頁概念、口說提示與問答已提供 | 待短講與個人分工確認 | 尚未記錄 |
| [L08：報告前回想](simpsons-report/L08_pre_report_review.md) | 30分鐘流程與口袋卡已提供 | 待實際回想／計時 | 尚未記錄 |
| [L09：研究問題、E-ELAN與縮放](paper-reading/L09_research_eelan_scaling.md) | 圖解、手算、證據、講稿及複習已提供 | 待回答／短講 | 尚未記錄 |
| [L10：規劃式重參數化](paper-reading/L10_planned_reparameterization.md) | 模組圖、BN與核融合手算、證據與複習已提供 | 待回答／短講 | 尚未記錄 |

## 現在從哪裡開始

依要求提供[L09](paper-reading/L09_research_eelan_scaling.md)與[L10](paper-reading/L10_planned_reparameterization.md)，各50分鐘，分日讀。最近實際對話仍為L05／L05-B；沒有新增回饋，不推定L06～L08已理解。L09／L10教材已提供，待回答或指圖短講。

## 紀錄原則

自述理解、逐題檢核、口頭彩排為不同證據。尊重使用者自述繼續下一課，沒有計時就不補填實際學習時長。

下一階段L11為主頭、輔助頭與標籤分配，尚未發布。

## 2026-11-30補充紀錄

L04已彙整SE位置、上／下採樣、IDetect、三尺度候選與SPPCSPC六組問題，[集中複習入口](foundations/L04_architecture_reading.md#l04-faq)。原圖v2與原課程編號保留，未新增必修時數。這是提問與解說紀錄，不代表逐題檢核或彩排通過。

## 2026-11-30：L01～L03分課歸檔

- [L01澄清索引](foundations/L01_detection_data_training.md#l01-clarifications)：六組教材歸納，保留11/29理解自述，未虛構個人逐題提問。
- [L02實際提問](foundations/L02_cnn_multiscale.md#l02-qa)：權重數、多尺度、小物件、MPS、整體流程、RepConv、ELAN與兩者比較，共八組。
- [L03澄清索引](foundations/L03_loss_focal.md#l03-clarifications)：六組既有教材澄清，目前未找到獨立技術追問。

各課複習頁已加入連結，L04既有六組問答保留。本次只是歸檔，沒有新增理解通過或實際學習時長。

## 2026-11-30：v3課號與32頁專案簡報整合

課號統一至L17，L05-B為L05當日訓練設定補充。已依提供簡報實際頁序建立[32頁學習對照](simpsons-report/SLIDE_LEARNING_MAP.md)。排定12/02結束前介紹核心原理，12/03 L07導覽、串講與補強，12/04 L08只回想。

當次修訂時L05-B、L06～L17尚未提供；目前教材狀態以下方11/30提前備妥紀錄為準，不新增理解通過或實際分鐘。原簡報未修改；公開對照不含原圖、姓名／學號、完整參數表與實驗成績。

## 2026-11-30：L06～L08提前備妥

L05-B、L06、L07、L08均有可讀教材；先前「待製作」紀錄是當時狀態，已由本次更新。原始PPT及實測成績不公開，使用者實際學習／口說狀態不預填。

## 2026-11-30：L05四組實際問答歸檔

已將係數手算、W₁／W₂來源、256→16→256與SE用途四組實際提問整理於[L05第13節](foundations/L05_se_attention.md#l05-user-qa)。原逐步手算保留，新增導覽、摘要路徑圖、參數比較、街景教學例子、限制及四題複習。預設澄清與實際提問分開；未將提問解說當成理解通過，未補填時間。原簡報與實驗紀錄不變。

## 2026-12-05：L09／L10提供

依v3各50分鐘提供兩課；3張自製SVG、2份複習及獨立來源定位表。核對CVF原PDF雜湊、頁碼與相關頁面、固定官方程式；§3.1段落定位更新為第1–3段，操作細節在第3段。無模型執行、PPT製作或專案數據混入；理解與時間未代填。
