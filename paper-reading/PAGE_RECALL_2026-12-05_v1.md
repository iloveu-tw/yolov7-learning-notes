# YOLOv7論文導讀｜逐頁記憶摘要

日期：2026-12-05。依既有五章整合版整理；15頁主報告＋5頁備用，不是新增PPT。主標題保留原稿；副標題為本次複習用擬定，備用頁的章節分類亦為本次導覽標記。主要內容是報告安排摘要，非新增研究結論。

[回學習首頁](../README.md) · [來源與引用說明](REFERENCES.md)

本頁為可獨立閱讀的記憶摘要；完整逐頁稿、講稿及原始PDF未隨本次發布。摘要與Simpsons專案內容分開，不表示已完成口頭彩排。

## S01｜YOLOv7：如何在訓練時學得更好，部署時仍保持效率？

- 章節：開場
- 主標題：YOLOv7：如何在訓練時學得更好，部署時仍保持效率？
- 複習用副標題：方法、證據與限制的閱讀路線
- 主要內容：介紹論文、作者、報告定位與整體問題；說明本報告是物件偵測文獻導讀。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** 主文首頁題名／作者區，PDF第1頁／印刷第7464頁；研究目標見Wang et al., CVPR 2023，PDF第1頁／印刷第7464頁，§1第2段；背景圖Fig.1。

## S02｜研究背景及動機：先看取捨，再看方法

- 章節：一、研究背景及動機
- 主標題：研究背景及動機：先看取捨，再看方法
- 複習用副標題：即時偵測的速度與準確率取捨
- 主要內容：用Fig.1建立閱讀動機，介紹五章路線。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**圖源：** Wang et al., CVPR 2023，PDF第1頁／印刷第7464頁，Fig.1；圖說不編段。研究動機見Wang et al., CVPR 2023，PDF第1頁／印刷第7464頁，§1第2段；背景圖Fig.1。

## S03｜物件偵測在做什麼？用CNN背景接上架構

- 章節：一、研究背景及動機
- 主標題：物件偵測在做什麼？用CNN背景接上架構
- 複習用副標題：從CNN接到偵測的功能分工
- 主要內容：回想分類與定位、骨幹／頸部／預測頭、一階段與二階段。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**背景依據：** 官方配置C04–C06，見[來源表](REFERENCES.md)；Wang et al., CVPR 2023補充資料，PDF第1頁／無印刷頁碼，§A.1.1第1–3段及Fig.A1–A4。

## S04｜作者的問題：增加訓練幫助，能否不增加部署負擔？

- 章節：一、研究背景及動機
- 主標題：作者的問題：增加訓練幫助，能否不增加部署負擔？
- 複習用副標題：訓練上的幫助與部署成本如何兼顧
- 主要內容：提出重參數化相容性、多頭學習目標與免費技巧的研究問題。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第1頁／印刷第7464頁，§1第2段；背景圖Fig.1。 Wang et al., CVPR 2023，PDF第2頁／印刷第7465頁，§1第3–4段。

## S05｜方法全貌：架構設計與訓練設計分開看

- 章節：二、研究方法與模型架構
- 主標題：方法全貌：架構設計與訓練設計分開看
- 複習用副標題：四項方法與模型變體的地圖
- 主要內容：分架構與訓練設計，定位新方法、沿用技巧及不同變體的適用範圍。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第2頁／印刷第7465頁，§1第3–4段。 Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§4.3第1段。 Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.1第1–2段。 官方C04–C06見[來源表](REFERENCES.md)。

## S06｜E-ELAN：擴展特徵，同時考慮梯度怎麼回傳

- 章節：二、研究方法與模型架構
- 主標題：E-ELAN：擴展特徵，同時考慮梯度怎麼回傳
- 複習用副標題：Expand／Shuffle／Merge與梯度路徑
- 主要內容：用Fig.2比較ELAN與E-ELAN，提醒連線設計與適用配置。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第3頁／印刷第7466頁，§3.1第1–2段及Fig.2。 Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.1第1–2段。 Wang et al., CVPR 2023補充資料，PDF第1頁／無印刷頁碼，§A.1.1第1–3段及Fig.A1–A4。

## S07｜複合縮放：加深會連帶把後面的輸入加寬

