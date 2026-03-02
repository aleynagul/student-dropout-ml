# 🎓 Öğrenci Terk ve Akademik Başarı Tahmin Modeli

Bu proje, öğrencilerin akademik durumlarını (Dropout, Enrolled, Graduate) makine öğrenmesi yöntemleri kullanarak tahmin etmeyi amaçlamaktadır.

Kullanılan veri seti:
UCI Machine Learning Repository – Predict Students' Dropout and Academic Success  
Toplam gözlem sayısı: 4424  
Toplam değişken: 36 özellik + 1 hedef değişken

---

## 📊 Problem Türü

Çok sınıflı sınıflandırma (Multiclass Classification):

- Dropout (Okulu Bırakan)
- Enrolled (Kayıtlı)
- Graduate (Mezun)

---

## 🔍 Keşifsel Veri Analizi (EDA)

- Veri setinde eksik değer bulunmamaktadır.
- Sınıflar kısmen dengesizdir.
- Akademik performans değişkenlerinin hedef değişken ile güçlü ilişkisi gözlemlenmiştir.

---

## 🤖 Kullanılan Modeller

1. Random Forest (Temel Model)
2. Ayarlanmış Random Forest (Overfitting azaltılmış)
3. Logistic Regression
4. Ölçeklendirilmiş Logistic Regression

---

## 📈 Model Performansı

- En yüksek test doğruluğu ≈ %77
- 5-fold cross-validation ortalaması ≈ %76.7

Hiperparametre ayarlamaları ve ölçeklendirme işlemleri sonrasında model performansı yaklaşık %77 civarında sabitlenmiştir. Bu durum sınıflar arasında kısmi örtüşme olduğunu göstermektedir.

---

## 📌 Önemli Bulgular

- En güçlü tahmin edici değişkenler 1. ve 2. dönem akademik performans göstergeleridir.
- Admission grade değişkeni istatistiksel olarak anlamlıdır (ANOVA testi, p < 0.001).
- Model, "Enrolled" sınıfını ayırt etmekte zorlanmaktadır.
- Demografik değişkenlerin etkisi akademik değişkenlere kıyasla daha düşüktür.

---

## 📊 İstatistiksel Analiz

Dropout ve Graduate grupları arasında yapılan ANOVA testi sonucu:

- F-istatistiği ≈ 60.49
- p-değeri < 0.001

Bu sonuç admission grade değişkeninin akademik sonuçlar üzerinde anlamlı etkisi olduğunu göstermektedir.

---

## 🧠 Sonuç

Çalışma sonuçları, öğrencilerin akademik ilerleme performanslarının, akademik durum tahmininde en belirleyici faktör olduğunu göstermektedir.  
Makine öğrenmesi modelleri yaklaşık %77 doğruluk oranına ulaşmış, ancak sınıflar arası örtüşme performansı sınırlandırmıştır.

---

## 🛠️ Kullanılan Teknolojiler

- Python
- Pandas
- Scikit-learn
- Seaborn
- Matplotlib

---

## 📂 Proje Yapısı

student-dropout-ml/
│
├── data/ (git tarafından izlenmez)
├── notebooks/
│   └── eda.ipynb
├── README.md
└── .gitignore