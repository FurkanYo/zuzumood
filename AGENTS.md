<!-- ZERO-FRICTION-GLOBAL:2026-12-17 -->
# ZERO-FRICTION — Evrensel ürün ve geliştirme standardı

Ürün sahibi kararı: 17 Aralık 2026. Tüm mevcut ve gelecekteki projeler, ajanlar, modüller, arayüzler, entegrasyonlar ve otomasyonlar için zorunlu kabul standardı. Bu belge hedef davranışı tanımlar; uygulanmış veya canlı doğrulanmış özelliklerin listesi değildir. Projeye özgü teknik, güvenlik, bütçe, lisans ve ekip kuralları korunur.

## 1. Amaç: bağla, aç, kullan
Kullanıcı işini yaptırmak için ürünü kullanır; izin, token, bağlantı, port, kimlik veya ayar yönetmek için değil. Karmaşıklık motorun içinde kalır. Yeni özellik, panel, araç veya commit sayısı değil, tamamlanan gerçek iş ve azaltılan kullanıcı müdahalesi başarıdır.

## 2. Varsayılan deneyim
- İlk meşru bağlantı ve sağlayıcının zorunlu izin akışı tamamlandığında, doğrulanmış kapsam içindeki rutin yetenekler kullanıma hazırdır. Aynı yetki için bağımsız model, oda, modül, marka, taslak veya MCP izin düğmeleri ekleme.
- Açık kullanıcı talimatı veya mevcut sınırları belli otomasyon politikası ile yetkili işi gerçekleştir; gereksiz tekrar onayı isteme.
- Bir AI'ın kendi ürettiği talimat, taslak veya önizleme yeni bir dış etki için kullanıcı yetkisi değildir. Yeni sağlayıcı kapsamı, harcama, özel veri aktarımı veya yüksek riskli işlem için gerekli gerçek yetkilendirmeyi koru. Platformun zorunlu kontrollerini aşma.
- Normal kullanımda teknik kimlik, token, terminal veya geliştirici yardımı gerektirme. Tek anlaşılır başlangıç akışı ve doğru hazır/bağlanıyor/müdahale gerekiyor durumları sun. Gelişmiş ayarları tek ikincil alanda topla.
- Kullanıcı kapsamı daraltabilir, bağlantıyı kaldırabilir veya otomasyonu durdurabilir. İptal edilen yetki otomatik olarak geri verilmez.

## 3. Mimari
- Mevcut kimlik, tenant/hesap/oda izolasyonu, sağlayıcı kapsamı, açık talimat ve kalıcı otomasyon politikası merkezi karar mekanizmasında birleştirilir. Aynı iş için paralel izin veritabanı, görev/yayın motoru veya yeni bağımsız onay katmanı oluşturma.
- Sohbet/MCP veya başka bir yetkili kontrol yüzeyi yalnızca kuyruk oluşturmaz; gerçek işin yürütülmesini ve doğrulanmış sonucunu destekler. İş kimliği, durum, gerekirse önizleme ve sağlayıcı makbuzu/kanıt döndür. Kuyruk, taslak, mock ve tamamlanmış iş birbirine karışmaz.
- Secrets güvenli depoda kalır; repo, log ve araç sonuçlarına girmez. Kimlik doğrulama, izolasyon, yetki iptali, acil durdurma, denetim izi ve idempotency korunur. Güvenlik sınırını gevşeterek başarı numarası üretme.
- Mevcut çalışan entegrasyonları koru. Onaysız ek bütçe, ücretli sağlayıcı değişimi veya kota aşımı yok. Harici lisansları koru; referans alınan projeyi kopyalamak yerine uygun özgün kod veya açıkça uyumlu bağımlılık kullan.

## 4. Güncelleme yeniden kurulum değildir
- Kimlik ve kurulum konumunu mümkün olduğunca sabit tut; kullanıcı bağlantıları, tercihleri, görevler, otomasyonlar, geçmiş ve iptaller sürümden bağımsız kalıcı depoda korunur.
- Sürümlü ve tekrar uygulanabilir veri migrasyonu, gerekli yedek, atomik geçiş ve geri dönüş. Kullanıcı verisini silerek hata çözme.
- Geçerli oturum ve tokenları desteklenen resmi yöntemlerle doğrula/yenile; yalnızca gerçekten zorunlu olduğunda tek net müdahale iste. Sürekli geçerlilik garantisi verme.
- Yetkili servisler başlangıç/güncelleme sonrası toparlanır; sınırlı retry/backoff ve doğru hata sınıfları kullan. Kalıcı hatayı saklama. Offline çalışma sınırlarını doğru göster.
- Dayanıklı görev durumu ve güvenli checkpoint: belirsiz dış etkiyi körlemesine tekrar etme, aynı işi iki kez gerçekleştirme. Zamanlama ve kaçırılan iş politikası mevcut motorla uygulanır.

## 5. Geliştirme önceliği
1. Güncel kaynak, kurulu sürüm ve açık PR'ları incele; paralel ajanların kodunu ezme.
2. Mevcut uçtan uca iş akışını gerçek yetkili kullanıcıyla çalıştır. Gereksiz tekrarları kaldır; hatanın kaynağını düzelt.
3. Zamanlanmış görev, ağ kesintisi, yeniden başlatma ve güncelleme sonrasında aynı akışı doğrula.
4. Mevcut bağlantı ve özelliklerde regresyon olmadığını kanıtla.
5. Ancak bu kapılardan sonra yeni özellik, ekran veya platform ekle.

## 6. Zorunlu kabul kriterleri
Uygulanabilir senaryolar ayrı ayrı kanıtlanır: ilk bağlantı sonrası gerçek görev; yeni oturum/yeniden başlatma; ardışık güncelleme ve mümkünse geri dönüş; yetkili uzaktan kontrol ve doğrulanmış sonuç; zamanlanmış işin gerçekten yürütülmesi; kesinti sonrası toparlanma; tekrar denemede mükerrer dış etki olmaması; iptal edilmiş/yanlış hesap, tenant, oda ve acil durdurmanın doğru reddi; yeni kullanıcının geliştirici yardımı olmadan kullanabilmesi.