- 章節：二、研究方法與模型架構
- 主標題：複合縮放：加深會連帶把後面的輸入加寬
- 複習用副標題：深度與寬度需要配合調整
- 主要內容：用Fig.3與Table 3介紹串接模型的複合縮放及取捨。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第3–4頁／印刷第7466–7467頁，§3.2第1–2段及Fig.3；第1段跨頁。 Wang et al., CVPR 2023，PDF第7頁／印刷第7470頁，§5.4.1第1段及Table 3；base、width only、depth only、compound列，#Param.、FLOPs、Size、AP val、AP val 50、AP val 75欄；640、COCO val2017。

## S08｜規劃式重參數化：能融合，不代表放哪裡都好

- 章節：二、研究方法與模型架構
- 主標題：規劃式重參數化：能融合，不代表放哪裡都好
- 複習用副標題：分支融合與替換位置要分開理解
- 主要內容：用Fig.4介紹RepConv／RepConvN、identity與融合條件。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第4頁／印刷第7467頁，§4.1第1–2段及Fig.4。 Wang et al., CVPR 2023，PDF第7–8頁／印刷第7470–7471頁，§5.4.2第1–3段（第3段跨頁）；Fig.6–7及Table 4–5。Table 4為3-stacked ELAN及Fig.6(a–e)列，Table 5為YOLOR-W6／YOLOR-CSP及其替換列，AP val系列欄；COCO val2017，表內未列輸入尺寸。 官方C01／C04見[來源表](REFERENCES.md)。

## S09｜主頭引導：讓輔助頭先學廣，再由主頭學精

- 章節：二、研究方法與模型架構
- 主標題：主頭引導：讓輔助頭先學廣，再由主頭學精
- 複習用副標題：主頭與輔助頭如何取得學習目標
- 主要內容：用Fig.5比較獨立、主頭引導及由粗到細標籤分配。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第4–5頁／印刷第7467–7468頁，§4.2第1段及Fig.5(a–b)；該段跨頁。 Wang et al., CVPR 2023，PDF第5頁／印刷第7468頁，§4.2第2–5段及Fig.5(c–e)。 Wang et al., CVPR 2023補充資料，PDF第1頁／無印刷頁碼，§A.1.1第4段及Fig.A5。 partial配置另見Wang et al., CVPR 2023，PDF第8頁／印刷第7471頁，§5.4.3第3段及Table 8；base(v7-E6E)、aux、partial aux列，Size、AP val、AP val 50、AP val 75欄；1280、COCO val2017。

## S10｜原論文怎麼驗證？先分清資料與比較層次

- 章節：三、原論文實驗設計與評估方式
- 主標題：原論文怎麼驗證？先分清資料與比較層次
- 複習用副標題：資料切分、完整模型比較與消融
- 主要內容：區分COCO訓練／驗證／測試用途，以及Table 1、2、3～8各回答什麼。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.1第1–2段。 Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.2第1段；Table 1，全部模型列，#Param.、FLOPs、Size與AP系列欄；相同訓練設定、COCO val2017，尺寸依列。 Wang et al., CVPR 2023，PDF第7頁／印刷第7470頁，§5.3第1段；Table 2，全部模型列，#Param.、FLOPs、Size、FPS V100、AP test / AP val、AP test 50、AP test 75欄；no-TRT、無額外物件偵測訓練資料，尺寸依列。 Wang et al., CVPR 2023補充資料，PDF第2頁／無印刷頁碼，§A.1.2第1–2段及§A.1.3第1段、Fig.A6–A7。

## S11｜怎麼讀成績？AP不是分類正確率，FLOPs不是FPS

