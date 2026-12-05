# 論文導讀摘要：來源與引用說明

[逐頁記憶摘要](PAGE_RECALL_2026-12-05_v1.md) · [回首頁](../README.md)

本次發布20頁的標題與內容規劃摘要，不發布原始PDF、論文圖表或專案資料。摘要沿用既有研讀稿的來源定位，本次未重新稽核每項PDF主張。主標題來自原逐頁稿；副標題與備用頁分類為2026-12-05複習用整理，不是作者原文。

## 原論文版本

YOLOv7: Trainable Bag-of-Freebies Sets New State-of-the-Art for Real-Time Object Detectors；Chien-Yao Wang、Alexey Bochkovskiy、Hong-Yuan Mark Liao；CVPR 2023。

既有核對紀錄：CVF會議版12頁，PDF第1頁對應印刷第7464頁，印刷頁碼7464–7475；SHA-256為ba3fd0635a412b726b2bdab6ec9c88254f9d40248eb4f6a4a8d1f46420ffa46d。補充資料獨立編頁、沒有印刷頁碼，不混用arXiv版本。

官方來源：[CVF書目頁](https://openaccess.thecvf.com/content/CVPR2023/html/Wang_YOLOv7_Trainable_Bag-of-Freebies_Sets_New_State-of-the-Art_for_Real-Time_Object_Detectors_CVPR_2023_paper.html)；[CVF補充資料](https://openaccess.thecvf.com/content/CVPR2023/supplemental/Wang_YOLOv7_Trainable_Bag-of-Freebies_CVPR_2023_supplemental.pdf)。

## 定位慣例

摘要引用的段落號是本報告自行建立的定位慣例，非原文印有段號。各小節正文先左欄後右欄，跨頁連續計數，排除圖說與表格；跨頁段落標完整範圍。表格依表號、資料列、欄名與評估條件定位，不虛構正文段落。完整逐頁稿的額外分析與圖表未隨本次發布。

## 官方程式來源代號

以下是摘要沿用的C01～C06，固定commit a207844b1ce82d204ab36d87d496728d3d2348e7；僅靜態參照，未執行模型。

| 代號 | 官方來源 | 用途 |
|---|---|---|
| C01 | [models/common.py L463–584](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/common.py#L463-L584) | RepConv、identity條件、BN融合 |
| C02 | [utils/loss.py L1176–1290](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/loss.py#L1176-L1290) | 兩組分配使用lead預測、輔助loss係數及解碼 |
| C03 | [utils/loss.py L1593–1695](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/loss.py#L1593-L1695) | 5-positive／3-positive候選選取 |
| C04 | [cfg/training/yolov7.yaml](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/cfg/training/yolov7.yaml) | 三尺度IDetect、末端RepConv |
| C05 | [cfg/training/yolov7-w6.yaml](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/cfg/training/yolov7-w6.yaml) | 四尺度IAuxDetect |
| C06 | [cfg/training/yolov7-e6e.yaml](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/cfg/training/yolov7-e6e.yaml) | 等效E-ELAN及partial aux配置 |

## L09／L10深入定位｜2026-12-05

新增[逐項來源與教學界線](L09_L10_SOURCES.md)，核對原文相關頁面與固定官方程式。§3.1依小節正文計為第1～3段，方法操作在第3段；舊摘要概括第1～2段的定位保留為歷史，本次新教材採核對後範圍。