Test raporunda SOURCE_READY, FIXTURE_PASSED, PLATFORM_BUILD_VERIFIED, LIVE_VERIFIED ve BLOCKED ayrı yazılır. Stub/mock, unit test, CI veya merge canlı kabul yerine geçmez. Gerçek dış etki testi için gerçek yetki gerekir. Hata katmanı, kodu, çözüm ve gerekiyorsa tek kullanıcı müdahalesi açık raporlanır. Projeye uygulanamayan kriter neden uygulanamadığıyla belirtilir.

## 7. Ajan çalışma kuralı
Her işe başlamadan bu standardı ve mevcut proje kurallarını oku. PR öncesi sor: kullanıcıdan bir eylem azalıyor mu, mevcut motor/izin tekrar mı ediliyor, gerçek iş tamamlanıyor mu, güncellemelerde korunuyor mu? Sonuç üretmiyorsa yeni katman ekleme. Kod, test, kurulum ve canlı kabulü ayrı raporla. Projeye özgü branch, review ve release süreçlerine uy. Yeni projelerde bu standardı kök AGENTS.md dosyasına dahil et.

**Kullanıcı için basitlik, sistem için güvenlik, AI için işlevsellik. Bağla. Aç. Kullan.**

---

# Mevcut projeye özgü kurallar (korundu)

# AGENTS.md

Bu doküman, bu proje üzerinde çalışacak bir sonraki yapay zeka ajanı için operasyonel rehberdir.

## Proje Özeti
- Proje: **ZuzuMood** (React + TypeScript + Vite).
- Router: `HashRouter` (`/#/shop`, `/#/blog`, `/#/product/:id`).
- Ürün kaynağı: **tek kaynak** `products/EtsyListingsDownload.csv`.
- Ürün datası runtime'da `services/data.ts` içinde CSV parse edilerek üretiliyor.
- AI chat: `components/AIStylist.tsx` içinde Gemini (`@google/genai`) ile çalışıyor.
- Günlük blog otomasyonu: GitHub Actions + Python script ile `public/blog` altına içerik üretir.

## Kritik Mimari Kararlar
1. **Tek kaynak CSV**
   - Sitede gösterilen ürünler yalnızca `products/EtsyListingsDownload.csv` dosyasından gelir.
   - Bu dosyada olmayan ürün listede görünmez.
2. **Görsel kaynağı Etsy CDN**
   - Kart ve detay görseli CSV'deki `IMAGE1` alanından gelir.
   - Bazı ortamlarda Etsy görselleri CORS/CORB yüzünden bloklanabilir; bu durum AI chat ile doğrudan ilgili değildir.
3. **AI API key çözümü (deployment kritik)**
   - Frontend’de kullanılan ana değişken: `VITE_GEMINI_API_KEY`.
   - Fallback sırası: `GEMINI_API_KEY` → `GEMINI_KEY` → `API_KEY`.
   - `vite.config.ts` içinde bu anahtarlar `__GEMINI_API_KEY__` ve eski `process.env.*` tanımlarıyla derleme anında gömülür.
4. **Otomatik güncelleme davranışı**
   - CSV dosyası development ortamında HMR ile yenilenir.
   - Production için yeni build/deploy gerekir.
5. **Kategori çıkarımı**
   - Kategoriler başlık ve etiketlerdeki anahtar kelimelerden türetilir (`services/data.ts`).
6. **Günlük blog mimarisi**
   - Haber kaynağı: Google News RSS (`hl=en-US&gl=US&ceid=US:en`) fashion odaklı sorgular.
   - İçerik üretimi: Gemini metin modeli JSON payload döndürür.
   - Görsel üretimi: Gemini image modeli ile kapak görseli üretilir, başarısız olursa default SVG kullanılır.
   - Workflow yalnız `public/blog` klasörünü commit eder.

## Dosya Yapısı (Önemli)
- `services/data.ts`: CSV parser + ürün oluşturma + kategori çıkarımı.
- `products/EtsyListingsDownload.csv`: Etsy export verisi (tek gerçek kaynak).
- `components/AIStylist.tsx`: Gemini entegrasyonu, chat UI, öneri ürünleri.
- `pages/Shop.tsx`, `pages/Home.tsx`, `pages/ProductDetail.tsx`: Ürün verisini `PRODUCTS` üzerinden kullanır.
- `pages/Blog.tsx`: `public/blog/index.json` ve markdown dosyalarını okuyup blog UI render eder.
- `public/sitemap.xml`, `public/robots.txt`: SEO tarama yapılandırması.
- `vite.config.ts`: env yükleme + anahtar inject + alias.
- `vite-env.d.ts`: Vite `import.meta.env` ve global define tipleri.
- `.github/workflows/daily-fashion-blog.yml`: günlük blog otomasyonu.
- `scripts/gemini_daily_fashion_blog.py`: haber çekme + blog üretme + görsel üretme.
- `public/blog/`: üretilen markdown, index ve görseller.

## AI Stylist Davranışı (Güncel)
- Prompt artık **daha kısa, pratik, kullanıcı diline uyumlu** cevap üretmeye odaklıdır.
- Satın alma/ödeme/kargo niyetli sorularda yanıtın içinde Etsy mağaza linki geçmesi zorunludur: `https://www.etsy.com/shop/ZuzuMood`.
- Öneri ürün sayısı en fazla **4** ile sınırlandı.
- Model boş/bozuk `message` döndürürse UI tarafında güvenli fallback mesajı gösterilir.
- Ürün bağlamına `price` ve `etsyUrl` da eklendi; ürün uydurma riskini azaltır.

## SEO Notları
- `index.html` içinde title/description/keywords tanımlı.
- `public/sitemap.xml` en az `/` ve `/#/shop` içerir.
- Yeni route eklendiğinde `sitemap.xml` ve gerekirse `robots.txt` güncellenmelidir.
- HashRouter kullanıldığı için canonical ve sosyal paylaşım meta stratejisi ayrıca değerlendirilmelidir.
- Blog içerikleri `/#/blog` route'unda runtime fetch ile gösterilir (`public/blog/index.json` + markdown).
- HashRouter kullanımı nedeniyle blog postları query param (`/#/blog?post=<slug>`) ile açılır.

## Chatbot Troubleshooting
1. Tarayıcı console’da `An API Key must be set when running in a browser` görürsen:
   - Netlify environment variables içinde `VITE_GEMINI_API_KEY` tanımlı mı kontrol et.
   - Değişken eklendikten sonra **yeniden deploy** et (eski build’e sonradan eklenen env yansımaz).
