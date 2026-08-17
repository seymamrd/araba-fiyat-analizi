# 🚗 Mercedes-Benz Otomobil Fiyat Tahmin Modeli

Bu proje, Mercedes-Benz araç verilerini kullanarak veri temizleme, keşifçi veri analizi (EDA) ve Derin Öğrenme (Keras/TensorFlow) teknikleriyle fiyat tahmini yapan bir makine öğrenmesi çalışmasıdır.

---

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

* **Python 3.x**
* **Pandas & NumPy:** Veri işleme ve manipülasyonu
* **Matplotlib & Seaborn:** Veri görselleştirme ve korelasyon analizleri
* **Scikit-learn:** `train_test_split`, `MinMaxScaler`
* **TensorFlow / Keras:** `Sequential`, `Dense` katmanları ile regression modeli

---

## 📊 Proje Adımları

1. **Keşifçi Veri Analizi (EDA):**
   * Eksik veri ve veri dağılım kontrolleri yapıldı.
   * `price` (fiyat), `year` (yıl), `mileage` (mil) ve motor gücü arasındaki korelasyonlar Seaborn grafik türleri (countplot, scatterplot, distribution plot) ile incelendi.

2. **Veri Temizleme & Ön İşleme:**
   * En yüksek fiyatlı %1'lik aykırı değerler (outliers) taranarak veri setinden çıkarıldı ve modelin ezmesi (overfitting) engellendi.
   * Yıl bazlı hatalı/uç veriler temizlendi.
   * Bağımsız değişkenler `MinMaxScaler` kullanılarak 0-1 aralığına ölçeklendi.

3. **Model Mimarisi & Eğitim:**
   * **Katmanlar:** 4 adet gizli katman (512 neuron, ReLU aktivasyon) ve 1 çıkış katmanı.
   * **Optimizer:** `adam`
   * **Loss Function:** `mse` (Mean Squared Error)
   * Model 300 epoch boyunca eğitildi.

4. **Değerlendirme:**
   * Eğitim ve test kayıp (loss) değerleri grafik üzerinde karşılaştırıldı.
   * Test verisi üzerindeki tahmin performansı değerlendirildi.

---

## 🚀 Projeyi Yerelde Çalıştırma

1. Repoyu klonlayın:
