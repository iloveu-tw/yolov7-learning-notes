# L09／L10來源、引用與教學界線

[回L09](L09_research_eelan_scaling.md) · [回L10](L10_planned_reparameterization.md) · [來源總覽](REFERENCES.md)

2026-12-05核對。主文為既有CVF會議版，12頁，印刷頁碼7464–7475，SHA-256：ba3fd0635a412b726b2bdab6ec9c88254f9d40248eb4f6a4a8d1f46420ffa46d。唯讀解析與視覺檢查相關頁面，未重複下載PDF、未執行模型。

段號是本教材定位慣例，非原文印有段號：每小節正文先左欄後右欄、跨頁連續計數，排除圖說與表格。表格標資料列、欄位與條件，不虛構段落。補充資料頁碼獨立且無印刷頁碼。

**本次更正定位：** 主文§3.1依首行縮排實際有三段：第1段從In most of the literature開始，第2段從Regardless開始（延續至同頁右欄頂端），第3段從In terms of architecture開始。既有研讀稿有以第1–2段概括整節的寫法；本課操作細節使用第3段，不悄悄沿用舊範圍。此更正不修改歷史原稿。

證據標記：原論文／補充資料是作者內容；官方實作是固定程式；教學例子與推導是自製；分析推論不當作作者證明；缺乏資料者保持疑問。三張SVG皆為自製技術教學圖，不是官方完整架構，不含專案資料。

原始來源：[CVF書目與主文入口](https://openaccess.thecvf.com/content/CVPR2023/html/Wang_YOLOv7_Trainable_Bag-of-Freebies_Sets_New_State-of-the-Art_for_Real-Time_Object_Detectors_CVPR_2023_paper.html)；[CVF補充資料](https://openaccess.thecvf.com/content/CVPR2023/supplemental/Wang_YOLOv7_Trainable_Bag-of-Freebies_CVPR_2023_supplemental.pdf)。

<a name="r1"></a>
## R1｜研究目標與貢獻定位

Wang et al., CVPR 2023，PDF第1頁／印刷第7464頁，§1第2段及Fig.1；PDF第2頁／印刷第7465頁，§1第3–4段。支援即時偵測與trainable bag-of-freebies研究定位；本課比喻不屬原文。

<a name="r2"></a>
## R2｜ELAN到E-ELAN

Wang et al., CVPR 2023，PDF第3頁／印刷第7466頁，§3.1第1–3段及Fig.2；ELAN背景為第1段，擴展動機為第2段，computational block／transition layer與expand、shuffle、merge操作為第3段。Fig.2(c)為ELAN，(d)為E-ELAN；圖說不編正文段號。

<a name="r3"></a>
## R3｜串接式複合縮放

Wang et al., CVPR 2023，PDF第3–4頁／印刷第7466–7467頁，§3.2第1–2段及Fig.3；第1段跨頁。支援深度縮放牽動轉換層輸入通道與協同寬度調整。3份／5份32通道及6144／10240的算式是教學推導，非原表。

<a name="r4"></a>
## R4｜等效E-ELAN

Wang et al., CVPR 2023補充資料，PDF第1頁／無印刷頁碼，§A.1.1第1–3段及Fig.A1–A4；第2段提及邊緣裝置對group convolution／shuffle的支援與Fig.A3等效架構，第3段連到partial auxiliary head及Fig.A4。概念方法不能直接當逐層部署圖。

<a name="r5"></a>
## R5｜模型變體

Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.1第1–2段（特別第2段）。支援tiny、標準v7、W6、X、E6／D6與E6E之設計關係；程式層級頭部差異另見C2。

<a name="r6"></a>
## R6｜Table 3縮放證據

Wang et al., CVPR 2023，PDF第7頁／印刷第7470頁，§5.4.1第1段及Table 3；資料列base(v7-X light)、width only(1.25w)、depth only(2.0d)、compound(v7-X)；欄位#Param.、FLOPs、Size、AP val（完整表另有AP val 50、AP val 75）；COCO val2017、輸入640。正文描述compound為計算區塊1.5倍深度、轉換層1.25倍寬度。AP差值為本教材依表計算的分析。

<a name="r7"></a>
## R7｜Table A2的E-ELAN配置比較

Wang et al., CVPR 2023補充資料，PDF第2頁／無印刷頁碼，§A.2之Table A2；資料列base(v7-E6)、compound scaling(v7-D6)、extended ELAN(v7-E6E)，本課選D6／E6E列；欄位#Param.、FLOPs、AP val。驗證集依主文§5.1，表內未另列輸入尺寸。E6E的資源不同，不能視為完全隔離shuffle的比較。

<a name="r8"></a>
## R8｜規劃式重參數化方法

Wang et al., CVPR 2023，PDF第4頁／印刷第7467頁，§4.1第1–2段及Fig.4；第2段由左欄底部延續右欄。支援RepConv／RepConvN與殘差、串接結構的替換考量；不等於所有skip connection應移除。

<a name="r9"></a>
## R9｜Table 4～5重參數化消融

Wang et al., CVPR 2023，PDF第7–8頁／印刷第7470–7471頁，§5.4.2第1–3段（第3段跨頁），及Fig.6–7、Table 4–5。Table 4資料列base(3-S ELAN)、Figure 6(a～e)，本課取AP val欄；Table 5資料列YOLOR-W6 base、RepCSP、RCSP、RepRCSP及YOLOR-CSP base、RepRCSP，本課取AP val欄。COCO val2017，表內未另列輸入尺寸。表格未呈現多seed區間是教材對呈現範圍的判讀，不宣稱作者沒有進行任何其他測試。

<a name="r10"></a>
## R10｜BN融合與沿用技巧

Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§4.3第1段；補充資料PDF第2頁／無印刷頁碼，§A.1.3第1段及Fig.A6–A7。BN公式與模組支路融合的展開由本課教學推導，並以C1核對固定實作；不是主文原印式號。

<a name="c1"></a>
## C1｜官方RepConv程式

【官方實作】固定commit a207844b1ce82d204ab36d87d496728d3d2348e7，[models/common.py L463–584](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/common.py#L463-L584)。建構、forward、get_equivalent_kernel_bias及_fuse_bn_tensor，確認identity條件、分支BN、核補零、總和後活化及固定BN統計；不執行程式。

<a name="c2"></a>
## C2｜官方配置適用範圍

同一固定commit：[yolov7.yaml](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/cfg/training/yolov7.yaml)、[yolov7-w6.yaml](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/cfg/training/yolov7-w6.yaml)、[yolov7-e6e.yaml](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/cfg/training/yolov7-e6e.yaml)。標準版三個末端RepConv與IDetect，W6／E6E四尺度IAuxDetect。各RepConv實例是否有identity，須將配置通道與C1建構條件一起看；不可說主文逐層明寫此設定。