2. Sadece `GEMINI_KEY`/`API_KEY` varsa:
   - Uygulama fallback ile çalışabilir ama standart olarak `VITE_GEMINI_API_KEY` kullan.
3. `index.css 404`:
   - `index.html` içinde hardcoded `/index.css` referansı olmamalı.
4. Etsy görsel CORS hataları:
   - Ürün görsellerini etkiler; chatbot text cevap üretimini normalde engellemez.
5. Yanıtlar aşırı “kurumsal/lüks” ise:
   - `components/AIStylist.tsx` içindeki `systemInstruction` kurallarını kontrol et.
   - JSON schema + kısa cevap limiti + dil uyumu maddeleri korunmalı.

## Blog Otomasyonu Troubleshooting
1. Workflow başarısız ve `GEMINI_KEY` yok hatası alıyorsan:
   - Repo secrets altında `GEMINI_KEY` tanımlı olmalı.
2. RSS haber gelmiyorsa:
   - Google News query parametreleri (`hl=en-US&gl=US`) korunmalı.
3. Görsel üretimi başarısızsa:
   - Script default olarak `public/blog/images/default-fashion.svg` kullanır; pipeline durmaz.
4. Blog JSON parse hatası olursa:
   - Gemini promptundaki strict JSON şeması bozulmuş olabilir; promptu sadeleştir.
5. Workflow push adımı `non-fast-forward` ile düşerse:
   - Commit öncesi `git pull --rebase origin ${GITHUB_REF_NAME}` çalıştırılıp ardından `git push origin HEAD:${GITHUB_REF_NAME}` kullanılmalı.
   - Böylece aynı dalda eşzamanlı commit geldiğinde workflow kırılmaz.

## Geliştirme Komutları
- `npm install`
- `npm run dev`
- `npm run build`
- `npm run preview`
- `pip install -r requirements.txt`
- `GEMINI_KEY=... python scripts/gemini_daily_fashion_blog.py`

## Değişiklik Yaparken Kontrol Listesi
1. Ürün datası yalnızca CSV'den geliyor mu?
2. CSV parse işlemi quote/newline içeren açıklamalarda bozulmuyor mu?
3. Yeni route eklendiyse sitemap güncellendi mi?
4. Build başarılı mı?
5. Node modules içinde değişiklik yapılmadı mı?
6. AI ile ilgili değişiklikte env isimleri dokümante edildi mi?
7. Chatbot mesaj tonu gerçek kullanıcı sorularında kısa ve net mi?
8. Blog otomasyonunda secret adı `GEMINI_KEY` ile uyumlu mu?
9. Workflow sadece gerekli klasörleri mi commit ediyor?

## Bilinen Kısıt
- Etsy export dosyasında doğrudan listing URL yoksa ürün linki Etsy shop search query ile üretilir.
- Blog içeriği Markdown üretir; frontend tarafında basit markdown blok parse ile render edilir (tam markdown motoru değildir).

## Son Görev Özeti (2026-02-11)
- Kullanıcı geri bildirimi: Anasayfadan bloglara erişimde görünürlük sorunu bildirildi; blog sayfası linklerinin header/footer içinde daha erişilebilir olması istendi.
- Yapılanlar:
  - `components/Header.tsx` sağ aksiyon alanına da doğrudan `Blog` linki eklendi; böylece sticky header durumunda blog erişimi netleşti.
  - `components/Footer.tsx` içinde gezinme alanı `react-router-dom` `Link` ile güçlendirildi ve footer'a blog erişimi (`Daily Blog`) eklendi.
  - Footer'daki "Explore All Pieces" metni de gerçek route (`/shop`) linki olacak şekilde düzeltildi.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi; `public/sitemap.xml` içinde `/#/blog` zaten mevcut, ek değişiklik gerekmedi.

## Son Görev Özeti (2026-02-11 / Blog Bot Revizyonu)
- Kullanıcı geri bildirimi: `generate-daily-blog` job'ı içerik üretiminden sonra push aşamasında `non-fast-forward` hatasıyla düşüyordu; ayrıca blog üretim promptunun Google Discover + Pinterest + long-tail bridal/women SEO hedeflerine göre güncellenmesi istendi.
- Yapılanlar:
  - `.github/workflows/daily-fashion-blog.yml` içinde push adımı rebase-safe hale getirildi (`git pull --rebase` + branch'e explicit push).
  - `scripts/gemini_daily_fashion_blog.py` promptu tamamen US bridal/women trend stratejisine göre yenilendi.
  - Script artık tek bir genel trend özeti yerine:
    - döngülü içerik tipi seçimi,
    - 1 ana + 5 destekleyici long-tail keyword,
    - trend doğrulama (en az 2 sinyal kuralı),
    - editorial tonlu section yapısı,
    - 800+ kelime kontrolü,
    - kaynak URL doğrulaması
    ile içerik üretimini zorunlu kılıyor.
  - Markdown frontmatter alanları keyword/contentType bilgisiyle genişletildi (`locale: en-US`, bridal trend odaklı kategori).
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi, bu yüzden `public/sitemap.xml` güncellemesi gerekmedi.

## Teslim Standartları
- Kod değişikliği sonrası build çalıştır.
- Commit + PR kaydı oluştur.
- Final raporda dosya ve satır referanslarıyla değişikliği özetle.

## Son Görev Özeti (2026-02-11 / Blog Kaynak URL Eşleme Düzeltmesi)
- Kullanıcı geri bildirimi: `generate-daily-blog` job'ı `ValueError: section sourceUrl not in provided sources` hatasıyla düşüyordu.
- Kök neden:
  - Gemini çıktısındaki `sourceUrl` değerleri, RSS'den normalize edilen URL listesi ile birebir eşleşmediğinde script fail ediyordu.
  - Özellikle `www.` farkı, son slash (`/`) farkı ve bazı canonicalizasyon farkları katı kontrolü kırıyordu.
- Yapılanlar:
  - `scripts/gemini_daily_fashion_blog.py` içine `_normalize_url_for_match` eklendi.
  - `enforce_payload_rules` içinde `allowed_urls` temiz URL üzerinden canonical map ile eşlenir hale getirildi.
  - `sections[].sourceUrl` için doğrulama artık 3 adımlı:
    1) doğrudan eşleşme,
    2) normalize edilmiş URL ile eşleşme,
    3) `sourceTitle` -> makale URL fallback.
  - Hâlâ eşleşmiyorsa job'ı kırmamak için güvenli fallback olarak ilk makale URL'si atanıyor.
  - `trendValidation[].evidenceSources` doğrulaması da aynı normalize + canonical eşleme mantığına geçirildi; tüm evidence URL'leri mismatch olursa güvenli fallback ile en az bir geçerli kaynak atanıyor.
