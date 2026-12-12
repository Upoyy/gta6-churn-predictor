# GTA 6 Launch Streamer Churn Predictor (CRISP-DM + Streamlit)

## Struktur Folder
- `gta6_streams_hourly.csv`: Dataset hourly streaming GTA 6 di Kick.com (17.763 baris, 12 kolom).
- `train_model.py`: Skrip pelatihan CRISP-DM lengkap (EDA, Preprocessing, Outlier Handling, Feature Engineering, GridSearchCV untuk Logistic Regression, Random Forest, dan SVM).
- `model_churn.pkl`: Artefak model terbaik hasil training (Random Forest, Test ROC-AUC = 0.9479).
- `app.py`: Aplikasi web Streamlit dengan tampilan HTML5 & CSS.
- `requirements.txt`: Daftar library Python yang dibutuhkan.
- `static/`: Grafik hasil EDA dan evaluasi model (`eda_churn_dist.png`, `roc_comparison.png`, `best_confusion_matrix.png`).

## Cara Menjalankan di Lokal
```bash
pip install -r requirements.txt
streamlit run app.py
```

*(Opsional)* Jika ingin melatih ulang model dari awal:
```bash
python train_model.py
```
