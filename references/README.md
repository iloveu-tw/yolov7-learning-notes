# 來源與教材性質

[回首頁](../README.md) · [回第一課](../foundations/L01_detection_data_training.md)

本頁僅列第一課實際用到的來源。引用與計算分開，外部文件只作對應概念參照，不把教材玩具模型當成來源的實驗。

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