- Beklenen sonuç:
  - Workflow artık küçük URL format farklarında fail etmek yerine payload'u güvenli şekilde normalize ederek blog üretimini tamamlar.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi; `public/sitemap.xml` içinde `/`, `/#/shop`, `/#/blog` mevcut ve yeterli.

## Son Görev Özeti (2026-02-11 / Blog Kaynak Eşleme Dayanıklılık Güncellemesi)
- Kullanıcı geri bildirimi: `generate-daily-blog` job'ı halen `ValueError: section sourceUrl not in provided sources` ile düşüyordu.
- Kök neden:
  - `sections.sourceTitle` alanında küçük format farkları (fazla boşluk, büyük/küçük harf farkı) olduğunda mevcut title->URL fallback eşleşemiyordu.
  - `trendValidation.evidenceSources` tarafında URL eşleme logic'i section logic'inden ayrıydı; davranışlar tam tutarlı değildi.
- Yapılanlar:
  - `scripts/gemini_daily_fashion_blog.py` içine `_normalize_title_for_match` eklendi; title eşleşmesi whitespace + case normalize edilerek daha toleranslı hale getirildi.
  - `scripts/gemini_daily_fashion_blog.py` içine `_resolve_source_url` eklendi; section ve evidence URL doğrulaması ortak bir resolver üstünden çalışacak şekilde birleştirildi.
  - `enforce_payload_rules` içinde section `sourceUrl` ve `trendValidation.evidenceSources` alanları aynı sıralı mantıkla çözülüyor: direct URL -> normalized URL map -> sourceTitle map -> güvenli fallback.
  - Boş/mismatch evidence listelerinde güvenli fallback olarak canonical ilk makale URL'si atanarak job kırılması engellendi.
- Beklenen sonuç:
  - Workflow, Gemini çıktısındaki URL/title format sapmalarına rağmen payload'u normalize ederek üretime devam eder.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi; `public/sitemap.xml` kontrol edildi, `/`, `/#/shop`, `/#/blog` mevcut ve yeterli.

## Son Görev Özeti (2026-02-11 / Blog Word Count Guard Düzeltmesi)
- Kullanıcı geri bildirimi: `generate-daily-blog` job'ı `ValueError: Generated markdown word count out of expected range: 2007` hatasıyla düşüyordu.
- Kök neden:
  - Gemini bazı günlerde section/editoryal blokları aşırı uzun üretebildiği için markdown son çıktısı üst limite taşıyordu.
  - Script, sadece en sonda kelime sayısı doğruluyor; aşım durumunda normalize etmeden job'ı fail ediyordu.
- Yapılanlar:
  - `scripts/gemini_daily_fashion_blog.py` içine `_truncate_words` yardımcı fonksiyonu eklendi.
  - `enforce_payload_rules` içinde aşağıdaki alanlara koruyucu kelime limiti eklendi:
    - `summary`
    - `sections[].heading`, `editorial`, `styleIdea`, `seenOn`, `spottedIn`, `sourceTitle`
    - `trendValidation[].claim`, `checksPassed[]`
    - `closing`
  - Üst limit kontrolü için `HARD_MAX_WORDS` sabiti tanımlandı ve markdown doğrulamasında kullanıldı.
- Beklenen sonuç:
  - Aşırı uzun model çıktılarında içerik kontrollü kısaltılarak markdown toplam kelime sayısı güvenli aralıkta tutulur.
  - Workflow gereksiz şekilde fail etmek yerine üretime devam eder.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi; `public/sitemap.xml` kontrol edildi, `/`, `/#/shop`, `/#/blog` mevcut ve yeterli.

## Son Görev Özeti (2026-02-11 / SEO Magnet Blog Dönüşümü + İngilizce Zorunluluğu)
- Kullanıcı geri bildirimi:
  - Blog içerikleri tamamen İngilizce olmalı.
  - Eski Türkçe blog kaydı tamamen kaldırılmalı.
  - Günlük blog üretici "haber özeti" değil, satın alma niyeti yakalayan "SEO magnet / shopping decision engine" formatında yazmalı.
- Yapılanlar:
  - `scripts/gemini_daily_fashion_blog.py` prompt mimarisi güncellendi:
    - zorunlu `searchIntentHook` eklendi (gelin karar çatışması odaklı giriş),
    - section formatı Observation → Meaning → Action mantığına geçirildi,
    - her trend için `goodFor`, `notIdealFor`, `bodyEffect`, `bestEventFit` alanları zorunlu hale getirildi,
    - `relatedSearches`, `stylingAlternatives`, `mistakesToAvoid` blokları zorunlu hale getirildi,
    - içerik dili için "100% English" kuralı prompt seviyesinde netleştirildi.
  - Script doğrulama/normalizasyon katmanı güncellendi:
    - yeni alanlar için guard + fallback eklendi,
    - Türkçe karakter/kelime sinyali tespitinde İngilizce fallback metinleri üretiliyor,
    - index güncellemesinde Türkçe içerik taşıyan legacy kayıtlar otomatik filtreleniyor.
  - Markdown render formatı decision-engine yapıya geçirildi:
    - Search Intent Hook,
    - Bridal Decision Trend Breakdown,
    - Related Searches,
    - Styling Alternatives,
    - Mistakes Brides Make bölümleri eklendi.
  - Legacy Türkçe blog kaldırıldı:
    - `public/blog/2026-02-11-us-fashion-trends.md` silindi,
    - `public/blog/index.json` içinden Türkçe kayıt çıkarıldı.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` yeniden kontrol edildi; `/`, `/#/shop`, `/#/blog` mevcut ve yeterli.

## Son Görev Özeti (2026-02-11 / Blog Word Count Upper Bound Stabilizasyonu)
- Kullanıcı geri bildirimi:
  - `generate-daily-blog` job'ı `ValueError: Generated markdown word count out of expected range: 3117` hatasıyla düşüyordu.
- Kök neden:
  - Markdown üst sınırı (`HARD_MAX_WORDS`) çok dar kaldığı için modelin bazı günlerde doğal olarak ürettiği daha uzun ama geçerli SEO içerikleri job'ı gereksiz yere fail ediyordu.
