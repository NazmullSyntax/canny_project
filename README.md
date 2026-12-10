# Canny Edge Detection — Manual Implementation

University practical assignment — implements all 5 Canny steps **manually** using NumPy.

## Files
- `Canny_Edge_Detection_Manual.ipynb` — main notebook
- `test_image.jpg` — input image (place any image here)
- `requirements.txt` — dependencies

## How to run in VS Code
1. `pip install -r requirements.txt`
2. Open the notebook in VS Code.
3. Click **Select Kernel** (top-right) and choose your Python interpreter.
4. Click **Run All**.
5. Ensure `test_image.jpg` is in the same folder as the notebook.

## How to run in Google Colab
1. Upload the notebook to Colab.
2. Upload `test_image.jpg` via the left **Files** panel.
3. Run all cells.

## No built-in Canny
This notebook does **not** use `cv2.Canny`, `cv2.GaussianBlur`, `cv2.Sobel`, `scipy.ndimage`, or `skimage.feature.canny`.