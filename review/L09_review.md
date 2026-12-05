# L09複習｜E-ELAN與複合縮放

[回教材](../paper-reading/L09_research_eelan_scaling.md) · [回首頁](../README.md)

參考答案不代表你的實際回答。先遮住答案說一次，再展開。

## 1．兩份80×80×32特徵，串接與相加分別得到？
<details><summary>答案</summary>

沿通道串接為80×80×64；逐元素相加為80×80×32，條件是形狀相容。

</details>

## 2．ELAN與E-ELAN都是YOLOv7這篇首次提出嗎？
<details><summary>答案</summary>

不是。ELAN是前作；本篇提出E-ELAN延伸，不能把兩者混稱。方法來源見教材R2。

</details>

## 3．Expand、Shuffle、Merge cardinality各做什麼？
<details><summary>答案</summary>

擴展通道與特徵轉換基數；按群組重組並串接；最後相加相容群組。基數不是類別數；不能把串接與相加混用。

</details>

## 4．E-ELAN概念圖就是標準YOLOv7完整配置嗎？
<details><summary>答案</summary>

不是。本文由E6加入E-ELAN形成E6E，補充還有等效架構；模型家族、概念圖與官方實作需分開。

</details>

## 5．5份各32通道特徵串接，再接輸出64的1×1標準卷積，無bias，權重數？
<details><summary>答案</summary>

輸入160通道；1×1×160×64=10240。空間80×80影響計算量，不再乘進權重數。

</details>

## 6．Table 3的compound比depth-only好，是否成本也全部更低？
<details><summary>答案</summary>

不是。AP52.9對52.7高0.2點，但參數71.3M對69.3M、FLOPs189.9G對187.6G都較高。深度倍率也不同；不能視為完全隔離單一變因。條件為COCO val2017、640，見教材R6。

</details>

## 7．Table A2的D6與E6E差0.5AP，能證明shuffle本身有效嗎？
<details><summary>答案</summary>

不能單獨歸因。完整配置資源不同，參數變少但FLOPs變多，且沒有在表中給多seed區間；AP不能直接證明梯度多樣性機制。見教材R7。

</details>

## 一分鐘出口

說出「為什麼需要E-ELAN→三步操作→一項證據→一項限制」，再手算串接通道。實際回答：待填；卡點：待回饋；時間：未記錄。
