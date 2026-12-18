# E-Commerce Shipping Delivery Delay Prediction

A beginner-friendly machine-learning project that uses a Random Forest classifier to estimate whether an e-commerce shipment is likely to be delayed. The project includes a Jupyter Notebook, evaluation metrics, a confusion matrix, and an interactive prediction widget.

## Project files

```text
Delivery-Delay-Prediction/
├── pbl-ml.ipynb       # Complete notebook: loading, cleaning, model, evaluation and simulator
├── requirements.txt   # Python dependencies
├── README.md          # Project instructions
└── .gitignore         # Excludes local environments, credentials and downloaded data
```

## Dataset

* **Name:** E-Commerce Shipping Data / Customer Analytics
* **Source:** [Kaggle – Prachi13, Customer Analytics](https://www.kaggle.com/datasets/prachi13/customer-analytics)
* **KaggleHub handle:** `prachi13/customer-analytics`
* **Target column:** `Reached.on.Time\_Y.N`

The source dataset uses this target convention:

|Target value|Meaning|
|-|-|
|`0`|Reached on time|
|`1`|Did not reach on time (delayed)|

The notebook preserves this convention. It does not reverse the target labels. The dataset is downloaded at runtime and is not included in this repository; check the dataset's current Kaggle terms/licence before using or redistributing its data.

## Features

The model uses the available shipment/order features, including warehouse block, shipment mode, customer-care calls, customer rating, product cost, prior purchases, product importance, gender, discount offered, and product weight. The `ID` field is removed before model training.

## Machine-learning workflow

1. Load the Kaggle CSV or a local CSV file.
2. Remove duplicate rows and rows with missing/invalid target labels.
3. Preserve the source target meaning: `0 = On Time`, `1 = Delayed`.
4. Split the data into training and test sets using an 80:20 stratified split.
5. Impute missing numeric and categorical feature values and one-hot encode categorical fields.
6. Train a Random Forest classifier with 200 trees, maximum depth 12, balanced class weights, and a fixed random seed.
7. Evaluate the held-out test set using accuracy, precision, recall, F1-score, ROC-AUC, PR-AUC (average precision), and a confusion matrix.
8. Use the interactive widgets to estimate the delay probability for an example shipment.

## Requirements

* Python 3.9 or later
* Jupyter Notebook/JupyterLab, or Google Colab
* Internet access to download the Kaggle dataset (unless you supply a local CSV)

Install the packages:

```bash
python -m pip install -r requirements.txt
```

## Run locally

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. (Recommended) Create a virtual environment:

```bash
   python -m venv .venv
   ```

4. Activate it:

   **Windows:**

```bash
   .venv\\Scripts\\activate
   ```

   **macOS/Linux:**

```bash
   source .venv/bin/activate
   ```

5. Install dependencies:

```bash
   python -m pip install -r requirements.txt
   ```

6. Start Jupyter:

```bash
   jupyter notebook
   ```

7. Open `pbl-ml.ipynb` and select **Run → Run All Cells**.

## Dataset access and troubleshooting

The notebook first tries to download `prachi13/customer-analytics` using KaggleHub. Public Kaggle datasets can usually be downloaded without credentials, but Kaggle may require sign-in, consent, or authentication in some environments.

If KaggleHub reports an authentication/permission error:

1. Sign in to [Kaggle](https://www.kaggle.com/).
2. Check the dataset page and accept any applicable dataset terms/consent prompts.
3. Follow the [KaggleHub authentication instructions](https://github.com/Kaggle/kagglehub#authenticate). You can authenticate interactively with `kagglehub.login()` in a notebook, or configure a Kaggle API token using Kaggle's documented method.
4. Never paste your Kaggle token into this notebook or commit it to GitHub.

**Manual CSV option:** Download the dataset from Kaggle, extract it, and set `LOCAL\_DATASET\_PATH = "Train.csv"` (or the actual path to the CSV containing `Reached.on.Time\_Y.N`) in the configuration cell near the top of the notebook. The loader checks that the target column exists.

## Synthetic demonstration data (optional)

A synthetic-data generator is included only for testing the notebook when Kaggle is unavailable. It is disabled by default. To use it intentionally, set `USE\_SYNTHETIC\_FALLBACK = True` in the configuration cell. The generated target follows the same convention (`1 = Delayed`, `0 = On time`). The notebook labels synthetic runs clearly. **Do not present metrics from synthetic data as real-world model performance.**

## Understanding the prediction widget

The widget lets a user enter the available order/shipment features and choose a delay-alert cutoff. The model returns the estimated probability of class `1` (Delayed). If the probability is at least the selected cutoff, the widget displays a high-delay-risk warning. Changing the cutoff changes the warning threshold; it does not retrain the model.

## Limitations

* Model performance depends on the dataset's quality and representativeness.
* Some available inputs (for example, customer-care calls or customer ratings) may be recorded after an order has already been placed. This can limit how early the model can provide a useful warning.
* A model score or probability is an estimate, not a guarantee that a shipment will be late or on time.
* The notebook reports the metrics from the current run. Results should be evaluated on suitable unseen data before any real operational use.

## Credits and academic submission

Project Title: Delivery Delay Prediction Using Machine Learning



Prepared By: Sayan Banerjee

Course: BCA (H) (MAWT)



Department: Computational science



Institution: Brainware University



Dataset Source: E-Commerce Shipping Data – Kaggle



Technologies Used: Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, and IPyWidgets.



This project focuses on predicting e-commerce delivery delays using machine learning techniques. It includes data preprocessing, model training, evaluation, and an interactive delivery delay prediction system.

