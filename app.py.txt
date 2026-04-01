import streamlit as st
import cv2
import numpy as np
from PIL import Image

# 設定網頁標題
st.title("🍎 蘋果生鏽（褐變）程度檢測器")
st.write("請上傳一張切開的蘋果照片，程式將自動分析其氧化變色的程度！")

# 建立檔案上傳器
uploaded_file = st.file_uploader("選擇一張蘋果照片...", type=["jpg", "png", "jpeg"])

if uploaded_file is not None:
    # 讀取並顯示上傳的圖片
    image = Image.open(uploaded_file)
    st.image(image, caption="📸 你上傳的蘋果照片", use_column_width=True)

    # 將 PIL 圖片轉換為 OpenCV 格式 (NumPy 陣列)
    img_array = np.array(image)
    
    # 確保圖片有三個通道 (RGB)
    if len(img_array.shape) == 3 and img_array.shape[2] == 3:
        # 將 RGB 轉換為 HSV 色彩空間，這樣更容易辨識特定顏色
        hsv_img = cv2.cvtColor(img_array, cv2.COLOR_RGB2HSV)

        # 設定「褐色/氧化區域」的 HSV 範圍 (這些數值可以根據實際光線微調)
        lower_brown = np.array([10, 50, 20])
        upper_brown = np.array([30, 255, 200])

        # 根據設定的顏色範圍建立遮罩 (Mask)
        mask = cv2.inRange(hsv_img, lower_brown, upper_brown)

        # 計算褐變區域的像素數量
        brown_pixels = cv2.countNonZero(mask)
        
        # 計算圖片總像素
        total_pixels = img_array.shape[0] * img_array.shape[1]
        
        # 計算百分比
        browning_ratio = (brown_pixels / total_pixels) * 100

        # 顯示結果
        st.markdown("---")
        st.write("### 🔍 分析結果")
        st.write(f"這顆蘋果表面的褐變（生鏽）程度約為： **{browning_ratio:.2f}%**")
        
        # 根據程度給予簡單的評語
        if browning_ratio < 5:
            st.success("✨ 這顆蘋果看起來還很新鮮！")
        elif browning_ratio < 20:
            st.warning("⚠️ 蘋果已經開始氧化囉！")
        else:
            st.error("🤎 這顆蘋果已經嚴重氧化生鏽了！")
    else:
        st.error("請上傳正常的彩色圖片喔！")