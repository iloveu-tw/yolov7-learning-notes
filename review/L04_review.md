# L04複習｜能不能沿圖說清楚？

[回教材](../foundations/L04_architecture_reading.md) · [回首頁](../README.md)

教材已提供，尚未取得你的回答或計時短講，不預填已理解。

## 1．80×80、3×3、256，各是什麼？

<details><summary>展開答案</summary>

80×80是空間位置的高與寬，3×3是局部卷積核的空間大小，256是特徵通道數。三者描述不同維度，256不等於類別數。

</details>

## 2．兩份40×40×256串接後？為何先上採樣？

<details><summary>展開答案</summary>

沿通道串接後為40×40×512。粗尺度路徑先從20×20上採樣到40×40，才可與40×40側路對齊。上採樣本身不能找回真實細節，骨幹側路另提供原有中尺度資訊。

</details>

## 3．三尺度是三個模型嗎？25,200代表什麼？

<details><summary>展開答案</summary>

是同一模型、同一IDetect的三尺度分支。25,200是本課640輸入、每尺度3個anchor時的篩選前候選數；可能有低分或重複候選，不能當成最終物件數。

</details>

## 4．為什麼不能把YAML的head全部叫最末端預測頭？

<details><summary>展開答案</summary>

官方head區段也收錄上採樣、串接及融合模組，包含教學功能分區中的Neck。讀圖時須分清程式區段名稱與功能分類。

</details>

## 5．第102號RepConv有identity支路嗎？

<details><summary>展開答案</summary>

本固定配置沒有。它由128輸入通道變256輸出通道，雖stride=1，但不滿足通道相同的條件。103與104也同樣改變通道數。不能從類別名稱推定每處都有identity。

</details>

## 6．第10號層接了哪四份特徵？

<details><summary>展開答案</summary>

9、7、5、4。空間同為160×160，每份64通道，串接成256通道。這個局部例子說明連線設計，不代表整個E-ELAN。

</details>

## 7．輸入320方形，stride 8／16／32的尺度？

<details><summary>展開答案</summary>

40×40、20×20、10×10。P3不會永遠固定80×80；這是整除條件下的尺寸手算，不是要求修改或執行模型。

</details>

## 8．1×1卷積只看一個位置，是否不做任何事？

<details><summary>展開答案</summary>

仍會在該位置組合輸入通道，可以改變輸出通道數。圖2的54號層把1024通道改成256，空間40×40維持不變。

</details>

## 9．下採樣與SPP池化，為什麼一個變小、一個不變？

<details><summary>展開答案</summary>

要一起看視窗、stride與padding。本課2×2、stride 2池化把4×4變2×2；SPPCSPC的5／9／13池化用stride 1與padding 2／4／6，維持寬高。不是所有池化都會下採樣。

</details>

## 10．Neck串接與IDetect彙整候選，有何不同？

<details><summary>展開答案</summary>

Neck沿通道串接相同寬高的特徵；IDetect推論時將各尺度解碼候選沿列數串接。例如80類條件下N×19,200×85、N×4,800×85及N×1,200×85合成N×25,200×85。這一步沒有消除重複框。

</details>

[回看六組實際問題與澄清](../foundations/L04_architecture_reading.md#l04-faq)。

## 看圖短講檢查

- 能找到輸入、三條骨幹側路與最終預測嗎？
- 能解釋一次「先對齊空間，再串接通道」嗎？
- 能指出哪些細節在縮約圖中合併表示嗎？
- 能分清官方配置、教學示意及專案額外修改嗎？

實際回答：待填。卡點：待回饋。學習與短講時間：未記錄。

來源見[教材引用](../foundations/L04_architecture_reading.md)與[S16–S20](../references/README.md#s16)。
