# 來源與教材性質

[回首頁](../README.md) · [回第一課](../foundations/L01_detection_data_training.md)

本頁列L01至L08及L05-B實際使用的來源。引用與計算分開，外部文件只作對應概念參照，不把教材玩具模型當成來源的實驗。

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


<a name="s10"></a>

## S10｜三項損失與Focal啟用條件

【官方實作】以下S10～S13、S15均固定於WongKinYiu/yolov7，commit：
`a207844b1ce82d204ab36d87d496728d3d2348e7`。這是可確認版本的程式，不宣稱為原論文全部實驗快照。

[utils/loss.py，L556–636](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/loss.py#L556-L636)：

- L564–573：cls／obj的BCE、label smoothing、只有fl_gamma>0才包Focal。
- L576：三尺度objectness平衡係數；不是三項損失總權重。
- L585及L638起：先建立配對；本課不展開OTA演算法。
- L598–617：配對後CIoU定位、品質相關obj目標、nc>1才計算cls。
- L623–636：跨尺度obj累積、三項加權、總和，以及返回時的batch倍率。

L03採這條標準P5 loss路徑說明，不把AuxOTA、BinOTA等變體混成一個實作。教學IoU、BCE及加權數字均不是官方實測。

<a name="s11"></a>

## S11｜輸入權重到有效權重、loss路徑

[train.py，L281–288](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/train.py#L281-L288)：box乘3/nl；cls乘nc/80×3/nl；obj乘(imgsz/640)²×3/nl，並設定gr=1。

[train.py，L300–301](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/train.py#L300-L301)初始化兩種loss；[L359–365](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/train.py#L359-L365)依loss_ota選擇呼叫。不能只看到類別定義，就認定某次訓練有用。

<a name="s12"></a>

## S12｜一份固定P5設定，不代表全家族

[data/hyp.scratch.p5.yaml，L8–16](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/data/hyp.scratch.p5.yaml#L8-L16)：box=0.05、cls=0.3、obj=0.7、fl_gamma=0.0；最後的loss_ota=1見[檔案末行](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/data/hyp.scratch.p5.yaml)。

這些是設定檔輸入，不是專案run有效值，也不能由此推定所有官方配置均相同。

<a name="s13"></a>

## S13｜IoU與CIoU的實作區別

[utils/general.py，L344–387](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/general.py#L344-L387)：交集、聯集、IoU，以及CIoU的中心距離與長寬比處理。L03先用1−IoU教學，明確不當作完整官方box loss。

<a name="s14"></a>

## S14｜Focal Loss的原始研究歸屬

Lin、Goyal、Girshick、He、Dollár，*Focal Loss for Dense Object Detection*，ICCV 2017。

[作者所屬研究機構的論文介紹](https://ai.meta.com/research/publications/focal-loss-for-dense-object-detection/)；[CVF論文入口](https://openaccess.thecvf.com/content_iccv_2017/html/Lin_Focal_Loss_for_ICCV_2017_paper.html)。

本課僅依研究機構摘要核對提出者、會議年份及降低容易樣本影響的動機；CVF頁面／PDF本次直接讀取遇403，未下載或聲稱逐頁研讀。公式與實作細節依S15核對，數字由教材自行計算。這不是YOLOv7原論文的新貢獻，也不借用原研究結果證明專案有效。

<a name="s15"></a>

## S15｜Focal公式與預設參數

[utils/loss.py，L121–148](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/loss.py#L121-L148)：FocalLoss類別預設gamma=1.5、alpha=0.25；先算BCE，再乘alpha_factor與(1−p_t)^gamma，最後按reduction聚合。實際gamma由呼叫端傳入。

L03圖表用gamma=2、暫不含alpha，單獨解釋調節因子，並另列含alpha例子。硬標籤與軟目標分開說明，不宣稱這些教學數字是官方實驗。

## L03自製教材與版本

2026-11-29提供：三項損失示意、更新流程、Focal單項損失比較。數字均為手算／純算術驗證，沒有匯入torch、載入模型、執行推論或訓練。L02仍未逐題檢核，依使用者同意繼續L03，不代填理解成果。


<a name="s16"></a>

## S16｜L04架構與靜態尺寸依據

【官方實作】固定commit a207844b1ce82d204ab36d87d496728d3d2348e7的[cfg/training/yolov7.yaml](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/cfg/training/yolov7.yaml)。

- L1–10：nc=80、depth／width倍數1、三尺度各3個anchor。
- L14–71：骨幹；3～11號局部聚合及24、37、50號側路特徵。
- L75–103：51號SPPCSPC，52～55號第一次上採樣／側路／串接，63號整合後再向細尺度。
- L105–133：向中、粗尺度降採樣及融合；80、93號串接都有三個來源，縮約圖未展開其內部。
- L135–139：102～104號RepConv、105號IDetect。

【教學尺寸推導】640方形RGB、倍數1的條件下，用配置連線與整數尺寸公式逐層推導。沒有匯入torch、建立模型、載入權重或執行forward。結果是算術核對，不等於模型執行驗證。

圖1合併部分中間卷積、1×1通道調整與降採樣內部支路；圖2展開52～55的尺寸，56～63合併表示；圖3僅重繪3～11號局部連線。三圖適用標準P5配置，不套到tiny或P6家族全部變體。

<a name="s17"></a>

## S17｜SPPCSPC

[models/common.py，L262–282](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/common.py#L262-L282)：不同池化核5、9、13，stride=1與適當padding，配合卷積、串接形成模組。L04只說明粗尺度處理用途，未宣稱單獨效果已被本課實驗證明。

<a name="s18"></a>

## S18｜串接的維度

[models/common.py，L56–62](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/common.py#L56-L62)：Concat按指定維度串接，該配置args=[1]對應NCHW中的通道維度。教材為易讀改用H×W×C書寫，沒有更改實作資料排列。

<a name="s19"></a>

## S19｜RepConv支路不能一概而論

[models/common.py，L463–505](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/common.py#L463-L505)：類別名稱RepConv，程式註解寫Represented convolution；本課按重參數化機制以Re-parameterized Convolution解釋其用途，不把展開名稱當作類別旁的原文引句。

僅c2==c1且stride==1時建立identity＋BN分支；另有3×3＋BN與1×1＋BN，最後相加後活化。配合S16可推得102、103、104輸入輸出通道不同，故這三處不建立identity。這是固定配置的程式條件分析，不是整個家族共同結論。

<a name="s20"></a>

## S20｜IDetect、三尺度與候選維度

[models/yolo.py，L97–140](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/yolo.py#L97-L140)：nc+5、anchor數、各分支輸出卷積與ImplicitA／ImplicitM，reshape及推論解碼、候選合併。

[models/yolo.py，L736起parse_model](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/yolo.py#L736)：依配置解析模組、來源與通道。L04未執行此函式，只依配置作靜態算術追蹤。

每尺度3 anchors、80類、640方形輸入時，3×85=255是預測卷積輸出通道，25,200是解碼／篩選前的候選位置與anchor組合數。不是最終物件數，也不是模型實測。

## L04圖表、專案銜接與學習狀態

2026-11-29提供。兩張PNG為自製架構／尺寸重繪，一張Mermaid為局部連線圖；均無角色原圖或模型輸出。專案第9、15頁僅作獨立口說銜接，記為「簡報呈現的設計」，未以此核驗實際run或SE效果。

本課對應v3的L03回想20分＋讀圖30分；提前提供不代表實際已花50分鐘或理解通過。來源定位用固定commit檔案行號，與原論文頁段引用分開。


<a name="s21"></a>

## S21｜L04問答：池化、隱式參數與後處理

同一固定官方commit a207844b1ce82d204ab36d87d496728d3d2348e7：

- [models/common.py，L30–36](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/common.py#L30-L36)：MP預設2×2、stride 2的最大池化。
- [models/common.py，L433–459](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/models/common.py#L433-L459)：ImplicitA可學加法參數、ImplicitM可學乘法參數；IDetect如何使用它們另見S20。
- [utils/general.py，L608–686](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/general.py#L608-L686)：一般NMS路徑的候選篩選、類別分數處理、類別偏移與NMS。merge=False，不能把候選串接或一般NMS說成預設平均框座標。
- 最近鄰配置依S16；上／下採樣數字矩陣與尺寸公式代入為自製教學例子，不是程式執行輸出。
- SPPCSPC的5／9／13池化、stride 1與補邊維持空間尺寸依S17，不將池化一概當下採樣。

2026-11-30把六組實際提問彙整到L04第14節；SE插入位置仍以專案簡報設計說明處理，未核驗專案模型／run。未新增YOLOv7主文實驗主張或效果數值。


<a name="s22"></a>

## S22｜SE原始研究與版本

Hu, Jie；Shen, Li；Sun, Gang，Squeeze-and-Excitation Networks，CVPR 2018。與YOLOv7 CVPR 2023主文是不同論文，不混用頁碼。

- [CVF論文入口](https://openaccess.thecvf.com/content_cvpr_2018/html/Hu_Squeeze-and-Excitation_Networks_CVPR_2018_paper.html)。
- [CVF會議論文PDF](https://openaccess.thecvf.com/content_cvpr_2018/papers/Hu_Squeeze-and-Excitation_Networks_CVPR_2018_paper.pdf)。
- 本次唯讀核對既有本機PDF：10頁，印刷頁7132–7141，標題與三位作者符合上述會議論文資訊。SHA-256：2acc7faca912aa54cb4759f933c40df02efcf77f2b3cfe2f4162e38d170f277e。未重複下載或公開上傳PDF。
- 核心流程圖定位：PDF第2頁／印刷第7133頁，Fig.1；L05從其中F_tr之後的特徵U開始說明。原圖僅作閱讀依據，公開教材圖為自行重繪。
- 段落定位沿用教材慣例：各小節正文先左欄後右欄、跨頁連續計數，排除圖說與表格，並非原文印有段號。

本課不引用其分類成績來證明專案偵測效果，也不將SE列為YOLOv7新貢獻。

<a name="s23"></a>

## S23｜Squeeze與全域平均

【原研究】Hu et al., CVPR 2018，PDF第3頁／印刷第7134頁，§3.1第1–3段、Eq.(2)，流程另參Fig.1（PDF第2頁／印刷第7133頁）。

第2段與Eq.(2)用全域平均生成每通道描述子，第3段Discussion說明摘要選擇。L05的2×2矩陣、平均值及80×80×256形狀均為教學代入，不是論文實測或作者指定的本課數值。

<a name="s24"></a>

## S24｜Excitation、通道縮放與輸入相依性

【原研究】Hu et al., CVPR 2018，PDF第3頁／印刷第7134頁，§3.2第1–4段、Eq.(3)與Eq.(4)，流程另參Fig.1（PDF第2頁／印刷第7133頁）。

- 第1段由左欄末延續右欄首，介紹門控條件及sigmoid，接Eq.(3)。
- 第2段說明ReLU、W₁／W₂形狀、兩層FC與縮減比例，接Eq.(4)。
- 第3段解釋逐通道相乘；第4段Discussion說明係數依輸入描述子調整。
- L05無bias時2C²/r、C=256／r=16的8192，以及含bias的8464，均為矩陣形狀的教學推導，不代表已驗證專案程式。
- 4通道例子的W₁／W₂由教材指定，r=2；全部算式僅用純算術核對，不匯入torch或執行模型。
- 輸入相同摘要產生相同係數、係數與可學參數的區分，以及sigmoid不要求總和1，是依公式的教學解釋。特定任務可能失敗的情境列為分析推論，不當作作者已證明的負面結果。

## L05來源與教學範圍

2026-11-30提供，原排12/01。兩張自製PNG分別說明主特徵／摘要路徑及手算；不使用角色圖片、原圖截取或模型輸出。專案第15頁僅獨立說明插入位置與參數條件，沒有核驗run、hook、梯度或結果。L04等前課理解狀態不因進入L05而自動通過。


<a name="s25"></a>

## S25｜P／R、F1操作點與AP計算

【官方實作】WongKinYiu/yolov7，固定commit a207844b1ce82d204ab36d87d496728d3d2348e7。

[utils/metrics.py，L18–110](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/metrics.py#L18-L110)：排序、累積TP／FP、PR插值、平均F1最大操作點，以及compute_ap的端點、precision envelope、101點插值與梯形積分。v5_metric會影響端點處理。

L06四候選表只列排序點，不聲稱其手繪形狀就是正式積分，也不把該程式等同所有版本COCOeval。P／R、F1與IoU手算是自製教學例子。test.py使用IoU大於號見S26；口語「達門檻」不可取代邊界程式規則。

<a name="s26"></a>

## S26｜AP匹配、混淆矩陣與平均

[test.py，L78–79](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/test.py#L78-L79)建立0.5～0.95十個IoU門檻；[L178–212](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/test.py#L178-L212)按類別處理匹配及記錄correct；[L224–227](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/test.py#L224-L227)取得AP50、IoU平均與各類平均。

[utils/metrics.py，L113–159](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/metrics.py#L113-L159)的ConfusionMatrix另有信心篩選與幾何匹配流程。L06不據此替專案自訂案例程式作一致性認定，也不依程式註解猜矩陣方向；讀真實矩陣須核對軸與產生流程。

NMS依S21，與預測對真值匹配分開。L06圓形／方形錯類例子是教學假設，不是角色案例或實測。

<a name="s27"></a>

## S27｜EMA、fitness與保存

[utils/torch_utils.py，L269–299](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/torch_utils.py#L269-L299)：ModelEMA，衰減隨更新次數過渡，更新浮點狀態。教學β=0.9是簡化值，不是該程式固定係數。

[utils/metrics.py，L12–15](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/utils/metrics.py#L12-L15)：fitness權重[0,0,0.1,0.9]；[train.py，L410–466](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/train.py#L410-L466)以EMA驗證、更新最佳fitness及保存checkpoint。L06的0.62／0.607為教學算值，非專案選模結果。

<a name="s28"></a>

## S28｜訓練設定與增強名詞的界線

[train.py，L110–112](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/train.py#L110-L112)累積與weight_decay縮放；[L180–196](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/train.py#L180-L196)最佳化器、參數群組與排程；[L341–349](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/train.py#L341-L349)warmup；[L374–380](https://github.com/WongKinYiu/yolov7/blob/a207844b1ce82d204ab36d87d496728d3d2348e7/train.py#L374-L380)實際更新與EMA。

有效loss係數及loss_ota路徑見S11。L05-B的增強名稱為一般概念解釋，不逐行核驗專案增強實際設定；momentum、衰減、warmup及學習率不互相等同。無訓練執行。

## L06～L08與專案來源

2026-11-30一次提前提供，原排12/02～12/04；各課預估時間不等於要求單日讀完130分鐘。L05-B亦提供約10分鐘補充，包含原L05預算。

- L06兩張圖為自製評估流程與PR排序點，不含原圖、角色成績或官方圖表截取。
- L07依使用者已提供且此前唯讀核對的32頁專案簡報，按實際頁序寫概念導覽及口說提示；不公開原PPT、姓名／學號、實測成績或完整設定表。
- L08是既有知識回想與設備提示，不代填本人分工、經驗、計時或完成狀態。
- 專案案例描述只作原簡報的讀法定位，沒有重新驗證run、資料集、模型、配對程式或結果。
- 本批不新增YOLOv7原論文實驗主張，不把專案設定與成績混入原論文導讀；也不宣稱重現官方AP或硬體測速。