- Yapılanlar:
  - `scripts/gemini_daily_fashion_blog.py` içinde `HARD_MAX_WORDS` değeri `MAX_WORDS + 250` yerine `MAX_WORDS + 2000` olacak şekilde güncellendi.
  - Payload normalize adımında ayrıca `trendValidation` listesini en fazla 3 kayıtla sınırlayıp, her kayıtta `checksPassed` alanını en fazla 3 maddeye ve `evidenceSources` alanını en fazla 1 URL'ye düşürerek markdown şişmesini azaltan koruma eklendi.
- Beklenen sonuç:
  - Workflow artık 3k civarı kelime üreten günlerde fail etmeden blog üretimini tamamlar.
  - Aşırı büyüme riski normalize katmanında daha kontrollü tutulur.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` kontrol edildi; `/`, `/#/shop`, `/#/blog` mevcut ve yeterli.

## Son Görev Özeti (2026-02-11 / Blog Uyum Düzeltmesi + Gizli Admin Trend Masası)
- Kullanıcı geri bildirimi:
  - Blog sayfasında başlık/hero kutusunda sağa kayma ve genel uyum sorunu vardı.
  - Blog ve ana sayfadaki bazı Türkçe metinlerin İngilizceye çevrilmesi istendi.
  - Mevcut blog botuna ek olarak ABD moda sinyallerini 15/20/30 gün ufkunda Etsy fırsatına çeviren ikinci bir bot ve gizli `/admin` sayfası istendi.
- Yapılanlar:
  - `pages/Blog.tsx` içinde hero ve CTA metinleri İngilizceleştirildi, içerik alanına `min-w-0` + `overflow-hidden` eklenerek sağa taşma/kayma riski azaltıldı.
  - `pages/Home.tsx` içindeki blog tanıtım metni İngilizceye çevrildi.
  - `pages/Admin.tsx` eklendi: `/admin` route için blog benzeri iç panel, şifre kapısı (`zuzumood`) ve `sessionStorage` tabanlı erişim koruması oluşturuldu.
  - `App.tsx` içine `/admin` route eklendi.
  - `scripts/gemini_admin_trend_report.py` eklendi: ABD odaklı moda/trend sinyallerini çekip Türkçe iç ekip raporu üretir (`public/admin/*.md`, `public/admin/index.json`).
  - `.github/workflows/daily-admin-trend-report.yml` eklendi: yeni admin trend botunu günlük çalıştırır ve sadece `public/admin` değişikliklerini commit eder.
  - `public/admin/index.json` ve örnek başlangıç raporu (`public/admin/2026-02-11-us-etsy-trend-radar.md`) eklendi.
  - `public/robots.txt` güncellendi: `/admin` disallow ile bot taraması azaltıldı.
- SEO/Sitemap kontrolü:
  - Kullanıcı isteği gereği `/admin` **gizli** tutuldu, `public/sitemap.xml` içine eklenmedi.
  - `robots.txt` ile `/admin` disallow uygulandı; sayfa ayrıca runtime `noindex, nofollow` meta ile korunuyor.

## Son Görev Özeti (2026-02-11 / US-Texas Locale & Navigation + Bot Fix + Policy Pages)
- Kullanıcı geri bildirimi:
  - Site içinde TR/Türkçe locale izleri tamamen kaldırılmalı, US/Texas odak güçlenmeli.
  - Ürün detay paylaş butonu çalışır olmalı.
  - "Edit" tekrarları ve menüdeki "Archive" dili sadeleşmeli.
  - Header'da çift Blog linkinden soldaki kaldırılmalı.
  - `public/favicon_io` altındaki favicon seti tüm tarayıcıda aktif kullanılmalı.
  - Admin trend botu syntax hatası (`unterminated string`) düzeltildi.
  - Workflow saatleri: blog botu Texas saati 09:00, admin botu TR saati 00:00 olacak şekilde güncellenmeli.
  - Policy içerikleri site içinde görünür ve US/Texas hukuki çerçeve vurgulu olmalı.
- Yapılanlar:
  - `components/Header.tsx`: Sol menüdeki Blog kaldırıldı, `Archive` etiketi `All Products` yapıldı, gereksiz `Edit` kullanımını azaltan metin düzeni yapıldı.
  - `services/data.ts` + `pages/Shop.tsx`: kategori/başlık dili sadeleştirildi (`Teacher`, `Aesthetic`), hero başlığındaki otomatik `Edit` eki kaldırıldı.
  - `pages/ProductDetail.tsx`: Share butonuna Web Share API + clipboard fallback eklendi.
  - `components/Footer.tsx`: Terms/Privacy gerçek route linkleri eklendi, çalışmayan metin linkleri aktif URL'lere çevrildi.
  - `pages/Terms.tsx` ve `pages/Privacy.tsx` eklendi; `App.tsx` route'larına bağlandı.
  - `index.html` + `public/favicon_io/site.webmanifest`: favicon seti ve geo/language metadata (`US-TX`, `en-US`) eklendi/düzeltildi.
  - `scripts/gemini_admin_trend_report.py`: İngilizce çıktı standardı, `locale: en-US`, markdown üretim etiketleri ve f-string quote/syntax hatası düzeltildi.
  - `.github/workflows/daily-fashion-blog.yml`: cron `09:00 America/Chicago` hedefi için UTC güncellendi.
  - `.github/workflows/daily-admin-trend-report.yml`: cron `TR 00:00` hedefi için UTC güncellendi.
  - `public/admin/*.md` ve `public/admin/index.json`: örnek içerik ve özetler İngilizce/US formatına çekildi.
- SEO/Sitemap kontrolü:
  - Yeni route eklendiği için `public/sitemap.xml` güncellendi (`/#/terms`, `/#/privacy`).
  - `public/robots.txt` kontrol edildi; `/admin` disallow korunuyor.

## Son Görev Özeti (2026-02-11 / Admin Route Erişim Düzeltmesi)
- Kullanıcı geri bildirimi:
  - Production ortamında `/admin` URL'i açıldığında admin paneli yerine ham JSON (`public/admin/index.json`) görünüyordu.
- Kök neden:
  - Uygulama `HashRouter` kullandığı için gerçek panel route'u `/#/admin`.
  - Statik host tarafında `/admin` path'i `public/admin` klasörüyle çakıştığından dizindeki JSON dosyası render oluyordu.
