# L05複習｜SE三步驟與三種權重

[回教材](../foundations/L05_se_attention.md) · [回首頁](../README.md)

狀態：待回答。以下是參考答案與預設澄清，不是你的實際回答紀錄。

## 1．80×80×256通過SE後？
<details><summary>展開答案</summary>

仍是80×80×256。GAP把摘要變1×1×256；主特徵保留，最後乘每通道一個係數。

</details>

## 2．8192怎麼算？有bias呢？
<details><summary>展開答案</summary>

C=256、r=16，中間維度16；16×256＋256×16=8192。不乘80×80，因為FC處理摘要且參數共用。兩層都有bias，再加16＋256，共8464。

</details>

## 3．推論係數改變等於訓練嗎？0.9是機率嗎？
<details><summary>展開答案</summary>

不是。固定W₁／W₂可對不同輸入產生不同s，沒有因此更新參數。0.9是縮放係數，不是物件機率或正確率。

</details>

## 4．[1,3；2,2]的GAP？乘0.5後？
<details><summary>展開答案</summary>

GAP=2。原圖乘0.5成[0.5,1.5；1,1]，不是只輸出平均值1。

</details>

## 5．16通道、r=4、無bias，參數數？
<details><summary>展開答案</summary>

中間維度4，16×4＋4×16=128。兩層都有bias則再加4＋16，共148。

</details>

## 6．每個像素有不同SE係數嗎？
<details><summary>展開答案</summary>

本課標準形式每通道一個係數，套用全部空間位置；保留原位置差異，但沒有逐格獨立係數。

</details>

## 7．係數要加總為1嗎？能直接放大10倍嗎？
<details><summary>展開答案</summary>

sigmoid各自輸出0～1係數，總和不必1；直接縮放形式不會用s=10把絕對值放大10倍。較大的s表示相對保留更多。

</details>

## 8．有梯度、權重更新，能證明有效嗎？
<details><summary>展開答案</summary>

只支持參與訓練，效果與成本仍需公平評估。SE原研究不能代替專案比較結論。

</details>

## 看圖短講

看[三步驟圖](../assets/foundations/L05/01_se_flow.png)，指出主特徵、GAP、兩層FC、係數與相乘路徑。

實際回答：待填。卡點：待回饋。學習／試講時間：未記錄。

[來源與教學界線](../references/README.md#s22)。
