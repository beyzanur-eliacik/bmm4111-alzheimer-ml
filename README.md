# BMM4111 Makine Öğrenmesi Dönem Ödevi

Bu depo, Balıkesir Üniversitesi Bilgisayar Mühendisliği Bölümü **BMM4111 Makine Öğrenmesi** dersi dönem ödevi kapsamında hazırlanmıştır. Tek bir veri kümesi üzerinde **Sınıflandırma**, **Regresyon** ve **Kümeleme** görevleri veri sızıntısı önlenerek uçtan uca uygulanmıştır.

## Veri Kümesi
- **Adı:** Alzheimer's Disease Dataset (`alzheimers_disease_data.csv`)
- **Kaynak:** Kaggle (Rabie El Kharoua) — https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset
- **Boyut:** 2149 gözlem, 35 sütun (`PatientID` ve sabit değerli `DoctorInCharge` çıkarılmıştır).

## İçerik
- `alzheimer_ml.ipynb`: Veri tanıma, ön işleme (`Pipeline`, `StandardScaler`, `OneHotEncoder`), 5-katlı çapraz doğrulama, `GridSearchCV` ve 3 öğrenme görevinin tamamını içeren Google Colab / Jupyter defteri.
- `alzheimers_disease_data.csv`: Çalışmada kullanılan ham veri kümesi.

## Nasıl Çalıştırılır?
### Yöntem 1: Google Colab (Önerilen)
1. `alzheimer_ml.ipynb` dosyasını Google Colab üzerinde açın.
2. `alzheimers_disease_data.csv` dosyasını Colab sol menüsündeki **Dosyalar** paneline yükleyin.
3. Menüden **Çalışma zamanı → Tümünü çalıştır** seçeneğine tıklayın.

### Yöntem 2: Yerel Ortam (Python / Jupyter)
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook alzheimer_ml.ipynb
```

## Kullanılan Yöntemler
- **Sınıflandırma (Hedef: `Diagnosis`):** Dummy Baseline, Random Forest, Yapay Sinir Ağı (MLP — `early_stopping=True` ve `GridSearchCV` ile mimari/`alpha` seçimi).
- **Regresyon (Hedef: `MMSE`):** Dummy Baseline (Ortalama), KNN Regressor (`k=15`), Random Forest Regressor.
- **Kümeleme (Hedefsiz):** K-Means (`StandardScaler` sonrası, Elbow ve Silhouette analizi ile `k=2`).