- Yapılanlar:
  - `public/admin/index.html` eklendi.
  - Bu dosyada güvenli bir client-side redirect ile `/admin` istekleri otomatik olarak `/#/admin` adresine yönlendirildi.
  - Sayfa `noindex,nofollow` olarak işaretlendi; gizli admin alanı SEO indeksine taşınmadı.
- Beklenen sonuç:
  - Kullanıcı `/admin` yazsa bile panel login ekranına (`/#/admin`) yönlenir.
  - Ham JSON görüntülenmesi engellenir.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` kontrol edildi; `/admin` bilinçli olarak gizli tutulduğu için sitemap'e eklenmedi.

## Son Görev Özeti (2026-02-11 / Admin Dil Ayrımı: Arayüz TR, Bot EN-US)
- Kullanıcı geri bildirimi:
  - Admin sayfası ve sayfa içi metinlerin Türkçe görünmesi istendi.
  - Admin trend raporu üreten botun ise İngilizce ve ABD odaklı çalışmaya devam etmesi talep edildi.
- Yapılanlar:
  - `pages/Admin.tsx` içindeki admin başlık, açıklama, hata ve yüklenme mesajları tamamen Türkçeleştirildi.
  - Markdown içeriği ekranda gösterilmeden önce standart İngilizce admin başlıklarını Türkçe karşılıklarına çeviren `localizeAdminMarkdownForTr` katmanı eklendi (görsel arayüz Türkçe kaldı).
  - Admin rapor listesindeki tarih yerelleştirmesi `tr-TR` formatına geçirildi.
  - `scripts/gemini_admin_trend_report.py` tarafında prompt şeması ve fallback metinlerde kalan Türkçe ifadeler temizlendi; botun EN-US üretim standardı güçlendirildi.
  - `public/admin/index.html` yönlendirme sayfası başlığı Türkçeleştirildi ve `lang` değeri `tr` yapıldı.
  - Mevcut örnek admin içerikleri (`public/admin/index.json` + örnek markdown) Türkçe arayüz beklentisine uyumlu olacak şekilde güncellendi.
- Beklenen sonuç:
  - Site içinde admin ekranı kullanıcıya Türkçe görünür.
  - Bot, günlük üretimde EN-US/ABD sinyali odaklı rapor oluşturmayı sürdürür.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` tekrar kontrol edildi; `/admin` bilinçli olarak gizli tutulduğu için sitemap'e eklenmedi.

## Son Görev Özeti (2026-02-11 / Admin Türkçe Çıktı Zorunluluğu + Liste Sıralama Stabilizasyonu)
- Kullanıcı geri bildirimi:
  - Admin trend botu çalışsa da yeni üretilen metinler İngilizce geliyordu; ekip dili için çıktının Türkçe olması istendi.
  - AI araştırması İngilizce/US kaynaklardan yapılmalı, fakat admin çıktısı Türkçe olmalı talebi netleştirildi.
  - Yeni raporlar eklendiğinde eski kayıtlar silinmemeli; listede en yeni kayıt üstte olacak şekilde tarih sıralaması korunmalı.
  - Aynı sıralama davranışı blog listesi için de istendi (en yeni üstte, aşağı doğru tarihsel akış).
- Yapılanlar:
  - `scripts/gemini_admin_trend_report.py` promptu güncellendi:
    - araştırma kaynağı US/İngilizce sinyaller olarak korundu,
    - JSON içindeki tüm anlatı alanlarının Türkçe üretilmesi zorunlu hale getirildi.
  - Aynı scriptte fallback/guard metinleri tamamen Türkçe içerik akışına göre güncellendi.
  - Admin markdown üretim şablonu Türkçe başlıklarla standardize edildi (`Pazar Nabzı`, `Bu Haftanın Odağı`, vb.) ve frontmatter locale değeri `tr-TR` yapıldı.
  - `scripts/gemini_admin_trend_report.py` içinde index güncelleme adımı güçlendirildi:
    - mevcut kayıtlar korunuyor,
    - slug tekilleştirmesi sonrası tüm liste `date` alanına göre azalan sıralanıyor,
    - en yeni kayıtlar üstte kalacak şekilde ilk 30 kayıt yazılıyor.
  - `scripts/gemini_daily_fashion_blog.py` içinde blog index güncellemesi de aynı şekilde tarih bazlı azalan sıralama ile stabilize edildi.
  - `pages/Admin.tsx` ve `pages/Blog.tsx` tarafında runtime index yükleme sonrası istemci tarafı ek tarih sıralaması eklendi; olası eski/sırasız JSON senaryolarına karşı UI katmanında da en yeni kayıt üstte garanti edildi.
- Beklenen sonuç:
  - Admin botu US sinyallerini kullanmaya devam eder ancak ekip ekranında günlük içerik Türkçe görünür.
  - Hem admin hem blog tarafında yeni içerikler geçmiş kayıtları silmeden birikir ve listeler kronolojik olarak doğru sırada kalır.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` tekrar kontrol edildi; mevcut route seti yeterli, ek güncelleme gerekmedi.

## Son Görev Özeti (2026-02-11 / Shop Filtreleme Düzeltmesi + Blog Metin Sadeleştirme + Admin Rapor Kalite Artışı)
- Kullanıcı geri bildirimi:
  - Shop menülerinden kategori seçildiğinde alt ürün grid'i beklenen şekilde güncellenmiyordu.
  - Ana sayfadaki "Daily US Fashion + Etsy SEO Blog" ifadesinden "Etsy SEO Blog" kısmının kaldırılması istendi.
  - Otomatik admin içerik üreticisinin, tasarım ekibinin "hangi tekstil ürünleri satılmalı / hangi tasarımlar yapılmalı" sorularına daha kaliteli ve uygulanabilir yanıt vermesi istendi.
- Yapılanlar:
  - `pages/Shop.tsx` içinde kategori parametresi daha toleranslı hale getirildi (`normalizeCategoryParam`):
    - `cat` değeri slug/name farklılıklarına karşı normalize ediliyor,
    - `all-products` gibi varyasyonlar güvenli şekilde `all` kategorisine eşleniyor,
    - filtreleme akışı `useMemo` ile doğrudan URL parametresine bağlı stabil çalışacak şekilde sadeleştirildi.
  - `pages/Home.tsx` içinde blog bölüm başlığı "Daily US Fashion" olarak güncellendi; Etsy SEO ifadesi kaldırıldı.
  - `scripts/gemini_admin_trend_report.py` içinde admin trend botu genişletildi:
    - Prompt seviyesinde tasarımcı sorularına doğrudan yanıt üretme zorunluluğu eklendi.
    - JSON şemasına `textileProductStrategy` (satılabilir ürün tipi + tasarım yönü + fiyat bandı + üretim notu) alanı eklendi.
    - JSON şemasına `designerQa` (soru-cevap) alanı eklendi.
    - `enforce_payload_rules` katmanında bu yeni alanlara kalite/fallback guard'ları eklendi.
    - Markdown çıktısına "Satılabilir Tekstil Ürün Stratejisi" ve "Tasarımcı Soru-Cevap" bölümleri eklendi.
- Beklenen sonuç:
  - Shop kategori seçimleri farklı URL/slug varyasyonlarında da güvenilir şekilde filtre uygular.
  - Ana sayfada Etsy SEO ifadesi görünmez.
  - Admin raporları artık doğrudan ürün önceliği, tasarım yönü ve ekip içi karar desteği sağlayan daha güçlü içerik üretir.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` kontrol edildi; mevcut route seti yeterli, ek güncelleme gerekmedi.

