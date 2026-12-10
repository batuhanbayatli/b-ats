<div align="center">

# bATS`.`
### Yükle • Düzelt • Puanla

**İnsan Onaylı (Human-in-the-Loop) & İstemci Taraflı ATS ve Aday Havuzu Motoru**

[![Canlı Demo](https://img.shields.io/badge/Canlı_Demo-b--ats--q54a.vercel.app-C5A24A?style=for-the-badge&logo=vercel&logoColor=white)](https://b-ats-q54a.vercel.app/)
[![Mimari](https://img.shields.io/badge/Mimari-Zero--Backend_%7C_Client--Side-111111?style=for-the-badge)](#mimari-ve-gizlilik)
[![Lisans](https://img.shields.io/badge/Lisans-MIT-2E6B2E?style=for-the-badge)](LICENSE)

*Model ayırsın, sen kontrol et, sistem puanlasın. Uydurma yok, sürpriz yok.*

---

[🚀 Canlı Uygulamayı Aç](https://b-ats-q54a.vercel.app/) • [✨ Özellikler](#-öne-çıkan-özellikler) • [⚙️ Puanlama Mantığı](#%EF%B8%8F-puanlama-ve-eşleştirme-mimarisi) • [👤 Geliştirici](#-geliştirici)

</div>

## Neden bATS?

Geleneksel Aday Takip Sistemleri (ATS), özgeçmişleri arka planda kapalı bir algoritma ("kara kutu") ile ayrıştırır. Çok sütunlu tasarımlar, tablo yapıları veya farklı tarih formatları nedeniyle adayın deneyimi ya da unvanı yanlış okunabilir ve nitelikli adaylar daha insan gözü görmeden elenebilir.

**bATS**, bu süreci şeffaf bir **Human-in-the-Loop (İnsan Onaylı)** iş akışına dönüştürür:

> **1. YÜKLE** (`PDF / DOCX / TXT` • Çoklu CV Desteği) ➔ **2. KONTROL & DÜZELT** (`🟢 Emin` • `🟡 Kontrol` • `🔴 ?`) ➔ **3. PUAN & ÖNERİ** (`Kanıta Dayalı Skor` • `İşveren Sorgusu` • `İlan Uyumu`)

---

## ✨ Öne Çıkan Özellikler

### 🛡️ 1. Güven Rozetli İnsan Onayı (Adım 2)
Ayrıştırılan her veri bloğu, sistemin tespit kesinliğine göre üç renk kodlu güven rozetiyle sunulur:
* 🟢 **Emin:** Tarih, kurum veya yetenek kalıbı yüksek kesinlikle eşleşti.
* 🟡 **Kontrol Et:** Kısmi eşleşme tespit edildi, kullanıcı gözden geçirmesi önerilir.
* 🔴 **Emin Değil:** Belirsiz format; sistem tahmin yürütmez, alanı boş veya uyarımlı bırakır.

### 🏢 2. Dinamik İşveren Arama ve Aday Havuzu
Birden fazla CV'yi tek seferde sürükleyip bırakarak toplu analiz başlatabilir, adayları havuza aktarabilir ve karmaşık filtrelerle tarayabilirsiniz:
* **Mantıksal Operatörler:** `VE` / `VEYA` bağlaçlarıyla çoklu koşul kurgulama.
* **Lokasyon Bazlı Deneyim Hesabı:** Sadece toplam tecrübeyi değil, belirli bir şehir veya ülkedeki çalışma süresini (`Tokyo:5`, `Japonya >= 10 yıl`, `Mersin >= 5 yıl`) otomatik hesaplama.
* **Özel Bonus Puanlama:** Her koşula özel ağırlık puanı tanımlama ve her sonucun altında **onaylı kanıt satırını** görüntüleme.

### 🎯 3. İlan Uyumu Analizi
Herhangi bir iş ilanı metnini yapıştırdığınızda sistem, ilandaki zorunlu yetenekleri, deneyim yılı şartını, eğitim düzeyini, yabancı dil ve sertifika gereksinimlerini adayın onaylı profiliyle karşılaştırarak eksikleri ve uyum yüzdesini raporlar.

### 📚 4. Yerleşik Sektörel Taksonomi
Farklı yazım biçimlerini (Türkçe karakterli/karaktersiz varyasyonlar ve kısaltmalar) ortak bir standartta birleştirir:
* **Sigortacılık & Finans:** `SEGEM`, `Aktüerya`, `Reasürans`, `Underwriting`, `Hasar`, `Poliçe`, `Rücu`, `Zeyil`, `Provizyon`, `Elementer`, `BES`, `Ekspertiz`
* **Muhasebe & Operasyon:** `SAP`, `ERP`, `Cari Hesap`, `Mutabakat`, `Bordro`, `Kaizen`, `ISO 9001`
* **Yazılım & Veri:** `Python`, `SQL`, `Power BI`, `JavaScript`, `React`, `Docker`, `AWS`

---

## ⚙️ Puanlama ve Eşleştirme Mimarisi

<details>
<summary><b>📊 ATS Genel Puan Ağırlıklarını Görüntüle (Tıklayın)</b></summary>
<br>

| Değerlendirme Kriteri | Ağırlık | Hesaplama Dayanağı |
| :--- | :---: | :--- |
| **Yetenek Eşleşmesi** | `%35` | Onaylı yetenek sayısı ve sektörel taksonomi karşılığı |
| **Unvan Uyumu** | `%25` | Deneyim kayıtlarındaki pozisyon tutarlılığı |
| **Deneyim Derinliği** | `%20` | Toplam çalışma yılı (`Devam/Halen` dahil) ve kayıt sayısı |
| **Eğitim** | `%10` | Okul, bölüm ve dönem bilgilerinin tamlığı |
| **Dil ve Sertifika** | `%10` | Yabancı dil seviyeleri ve mesleki sertifika varlığı |

</details>

<details>
<summary><b>🔒 Mimari ve Gizlilik İlkeleri (Tıklayın)</b></summary>
<br>

* **Sıfır Sunucu (Zero-Backend):** Yüklenen PDF, DOCX ve TXT dosyaları hiçbir harici sunucuya veya veritabanına gönderilmez; tüm okuma ve puanlama işlemleri tarayıcı belleğinde (RAM) gerçekleşir.
* **Tek Dosya Mimarisi:** Harici derleme aracı (Webpack/Vite) gerektirmez. `PDF.js` (v3.11.174) ve `Mammoth.js` (v1.6.0) kütüphaneleri üzerinden istemci taraflı ayrıştırma yapar.

</details>

---

## 🚀 Yerelde Çalıştırma

Uygulamayı doğrudan canlı adresten kullanabileceğiniz gibi bilgisayarınızda da çalıştırabilirsiniz:

1. Bu depodaki `index.html` dosyasını indirin.
2. Dosyaya çift tıklayarak herhangi bir modern tarayıcıda (Chrome, Edge, Safari, Firefox) açın.

---

## 👤 Geliştirici

**Batuhan Bayatlı**  
🔗 LinkedIn: [linkedin.com/in/batuhanbayatlı](https://www.linkedin.com/in/batuhanbayatlı)

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır.
