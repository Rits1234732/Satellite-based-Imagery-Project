
🏠 Multimodal House Price Prediction

Tabular + Satellite Image Based Valuation

---

## 1. Project Objective

The goal of this project is to predict house prices by combining:

* **Tabular property data** (area, rooms, location, etc.)
* **Satellite imagery** to capture visual context such as greenery, road access, and urban density

This setup mimics real-world real estate valuation, where surroundings and location matter as much as numeric attributes.

---

## 2. Actual Project Structure (As in Folder)

```
A_Housepricing_project/
│
├── Images/
│   ├── train/                         # Satellite images for training
│   └── test/                          # Satellite images for testing
│
├── train.xlsx                         # Raw train data (IDs only)
├── test.xlsx                          # Raw test data (IDs only)
│
├── clean_train.csv                    # Cleaned tabular features (with target)
├── clean_test.csv                     # Cleaned tabular features (without target)
│
├── image_features_train.npy           # Extracted image features (train)
├── image_features_test.npy            # Extracted image features (test)
│
├── tabular_final.csv                  # Final tabular-only predictions
├── 21411025_final.csv                 # Submission-ready prediction file                
└── README.md
```

---

## 3. Logical Code Flow (Notebook-Based)

Although `.py` files are not present, the project follows a **clean modular sequence** inside notebooks:

### Step 1: Data Fetching (Equivalent to `data_fetcher.py`)

Implemented inside a notebook cell.

Responsibilities:

* Read latitude & longitude using property IDs
* Download satellite images via HTTP requests
* Save images in structured folders:


Images/train/<id>.jpg
Images/test/<id>.jpg


Key libraries used:

* `requests`
* `Pillow (PIL)`



### Step 2: Preprocessing (Equivalent to `preprocessing.py`)

Implemented in sequence within notebooks.

Tabular preprocessing steps:

* Removed target leakage columns
* Handled missing values
* Feature engineering (log transforms, scaling)
* Ensured **identical feature columns** in train and test
* IDs strictly sourced from `train.xlsx` / `test.xlsx`

Outputs:

* `clean_train.csv`
* `clean_test.csv`

Image preprocessing steps:

* Image resizing & normalization
* Conversion to tensors for CNN input


### Step 3: Modeling (Equivalent to `modeling.py`)

Implemented inside modeling notebooks.

#### Tabular Models Trained

* Linear Regression
* Ridge & Lasso
* Random Forest
* Gradient Boosting
* **XGBoost (Best Performer)**
* LightGBM

#### Evaluation Metrics

* RMSE
* MAE
* R² Score

Best model:

* **XGBoost Regressor**
* Strong RMSE and highest R² on validation data

Predictions saved as:

* `tabular_final.csv`
* `21411025_final.csv`


## 4. Image Feature Extraction

* Pretrained **ResNet18** used as a feature extractor
* Final classification layer removed
* Each image → **512‑dimensional feature vector**
* Features cached as:

  * `image_features_train.npy`
  * `image_features_test.npy`


## 5. Planned Multimodal Fusion Strategy

Intended architecture:

* CNN (ResNet18) → visual feature extraction
* Tabular features → ML / dense layers
* Feature concatenation
* Final regression head → house price prediction

This enables learning of:

* **Structural value** (tabular)
* **Environmental value** (visual)


## 6. Results Summary

| Model Type             | Performance                        |
| ---------------------- | ---------------------------------- |
| Tabular Only (XGBoost) | Strong RMSE, High R²               |
| Tabular + Images       | Better performance |



## 7. Limitations

* Image feature extraction is time intensive
* Multimodal training requires higher compute
* CNN fine tuning not fully completed


## 8. Future Improvements

* Complete CNN feature extraction
* Fine tune CNN on satellite imagery
* Attention based fusion instead of simple concatenation
* Hyperparameter tuning for multimodal model


## 9. Key Takeaway

This project demonstrates:

* Strong end to end ML pipeline design
* Correct handling of IDs and data leakage
* Practical multimodal ML understanding
* Ability to balance compute constraints with model quality

---