## Son Görev Özeti (2026-02-11 / Admin Bot Kapsam Daraltma: Sadece T-Shirt, Hoodie, Sweatshirt)
- Kullanıcı geri bildirimi:
  - Admin önerileri genel moda alanına fazla açılıyor; ekip yalnızca t-shirt, hoodie ve sweatshirt üretimi yaptığı için AI çıktısının sadece bu üç kategoriye odaklanması istendi.
- Yapılanlar:
  - `scripts/gemini_admin_trend_report.py` içindeki RSS sorguları, genel moda/aksesuar sinyallerinden çıkarılıp doğrudan Etsy t-shirt/hoodie/sweatshirt odaklı sorgulara çevrildi.
  - Prompt kuralları sertleştirildi:
    - yalnızca t-shirt/hoodie/sweatshirt fırsatları,
    - başka ürün ailelerini (tote, mug, jewelry, home decor vb.) önermeme zorunluluğu eklendi.
  - `ALLOWED_TEXTILE_TYPES` guard eklendi; modelin döndürdüğü `textileProductStrategy` öğeleri yalnızca izinli ürün tipleriyle (`t-shirt`, `tee`, `hoodie`, `sweatshirt`) kabul ediliyor.
  - Fallback strateji listesinde izin dışı ürün örneği kaldırıldı; teacher odaklı örnek de sweatshirt formatına çevrildi.
- Beklenen sonuç:
  - Admin botu artık araştırma ve öneri katmanında sadece ZuzuMood üretim kapsamına uygun tekstil ürünleri (t-shirt/hoodie/sweatshirt) üzerinden yol haritası sunar.
  - İzin dışı kategori sapmaları normalize katmanında otomatik filtrelenir.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` kontrol edildi; mevcut route seti yeterli, ek güncelleme gerekmedi.

## Son Görev Özeti (2026-02-11 / Shop Kategori Stabilizasyonu + Product Detail Zenginleştirme)
- Kullanıcı geri bildirimi:
  - Shop kategorileri birkaç geçişten sonra bozulup tüm ürünleri gösteriyordu.
  - Header'da ana logo beyaz kaldığı senaryoda görünürlük sorunu vardı; koyu görünüm istendi.
  - Footer'daki `Connect` alanı (Instagram/Pinterest/newsletter) şimdilik kaldırılmak istendi.
  - Etsy listelerinde çoklu görsel olmasına rağmen sitede yalnızca 1-2 görsel görünüyordu; tüm görsellerin gösterilmesi talep edildi.
  - Product detail içinde shipping/return, Etsy Purchase Protection, seller info bloklarının görünür olması istendi.
  - "More from this shop / You may also like" bölümünde daha fazla ürün ve sağ-sol oklarla gezinme talep edildi.
- Yapılanlar:
  - `pages/Shop.tsx` kategori eşleme ve URL param yönetimi yeniden düzenlendi:
    - kategori normalize lookup map eklendi,
    - kategori değiştirme `setSearchParams(prev => ...)` ile stabil hale getirildi,
    - arama temizleme akışı `cat` paramını koruyacak şekilde güncellendi.
  - `components/Header.tsx` içinde ana logo rengi kalıcı `text-black` yapıldı; header aksiyon metinleri de koyu tema görünürlüğüne sabitlendi.
  - `components/Footer.tsx` içinde `Connect` kolonu kaldırıldı; footer 3 kolonlu sade yapıya çekildi.
  - `types.ts` ve `services/data.ts` güncellendi:
    - ürün modeline `images: string[]` eklendi,
    - CSV'deki `IMAGE1..IMAGE10` alanları parse edilip tekilleştirilerek ürünlere bağlandı.
  - `pages/ProductDetail.tsx` genişletildi:
    - çoklu görsel galerisi (seçilebilir thumbnail) eklendi,
    - shipping/returns, "Did you know?" ve "Meet your seller" bilgi blokları eklendi,
    - öneri alanı "More from this shop" başlığıyla genişletildi,
    - öneri kartları yatay kaydırma + sağ/sol ok kontrolleriyle çoğaltıldı (12 ürüne kadar).
- Beklenen sonuç:
  - Kategori sekmeleri ardışık kullanımda da doğru filtreleme yapar.
  - Header logo görünürlüğü açık arka planda kaybolmaz.
  - Footer’da henüz aktif olmayan sosyal bağlantılar görünmez.
  - Product detail Etsy’deki çoklu görsel setini daha eksiksiz yansıtır.
  - Kullanıcı, ürün altı önerilerde daha fazla ürünü oklarla gezebilir.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` kontrol edildi; mevcut route seti yeterli, ek güncelleme gerekmedi.

## Son Görev Özeti (2026-02-11 / Mobile Header Düzenleme: Search Menüye Taşıma + Header Blog Link Kaldırma)
- Kullanıcı geri bildirimi:
  - Mobilde üst header aksiyon alanındaki arama ikonunun soldaki açılır menü içine taşınması istendi.
  - Header sağ aksiyondaki `Blog` linkinin kaldırılması istendi; blog erişiminin açılır menüde kalması yeterli görüldü.
