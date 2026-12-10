# bATS — Yükle • Düzelt • Puanla

**İnsan Onaylı (Human-in-the-Loop) ve İstemci Taraflı (Client-Side) ATS & Aday Havuzu Analiz Aracı**

🌐 **Canlı Uygulama:** [https://b-ats-q54a.vercel.app/](https://b-ats-q54a.vercel.app/)

---

## Nedir?

Klasik Aday Takip Sistemleri (ATS), özgeçmişleri arka planda otomatik olarak ayrıştırırken format hataları nedeniyle aday verilerini yanlış okuyabilir ve adayları hatalı biçimde eleyebilir. **bATS**, bu "kara kutu" yaklaşımını tersine çevirir:

> *"Model ayırsın, sen kontrol et, sistem puanlasın. Uydurma yok, sürpriz yok."*

## Öne Çıkan Özellikler

* **100% Tarayıcı Tabanlı ve Gizlilik Odaklı:** PDF (`PDF.js`), DOCX (`Mammoth.js`) ve TXT dosyaları hiçbir sunucuya gönderilmeden doğrudan kullanıcının tarayıcısında ayrıştırılır.
* **3 Adımlı İnsan Onaylı Akış:**
  1. **Yükle:** Tekli veya çoklu CV yükleme ya da ham metin yapıştırma.
  2. **Kontrol & Düzelt:** Ayrıştırılan alanları **Yeşil (Emin)**, **Sarı (Kontrol Et)** ve **Kırmızı (Emin Değil)** güven rozetleriyle inceleme, düzenleme ve eksikleri tamamlama.
  3. **Puan & Öneri:** Onaylanmış ve kanıta dayalı veri üzerinden 100 üzerinden ağırlıklı ATS puanlaması.
* **Çoklu Aday Havuzu & Dinamik İşveren Sorgu Motoru:**
  * Birden fazla CV'yi tek seferde ayrıştırıp aday havuzuna aktarma.
  * `VE / VEYA` mantığıyla pozisyon, yetenek, dil seviyesi, sertifika ve lokasyon bazlı deneyim süresi (ör. `Tokyo:5`, `Japonya >= 10 yıl`) sorgulama ve bonus puanlama.
* **İlan Uyumu Karşılaştırması:** İş ilanı metni ile adayın onaylı profilini ünvan, yetenek, deneyim süresi, eğitim ve dil/sertifika kriterleri üzerinden yüzdelik olarak eşleştirme.
* **Sektörel Taksonomi:** Yazılım, finans, muhasebe, kalite kontrol ve sigortacılık (`SEGEM`, `Aktüerya`, `Reasürans`, `Underwriting`, `Hasar`, `Poliçe` vb.) terimlerini standartlaştıran yerleşik kelime sözlüğü.

## Kurulum ve Kullanım

Herhangi bir derleme (build) adımı veya harici sunucu kurulumu gerektirmez:

1. Canlı sürümü doğrudan [b-ats-q54a.vercel.app](https://b-ats-q54a.vercel.app/) adresinden açın.
2. Yerelde çalıştırmak için `index.html` dosyasını indirip herhangi bir modern web tarayıcısında açmanız yeterlidir.

## Teknoloji Yığını

* **Arayüz:** Saf HTML5, CSS3 (Editoryal Tipografi: *Playfair Display* & *Inter*)
* **Mantık & Ayrıştırma:** Vanilla JavaScript (ES5/ES6 uyumlu)
* **Dosya Okuma:** `PDF.js` (v3.11.174) & `Mammoth.js` (v1.6.0)

---

## Geliştirici

**Batuhan Bayatlı**  
🔗 LinkedIn: [linkedin.com/in/batuhanbayatlı](https://www.linkedin.com/in/batuhanbayatlı)

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır.
