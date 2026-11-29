# Climate Risk & Crop Yield Intelligence Platform

## 1. Projenin Amacı

Bu proje, uydu görüntüleri, meteorolojik veriler ve geçmiş
tarımsal verim kayıtları kullanılarak mısır bitkisinin
veriminin tahmin edilmesi ve kuraklık riskinin
değerlendirilmesi amacıyla geliştirilmiştir.

Makine öğrenmesi, derin öğrenme ve RAG destekli AI Agent
teknolojileri birlikte kullanılmıştır.

## 2. Çalışma Alanı

ABD'de mısır üretiminin önemli olduğu beş eyalet:

- Illinois
- Indiana
- Iowa
- Minnesota
- Nebraska

Çalışma dönemi: 2022–2025.

## 3. Veri Kaynakları

- NASA AppEEARS: MOD13A1.061 NDVI ve EVI
  https://appeears.earthdatacloud.nasa.gov/

- NOAA: Meteorolojik veriler
  https://www.ncei.noaa.gov/cdo-web/

- USDA NASS: Mısır verim verileri
  https://quickstats.nass.usda.gov/

- US Drought Monitor: DSCI kuraklık verileri
  https://droughtmonitor.unl.edu/

- US Census Bureau: Eyalet sınırları
  https://www.census.gov/geographies/mapping-files.html

- Open-Meteo: Hava durumu tahminleri
  https://open-meteo.com/

- USDA: RAG sistemi için bilimsel ve tarımsal kaynaklar
  https://www.usda.gov/

Ayrıntılı kaynak bilgileri ve erişim tarihleri
Jupyter Notebook içerisinde belirtilmiştir.

## 4. Kullanılan Teknolojiler

- Python
- Jupyter Notebook
- Pandas ve NumPy
- Matplotlib ve Seaborn
- GeoPandas ve Rasterio
- Scikit-learn
- TensorFlow ve Keras
- PostgreSQL ve Docker
- SQLAlchemy
- OpenAI API
- ChromaDB
- PyPDF

## 5. Kurulum

Proje klasöründe terminal açarak gerekli Python
kütüphanelerini yükleyin.

```bash
pip install -r requirements.txt
```

## 6. Docker ve PostgreSQL Kurulumu

Docker Desktop uygulamasını başlatın.

Yeni bir PostgreSQL konteyneri oluşturmak için:

```bash
docker run --name corn-postgres -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=YOUR_PASSWORD -e POSTGRES_DB=corn_db -p 127.0.0.1:5432:5432 -d postgres:16
```

Veritabanı bağlantı bilgileri:

| Parametre | Değer |
|---|---|
| Container | corn-postgres |
| Image | postgres:16 |
| Host | 127.0.0.1 |
| Port | 5432 |
| Database | corn_db |
| Username | postgres |

YOUR_PASSWORD yerine kendi şifrenizi belirleyin.

Konteyner daha önce oluşturulmuşsa yeniden oluşturmayın.
Mevcut konteyneri başlatmak için:

```bash
docker start corn-postgres
```

## 7. OpenAI API ve RAG

AI Agent, OpenAI API üzerinden gpt-5.4-mini modelini
kullanmaktadır.

API anahtarı ve PostgreSQL şifresi Notebook çalıştırılırken
güvenli giriş yöntemiyle girilir.

RAG sistemi, rag_docs klasöründeki bilimsel PDF
dosyalarını kullanır.

ChromaDB vektör veritabanı Notebook tarafından oluşturulur.

API kullanımı ücret oluşturabilir.

## 8. Projenin Çalıştırılması

```bash
jupyter notebook
```

Proje klasöründeki .ipynb dosyasını açın.

Gerekli veri dosyalarının ilgili klasörlerde bulunduğunu
kontrol edin.

Docker konteynerinin çalıştığından emin olun.

Notebook hücrelerini sırasıyla çalıştırın.

Eksik uydu dosyaları NASA AppEEARS üzerinden
MOD13A1.061 ürünü seçilerek temin edilebilir.
Bölge sınırları için corn_5_states.geojson kullanılır.

## 9. Model Performansları

2025 yılı test verileri üzerinden elde edilen sonuçlar:

| Model | R² | RMSE |
|---|---:|---:|
| Linear Regression | -0.6261 | 8.8933 |
| Random Forest | -0.2162 | 7.6913 |
| Gradient Boosting | 0.0142 | 6.9244 |
| LSTM | -3.9690 | 15.5465 |

Gradient Boosting, mevcut veri setinde en düşük RMSE
değerini veren model olmuştur.

## 10. AI Agent

AI Agent aşağıdaki verileri sorgulayabilmektedir:

- NDVI ve EVI değerleri
- Hava durumu tahminleri
- Tahmini verim açığı
- DSCI kuraklık göstergeleri
- Bilimsel tarım ve sulama kaynakları

Beş örnek konuşma agent_transcripts.json dosyasına
kaydedilmiştir.

## 11. Dashboard

![Project Dashboard](dashboard.png)

Dashboard, bölgesel verim riskini, NDVI eğilimlerini,
model performanslarını ve AI Agent cevap örneğini
göstermektedir.

## 12. Sınırlamalar

- Veri seti beş eyalet ve dört yıl ile sınırlıdır.
- Test örneği sayısı düşüktür.
- ML ve DL modellerinin eğitim örneği sayıları farklıdır.
- Modelin genelleme performansı sınırlıdır.
- Uydu verileri eyalet düzeyindeki bitki örtüsünü temsil eder.
- 2025 verim açığı skoru güncel kuraklık riski değildir.
- AI Agent yorum ve kaynak gösterme hataları yapabilir.
- Tarla düzeyindeki kararlar için ek veriler gereklidir.