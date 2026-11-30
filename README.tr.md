# 🤖 NER + AI Metin Üretimi: Türkçe metinde isim, kimlik no ve telefon numarası bulun

<p>
  <img src="https://github.com/yagmurtncr/Ner-Ai-Project/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/BERT-Fine--tuned-FFD21E?logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" />
</p>

> **Türkçe Varlık İsmi Tanıma (NER) ve yapay zekâ ile metin üretimi platformu**: varlık türüne özel
> eşik optimizasyonlu ince ayarlı BERT, FastAPI web arayüzü, OpenAI GPT tabanlı sentetik veri üretimi
> ve zengin değerlendirme/görselleştirme araçları.

İleri düzey bir Türkçe Varlık İsmi Tanıma (NER) ve yapay zekâ destekli cümle üretimi platformu. İnce
ayarlı bir BERT modeli, varlık türüne özel eşik optimizasyonu, FastAPI web arayüzü, OpenAI GPT entegrasyonu
ve kapsamlı görselleştirme araçlarını bir araya getirir.

[English](README.md) · **Türkçe**

## Bu nedir?

Belgeler, e-postalar ve destek talepleri isimler, TC kimlik numaraları ve telefon numaraları gibi kişisel bilgilerle doludur. Bunları elle bulmak yavaştır ve birini gözden kaçırmak gizlilik sorunu yaratabilir. Bu proje, bu bilgileri otomatik olarak yakalayan bir Türkçe dil modeli eğitir ve sonuçları basit bir web sayfasında vurgulanmış olarak gösterir.

- **Beş tür bilgi:** kişi, kurum, TC kimlik no, telefon numarası ve tarih.
- **Akıllı eğitim verisi:** GPT gerçekçi Türkçe örnek cümleler yazar; eğitim için gerçek kişisel veri gerekmez.
- **Türe göre ayar:** her bilgi türünün kendi güven eşiği vardır; "her şeyi bul" ile "yanlış alarm verme" arasında denge kurar.
- **Denemesi kolay:** tek komut web sayfasını başlatır; Docker desteklenir.

![Türkçe metinde isim, kimlik ve telefon bulmak](docs/images/how_it_works_tr.svg)

---

