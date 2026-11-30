# L03複習｜先想，再展開答案

[回教材](../foundations/L03_loss_focal.md) · [回首頁](../README.md)

狀態：待實際回答，不代填通過。表內算例均為教學條件。

## 先記住這六句

1. box看框的幾何，obj看候選存在性／品質分數，cls看類別。
2. 訓練先有標註與配對，不是所有候選都框同一個物件。
3. 模型權重由訓練更新，損失權重調整各項訓練目標的影響。
4. 改損失權重後，total loss不能直接與舊設定比大小。
5. Focal降低容易項的相對影響，不保證提高AP。
6. 有實作、有設定、實際啟用、有效果，是四件不同的事。

## 1．框對、類別錯；背景亂報，各對應什麼？

<details><summary>展開答案</summary>

前者最直接對應cls；後者最直接對應obj。實際項目會透過共用特徵和品質目標互相影響，不是完全隔離。

</details>

## 2．cls權重改大，total loss從0.7變1.0，能說變差嗎？

<details><summary>展開答案</summary>

不能。即使預測不變，評分係數變了，總數也會變。最終模型要在一致驗證協定下比較，不從不同目標函數的原始總數直接排名。

</details>

## 3．Focal會把困難項絕對損失放大嗎？γ＝0會啟用嗎？

<details><summary>展開答案</summary>

本課例子中兩者都降低，容易項降低得更多，困難項因而相對重要。固定官方ComputeLossOTA只在fl_gamma>0時套Focal；0時不套。這與把γ＝0代入含α公式是不同問題。

</details>

## 4．BCE手算：y＝0、p＝0.2

<details><summary>展開答案</summary>

−ln(1−0.2)＝−ln(0.8)≈0.22314。模型較偏向正確的「否」，比y＝0、p＝0.9時的2.30259小。

</details>

## 5．同為10×10，水平位移5：IoU是多少？

<details><summary>展開答案</summary>

交集50，聯集100＋100−50＝150，IoU＝1/3。簡化1−IoU＝2/3；不是完整CIoU loss。

</details>

## 6．背景p＝0.1，Focal的pₜ是多少？

<details><summary>展開答案</summary>

硬標籤y＝0，所以pₜ＝1−p＝0.9。這是較容易的正確背景判斷，不是因為p低就困難。

</details>

## 7．本課γ＝2、pₜ＝0.9，調節因子是多少？

<details><summary>展開答案</summary>

(1−0.9)²＝0.01。暫不含α時，把BCE約0.10536乘0.01，得到0.00105。γ＝2是本課算例，不是宣稱官方預設。

</details>

## 8．把cls權重乘2，是否等於學習率乘2？

<details><summary>展開答案</summary>

不是。前者改變某一項損失的相對貢獻；後者在簡化SGD中縮放整體梯度步伐。還有其他損失與最佳化器機制，不能直接互換。

</details>

## 9．Loss越小，AP一定越高嗎？

<details><summary>展開答案</summary>

不是同一種量。loss是訓練目標，AP是評估指標，泛化也需驗證。不能把loss＝0.2說成正確率80%。

</details>

## 10．為什麼YAML的cls＝0.3不一定是最後值？

<details><summary>展開答案</summary>

固定官方train.py會依nc與nl縮放；本課nc＝2、nl＝3的假設代入是0.0075。實際run需核對其程式、輸入及有效值，本課沒有替專案run作認定。

</details>

## 自己的紀錄

- 最不確定的一個概念：待填。
- 三題回答：待填。
- 能否不用看稿講一分鐘：待實際記錄。
- 實際學習分鐘：未記錄。

來源及教學界線見[教材](../foundations/L03_loss_focal.md)與[來源表](../references/README.md#s10)。

## 問題與澄清回顧

[本課集中歸檔](../foundations/L03_loss_focal.md#l03-clarifications)：教材既有澄清歸納；未虛構個人提問紀錄。參考答案與個人實際回答仍分開記錄。
