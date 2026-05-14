# AIoT 手勢辨識專案 (剪刀、石頭、布)

本目錄 (`dic8`) 包含了用於手勢辨識 (Rock-Paper-Scissors, RPS) 的測試程式與工具。本專案旨在利用機器學習模型（SVM、MobileNetV2、EfficientNetB0）辨識攝影機捕捉到的手勢。

## 目錄檔案說明

- **`carema.py`**: 基礎攝影機測試程式。用於確認攝影機連接是否正常以及畫面顯示。
- **`test.py`**: 模型測試程式。用於評估已訓練模型的準確率，並生成分類報告。
- **`camera.png`**: 攝影機辨識結果範例圖。
- **`test.png`**: 模型測試結果 (Accuracy/Classification Report) 範例圖。

## 環境安裝

在執行程式前，請確保已安裝以下 Python 套件：

```bash
pip install opencv-python numpy scikit-learn joblib tensorflow
```

## 使用說明

### 1. 攝影機測試 (`carema.py`)
執行此程式可開啟攝影機視窗，確認鏡頭運作正常。
```bash
python carema.py
```
- 按下 **`q`** 鍵可關閉視窗。

### 2. 模型效能測試 (`test.py`)
此程式會讀取測試資料集並評估模型表現。執行時需指定模型類型：

```bash
# 測試 SVM 模型
python test.py --model svm

# 測試 MobileNet 模型
python test.py --model mobilenet

# 測試 EfficientNet 模型
python test.py --model efficientnet
```

> [!IMPORTANT]
> **執行前注意：**
> 1. 請確保目錄下存有對應的模型檔案 (`rps_svm_model.pkl`, `rps_mobilenet_model.h5`, `rps_efficientnet_model.h5`)。
> 2. `test.py` 預設會尋找上一層目錄的資料集：`../dataset/test`。請確認資料集路徑正確。

## 執行結果範例

### 攝影機即時辨識
![Camera Result](camera.png)

### 模型測試報告
![Test Result](test.png)

---
*本專案為 AIoT 課程 DIC8 實作內容。*
