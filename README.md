![NASA Data Hub Banner](assets/banner.png)

# 🌌 NASA SpaceApps Data Hub: Earth Intelligence Engine

<p align="center">
  <img src="https://img.shields.io/badge/NASA-Data%20Portal-blue?style=for-the-badge&logo=nasa" alt="NASA Badge">
  <img src="https://img.shields.io/badge/Python-3.9+-yellow?style=for-the-badge&logo=python" alt="Python Badge">
  <img src="https://img.shields.io/badge/Streamlit-Framework-FF4B4B?style=for-the-badge&logo=streamlit" alt="Streamlit Badge">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License Badge">
  <img src="https://img.shields.io/badge/Space%20Apps-2024-orange?style=for-the-badge" alt="Space Apps 2024">
</p>

> **"Veri, gezegenimizin bugünü ile yarını arasındaki en güçlü, en sarsılmaz köprüdür."**  
> NASA SpaceApps Data Hub, NASA'nın on yıllardır biriktirdiği, petabaytlarca büyüklüğe ulaşan ve çoğu zaman bilimsel jargonun arkasında gizli kalan "Earth Observation" (Dünya Gözlem) veri hazinesini, insanlığın ortak zekasına sunmak için tasarlanmış hibrit bir analiz ekosistemidir. Bu platform, sadece ham uydu görüntülerini göstermekle yetinmez; NASA'nın Terra, Aqua, Landsat ve Sentinel misyonlarından gelen ham sinyalleri, gelişmiş sinyal işleme ve makine öğrenmesi algoritmalarıyla filtreleyerek, karar vericiler için kritik "stratejik içgörülere" dönüştürür. Amacımız, uzaydan gelen her bir pikselin, dünyamızdaki iklim krizine karşı verilen mücadelede somut bir silaha, sürdürülebilir bir geleceğe giden yolda ise parlayan bir fener haline gelmesini sağlamaktır.

---

## 🛰️ Vizyon & Misyon: Gezegensel Bilişim ve Açık Bilim

NASA SpaceApps Data Hub projesi, bilim dünyasının HDF5 ve NetCDF gibi karmaşık, çok boyutlu veri yapılarını, son kullanıcının parmak uçlarına kadar indirgeyen bir dijital köprü kurma vizyonuyla doğmuştur. Projemizin temel odağı, **iklim değişikliğinin yıkıcı dinamiklerini, biyolojik çeşitlilikteki sessiz yok oluşları ve ani gelişen doğal afetlerin yıkıcı etkilerini** sadece izlemek değil, bu süreçlerin matematiksel modellemesini yaparak proaktif bir savunma hattı oluşturmaktır. Misyonumuz, "Space Apps" ruhunun temelini oluşturan şeffaflık ve iş birliği prensiplerini, NASA'nın "Open Science" (Açık Bilim) vizyonuyla harmanlamaktır. Her satır kodda, karmaşık astrofiziksel verilerin, sıradan bir vatandaşın bile anlayabileceği estetik bir tasarım diliyle buluşmasını ve gezegenimiz üzerinde ortak bir sorumluluk bilinci inşa etmeyi hedefliyoruz.

---

## 🏗️ Teknik Mimari (System Architecture) & Veri Akışı

Projemiz, heterojen veri kaynaklarını tek bir analitik potada eriten modüler bir mikro-mimari üzerine inşa edilmiştir:

```mermaid
graph TD
    A[NASA Earthdata / GIBS / LP DAAC] -->|REST API / STAC| B(Data Ingestion Layer)
    B --> C{Pre-processing & Calibration}
    C -->|Top-of-Atmosphere Correction| D[Spectral Calculation Engine]
    C -->|DEM Refinement| E[3D Topographic Engine]
    D -->|NDVI / EVI / NDWI| F[Analytics Metadata Hub]
    E -->|Surface Roughness / Slope| F
    F --> G[Streamlit Global Dashboard]
    G --> H[Interactive Visualization & Reporting]
    style A fill:#003366,stroke:#fff,stroke-width:2px,color:#fff
    style G fill:#ff4b4b,stroke:#fff,stroke-width:2px,color:#fff
```

---

## 🔬 Bilimsel Metodoloji: Spektral Analiz ve Optik Fizik

Platform, yeryüzünden yansıyan elektromanyetik spektrumu analiz ederek, çıplak gözle görülmesi imkansız olan biyofiziksel değişimleri rakamlarla ifade eder:

1.  **NDVI (Normalized Difference Vegetation Index) - Bitki Örtüsü Dinamiği:**
    $$NDVI = \frac{NIR - Red}{NIR + Red}$$
    *Landsat 8-9 (OLI) OLI_B5 ve OLI_B4 bantları kullanılarak hesaplanır. Bitki sağlığını, klorofil yoğunluğunu ve fotosentetik kapasiteyi 1.0 (gür orman) ile -1.0 (su/boş alan) arasında skalar bir değerle sunar.*

