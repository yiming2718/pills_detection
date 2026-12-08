# 藥物辨識系統 Pills Detection

用 Webcam 拍攝藥品，畫面上會即時框出藥品，並顯示中文藥名、適應症、用量和常見副作用。

模型使用 [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) 訓練，介面用 Tkinter 製作，影像處理使用 OpenCV。

> ⚠️ **這是學習用的專題，辨識結果和藥品說明僅供參考，不能當作醫療建議。** 用藥前請以藥袋標示為準，有疑問請詢問醫師或藥師。

---

## 目錄

- [功能](#功能)
- [可辨識的藥品](#可辨識的藥品)
- [環境需求](#環境需求)
- [安裝](#安裝)
- [使用方式](#使用方式)
- [訓練模型](#訓練模型)
- [專案結構](#專案結構)
- [注意事項](#注意事項)
- [已知問題](#已知問題)
- [改進計畫](#改進計畫)

---

## 功能

- 開啟電腦攝影機，即時辨識畫面中的藥品
- 每種藥品用不同顏色的框標示，框上方顯示英文名稱
- 視窗上方顯示中文藥名，下方顯示藥品說明（適應症、用量、副作用）
- 可以隨時開關攝影機

## 可辨識的藥品

目前模型可辨識 8 種藥品：

| 編號 | 英文名稱 | 中文名稱 |
|:---:|---|---|
| 0 | Rivopam | 可那平錠 |
| 1 | nexium | 耐適恩錠 |
| 2 | Tonec | 痛停錠 |
| 3 | BOGEN-50 S.C. TABLETS | 培元糖衣錠 |
| 4 | E-WEGEN | 明大育胃源錠 |
| 5 | vitamincold | 長安維他命感冒膠囊 |
| 6 | tonpicon_capsules_S.D. | 世達通鼻康膠囊 |
| 7 | panadol | 普拿疼 |

編號順序要和 `med_gui/classes.txt`、資料集的 `data.yaml` 一致，改動時三個地方要一起改。

## 環境需求

| 項目 | 版本 / 說明 |
|---|---|
| 作業系統 | Windows 10 / 11（macOS、Linux 應該也能跑，但沒有實際測過） |
| Python | 3.9 以上 |
| 攝影機 | 筆電內建鏡頭或 USB 攝影機 |
| 顯示卡 | 只跑辨識不需要；重新訓練建議用 NVIDIA 顯示卡或是使用Google Colab |

## 安裝

**1. 下載專案**

```bash
git clone <repo 網址>
cd pills_detection
```

**2. 建立虛擬環境（建議）**

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

**3. 安裝套件**

```bash
pip install -r requirements.txt
```

如果要用顯示卡訓練，請先到 [PyTorch 官網](https://pytorch.org/get-started/locally/) 依照自己的 CUDA 版本裝好 `torch`，再執行上面這行。

**4. 放入模型權重**

權重檔（`.pt`）太大，沒有放進 repo，需要另外下載，放到這個位置：

```
med_gui/runs/train/exp/weights/best.pt
```

## 使用方式

程式是用相對路徑讀取模型和類別檔，所以**要先進到 `med_gui` 資料夾再執行**：

```bash
cd med_gui
python ../pills_detection_app.py
```

執行後會開啟視窗和攝影機。把藥品放到鏡頭前，辨識到時畫面會框出藥品，上方顯示藥名，下方顯示說明。

幾個可以調整的地方（都在 `pills_detection_app.py` 裡）：

| 設定 | 位置 | 說明 |
|---|---|---|
| 攝影機編號 | `self.video_source = 0` | 有多台攝影機時改成 1、2… |
| 信心門檻 | `confidence_threshold=0.5` | 調高可減少誤判，調低可增加辨識到的數量 |
| 視窗大小 | `root.geometry("428x900")` | 依螢幕調整 |

## 訓練模型

目前的模型是在 `med_gui/yolo_app.ipynb` 裡，用 YOLOv8 和 `Pills_Detection_0.6` 資料集訓練出來的。

**資料集**

`Pills_Detection_0.6/` 是從 Roboflow 匯出的 YOLO 格式資料集，同樣因為檔案太大沒有放進 repo，需要另外下載放到專案根目錄。

| 分割 | 圖片數 |
|---|---:|
| train | 609 |
| valid | 261 |

**用指令訓練**

```bash
yolo detect train data=Pills_Detection_0.6/data.yaml model=yolov8n.pt epochs=100 imgsz=640
```

訓練完成後，最好的權重會存在 `runs/detect/train*/weights/best.pt`，把它複製到 `med_gui/runs/train/exp/weights/best.pt` 就能給程式使用。

> 注意：`data.yaml` 裡有寫 `test: ../test/images`，但目前資料集沒有 test 資料夾，跑 `val` 時不要指定 `split=test`。

## 專案結構

```
pills_detection/
├── pills_detection_app.py      # 主程式：攝影機畫面 + YOLO 辨識 + Tkinter 介面
├── requirements.txt
├── README.md
├── med_gui/
│   ├── yolo_app.ipynb          # 開發和訓練用的 notebook
│   ├── classes.txt             # 類別名稱，順序要和模型一致
│   ├── user.py                 # 介面主題配色（目前主程式沒有用到）
│   ├── custom.yaml             # 早期測試用的設定檔，和本專案的資料無關
│   └── runs/train/exp/weights/
│       └── best.pt             # 訓練好的模型（需另外下載）
├── Pills_Detection_0.6/        # Roboflow 資料集（需另外下載）
├── images/                     # 自己拍的藥品照片
├── labels/                     # 上面照片對應的標註
└── .raw/                       # 原始圖片，含尚未加入訓練的藥品
```

`Pills_Detection_0.6/`、`images/`、`labels/`、`.raw/`、`runs/` 和所有 `.pt` 檔都已經寫在 `.gitignore`，不會被推上 GitHub。

## 注意事項

- **辨識結果不能當作醫療建議。** 模型只學過 8 種藥品，遇到沒看過的藥，可能會被誤認成其中一種。
- 藥品說明是手動整理的，內容可能不完整或已經更新，請以藥品仿單和藥袋為準。
- 光線太暗、反光或藥品被擋住時，辨識效果會明顯變差。
- 權重檔和資料集需要另外下載，clone 下來之後不能直接執行。
- 資料集裡的藥品照片僅供學習使用，請勿用於商業用途。

## 已知問題

- `pills_detection_app.py` 裡串了三個版本的程式（用 `#####` 分隔），關掉第一個視窗後會再開第二個、第三個。
- 同一個框會畫兩次，第二次畫在 RGB 影像上，所以紅色和藍色會互換。
- 類別名稱分散在 `classes.txt`、`data.yaml` 和程式裡的字典，`tonpicon` 的寫法三個地方都不一樣，容易對不上。
- 必須在 `med_gui` 資料夾裡執行，從其他地方執行會找不到模型。

## 改進計畫

已經整理好修正版的程式和重新訓練的步驟，還沒套用到這個專案：

- [ ] 主程式只保留一個版本，修正框畫兩次、顏色互換的問題
- [ ] 把藥名和說明移到 `drug_info.json`，類別名稱只從模型讀取，不再手動對照
- [ ] 改用以程式所在位置為準的路徑，從哪裡執行都能找到模型
- [ ] 新增 `split_dataset.py`，重新切出 train / valid / test，並避免同一顆藥的照片同時出現在訓練和驗證資料
- [ ] 新增 `train.py`，改用 YOLO26s 重新訓練，加入適合藥品的資料增強（例如任意角度旋轉、不改變顏色）
- [ ] 把 `.raw/` 裡的其他藥品加入訓練，增加可辨識的種類
