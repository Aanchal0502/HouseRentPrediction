# House Rent Prediction Portal

## Project files

- `app.py`: Streamlit portal and prediction code.
- `house_rent_model.joblib`: trained model pipeline exported from the notebook.
- `House_Rent_Dataset.csv`: optional reference dataset used to populate City and Area Locality dropdowns.
- `requirements.txt`: Python dependencies.

## Step 1 — Export the model from your notebook

Run the training cells through the model comparison cell, then run:

```python
import joblib

best_pipeline = results["Gradient Boosting"]
joblib.dump(best_pipeline, "house_rent_model.joblib")
```

Copy the resulting `house_rent_model.joblib` into this project folder, beside `app.py`.

Important: this model artifact contains the fitted preprocessing and Gradient Boosting pipeline, but the notebook's `engineer_features()` function is outside the pipeline. The app repeats that exact feature engineering before calling `model.predict()`.

## Step 2 — Add the dataset (recommended)

Copy `House_Rent_Dataset.csv` into this folder. It is used only to populate the City and Area Locality dropdowns. The model prediction itself uses the saved model file.

If the CSV is absent, the app uses the known city/category choices and lets the user type an area locality.

## Step 3 — Install dependencies

Open Anaconda Prompt or terminal in this folder:

```bash
python -m venv .venv
```

Windows:
```bash
.venv\Scripts\activate
```

Install:
```bash
pip install -r requirements.txt
```

Use a scikit-learn version compatible with the version used to train the model. If loading the joblib file raises a version warning/error, install the same scikit-learn version shown in the notebook environment (`import sklearn; print(sklearn.__version__)`) and retrain/export if necessary.

## Step 4 — Run the portal

```bash
streamlit run app.py
```

Streamlit will print a local URL, usually `http://localhost:8501`. Open it in your browser.

## Important note

The prediction is an estimate, not a guaranteed market quote. The training dataset has 4,746 rows and was collected for a particular market/time period. The model may be less reliable for unseen localities, unusual property types, or changed market conditions.