## 📋 İçindekiler
- [🎯 Genel Bakış](#-genel-bakış)
- [✨ Özellikler](#-özellikler)
- [🚀 Kurulum](#-kurulum)
- [💻 Kullanım](#-kullanım)
- [📁 Proje Yapısı](#-proje-yapısı)

---

## 🎯 Genel Bakış
Bu proje gelişmiş bir Türkçe NER sistemi sunar:
- ✅ Varlık türüne özel eşik optimizasyonu
- 🌐 Etkileşimli web arayüzü (FastAPI)
- 🤖 OpenAI GPT ile sentetik cümle üretimi
- 🐳 Docker ile kolay dağıtım
- 📊 Kapsamlı değerlendirme ve görselleştirme araçları

Gelişmiş NER yeteneklerine ihtiyaç duyan araştırmacılar, geliştiriciler ve kurumlar için tasarlanmıştır.

---

## ✨ Özellikler
- **🧠 İnce ayarlı BERT NER**: Türkçe metinde PERSON, ORG, TCNO, PHONE ve DATE varlıklarını tanır
- **🎯 Varlık türüne özel eşik**: her varlık türü için precision/recall optimizasyonu
- **🌐 FastAPI web arayüzü**: kullanıcı dostu, etkileşimli bir NER ve metin üretimi uygulaması
- **🤖 OpenAI GPT entegrasyonu**: gerçekçi sentetik Türkçe cümleler üretir
- **📊 Görselleştirme araçları**: PR eğrileri, karışıklık matrisleri ve eşik analizleri
- **🐳 Docker desteği**: her ortamda sorunsuz dağıtım

---

## 🏗️ Mimari

<details>
<summary>Ayrıntılı mimari</summary>

```mermaid
flowchart LR
    subgraph Data["Sentetik veri üretimi"]
        GPT["OpenAI GPT"] --> SYN["Sentetik Türkçe cümleler"]
        SYN --> TRAIN["Eğitim seti (BIO etiketleri)"]
    end

    TRAIN --> FT["BERT ince ayarı (token sınıflandırma)"]
    FT --> MODEL[("NER modeli")]

    subgraph Inference["Çıkarım"]
        TXT["Girdi metni"] --> MODEL
        MODEL --> THRESH["Varlık türüne özel eşik"]
        THRESH --> ENT["Varlıklar: PERSON · ORG · TCNO · PHONE · DATE"]
    end

    ENT --> UI["FastAPI web arayüzü"]
    ENT --> VIZ["Görseller (PR eğrileri, karışıklık matrisi)"]
```

</details>

---

## 🚀 Kurulum

1. **Repoyu klonlayın:**
   ```bash
   git clone https://github.com/yagmurtncr/Ner-Ai-Project.git
   cd Ner-Ai-Project
   ```

2. **Sanal ortam oluşturun (önerilir):**
   ```bash
   python -m venv ner-env
   ner-env\Scripts\activate     # Windows
   # ya da
   source ner-env/bin/activate  # Linux/Mac
   ```

3. **Bağımlılıkları kurun:**
   ```bash
   pip install -r requirements.txt
   ```

4. **OpenAI API anahtarınızı ayarlayın:**
   ```bash
   # bir .env dosyası oluşturup API anahtarınızı ekleyin
   echo "OPENAI_API_KEY=api_anahtariniz" > .env
   ```

5. **Docker ile çalıştırın (isteğe bağlı):**
   ```bash
   docker-compose up --build
   ```

---

## 💻 Kullanım

### 1. 🌐 Web arayüzünü başlatın
```bash
uvicorn app:app --reload
```
- Tarayıcınızda [http://localhost:8000](http://localhost:8000) adresini açın
- Metin girin, bulunan varlıkları görün ve sentetik cümleler üretin

### 2. 📊 Model değerlendirme
```bash
python evaluate.py
```
- Sonuçlar `visual_results/` klasörüne kaydedilir

### 3. 🎓 Model eğitimi
```bash
python train_model.py
```

### 4. 🔧 Veri işleme araçları
```bash
# veri setini dengele
python data_utils/balanced_data.py

# CoNLL'den CSV'ye dönüştür
python data_utils/convert_conll_to_csv.py

# sahte TC kimlik / telefon numarası üret
python data_utils/generate_fake_tc_num.py
```

---

## 📁 Proje Yapısı
```
Ner-Ai-Project/
├── 📄 app.py                     # FastAPI web arayüzü ve backend
├── 📄 evaluate.py                # Model değerlendirme ve eşik analizi
├── 📄 train_model.py             # Model eğitim betiği
├── 📄 postprocess.py             # NER sonuçlarının son işlenmesi
├── 📄 preprocess.py              # Veri ön işleme
├── 📁 data_utils/                # Veri işleme araçları
│   ├── balanced_data.py          # veri seti dengeleme
│   ├── convert_conll_to_csv.py   # CoNLL → CSV dönüşümü
│   ├── openai_bio_generator.py   # OpenAI ile veri üretimi
│   └── generate_fake_tc_num.py   # sahte TC kimlik / telefon üretimi
├── 📁 templates/                 # HTML şablonları
├── 📁 tests/                     # birim testleri (checksum, BIO, son işleme)
├── 📄 requirements.txt           # Python bağımlılıkları
├── 📄 Dockerfile                 # Docker yapılandırması
└── 📄 docker-compose.yml         # Docker Compose yapılandırması
```

---

## 🧪 Testler ve CI

```bash
ruff check .     # lint
pytest -q        # birim testleri (TC kimlik checksum, BIO etiketleme, NER son işleme)
```

GitHub Actions her push ve pull request'te `ruff` + `pytest` çalıştırır.

---

## 📄 Lisans

[MIT Lisansı](LICENSE) ile yayınlanmıştır.
