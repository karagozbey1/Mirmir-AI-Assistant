# Mırmır — Üç Boyutlu Yapay Zeka Destekli Kişisel Asistan

![Flutter](https://img.shields.io/badge/Flutter-Dart_3.10+-02569B?style=flat-square&logo=flutter&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Asenkron_REST-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Gunicorn_+_Uvicorn-2496ED?style=flat-square&logo=docker&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-Offline_3D_GLB-111111?style=flat-square&logo=threedotjs&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-20_Test_Paketi-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

> **Erişim ve Şeffaflık Notu:** Mırmır canlı ve ticari bir ürün olarak geliştirildiği için kaynak kodları özel bir depoda tutulmaktadır. Bu doküman, uygulamanın sistem mimarisini, veritabanı tasarımını, güvenlik mekanizmalarını ve öne çıkan mühendislik kararlarını şeffaf biçimde incelemek isteyen geliştiriciler ve teknik yöneticiler için hazırlanmıştır.

---

## Proje Özeti ve Çözdüğü Problem

Günlük hayatı düzenlemek isteyen kullanıcılar takvim, görev yöneticisi, bütçe uygulaması, alışveriş listesi ve not defteri arasında sürekli geçiş yapmak ve her alana elle veri girmek zorunda kalır. Mırmır, bu parçalı deneyimi etkileşimli bir üç boyutlu sanal kedi arayüzü altında tek akışta birleştiren çapraz platform mobil kişisel asistan uygulamasıdır. Uygulama; görev ve etkinlik planlama, kişisel bütçe, borç ve birikim takibi, fiş okuma, alışveriş, kontrol ve istek listeleri, su ve kalori takibi ile kişisel hafıza yönetimini aynı sistem çatısında toplar.

Sistemin temel mühendislik yaklaşımı, kullanıcı girdilerini zahmetsiz biçimde yapılandırılmış verilere dönüştürürken veri bütünlüğünü yapay zekanın inisiyatifine bırakmamaktır. Kullanıcılar metin yazarak, sesli komut vererek veya fiş fotoğrafı yükleyerek sisteme girdi sağlar. Arka uç bu girdilerden yapılandırılmış aksiyonlar çıkarır; güven skoru yüksek işlemleri doğrudan uygular, belirsiz veya riskli kayıtları ise kullanıcının onay kutusuna yönlendirir. İstemci katmanı Flutter ile, arka uç katmanı ise FastAPI ve PostgreSQL `pgvector` uzantısı üzerinde tamamen durumsuz ve asenkron bir REST mimarisiyle inşa edilmiştir.

---

## Sistem Mimarisi ve Katman Tasarımı

Proje, monorepo düzeninde iki ana uygulamadan oluşur. Arka uç tarafı Python 3.11 üzerinde çalışan katmanlı bir FastAPI servisi olarak kurgulanmıştır; mobil istemci tarafı ise 118 Dart dosyasından oluşan özellik ve katman hibrit yapısında bir Flutter uygulamasıdır. İki katman arasındaki tüm veri alışverişi durumsuz REST HTTP ve JSON sözleşmeleri, dosya yükleme uç noktaları ve ikili ses yanıtları üzerinden yürür. Kod tabanında WebSocket veya Server-Sent Events bağlantısı bulunmaz; ön plan hatırlatma bildirimleri Firebase Cloud Messaging dinleyicisi ve uygulama açıkken 30 saniyede bir çalışan periyodik yoklama mekanizmasıyla teslim edilir.

```mermaid
flowchart TB
    subgraph Mobil["Flutter Mobil İstemci — 118 Dart Dosyası"]
        UI["Riverpod ve GoRouter Arayüz Katmanı"]
        Sahne3D["Çevrimdışı Three.js WebView Köprüsü\n384 KB Parçalı GLB ve PNG Geri Dönüş"]
        VAD["İstemci Ses Aktivite Motoru\n16 kHz PCM ve 400 ms Ön Tampon"]
        NativeAuth["Yerel Kimlik Katmanı\niOS Swift CryptoKit ve Google Sign-In"]
        Ag["Dio Ağ İstemcisi\nTek Uçuşlu 401 Token Yenileme Kilidi"]
    end

    subgraph Sunucu["FastAPI Arka Uç — Python 3.11 / Gunicorn ve 2 Uvicorn Worker"]
        API["20 Aktif REST Router\nSlowAPI Hız Sınırı ve CSRF Koruması"]
        Servis["27 Servis Modülü\nAI Guard, TTS, Ses Geçidi ve Abonelik"]
        Isci["Arka Plan Hatırlatma İşçisi\nPostgreSQL Advisory Lock Lider Seçimi"]
        Repo["18 Repository Modülü\nSQLAlchemy 2.0 Async ve SQL Koruması"]
    end

    subgraph Depolama["Veri ve Nesne Depolama"]
        PG[("PostgreSQL 16 ve pgvector\n25 ORM Tablosu ve 1536 Boyutlu Vektör")]
        S3[("S3 Uyumlu Nesne Depolama\nGeçici AES-256-GCM Şifreli Fişler")]
    end

    subgraph Harici["Harici Servis Entegrasyonları"]
        OpenAI["OpenAI API\nGPT-4o-mini, Whisper-1, TTS-1, Embeddings"]
        FCM["Firebase Cloud Messaging\nAnlık Push Bildirimleri"]
        RC["RevenueCat API ve Webhook\nFail-Closed Abonelik Doğrulama"]
    end

    Mobil -->|"HTTPS REST ve Bearer JWT"| API
    API --> Servis
    Servis --> Repo
    Isci --> PG
    Repo --> PG
    Servis --> S3
    Servis --> OpenAI
    Servis --> FCM
    Servis <--> RC
```

Arka uç katmanında sorumluluklar kesin sınırlarla ayrılmıştır. `server.py` dosyası yalnızca uygulama fabrikasını, ara katman kayıtlarını, genel hata yakalayıcıları ve yaşam döngüsü yönetimini üstlenir. `api` klasöründeki 21 modül yalnızca HTTP isteklerini karşılayıp bağımlılık enjeksiyonunu gerçekleştirir; bu yönlendiricilerin 20 tanesi `/api` öneki altında üretimde aktif olarak çalışırken, hata ayıklama yönlendiricisi yalnızca geliştirme ortamında devreye alınır. İş kuralları, yapay zeka yönlendirmesi ve abonelik mantığı 27 modülden oluşan `services` katmanında yaşar. Veritabanı sorguları 18 modüllük `repositories` katmanında, ORM ve Pydantic tanımları 9 modüllük `models` katmanında, dış servis istemcileri ise 8 modüllük `infrastructure` katmanında izole edilir.

```mermaid
pie showData
    title Arka Uç Kod Tabanı Modül Dağılımı — Toplam 83 Modül
    "Services — İş Kuralları ve AI" : 27
    "API — HTTP Router Katmanı" : 21
    "Repositories — Veri Erişim" : 18
    "Models — ORM ve Pydantic" : 9
    "Infrastructure — Dış İstemciler" : 8
```

Mobil istemcide `GoRouter` ana rotası doğrudan etkileşimli üç boyutlu kedi odasını açar; bugün, planlar, bütçe, sağlık, listeler, profil, mağaza, fiş tarama ve arama ekranları bu odanın üzerine geri dönüşlü bir çerçeve yapısıyla yerleşir. Üç boyutlu sahneyi yöneten `Cat3dView` bileşeni, yerel olarak gömülmüş `three.min.js` ve `GLTFLoader.js` betiklerini tek bir HTML belgesi içinde birleştirerek WebView ortamına yükler. Ardından `mirmir_cat.glb` üç boyutlu modeli 384 kilobaytlık base64 parçalar halinde JavaScript katmanına aktarılır. Bu tasarım sayesinde uygulama herhangi bir harici CDN veya CORS bağımlılığı olmadan çevrimdışı üç boyutlu sahne çalıştırır; cihazın WebGL desteği yetersiz kalırsa veya sahne zaman aşımına uğrarsa sistem kullanıcıya hata göstermeden PNG görsel görünümüne geçiş yapar.

---

## Yapay Zeka Aksiyon Yönlendirici ve Çift Uçlu Ses Hattı

Mırmır, büyük dil modellerinin ürettiği yanıtları hiçbir zaman doğrudan veritabanına yazmaz. Metin, ses veya fiş görüntüsünden gelen her kullanıcı girdisi, katı doğrulama katmanlarından ve güven eşiği mekanizmasından geçirilerek işlenir. Süreç genelinde tek bir paylaşımlı `AsyncOpenAI` istemcisi kullanılır; bu istemci 60 saniyelik zaman aşımı ve iki tekrar deneme politikasıyla `gpt-4o-mini` modeline bağlanır.

```mermaid
flowchart LR
    Girdi["Kullanıcı Girdisi\nMetin, Ses veya Fiş"] --> Ayrim{"Girdi Türü"}
    Ayrim -->|"Ses Kaydı"| SesHatti["İstemci 16 kHz VAD ve\nSunucu NumPy FFT/ZCR Geçidi"]
    Ayrim -->|"Fiş Görseli"| FisHatti["Pillow 8 MB ve 20 MP Kontrolü\nGeçici AES-256-GCM S3 Yükleme"]
    Ayrim -->|"Metin"| LLM

    SesHatti -->|"Whisper verbose_json\nSegment Halüsinasyon Filtresi"| LLM["OpenAI gpt-4o-mini\nYapılandırılmış JSON Çıkarımı"]
    FisHatti -->|"OpenAI Vision\nSıfır Sıcaklık Çıkarımı"| LLM

    LLM --> Denetim["Katı Pydantic Şemaları\nDecimal Finansal Kontrol ve AI Guard"]
    Denetim --> Skor{"Güven Skoru Değerlendirmesi"}

    Skor -->|"0.85 ve Üzeri"| Otomatik["Otomatik Uygulama\nAtomik Veritabanı Yazımı"]
    Skor -->|"0.60 ile 0.84 Arası"| Onay["Onay Kutusuna Yönlendirme\ninbox_items Kaydı"]
    Skor -->|"0.60 Altı"| Netlestir["Kullanıcıdan Netleştirme İsteme\nVeri Değişikliği Yapılmaz"]

    Otomatik --> Vektor["Arka Plan Görevi\nEksik pgvector Embedding Tamamlama"]
```

Sesli etkileşim tarafında gereksiz API maliyetini ve boş kayıtlardan doğan Whisper halüsinasyonlarını engellemek için çift uçlu bir sinyal işleme hattı kurulmuştur. Flutter istemcisinde `record` paketiyle yakalanan 16 kHz ham PCM akışı üzerinde 300 ile 3000 Hz arası bant geçiren filtre, sıfır geçiş oranı, tepe faktörü ve 400 milisaniyelik bellek içi ön kayıt halka tamponu içeren uyarlanabilir bir ses aktivite algılayıcısı çalışır. Kayıt sunucuya ulaştığında olay döngüsünü bloklamamak için ayrı iş parçacığında çalışan vektörize NumPy FFT ve ZCR geçidi sesi yeniden doğrular. Ardından `whisper-1` modeli `verbose_json` biçiminde ve sıfır sıcaklıkta çağrılır; dönen her segmentin konuşmama olasılığı, ortalama log olasılığı ve sıkıştırma oranı denetlenerek gürültü kaynaklı hatalı metinler elenir.

Sesli yanıt sentezi `aiohttp` paylaşımlı bağlantı havuzu üzerinden OpenAI `tts-1` ve `nova` sesiyle en fazla 300 karakter sınırında gerçekleştirilir. Üretilen ses dosyaları kullanıcı kimliğinin SHA-256 özetiyle izole edilen klasörlerde atomik dosya değişimiyle saklanır; disk önbelleği kullanıcı başına en fazla 500 dosya ve 7 gün ömürle sınırlandırılır. Ücretsiz plandaki kullanıcılar günlük sınırlı canlı örnek veya yerel statik ses klipleriyle karşılanır.

Kişisel hafıza araması ise OpenAI `text-embedding-3-small` modeliyle üretilen 1536 boyutlu vektörlerin PostgreSQL `pgvector` sütununda saklanmasıyla çalışır. Sorgular 0.35 benzerlik eşiğiyle kosinüs uzaklığı üzerinden yürütülür. Sohbet yanıt süresini uzatmamak için eksik hafıza vektörleri FastAPI arka plan görevleriyle sonradan doldurulur; vektör henüz hazır değilse veya harici API erişilemez durumdaysa arama motoru kesintisiz biçimde `ILIKE` anahtar kelime sorgusuna geçiş yapar.

---

## Veritabanı Mimarisi ve Veri Tutarlılığı

Veri katmanı PostgreSQL 16 ve `pgvector` uzantısı üzerinde, SQLAlchemy 2.0 asenkron motoru ve `asyncpg` sürücüsüyle yönetilir. Bağlantı havuzu 20 kalıcı bağlantı ve 30 taşma kapasitesiyle, bağlantı ön kontrolü açık ve 1800 saniyelik yenileme süresiyle yapılandırılmıştır. Uygulama başlangıcında `pgvector` uzantısı ve 25 ORM tablosu oluşturulur; ardından şema güncellemeleri her biri kendi işlem bloğunda yürüyen idempotent DDL ifadeleriyle uygulanır.

```mermaid
erDiagram
    USERS ||--o{ REFRESH_TOKENS : "oturum zinciri"
    USERS ||--o{ SUBSCRIPTIONS : "abonelik durumu"
    USERS ||--o{ MEMORIES : "pgvector hafiza"
    USERS ||--o{ EVENTS_TASKS : "CRON planlama"
    USERS ||--o{ RECEIPTS : "sifreli fis tarama"
    USERS ||--o{ TRANSACTIONS : "finans hareketi"
    USERS ||--o{ INBOX_ITEMS : "yapay zeka onayi"
    USERS ||--o{ OPERATIONS : "idempotency kilidi"
    RECEIPTS ||--o{ TRANSACTIONS : "tek islemle onay"

    USERS {
        uuid id PK
        jsonb cat
        jsonb preferences
        array owned_items
    }
    REFRESH_TOKENS {
        string token_hash UK
        string parent_token_hash
        string replaced_by_hash
    }
    MEMORIES {
        vector embedding_1536
        jsonb structured_data
        timestamp deleted_at
    }
    RECEIPTS {
        string status
        jsonb items
        boolean raw_image_recoverable
    }
    OPERATIONS {
        string key UK
        jsonb result
    }
```

Tüm kullanıcı tablolarında UUID metin birincil anahtarları ve `users` tablosuna kademeli silme ilişkisi yer alır. Veri katmanındaki tutarlılık ve güvenlik kararları şu mekanizmalar üzerine kurulmuştur:

- **SQL Enjeksiyon Korumalı Dinamik Sorgu Çevirisi:** `BaseRepository` sınıfı mantıksal operatörleri ve noktalı JSONB yollarını parametreli PostgreSQL sorgularına çevirir. Dinamik tablo, kolon ve JSONB anahtar isimleri yalnızca güvenli tanımlayıcı düzenli ifadesinden geçtikten sonra SQL cümlesine kabul edilir.
- **Atomik JSONB Birleştirme:** Kullanıcı tercihleri sütununda sağlık, seri, kota ve güvenlik anahtarlarının eşzamanlı isteklerde birbirini ezmesini engellemek için tüm güncellemeler PostgreSQL atomik JSONB birleştirme operatörüyle delta yaması olarak uygulanır.
- **Çoklu İşçide Lider Seçimi:** Gunicorn iki ayrı işçi süreciyle çalıştığı için arka plan hatırlatma işçisi her döngüde `pg_try_advisory_lock` çağrısıyla tek bir lider seçer. Bildirim tablosundaki kullanıcı ve tekilleştirme anahtarı kısıtı, aynı hatırlatmanın mükerrer gönderilmesini veritabanı seviyesinde imkansız kılar.
- **Çok Tablolu Atomik İşlemler:** Fiş onaylama süreci tek bir veritabanı işlemi içinde fiş durumunu onaylıya çevirir ve fişteki tüm kalemleri harcama tablosuna yazar. KVKK kapsamındaki hesap silme akışı ise 24 kullanıcı tablosunu çocuk kayıtlardan başlayarak tek işlem bloğunda temizler.

| Veri Alanı | Tablo Sayısı | Kapsanan Tablolar | Temel Veri Tasarımı |
| :--- | :---: | :--- | :--- |
| Kimlik ve Abonelik | 6 | `users`, `user_preferences`, `google_identities`, `refresh_tokens`, `session_limits`, `subscriptions` | Yalnızca SHA-256 özeti saklanan token zinciri, atomik JSONB tercih yaması ve zaman damgalı abonelik kaydı |
| Sohbet ve Hafıza | 3 | `messages`, `memories`, `people` | 1536 boyutlu kosinüs uzaklığı araması, yumuşak silme ve kullanıcı bazlı tekil kişi indeksleri |
| Planlama ve Listeler | 7 | `events`, `tasks`, `reminders`, `shopping_items`, `wishlist_items`, `checklists`, `checklist_items` | `croniter` tabanlı tekrar kuralları, `ZoneInfo` saat dilimi doğrulaması ve kademeli alt öğe silme |
| Finans ve Fişler | 5 | `transactions`, `budgets`, `debts`, `savings_goals`, `receipts` | Ay ve kategori bazlı tekil bütçe kısıtı, `Decimal` yuvarlama kuralı ve tek işlemli fiş onayı |
| Onay ve Sistem | 4 | `inbox_items`, `notifications`, `device_tokens`, `operations` | Güven skorlu onay kayıtları, bildirim tekilleştirme anahtarı ve webhook idempotency kilidi |

---

## Güvenlik, Kimlik Doğrulama ve Sıfır Kalıcılık Gizliliği

Uygulamanın güvenlik mimarisi varsayılan olarak kapalı kalacak biçimde tasarlanmıştır. Üretim ortamı etkinleştirildiğinde HTTPS yönlendirmesi, güvenli çerez bayrakları ve en az 32 karakter uzunluğunda `JWT_SIGNING_KEY` ile `AD_REWARD_SECRET` anahtarları zorunlu tutulur; bu koşullar sağlanmazsa sunucu başlangıç aşamasında hata fırlatarak açılmayı reddeder. Aynı ortamda hata ayıklama uç noktaları hiç kaydedilmez ve mobil istemcideki tüm simülasyon modları otomatik olarak kapanır.

### Fiş Görüntüsü Sıfır Kalıcılık Akışı

Kullanıcıların yüklediği fiş fotoğrafları kalıcı olarak depolanmaz ve bulut ortamında düz metin halinde bekletilmez. Görsel yüklendiği anda doğrulanır, tek kullanımlık anahtarla şifrelenir ve yapay zeka çıkarımı biter bitmez hem şifreleme anahtarı bellekten düşürülür hem de nesne buluttan kalıcı olarak silinir.

```mermaid
sequenceDiagram
    autonumber
    participant Mobil as Flutter İstemci
    participant Servis as FastAPI Fiş Servisi
    participant S3 as S3 Nesne Depolama
    participant Vision as OpenAI Vision
    participant DB as PostgreSQL

    Mobil->>Servis: Fiş görseli gönderir — en fazla 8 MB
    Servis->>Servis: Pillow ile JPG, PNG, WebP ve 20 MP sınırını doğrular
    Servis->>Servis: Tek kullanımlık 256 bit anahtar üretir ve AES-256-GCM ile şifreler
    Servis->>S3: Kullanıcı kimliğine bağlı AAD ile şifreli nesneyi geçici yükler
    Servis->>Vision: Fiş kalemlerini yapılandırılmış JSON olarak çıkarır
    Vision-->>Servis: Ürün listesi ve Decimal toplam tutarı döner
    Servis->>S3: finally bloğunda nesneyi siler ve anahtarı bellekten düşürür
    Servis->>DB: Fişi PENDING durumunda kaydeder ve ham görseli kurtarılamaz işaretler
    Servis-->>Mobil: Kullanıcı önizlemesini döner
    Mobil->>Servis: Onay isteği gönderir
    Servis->>DB: Tek işlemde CONFIRMED günceller ve tüm harcama satırlarını yazar
```

### Katman Bazlı Güvenlik Kontrolleri

- **Oturum ve Token Rotasyonu:** Sunucu, 15 dakika geçerli HS256 imzalı erişim JWT belirteçleri üretir. Yenileme belirteçleri 365 gün ömürlüdür ve veritabanında yalnızca SHA-256 özetleri tutulur. Her yenilemede eski belirteç atomik biçimde geçersiz kılınarak yenisiyle zincirlenir; eşzamanlı yenileme yarışında sunucu 409 çakışma hatası döner. Mobil istemcideki Dio ara katmanı ise paralel gelen 401 yanıtlarını tek yenileme isteğinde toplayan tek uçuşlu kilitle oturum kopmasını engeller.
- **Native Apple ve Google Kimlik Doğrulama:** Google OAuth2 kimlik belirteçleri sunucu tarafında arka iş parçacığında doğrulanır. iOS tarafında `AppDelegate.swift` içinde `AuthenticationServices` ve `CryptoKit` kullanılarak SHA-256 nonce üreten özel bir `FlutterMethodChannel` kurulmuştur. Sunucu tarafı Apple JWKS anahtarlarını 1 saatlik bellek içi önbellekle ve bilinmeyen anahtar kimliği durumunda 60 saniye hız sınırlı yenilemeyle RS256 üzerinden doğrular.
- **IDOR ve CSRF Koruması:** Anonim oturumu bir Google veya Apple hesabına bağlayan uç noktalar, istek gövdesindeki kullanıcı kimliğine doğrudan güvenmez; mevcut oturumdaki kriptografik olarak doğrulanmış kimlikle eşleşmiyorsa isteği 403 hatasıyla reddeder. Çerez kullanan istemcilerde yazma istekleri için kaynak başlığı kontrolü ve HMAC-SHA256 türetilmiş CSRF belirteci sabit zamanlı karşılaştırmayla doğrulanır.
- **Abonelik ve Webhook Güvenliği:** Sistemde klasik yönetici rolleri yerine kiracı izolasyonu ve ücretsiz, Pro veya beş günlük deneme kademesi üzerinden yetkilendirme uygulanır. Abonelik senkronizasyonu doğrudan RevenueCat REST API'sine fail-closed sorgu atarak doğrulanır. Webhook uç noktası sabit zamanlı yetki kontrolü, `operations` tablosunda atomik olay kimliği kilidi ve olay zaman damgası karşılaştırmasıyla gecikmiş veya sıra dışı bildirimlerin abonelik durumunu bozmasını önler.
- **Girdi, Hız Sınırı, Log Maskeleme ve KVKK:** Tüm Pydantic girdi modelleri bilinmeyen alanları reddedecek ve finansal hesapları `Decimal` hassasiyetiyle işleyecek şekilde ortak bir taban sınıftan türetilir. Dakikada 300 istekli genel hız sınırı ve saatlik oturum limiti, yalnızca güvenilir proxy ağlarından gelen başlıkların geriye doğru taranmasıyla çözülen gerçek istemci IP adreslerine uygulanır. Kök günlükleyiciye bağlı `RedactingFilter` sınıfı JWT belirteçlerini, şifreleri ve e-posta adreslerini loglara yazılmadan maskeler. Ödüllü reklam akışları ise 300 saniye ömürlü, 30 saniye bekleme süreli ve günlük 3 hakla sınırlı HMAC-SHA256 imzalı tek kullanımlık nonce ile tekrar oynatma saldırılarına karşı korunur. Kullanıcılar tüm verilerini dışa aktarabilir veya tek onayla 24 tablo ile diskteki ses önbelleğinin kalıcı olarak silinmesini başlatabilir.

---

## Teknik Kod Tabanı Raporu ve Doğrulanmış Teknoloji Yığını

Aşağıdaki metrikler ve teknoloji listesi, depodaki kaynak dosyalar, bağımlılık tanımları ve yapılandırma dosyaları doğrudan incelenerek yalnızca kod tabanında aktif olarak kullanılan bileşenleri içerecek şekilde çıkarılmıştır.

| Ölçüt | Doğrulanmış Değer | Teknik Açıklama |
| :--- | :---: | :--- |
| Arka Uç Modül Sayısı | 83 Modül | 21 API, 27 Service, 18 Repository, 9 Model ve 8 Infrastructure modülü |
| Mobil İstemci Boyutu | 118 Dart Dosyası | Riverpod durum yönetimi, GoRouter ve çevrimdışı 3D WebView mimarisi |
| Veritabanı Şeması | 25 ORM Tablosu | PostgreSQL 16, `pgvector` vektör sütunu ve kademeli silme ilişkileri |
| Aktif API Yüzeyi | 20 REST Router | Durumsuz HTTP/JSON uç noktaları ve üretimde kapalı hata ayıklama rotası |
| Otomatik Test Altyapısı | 20 Pytest Paketi | Güvenlik, sözleşme, veritabanı, webhook ve regresyon testleri; 2 paralel worker |
| Üretim Çalışma Yapısı | 2 Gunicorn Worker | `UvicornWorker` ile asenkron işlem, 20 kalıcı ve 30 taşma DB bağlantısı |

| Mimari Katman | Aktif Kullanılan Teknolojiler |
| :--- | :--- |
| Mobil Çapraz Platform | Flutter, Dart 3.10.1, Riverpod, GoRouter, Dio, FlutterSecureStorage, Record, JustAudio, ImagePicker, WebView Flutter, Three.js ve GLTFLoader |
| Yerel Platform Katmanı | iOS Swift ile AuthenticationServices, CryptoKit ve FlutterMethodChannel; Android Kotlin, Gradle Kotlin DSL ve Java 17 |
| Arka Uç ve Sunucu | Python 3.11, FastAPI, Starlette, Gunicorn, Uvicorn, Pydantic v2, Aiohttp, Httpx, Croniter, SlowAPI ve PyJWT |
| Veritabanı ve Arama | PostgreSQL 16, `pgvector`, SQLAlchemy 2.0 Async ve Asyncpg |
| Yapay Zeka ve Medya | OpenAI GPT-4o-mini, Whisper-1, TTS-1, Text-Embedding-3-Small, Pillow ve NumPy FFT/ZCR |
| Bulut, Ödeme ve Bildirim | S3 Uyumlu Depolama için Boto3 ve AES-256-GCM, Firebase Cloud Messaging, Google Auth ve RevenueCat |
| Konteyner ve Test | Docker, Docker Compose, Render, Pytest ve Pytest-xdist |

---

## Uygulama Vitrini

> Ekran görüntüleri `assets/screenshots/` dizinine eklendiğinde aşağıdaki vitrin tablosu GitHub üzerinde otomatik olarak görüntülenecektir.

| Üç Boyutlu Oda ve Asistan | Sesli Komut ve Onay Kutusu | Fiş Tarama ve Bütçe | Planlar ve Sağlık Takibi |
| :---: | :---: | :---: | :---: |
| ![3D Kedi Odası](assets/screenshots/home_3d.png) | ![Sohbet ve Onay Kutusu](assets/screenshots/chat_inbox.png) | ![Fiş Tarama ve Bütçe](assets/screenshots/receipt_budget.png) | ![Planlar ve Sağlık](assets/screenshots/plans_health.png) |
| Çevrimdışı Three.js GLB sahnesi | Çift uçlu VAD ve onay akışı | Şifreli fiş tarama ve bütçe takibi | CRON tekrarlar ile su ve kalori takibi |

---

## Altyapı ve Çalıştırma Referansı

Arka uç servisi `python:3.11-slim` tabanlı Docker imajı üzerinde `gunicorn` ve iki adet `UvicornWorker` ile 8000 portunda çalışır. Yerel geliştirme ortamı, kalıcı veri hacmine ve sağlık kontrolüne sahip `pgvector/pgvector:pg16` servisini backend konteynerine bağlayan Docker Compose dosyasıyla tek komutta ayağa kalkar.

```bash
# PostgreSQL 16 pgvector veritabanını ve FastAPI servisini başlatma
docker compose up --build -d

# 20 test paketini paralel iki işçiyle çalıştırma
pytest -n 2 --dist loadscope
```

---

**Geliştiren:** Yusuf Karagöz — Yazılım Mühendisi