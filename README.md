
# Customer Churn Prediction

A Streamlit web app that predicts whether a bank customer is likely to churn (leave the bank), using an Artificial Neural Network (ANN) trained with TensorFlow/Keras.

Enter a customer's details — geography, gender, age, balance, credit score, and more — and the app returns a churn probability along with a clear prediction.

## Features

- 🧠 ANN model built with TensorFlow/Keras for churn prediction
- 🎚️ Interactive sliders and inputs for all customer features (age, tenure, balance, credit score, etc.)
- 🌍 One-hot encoding for geography, label encoding for gender
- 📏 Feature scaling with `StandardScaler` for consistent model input
- 📊 Real-time churn probability output
- ✅ Simple, clean single-page interface

## Tech Stack

- Python
- Streamlit
- TensorFlow / Keras
- scikit-learn (StandardScaler, LabelEncoder, OneHotEncoder)
- pandas / numpy
- pickle

## Project Structure
## Project Structure

project/
│── app.py
│── model.h5 # Trained ANN model
│── label_encoder_gender.pkl # Fitted LabelEncoder for gender
│── one_hot_encodeing_geo.pkl # Fitted OneHotEncoder for geography
│── scales.pkl # Fitted StandardScaler
└── README.md

## Installation

**Clone the repository**
```bash
git clone https://github.com/SAADO1/your-repo-name.git
```

**Move into the project directory**
```bash
cd your-repo-name
```

**Create a virtual environment**
```bash
python -m venv venv
```

**Activate it**

Windows
```bash
venv\Scripts\activate
```

Linux/Mac
```bash
source venv/bin/activate
```

**Install dependencies**
```bash
pip install streamlit tensorflow scikit-learn pandas numpy
```

## Run the Application

```bash
streamlit run app.py
```

Make sure `model.h5`, `label_encoder_gender.pkl`, `one_hot_encodeing_geo.pkl`, and `scales.pkl` are in the same directory as `app.py` — the app loads these at startup.

## How It Works

1. User enters customer details through the sidebar/form (geography, gender, age, balance, credit score, tenure, number of products, credit card status, active membership status, estimated salary)
2. Gender is label-encoded and geography is one-hot encoded using the pre-fitted encoders
3. All features are combined into a single input row and scaled using the pre-fitted `StandardScaler`
4. The scaled input is passed to the trained ANN model
5. The model outputs a churn probability between 0 and 1
6. If probability > 0.5, the customer is flagged as likely to churn; otherwise, not likely to churn

## Input Features

| Feature | Type | Range/Options |
|---|---|---|
| Geography | Categorical | From training data categories |
| Gender | Categorical | From training data classes |
| Age | Numeric | 18–92 |
| Balance | Numeric | Free input |
| Credit Score | Numeric | Free input |
| Estimated Salary | Numeric | Free input |
| Tenure | Numeric | 0–10 |
| Number of Products | Numeric | 1–4 |
| Has Credit Card | Binary | 0 or 1 |
| Is Active Member | Binary | 0 or 1 |

## Future Improvements

- Model performance metrics (accuracy, F1, ROC-AUC) displayed in-app
- Batch prediction via CSV upload
- Feature importance / SHAP explainability
- Model retraining pipeline
- Deployment to Streamlit Cloud / Render

## License

This project is open source and available under the MIT License.
