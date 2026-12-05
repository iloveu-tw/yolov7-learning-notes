# L10複習｜重參數化、融合條件與規劃位置

[回教材](../paper-reading/L10_planned_reparameterization.md) · [回首頁](../README.md)

參考答案不是實際作答或通過紀錄。

## 1．訓練有三支路，部署一定保留三支路嗎？
<details><summary>答案</summary>

若完成相容的等效融合，可用一個卷積加原共同活化；分支影響進入等效核與偏置，不是丟掉分支。但需查實際deploy狀態。

</details>

## 2．1×1核怎麼和3×3核相加？
<details><summary>答案</summary>

先融合各分支BN，再把1×1放在3×3中心、四周補0，確認空間／通道／groups／stride等對齊；偏置另相加。

</details>

## 3．W=2、b=1、μ=3、γ=2、β=0.5、v+ε=4，融合後？
<details><summary>答案</summary>

a=2/2=1，W′=2、b′=0.5+1×(1-3)=-1.5。x=4時融合前後都是6.5。這是推論固定統計的教學例子。

</details>

## 4．為什麼不能隨便把支路內ReLU移到外面？
<details><summary>答案</summary>

ReLU(1)+ReLU(-1)=1，但ReLU(1-1)=0。非線性一般不滿足分支相加的融合代數。

</details>

## 5．RepConvN刪除了所有殘差連線嗎？
<details><summary>答案</summary>

沒有。它不含模組內部identity，原網路外部殘差／串接仍是另一層級的連線。

</details>

## 6．標準配置的128→256 RepConv有內部identity嗎？
<details><summary>答案</summary>

固定官方版本建構條件是c1=c2且stride=1；128與256不同，因此該實例沒有內部identity。不能單靠類別名稱認定三條支路。依教材C1／C2，不冒充主文明寫。

</details>

## 7．Table 4最高比base高0.07點，證明任何替換都會提升嗎？
<details><summary>答案</summary>

不會。表內有下降配置，未提供多seed區間；代數可融合也不等於訓練效果一定更好。見教材R9。

</details>

## 8．為什麼本課標準SE不能直接像固定BN一樣吸收？
<details><summary>答案</summary>

SE係數依輸入變動，通常不能表示為對所有輸入固定的同一組卷積核；這與固定推論統計的BN不同。

</details>

## 60秒出口

看模組圖指出平行支路、條件式identity、相加與活化位置；說明一項融合條件、一項實驗限制。實際回答與時間待記錄。
