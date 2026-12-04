# E-Commerce Chatbot

**E-ticaret müşteri desteği için web tabanlı sohbet uygulaması**

Python ve FastAPI ile geliştirilen bu ekip projesi, kullanıcıların doğal dilde sipariş durumunu sorgulamasını, iade bilgilerine ulaşmasını ve ürün önerileri almasını amaçlayan bir prototiptir.

Bu depo, [orijinal ekip projesinin](https://github.com/nisaakarttal/chatbot) kişisel portföy amacıyla oluşturulmuş fork'udur.

## Özellikler

- Sipariş numarası üzerinden sipariş durumu sorgulama
- İade durumunu ve tarihini görüntüleme
- Örnek ürün önerileri sunma
- Türkçe kullanıcı mesajlarını normalleştirme ve anahtar kelime tabanlı yönlendirme
- Sohbet akışında sipariş numarası isteme
- Anlaşılamayan mesajlar için geri dönüş yanıtı
- JSON tabanlı veri kullanımı ve web arayüzü

## Teknolojiler

| Alan | Teknolojiler |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn |
| Frontend | HTML, CSS, JavaScript |
| Veri | JSON |
| Test ve dokümantasyon | JSON test veri seti, TXT test senaryoları, manuel test ve QA kontrol listeleri |
| Geliştirme araçları | Git, GitHub |

> Projenin ilk açıklamasında OpenAI entegrasyonu yer almaktadır. OpenAI paketi bağımlılıklar arasında bulunsa da mevcut sohbet motoru kural ve anahtar kelime tabanlı çalışmaktadır. Aktif bir OpenAI API entegrasyonu bu sürümde doğrulanmamıştır.

## Kişisel katkım — Test ve kalite güvencesi (QA)

Ekip çalışmasında JSON ve TXT tabanlı test süreçlerinden sorumluydum. Projenin test kapsamı aşağıdaki başlıkları içeriyor:

- Sipariş, iade ve ürün önerisi akışlarına yönelik normal test senaryoları
- Boş mesaj, geçersiz sipariş numarası ve alakasız kullanıcı girdileri gibi sınır durumları (edge cases)
- JSON test verilerinde beklenen kullanıcı niyeti ve yanıt içeriğinin tanımlanması
- Veri yapılarının doğrulanması, manuel test ve yanıt kalitesinin değerlendirilmesi
- Test planı, test senaryoları ve QA kontrol listesi ile dokümantasyon

### Test dokümanları

| Dosya | İçerik |
| --- | --- |
| [Test veri seti](test/dataset.json) | Kullanıcı girdileri, beklenen niyetler ve yanıt içerikleri |
| [Test planı](docs/test_plan.txt) | Test kapsamı, yöntemleri ve hedef başarı kriterleri |
| [Test senaryoları](docs/test_cases.txt) | Normal ve sınır durum senaryoları |
| [Veri doğrulama](docs/data_validation.txt) | JSON yapısı ve veri tipi kontrolleri |
| [Backend testleri](docs/backend_test.txt) | Sipariş sorgusu ve hatalı girdi kontrolleri |
| [Yanıt değerlendirmesi](docs/ai_evaluation.txt) | Örnek yanıt kalitesi değerlendirmeleri |
| [QA kontrol listesi](docs/qa_checklist.txt) | Yanıt doğruluğu, anlaşılabilirlik ve hata yönetimi |

Bu dokümanlar manuel test yaklaşımını ve beklenen davranışları tanımlar; otomatik testlerin çalıştırıldığı veya tüm başarı hedeflerinin karşılandığı iddia edilmemektedir.

## Sistem mimarisi

```mermaid
flowchart LR
    A[Kullanıcı] --> B[Web arayüzü]
    B --> C[FastAPI /api/chat]
    C --> D[Sohbet motoru]
    D --> E[JSON verileri]
    E --> D
    D --> C
    C --> B
```

## Proje yapısı

```text
chatbot/
├── docs/              # Test ve proje dokümantasyonu
├── frontend/          # HTML, CSS, JavaScript ve JSON verileri
├── models/            # Model dosyaları
├── routes/            # API yönlendirmeleri
├── services/          # Sohbet motoru
├── test/              # JSON test veri seti
├── utils/             # Yardımcı bileşenler
├── main.py            # FastAPI giriş noktası
└── requirements.txt   # Python bağımlılıkları
```

## Kurulum ve çalıştırma

Python 3 ve Git kurulu olmalıdır.

```bash
git clone https://github.com/meltemavci7/chatbot.git
cd chatbot
python -m venv .venv
```

Sanal ortamı etkinleştirin:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Bağımlılıkları kurun ve sunucuyu başlatın:

```bash
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

- Web arayüzü: http://127.0.0.1:8000
- API dokümantasyonu (Swagger UI): http://127.0.0.1:8000/docs

### Örnek kullanım

Sohbet ekranına **"Siparişim nerede?"**, **"İade durumumu öğrenmek istiyorum"** veya **"Ürün öner"** yazabilirsiniz. Sipariş ve iade sorgularında uygulama sipariş numarası ister.

## Ekip ve görev dağılımı

| Ekip üyesi | Görev |
| --- | --- |
| Hayrunnisa Kartal | Backend geliştirme ve OpenAI entegrasyonu (ekip görev dağılımı) |
| Lamia Yılmaz | Frontend geliştirme |
| Meltem Avcı | JSON ve TXT test süreçleri |

## Gelecek geliştirmeler

- Otomatik API testleri ve test raporlama
- Kullanıcı bazlı sohbet durumu ve oturum yönetimi
- Kullanıcı giriş sistemi ve sohbet geçmişi
- OpenAI API entegrasyonunun tamamlanması ve doğrulanması
- Çoklu dil ve sesli sohbet desteği
- Üretim ortamı için güvenlik ve hata yönetiminin iyileştirilmesi

## English summary

A web-based e-commerce support chatbot prototype built collaboratively with Python, FastAPI, JavaScript and JSON. The current implementation supports rule-based order tracking, return inquiries and example product recommendations.

**My role:** JSON/TXT testing and QA documentation, including test datasets, normal and edge-case scenarios, expected responses and data validation.

**Original repository:** [nisaakarttal/chatbot](https://github.com/nisaakarttal/chatbot)

---

Eğitim ve geliştirme amacıyla hazırlanmış bir ekip projesidir. Bu portföy kopyası, orijinal ekip çalışmasını ve katkı sahiplerini korur.
