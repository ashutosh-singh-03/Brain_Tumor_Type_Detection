# Brain Tumor Type Detection (MRI Classification)

Simple Flask app that classifies brain MRI images into: glioma, meningioma, pituitary, or no tumor.

Requirements
- Python 3.8+
- See `requirements.txt` for needed packages

Dataset
- Add dataset link here: <https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset>

- Kaggle notebook: <https://www.kaggle.com/code/ashutoshsingh03/brain-tumor?scriptVersionId=273110780>

Quick start
1. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   pip install -r .\requirements.txt
   ```

3. Place the trained model file at `model/MRI_Model_VGG16.h5` (not included in this repo).

4. Run the app:

   ```powershell
   python main.py
   ```

5. Open your browser at http://127.0.0.1:5000 and upload an MRI image to classify.

Notes
- The repository does not include large model files. Add your `.h5` model to `model/` or store it externally.
- `uploads/` and `model/*.h5` are excluded in `.gitignore` to keep the repo small. If you need the model in the remote, use Git LFS (`git lfs track "model/*.h5"`).
