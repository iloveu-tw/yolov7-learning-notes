# L06複習｜先判斷規則，再算數字

[回L06](../foundations/L06_metrics_selection.md) · [回首頁](../README.md)

參考答案不是你的實際回答。所有數字是教學例子，理解仍待檢核。

## 1．4個真值、5個預測、3個合格：P／R／F1？
<details><summary>展開答案</summary>

TP=3、FP=2、FN=1；P=3/5=0.6、R=3/4=0.75，F1=2PR/(P+R)約0.667。

</details>

## 2．NMS與真值匹配都是IoU，為何不同？
<details><summary>展開答案</summary>

NMS比較預測框彼此，評估配對比較預測框與真值；參與的框、用途與門檻不同，不能互換。

</details>

## 3．Test較高或Val換版，可以說模型又學會嗎？
<details><summary>展開答案</summary>

固定權重評分沒有更新參數。資料組成、標註版本與規則都可能影響數字，不能只從分數推定再次學習。

</details>

## 4．AP50=0.6是否等於60%的預測框正確？
<details><summary>展開答案</summary>

不是。AP讀排序形成的PR表現；固定門檻下預測有多少合格，對應Precision的問題。mAP還有類別與可能的IoU門檻平均。

</details>

## 5．兩類AP50為0.8、0.4，mAP50？
<details><summary>展開答案</summary>

0.6。這是類別平均，不依本例各類框數加權。

</details>

## 6．EMA舊值1、模型新值2，教學β=0.9？
<details><summary>展開答案</summary>

0.9×1＋0.1×2=1.1。這是參數平滑例子，不是平均AP；固定官方衰減隨更新數變化。

</details>

## 7．fitness比較
<details><summary>題目與答案</summary>

A輪mAP50=0.8、mAP50:95=0.6，fitness=0.62。B輪為0.85與0.58，fitness=0.607。此規則選A，不能只看AP50。

</details>

## 8．同seed差值+1、−2、+1百分點，平均？
<details><summary>展開答案</summary>

0百分點。不能只挑兩次正值宣稱穩定改善，也不能把共用Val的三seed當三份獨立圖片。

</details>

## 9．不同類別的重疊框一定被NMS互相消除嗎？
<details><summary>展開答案</summary>

不一定，要看class-aware／agnostic、IoU及分數設定。NMS不是對真值做語意判斷。

</details>

## 10．固定門檻矩陣的TP／FP能重算AP表格P／R嗎？
<details><summary>展開答案</summary>

不能直接重算。操作點、平均方式與配對流程可能不同。固定官方ap_per_class的P／R取平均F1最佳操作點。

</details>

## 11．20ms是否永遠等於50 FPS？
<details><summary>展開答案</summary>

只在同一計時範圍、單張串行等條件下可用1000/20換算。批次吞吐、傳輸、NMS與不同硬體需另說明。

</details>

## 自己記錄

三題回答：待填。最卡概念：待回饋。實際學習／試講時間：未記錄。
[來源S25～S28](../references/README.md#s25)。