- 章節：三、原論文實驗設計與評估方式
- 主標題：怎麼讀成績？AP不是分類正確率，FLOPs不是FPS
- 複習用副標題：準確、大小、計算量與實測速度分開讀
- 主要內容：回想IoU、AP50／AP75、COCO AP、物件尺寸指標、參數量、FLOPs、FPS與延遲。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**指標來源：** [COCO官方評估程式固定commit](https://github.com/cocodataset/cocoapi/blob/8c9bcc3cf640524c4c20a9c40e89cb6a2f2fa0e9/PythonAPI/pycocotools/cocoeval.py#L400-L545)。公式與完整說明見名詞文件（完整分析尚未隨本次發布）。

**主文應用：** Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.2第1段；Table 1，全部模型列，#Param.、FLOPs、Size與AP系列欄；相同訓練設定、COCO val2017，尺寸依列。 Wang et al., CVPR 2023，PDF第7頁／印刷第7470頁，§5.3第1段；Table 2，全部模型列，#Param.、FLOPs、Size、FPS V100、AP test / AP val、AP test 50、AP test 75欄；no-TRT、無額外物件偵測訓練資料，尺寸依列。

## S12｜主要結果：不同規模各有速度與準確率取捨

- 章節：四、實驗結果與批判性討論
- 主標題：主要結果：不同規模各有速度與準確率取捨
- 複習用副標題：速度與AP必須對應同一模型與條件
- 主要內容：用Table 2與重繪圖比較模型規模，避免把不同變體的最佳數字拼接。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第7頁／印刷第7470頁，§5.3第1段；Table 2，全部模型列，#Param.、FLOPs、Size、FPS V100、AP test / AP val、AP test 50、AP test 75欄；no-TRT、無額外物件偵測訓練資料，尺寸依列。 繪圖只用FPS V100與AP val；AP test另外列出，不混為一條軸。

## S13｜消融結果：有改善，但不是每個細節都全面勝出

- 章節：四、實驗結果與批判性討論
- 主標題：消融結果：有改善，但不是每個細節都全面勝出
- 複習用副標題：改善發生在哪個指標、哪個基線
- 主要內容：以Table 6、8為主，討論標籤分配與輔助頭消融，並連到重參數化證據。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第8頁／印刷第7471頁，§5.4.3第1段及Table 6；base(v7-E6)、independent、lead guided、coarse-to-fine lead guided列，Size、AP val、AP val 50、AP val 75欄；1280、COCO val2017。 Wang et al., CVPR 2023，PDF第8頁／印刷第7471頁，§5.4.3第3段及Table 8；base(v7-E6E)、aux、partial aux列，Size、AP val、AP val 50、AP val 75欄；1280、COCO val2017。 重參數化見Wang et al., CVPR 2023，PDF第7–8頁／印刷第7470–7471頁，§5.4.2第1–3段（第3段跨頁）；Fig.6–7及Table 4–5。Table 4為3-stacked ELAN及Fig.6(a–e)列，Table 5為YOLOR-W6／YOLOR-CSP及其替換列，AP val系列欄；COCO val2017，表內未列輸入尺寸。

## S14｜批判性判讀：比較條件與分母會改變結論

- 章節：四、實驗結果與批判性討論
- 主標題：批判性判讀：比較條件與分母會改變結論
- 複習用副標題：公平性、統計變異與泛化界線
- 主要內容：檢查速度來源、百分比分母、seed變異、硬體與計時條件。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.2第1段；Table 1，全部模型列，#Param.、FLOPs、Size與AP系列欄；相同訓練設定、COCO val2017，尺寸依列。 Wang et al., CVPR 2023，PDF第7頁／印刷第7470頁，§5.3第1段；Table 2，全部模型列，#Param.、FLOPs、Size、FPS V100、AP test / AP val、AP test 50、AP test 75欄；no-TRT、無額外物件偵測訓練資料，尺寸依列。 Wang et al., CVPR 2023補充資料，PDF第3頁／無印刷頁碼，Table A3；YOLOv7家族及比較模型列，FPS V100／FPS A100、Size、AP test / AP val等欄；batch=1、no-TRT、無額外物件偵測訓練資料，硬體分區、尺寸依列。 分母推算見實驗分析（完整分析尚未隨本次發布）；統計限制依Tables 3–8呈現方式判讀，不宣稱作者另有未公布結果。

## S15｜結論：重要的是方法如何配合，而非技巧越多越好

- 章節：五、結論、限制與展望
- 主標題：結論：重要的是方法如何配合，而非技巧越多越好
- 複習用副標題：收束貢獻，保留值得追問的問題
- 主要內容：整合架構、訓練與部署的關係，回顧證據限制與後續驗證方向。


原稿來源定位（沿用，未於本次重新稽核PDF）：

**來源：** Wang et al., CVPR 2023，PDF第2頁／印刷第7465頁，§1第3–4段。 Wang et al., CVPR 2023，PDF第3頁／印刷第7466頁，§3.1第1–2段及Fig.2。 Wang et al., CVPR 2023，PDF第3–4頁／印刷第7466–7467頁，§3.2第1–2段及Fig.3；第1段跨頁。 Wang et al., CVPR 2023，PDF第4頁／印刷第7467頁，§4.1第1–2段及Fig.4。 Wang et al., CVPR 2023，PDF第5頁／印刷第7468頁，§4.2第2–5段及Fig.5(c–e)。

## B01｜P5／P6及E-ELAN等效架構

- 章節：備用：架構與變體
- 主標題：P5／P6及E-ELAN等效架構
- 複習用副標題：用完整圖回答模型家族差異
- 主要內容：備查P5／P6配置、E-ELAN等效架構與連線；避免用一張縮約圖代表全家族。


原稿來源定位（沿用，未於本次重新稽核PDF）：

來源：Wang et al., CVPR 2023補充資料，PDF第1頁／無印刷頁碼，§A.1.1第1–3段及Fig.A1–A4。

## B02｜重參數化消融：位置重要，但差異可能很小

- 章節：備用：重參數化證據
- 主標題：重參數化消融：位置重要，但差異可能很小
- 複習用副標題：對照替換位置與同基線消融
- 主要內容：備查Fig.6～7與Table 4～5，說明位置差異與小幅改善的判讀。


原稿來源定位（沿用，未於本次重新稽核PDF）：

來源：Wang et al., CVPR 2023，PDF第7–8頁／印刷第7470–7471頁，§5.4.2第1–3段（第3段跨頁）；Fig.6–7及Table 4–5。Table 4為3-stacked ELAN及Fig.6(a–e)列，Table 5為YOLOR-W6／YOLOR-CSP及其替換列，AP val系列欄；COCO val2017，表內未列輸入尺寸。

## B03｜粗目標限制與局部輔助頭

- 章節：備用：標籤分配細節
- 主標題：粗目標限制與局部輔助頭
- 複習用副標題：粗候選的限制與partial aux接點
- 主要內容：補充粗細候選、解碼品質限制、局部輔助頭接點與Table 7～8。


原稿來源定位（沿用，未於本次重新稽核PDF）：

來源：Wang et al., CVPR 2023補充資料，PDF第1頁／無印刷頁碼，§A.1.1第4段及Fig.A5。 Wang et al., CVPR 2023補充資料，PDF第1頁／無印刷頁碼，§A.1.1第1–3段及Fig.A1–A4。 Wang et al., CVPR 2023，PDF第8頁／印刷第7471頁，§5.4.3第2段及Table 7；base(v7-E6)、aux without constraint、aux with constraint列，Size、AP val、AP val 50、AP val 75欄；1280、COCO val2017。 Wang et al., CVPR 2023，PDF第8頁／印刷第7471頁，§5.4.3第3段及Table 8；base(v7-E6E)、aux、partial aux列，Size、AP val、AP val 50、AP val 75欄；1280、COCO val2017。

## B04｜融合公式與沿用技巧

- 章節：備用：公式與既有技巧
- 主標題：融合公式與沿用技巧
- 複習用副標題：BN融合、支路合併與方法來源
- 主要內容：補充融合條件與公式，區分BN融合、YOLOR隱式知識、EMA等沿用技巧。


原稿來源定位（沿用，未於本次重新稽核PDF）：

來源：Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§4.3第1段。 Wang et al., CVPR 2023補充資料，PDF第2頁／無印刷頁碼，§A.1.2第1–2段及§A.1.3第1段、Fig.A6–A7。 官方C01見[來源表](REFERENCES.md)。

## B05｜原表與來源查核

- 章節：備用：原表查核
- 主標題：原表與來源查核
- 複習用副標題：回到原始列、欄與評估條件
- 主要內容：備查Table 1～3及來源文件，避免混用模型、尺寸、val與test。


原稿來源定位（沿用，未於本次重新稽核PDF）：

來源：Wang et al., CVPR 2023，PDF第6頁／印刷第7469頁，§5.2第1段；Table 1，全部模型列，#Param.、FLOPs、Size與AP系列欄；相同訓練設定、COCO val2017，尺寸依列。 Wang et al., CVPR 2023，PDF第7頁／印刷第7470頁，§5.3第1段；Table 2，全部模型列，#Param.、FLOPs、Size、FPS V100、AP test / AP val、AP test 50、AP test 75欄；no-TRT、無額外物件偵測訓練資料，尺寸依列。 Wang et al., CVPR 2023，PDF第7頁／印刷第7470頁，§5.4.1第1段及Table 3；base、width only、depth only、compound列，#Param.、FLOPs、Size、AP val、AP val 50、AP val 75欄；640、COCO val2017。