2.  **EVI (Enhanced Vegetation Index) - Hassas Tarımsal Analiz:**
    $$EVI = G \times \frac{NIR - Red}{NIR + C_1 \times Red - C_2 \times Blue + L}$$
    *Atmosferik aerosol etkilerini ve toprak arka plan sinyallerini kompanse ederek, özellikle tropikal ve yoğun bitki örtüsüne sahip bölgelerde (Amazonlar gibi) NDVI'dan daha doğru sonuçlar üretir.*

3.  **NDWI (Normalized Difference Water Index) - Hidrolojik İzleme:**
    $$NDWI = \frac{Green - NIR}{Green + NIR}$$
    *Su kütlelerinin spektral imzasını güçlendirerek baraj doluluk oranları, nehir yatağı değişimleri ve sel felaketlerinin sınırlarını santimetre hassasiyetinde tespit etmemizi sağlar.*

---

## 🔥 Temel Özellikler: Uçtan Uca Dünya Gözlem Modülleri

| Modül Adı | Bilimsel Kapsam ve Derinlik | Temel Teknoloji Katalizörleri |
| --- | --- | --- |
| **Advanced Spectral Engine** | Landsat ve Sentinel-2 verileri üzerinden multi-spektral analiz. Bitki sağlığı anomalilerini ve tarımsal rekolte tahminlerini mümkün kılar. | `OpenCV`, `Rasterio`, `NumPy` |
| **Real-time Fire Watch 2.0** | MODIS (Terra/Aqua) ve VIIRS sensörlerinden gelen anlık termal anomali verilerini işleyerek yangın yayılım vektörlerini hesaplar. | `EONET API`, `Folium` |
| **Atmospheric Dynamics** | Sentinel-5P TROPOMI sensörü ile troposferik CO2, NO2, SO2 ve metan gazı konsantrasyonlarını ızgara tabanlı bir sistemle vizüalize eder. | `Xarray`, `NetCDF4`, `Plotly` |
| **Geo-Spatial 3D Canvas** | SRTM (Shuttle Radar Topography Mission) verileriyle yeryüzünü 3 boyutlu modelleyerek vadi-yamaç analizleri ve drenaj haritaları üretir. | `PyVista`, `VTK` |

---

## 🛠️ Teknoloji Yığını: Bilimsel Mükemmellik ve Modern Estetik

### **Veri Hattı ve Analitik Motor (The Core)**
*   **Python 3.9+ Ecosystem:** Bilimsel hesaplamanın tartışmasız lideri olan Python, tüm veri boru hattımızı asenkron süreçlerle yönetir.
*   **Xarray & Dask:** Terabaytlarca boyutundaki NetCDF veri kümelerini, belleği (RAM) optimize ederek paralel işlemci birimlerinde işler.
*   **Geopandas & Rasterio:** Coğrafi koordinat sistemleri (CRS) arasındaki projeksiyon hatalarını sıfıra indirerek, uydudan gelen pikseli dünyadaki net konumuna kilitler.

### **Görsel Zeka ve Kullanıcı Deneyimi (The Shell)**
*   **Streamlit Deep Analytics:** Kullanıcıyı kod yazma zahmetinden kurtaran, tamamen interaktif, tepkisel ve estetik bir veri keşif platformu sunar.
*   **Plotly & PyVista:** Veriyi sadece 2 boyutta değil, zamanın (zaman serisi) ve uzayın (3D) derinliklerinde keşfetmenizi sağlayan dinamik grafik kütüphaneleri.

---

## 📊 Veri Boru Hattı (Data Pipeline): Ham Sinyalden Stratejik Veriye

Modern veri mühendisliği prensiplerini NASA verilerine uyguladığımız süreç:

1.  **Intelligent Ingestion:** NASA DAACs üzerinden STAC (SpatioTemporal Asset Catalog) protokolü ile sadece ihtiyacımız olan veri dilimini (clip-on-fly) çekerek bant genişliğini optimize ederiz.
2.  **Radiometric Calibration:** Uydudaki ham dijital sayıları (DN), Top-of-Atmosphere (TOA) reflektans değerlerine dönüştürerek bilimsel tutarlılığı garanti altına alırız.
3.  **Advanced Analysis:** Patern tanıma algoritmalarıyla, geçmişe dönük 20 yıllık veriyi tarayıp günümüzdeki anomalileri "kırmızı bayrak" olarak işaretleriz.
4.  **Actionable Presentation:** Karmaşık istatistikleri, bir belediye başkanının veya ekoloğun anında aksiyon alabileceği görsel uyarıcılar ve raporlar haline getiririz.

---

## 🚀 Hızlı Başlangıç & Kurulum Kılavuzu

### 1. Çalışma Alanınızı Hazırlayın
```bash
# Projeyi yerel diskinize indirin
git clone https://github.com/bahattinyunus/NASA-SpaceApps-Data-Hub.git
cd NASA-SpaceApps-Data-Hub
```

### 2. İzolasyon ve Bağımlılık Yönetimi
```bash
# Temiz bir sanal ortam oluşturun
python -m venv venv
# İşletim sisteminize uygun şekilde aktif edin
source venv/bin/activate  # MacOS/Linux
# venv\Scripts\activate   # Windows
# Bilimsel kütüphane yığınını yükleyin
pip install -r requirements.txt
```