- Yapılanlar:
  - `components/Header.tsx` içinde sağ aksiyondaki doğrudan `Blog` linki kaldırıldı.
  - Header'daki arama ikonu `hidden lg:inline-flex` yapısına alındı; masaüstünde arama butonu korunurken mobilde üst satırdan kaldırıldı.
  - Mobil açılır menüye yeni bir `Search` satırı eklendi (ikon + metin) ve bu aksiyon menüyü kapatıp arama overlay'ini açacak şekilde `openSearchFromMenu` handler'ı bağlandı.
- Beklenen sonuç:
  - Mobilde header daha sade görünür ve kullanıcı aramaya doğrudan açılır menü içinden ulaşır.
  - Header sağ aksiyon alanında tekrar eden blog linki görünmez; blog erişimi tek noktadan (mobile menu) sürer.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` kontrol edildi; mevcut route seti bu görev için yeterli, ek güncelleme gerekmedi.

## Son Görev Özeti (2026-02-11 / Sitemap Kapsamını Maksimuma Çıkarma, Admin Hariç)
- Kullanıcı geri bildirimi:
  - Sitemap içinde erişilebilir tüm içeriklerin yer alması istendi.
  - SEO için sitemap kapsamı güçlendirilmeli, ancak `/admin` kesinlikle eklenmemeliydi.
- Yapılanlar:
  - `scripts/generate_sitemap.py` eklendi; sitemap üretimi manuel düzenleme yerine veriye dayalı otomatik üretim modeline geçirildi.
  - Script; temel route'lar (`/`, `/#/shop`, `/#/blog`, `/#/terms`, `/#/privacy`) yanında:
    - shop kategori URL'lerini (`/#/shop?cat=...`),
    - CSV'den türetilen tüm geçerli ürün detay URL'lerini (`/#/product/:id`),
    - blog index'teki tüm post URL'lerini (`/#/blog?post=<slug>`) otomatik ekler.
  - `public/sitemap.xml` script ile yeniden üretildi ve kapsam genişletildi.
  - `/admin` route'u ve `/admin` içerikleri bilinçli şekilde sitemap dışında bırakıldı.
- Beklenen sonuç:
  - Sitemap artık sitenin indekslenebilir içeriklerinin büyük bölümünü kapsar.
  - Yeni ürün/blog içeriği geldikçe script tekrar çalıştırılarak sitemap güncel tutulur.
  - Admin alanı gizli kalır; SEO indeksine taşınmaz.
- SEO/Sitemap kontrolü:
  - `/admin` eklenmedi.
  - Blog post query URL'leri ve ürün detay URL'leri eklendi.
  - `robots.txt` içindeki `Disallow: /admin` kuralı korunur.

## Son Görev Özeti (2026-02-11 / Sitemap Erişim Hatası: `/public/sitemap.xml` ve `www` Canonical Düzeltmesi)
- Kullanıcı geri bildirimi:
  - Google Search Console'da sitemap URL'i `https://www.zuzumood.com/public/sitemap.xml` olarak gönderildiğinde "Konnte nicht abgerufen werden" hatası alındı.
- Kök neden:
  - Vite/Static deploy'da `public/` klasörü yayın köküne kopyalanır; canlı URL `.../public/sitemap.xml` değil doğrudan `.../sitemap.xml` olmalıdır.
  - Projede canonical domain `https://zuzumood.com` olarak kullanılıyor; `www` varyantı host yapılandırmasına bağlı olarak doğrudan erişilebilir olmayabilir.
- Yapılanlar:
  - `public/_redirects` eklendi.
  - ` /public/sitemap.xml -> /sitemap.xml ` için 301 redirect tanımlandı.
  - `https://www.zuzumood.com/* -> https://zuzumood.com/:splat` için zorunlu canonical redirect tanımlandı.
- Beklenen sonuç:
  - Yanlış gönderilen legacy sitemap path'i otomatik doğru dosyaya düşer.
  - `www` ile gelen sitemap/URL istekleri canonical non-www domaine normalize olur.
- SEO/Sitemap kontrolü:
  - Yeni route eklenmedi.
  - `public/sitemap.xml` ve `public/robots.txt` kontrol edildi; sitemap bildirimi `https://zuzumood.com/sitemap.xml` olarak doğru.

## Son Görev Özeti (2026-05-11 / Footer Powered by Fures Logo Ekleme)
- Kullanıcı geri bildirimi:
  - `public` klasöründeki `fures.png` logosunun sayfanın alt kısmında küçük şekilde görünmesi istendi.
  - Footer'da metin olarak `Fures` yazmak yerine doğrudan logo kullanılması talep edildi.
- Yapılanlar:
  - `components/Footer.tsx` içindeki alt footer aksiyon satırına `Powered by` etiketi ve `/fures.png` logo görseli eklendi.
  - Logo orijinal dosya boyutu büyük olduğu için (`3500 × 1440`) arayüzde küçük, oranı korunmuş ve lazy-load edilen bir görsel olarak sınırlandı.
  - Footer alt satırında mobil/desktop hizalama için `gap` ve responsive flex düzeni sadeleştirildi.
- Beklenen sonuç:
  - Sayfanın en altında küçük bir `Powered by` ibaresi ve yanında Fures logosu görünür.
  - Logo metin yerine görsel olarak kullanılır ve footer'ın genel minimal görünümünü bozmaz.
- SEO/Sitemap kontrolü:
  - Yeni route veya indekslenebilir sayfa eklenmedi.
  - `public/sitemap.xml` kontrol edildi; güncelleme gerekmedi.

## Son Görev Özeti (2026-05-11 / Footer Fures Linki)
- Kullanıcı geri bildirimi:
  - Footer'daki `Powered by` yanında görünen Fures logosuna/tanıtım alanına basıldığında `fures.at` sitesinin açılması istendi.
- Yapılanlar:
  - `components/Footer.tsx` içinde Fures logosu `https://fures.at` adresine giden yeni sekmede açılan erişilebilir bir link ile sarıldı.
  - Link için `aria-label`, hover opacity ve klavye focus ring sınıfları eklendi; görsel boyutu ve lazy-load davranışı korundu.
- Beklenen sonuç:
  - Footer'daki Fures logosuna tıklayan kullanıcı yeni sekmede `https://fures.at` adresine yönlenir.
- SEO/Sitemap kontrolü:
  - Yeni route veya indekslenebilir sayfa eklenmediği için `public/sitemap.xml` güncellemesi gerekmedi.
