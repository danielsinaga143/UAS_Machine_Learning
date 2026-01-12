# UAS Machine Learning

Repository ini berisi 3 proyek Machine Learning dan Deep Learning yang telah dikembangkan sebagai bagian dari Ujian Akhir Semester.

## 📁 Struktur Proyek

### 1. Fraud Detection (Klasifikasi)
**Folder**: `Fraud/`

Sistem deteksi fraud transaksi online menggunakan Machine Learning dan Deep Learning.

**Highlights**:
- Dataset: IEEE-CIS Transaction Data
- Models: Random Forest, XGBoost, LightGBM, Deep Neural Network
- Best Model: LightGBM (Tuned) - ROC-AUC: 0.956
- Teknik: Sentinel value imputation, hyperparameter tuning
- Deliverables: 9 saved models (`.pkl`, `.h5`)

**Metrics**:
- ROC-AUC: 0.956
- PR-AUC: 0.730
- F1-Score: 0.472
- Recall: 84%

---

### 2. Fish Species Classification (CNN)
**Folder**: `CNN/`

Klasifikasi 31 spesies ikan menggunakan Convolutional Neural Networks.

**Highlights**:
- Dataset: 31 kategori ikan (Bangus, Tilapia, Catfish, dll.)
- Models: Baseline CNN, Transfer Learning (VGG16/ResNet50)
- Data Augmentation: Rotation, flip, zoom, brightness
- Training: 3,100 images, Validation: 310 images

**Architecture**:
- Baseline: Custom CNN dengan 3 Conv blocks
- Transfer Learning: Pre-trained VGG16/ResNet50

---

### 3. Song Release Year Prediction (Regresi)
**Folder**: `Regresi/`

Prediksi tahun rilis lagu berdasarkan fitur audio menggunakan regression algorithms.

**Highlights**:
- Dataset: Audio features (timbre characteristics)
- Models: Linear Regression, Random Forest, XGBoost, Deep Neural Network
- Hyperparameter Tuning: RandomizedSearchCV
- Best Model: XGBoost (Tuned)

**Metrics**:
- MSE, RMSE, MAE, R² Score
- Comprehensive EDA dan feature correlation analysis

---

## 🛠️ Technologies Used

- **Python 3.12**
- **Machine Learning**: scikit-learn, XGBoost, LightGBM
- **Deep Learning**: TensorFlow, Keras
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Environment**: Virtual Environment (venv)

---

## 📊 Model Performance Summary

| Project | Best Model | Key Metric | Score |
|---------|-----------|------------|-------|
| Fraud Detection | LightGBM (Tuned) | ROC-AUC | 0.956 |
| Fish Classification | Transfer Learning | Accuracy | TBD |
| Song Year Prediction | XGBoost (Tuned) | R² Score | TBD |

---

## 🚀 How to Run

### 1. Clone Repository
```bash
git clone https://github.com/danielsinaga143/UAS_Machine_Learning.git
cd UAS_Machine_Learning
```

### 2. Setup Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm tensorflow jupyter
```

### 3. Run Notebooks
```bash
jupyter notebook
```

Then open:
- `Fraud/Fraud.ipynb` - Fraud Detection
- `CNN/CNN.ipynb` - Fish Classification
- `Regresi/Regresi.ipynb` - Song Year Prediction

---

## 📦 Saved Models

### Fraud Detection (`Fraud/models/`)
- `random_forest_model.pkl`
- `xgboost_model.pkl`
- `lightgbm_model.pkl`
- `lightgbm_tuned_model.pkl` ⭐ Best
- `deep_neural_network_model.h5`
- `standard_scaler.pkl`
- `label_encoders.pkl`
- `model_metrics.pkl`
- `ensemble_config.pkl`

### Fish Classification (`CNN/`)
- `best_baseline_cnn.h5`
- `best_transfer_learning_model.h5`

### Song Year Prediction (`Regresi/models_regression/`)
- `linear_regression_model.pkl`
- `random_forest_model.pkl`
- `xgboost_model.pkl`
- `xgboost_tuned_model.pkl` ⭐ Best
- `deep_neural_network_model.h5`
- `standard_scaler.pkl`
- `model_metrics.pkl`
- `feature_names.pkl`

---

## 📝 Key Features

### Fraud Detection
✅ Innovative missing value strategy (sentinel values)  
✅ Comprehensive model comparison  
✅ Hyperparameter optimization  
✅ Ensemble configuration  

### Fish Classification
✅ Transfer Learning with pre-trained models  
✅ Data augmentation techniques  
✅ Multi-class classification (31 classes)  

### Song Year Prediction
✅ End-to-end regression pipeline  
✅ Feature correlation analysis  
✅ Multiple regression algorithms  
✅ Comprehensive metrics evaluation  

---

## 👨‍💻 Author

**Daniel Sinaga**  
GitHub: [@danielsinaga143](https://github.com/danielsinaga143)

---

## 📄 License

This project is developed for educational purposes as part of UAS Machine Learning course.

---

## 🎓 Course Information

**Course**: Machine Learning  
**Institution**: [Your University Name]  
**Semester**: [Semester/Year]  
**Type**: Final Exam Project (UAS)

---

**Last Updated**: January 2026