### 3. NASA API Entegrasyonu
`.env` dosyanıza [NASA API Portal](https://api.nasa.gov/)'dan aldığınız anahtarı ekleyin:
```env
NASA_API_KEY=UZAY_CAGI_ANAHTARINIZ
```

### 4. Sistemi Başlatın
```bash
streamlit run src/app.py
```

---

## ☁️ Dağıtım, Ölçeklendirme ve Mikroservis Mimarisi

Proje, kurumsal seviyede süreklilik ve yüksek erişilebilirlik için modernize edilmiştir:

*   **Docker Containerization:** Uygulamayı kütüphane bağımlılıklarıyla birlikte paketleyerek her ortamda aynı performansı garanti ediyoruz (`docker build -t nasa-data-hub .`).
*   **Cloud Scaling:** Projemiz, Kubernetes (K8s) kümelerinde veya AWS Fargate üzerinde, gelen veri yüküne göre otomatik ölçeklenecek şekilde tasarlanmıştır.

---

## 🗺️ Proje Yol Haritası (Strategic Roadmap)

- [x] **Faz 1: Foundation (Temeller):** Veri boru hattı mimarisinin kurulması ve temel spektral endekslerin optimizasyonu.
- [x] **Faz 2: Vision (Görselleşme):** Streamlit tabanlı dinamik dashboard'un yayına alınması ve harita katmanlarının entegrasyonu.
- [ ] **Faz 3: Intelligence (Zeka):** Derin öğrenme (Deep Learning) modelleri ile otomatik ormansızlaşma tespiti ve erken uyarı sistemleri.
- [ ] **Faz 4: Ecosystem (Ekosistem):** Uzay ajansları ve STK'lar için açık uçlu, modüler API ve SDK mimarisinin sunulması.

---

## 🧑‍💻 Geliştirici Bilgileri: Geleceği İnşa Eden Vizyon

Bu projenin arkasındaki itici güç, teknolojiyi gezegenimizin sessiz çığlığı için bir ses haline getirme arzusudur.

**Bahattin Yunus Çetin**
*   **Profesyonel Profil:** IT Architect & Software Engineering Researcher.
*   **Akademik Temel:** Karadeniz Teknik Üniversitesi (KTU) - Yazılım Mühendisliği bölümünde, geleceğin sistemlerini tasarlayan bir araştırmacı ve geliştirici.
*   **Teknik Odak:** Yapay Zeka Tasarımı (AI Design), Coğrafi Bilgi Bilimi (Geo-Science), Büyük Veri Analitiği (Big Data) ve Kritik Altyapı Güvenliği.
*   **Vizyoner Katkı:** [GitHub: @bahattinyunus](https://github.com/bahattinyunus) üzerinden, dünyayı daha yaşanabilir kılacak teknolojik devrimlere liderlik ediyor.
*   **Bağlantı Kurun:** [LinkedIn: bahattinyunus](https://www.linkedin.com/in/bahattinyunus/) - Küresel projeler ve teknolojik iş birlikleri için profesyonel ağını her geçen gün büyütüyor.

---

## 🤝 Katkıda Bulunma ve Küresel İş Birliği

Bu proje, sınır tanımayan bir **Open Science** girişimidir. Eğer siz de NASA verilerini kullanarak dünyayı değiştirmek, GPU tabanlı veri paralelizasyonu üzerinde çalışmak veya sadece UI'ı bir uzay istasyonu kontrol paneli kadar şık hale getirmek istiyorsanız; kapımız size sonuna kadar açık! Lütfen önce [CONTRIBUTING.md](CONTRIBUTING.md) dosyasını inceleyin ve bu evrensel yolculuğun bir parçası olun.

---

## 🏆 Teşekkür, Atıf ve Saygı Duruşu

*   Gezegenimizi gözleyen devasa uyduları yöneten ve veriyi dünyayla paylaşan **NASA (LARC, FIRMS, LP DAAC)** ve **ESA (Copernicus)** ekiplerine derin şükranlarımızı sunarız.
*   Bu eser, **Space Apps Challenge 2024** global jürisine ve insanlığın geleceğine sunulmuş bir teknoloji manifestosudur.

---

<p align="center">
  <b>Gezegenimizi sadece anlamak için değil, onu kurtarmak için veriden güç alıyoruz.</b><br>
  ⭐ Eğer bu projeyi vizyoner ve heyecan verici bulduysanız "Star" vererek bize omuz verebilirsiniz!
</p>
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🌌 NASA SpaceApps Data Hub: Earth Intelligence Engine — HAVACILIK &amp; UZAY</h3>

<p>
  <i>Gökyüzü ve uzay teknolojileri için tasarlanan ileri mühendislik projesi.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/NASA-SpaceApps-Data-Hub#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-HAVACILIK%20%26%20UZAY-C8102E?style=for-the-badge" alt="PROJECT FOCUS: HAVACILIK & UZAY" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/NASA-SpaceApps-Data-Hub#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
