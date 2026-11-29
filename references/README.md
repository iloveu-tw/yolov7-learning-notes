# 來源與教材性質

[回首頁](../README.md) · [回第一課](../foundations/L01_detection_data_training.md)

本頁列L01與L02實際使用的來源。引用與計算分開，外部文件只作對應概念參照，不把教材玩具模型當成來源的實驗。

<a name="s1"></a>

## S1｜YOLO偵測標註檢查

【官方實作】WongKinYiu/yolov7，commit：

~~~text
a207844b1ce82d204ab36d87d496728d3d2348e7
~~~

[utils/datasets.py，L485–520](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/datasets.py#L485-L520)

可確認：該讀取器對偵測標註檢查五欄、非負及座標上限，並分開記錄空白與遺失標註。這不代表空檔必定標得正確，也不把分割標註的其他格式混成同一種偵測TXT格式。

此為固定公開版本，不宣稱是作者論文實驗當時完整程式快照。

<a name="s2"></a>

## S2｜框座標與正規化

【官方實作】同一commit的[utils/datasets.py，L590–630](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/datasets.py#L590-L630)。

程式在本段將xyxy轉成xywh，y／高除影像高，x／寬除影像寬。本課以自行設計的640×480畫布手算，沒有執行資料讀取或模型。

<a name="s3"></a>

## S3｜一般參數最佳化概念

【官方教學】[PyTorch：Optimizing Model Parameters](https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html)，本課閱讀日期2026-11-28。

參照範圍：訓練迴圈、損失、梯度、最佳化器及epoch／batch／學習率概念。這是會更新的官方教學，不是本專案的軟體環境紀錄，也不是YOLOv7的原始訓練協定。

本課的單參數平方誤差、梯度−8及學習率0.1為自製教學推導，不是從該教學搬來的YOLOv7實驗。

## S4｜原論文與官方程式入口

- [YOLOv7 CVPR 2023：主文與補充資料入口](https://openaccess.thecvf.com/content/CVPR2023/html/Wang_YOLOv7_Trainable_Bag-of-Freebies_Sets_New_State-of-the-Art_for_Real-Time_Object_Detectors_CVPR_2023_paper.html)
- [YOLOv7官方程式庫](https://github.com/WongKinYiu/yolov7)

第一課以先備知識為主，沒有報告原論文的數值效果。後續若引用作者主張，另附PDF／印刷頁碼、小節、正文段落及圖表；補充資料獨立計頁，不混用版本。

## 自製教材

- 圖1：分類、偵測、實例分割的幾何示意。
- 圖2：框的連續座標、中心、長寬及正規化。
- 圖3：訓練更新與固定模型評估的流程。
- 圖片數、資料切分、單參數更新及batch算例。

以上均標【教學解說】，沒有使用角色原圖、資料集截圖或任何模型推論輸出。尚未進行使用者的實際理解檢查。


<a name="s5"></a>

## S5｜卷積、通道與尺寸公式

【官方定義】[PyTorch 2.15：Conv2d](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Conv2d.html)，閱讀日期2026-11-29。

定位：Conv2d定義、Shape及Variables。對應N／C／H／W、互相關運算、stride／padding與輸出尺寸、權重形狀。L02數字矩陣及參數／記憶體算例均為自行設計，不是文件提供的實測。

此文件版本供概念核對，不代表本專案採用的PyTorch版本。

<a name="s6"></a>

## S6｜標準Conv模組

【官方實作】WongKinYiu/yolov7，commit a207844b1ce82d204ab36d87d496728d3d2348e7。

[models/common.py，L99–110](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/common.py#L99-L110)：一般Conv包含Conv2d、BN及預設SiLU。這是固定程式行為，不說成每個模組都完全相同。

<a name="s7"></a>

## S7｜標準YOLOv7的主要尺度與資料流

【官方配置】同一commit的[cfg/training/yolov7.yaml](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/cfg/training/yolov7.yaml)。

- L14–71：骨幹與分尺度路徑。
- L75–103：SPPCSPC、兩次上採樣、骨幹橫向串接及細尺度整合。
- L105–133：再向下採樣與中／粗尺度整合。
- L135–139：三個RepConv連到單一IDetect，對應P3／P4／P5。

L02圖4依此重繪縮約主要連線，合併部分中間卷積；不是完整逐層圖，也不是YOLOv7-tiny或P6變體的架構。圖上的640方形輸入是尺寸示意，不保證矩形批次或所有padding形狀相同。

<a name="s8"></a>

## S8｜MPS的概念

【官方文件】[PyTorch 2.15：MPS backend](https://docs.pytorch.org/docs/2.15/notes/mps.html)。

用於辨識MPS是運算後端，與卷積架構、數值格式及測速條件分開。本課沒有執行文件程式，不據此宣稱任何本機運算已通過驗收。

<a name="s9"></a>

## S9｜不要把標準版架構當成整個家族

【原論文】Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.1第2段；描述tiny／標準版／W6等配置，以及由E6加入E-ELAN得到E6E。

[CVF會議版PDF，從第6頁閱讀](https://openaccess.thecvf.com/content/CVPR2023/papers/Wang_YOLOv7_Trainable_Bag-of-Freebies_Sets_New_State-of-the-Art_for_Real-Time_Object_Detectors_CVPR_2023_paper.pdf#page=6)。

本教材主文版本為12頁、印刷7464–7475，SHA-256為ba3fd0635a412b726b2bdab6ec9c88254f9d40248eb4f6a4a8d1f46420ffa46d。段號為教材定位慣例：按各小節正文先左欄後右欄、跨頁連續計數，排除圖說與表格；不是原文印有段號。未把原PDF上傳本倉庫。

## L02自製圖與算例

四圖為卷積手算、RGB到特徵通道、尺度尺寸，以及依S7重繪的縮約資料流。未使用角色圖片或模型推論輸出。L01於11/29收到使用者「已理解」的自述；這不是數學測驗或模型驗證結果。
