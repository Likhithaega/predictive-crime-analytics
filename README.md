# Predictive Crime Analytics

A random-forest model predicts the most likely crime category from location, district, and time. The notebook trains and evaluates the model. The Flask page collects the same inputs and shows the prediction.

## Run the web app

`model.pkl` has to sit next to `app1.py`. It is not in GitHub because the file is too large. Use the copy already on this computer, or train again from `Crime_prediction_.ipynb`.

```bash
pip install flask pandas numpy scikit-learn nltk plotly joblib sqlalchemy
python app1.py
```

Open http://127.0.0.1:5000 and use Prediction. The form fields are offense code, longitude, latitude, district, precinct, year, month, and day.

## Notebook

Open `Crime_prediction_.ipynb` for the training and evaluation workflow. The large source CSVs are kept locally and are not in the repository.
