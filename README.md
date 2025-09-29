# 🖼️ Image Processing with TIFF (Resize, Clean, Enhance)

This repository provides tools for **image preprocessing** — resizing, cleaning/denoising, and enhancing — using **Python, OpenCV, and Pillow**.

It includes a ready-to-use **Jupyter Notebook** that works both locally and on **Google Colab**.

---

## 📂 Repository Structure

* `notebooks/` → Main Jupyter notebook (`image_processing_tiff.ipynb`)
* `src/` → Helper scripts (future expansion)
* `data/` → Place input/output images here
* `requirements.txt` → Dependencies

---

## 🚀 Use in Google Colab

Click the badge below to open the notebook directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sufian202262/image_processing_repo_colab/blob/main/notebooks/image_processing_tiff.ipynb)

### Steps in Colab

1. Open the notebook using the badge above.
2. Upload your images when prompted (they go into `input_images/`).
3. Run all cells.
4. Processed results will appear in `output_images/` and can be downloaded.

---

## 🛠️ Features in the Notebook

### **1. Resize Image**

```python
resized = resize_image(img, width=600, height=400)
```

### **2. Clean / Denoise**

```python
denoised = clean_image_cv2("input_images/sample.jpg")
```

### **3. Enhance**

```python
enhanced = enhance_image(img, brightness=1.2, contrast=1.3, sharpness=1.5)
```

### **4. Batch Processing**

```python
process_folder("input_images", "output_images", width=600, height=400)
```

---

## 📌 Local Setup (Optional)

1. Clone the repo:

```bash
git clone https://github.com/sufian202262/image_processing.git
cd image_processing
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook notebooks/image_processing_tiff.ipynb
```

---

## ✅ Requirements

* Python 3.8+
* NumPy
* Pillow
* OpenCV
* Matplotlib
* Jupyter

---

## 📄 License

MIT License
