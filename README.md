# Nefes — Alevilik Rehberi

Alevilik ve Bektaşilik üzerine kişiselleştirilmiş, yapay zeka destekli soru-cevap uygulaması.

## Proje yapısı

```
nefes-app/
├── index.html          → Uygulamanın kendisi (tek dosya, HTML+CSS+JS)
├── manifest.json        → PWA (ana ekrana eklenebilir uygulama) ayarları
├── sw.js                 → Service worker (çevrimdışı önbellekleme)
├── icon-192.png          → Uygulama ikonu (küçük)
├── icon-512.png          → Uygulama ikonu (büyük)
└── backend-proxy/
    ├── worker.js         → Cloudflare Worker — API anahtarını gizli tutan proxy
    └── wrangler.toml     → Worker deploy ayarı
```

## 1) GitHub'a yükleme

Bilgisayarında bu klasörle terminal aç ve sırayla çalıştır:

```bash
cd nefes-app
git init
git add .
git commit -m "İlk sürüm: Nefes - Alevilik rehberi"
```

GitHub'da yeni ve **boş** bir repo oluştur (github.com → New repository → "nefes-app", README eklemeden oluştur). Sonra:

```bash
git branch -M main
git remote add origin https://github.com/KULLANICI_ADIN/nefes-app.git
git push -u origin main
```

## 2) Backend proxy'yi kur (API anahtarını gizli tutmak için)

Tarayıcıdan doğrudan Anthropic API'ye istek atamazsın — anahtarın açığa çıkar. Bunun yerine küçük bir proxy sunucu kullanıyoruz. En kolay ve ücretsiz yol Cloudflare Workers:

```bash
cd backend-proxy
npm install -g wrangler
wrangler login
wrangler secret put ANTHROPIC_API_KEY
# (Anthropic Console'dan aldığın anahtarı yapıştır)
wrangler deploy
```

Deploy sonunda sana bir URL verecek, örneğin:
`https://nefes-proxy.SENIN-HESABIN.workers.dev`

Bu URL'yi `index.html` içinde şu satıra yapıştır:

```js
const API_ENDPOINT = "https://nefes-proxy.SENIN-HESABIN.workers.dev";
```

Değişikliği commit'leyip tekrar push et:

```bash
git add index.html
git commit -m "Backend proxy adresini bağla"
git push
```

## 3) GitHub Pages ile yayınlama (en hızlı yol — PWA)

1. GitHub'da repo sayfasına git → **Settings → Pages**
2. "Branch" olarak `main`, klasör olarak `/ (root)` seç → **Save**
3. Birkaç dakika sonra siteniz şurada yayında olur:
   `https://KULLANICI_ADIN.github.io/nefes-app/`
4. Telefonda bu adresi açıp tarayıcı menüsünden **"Ana Ekrana Ekle"** dediğinde uygulama gibi simge ve tam ekran deneyimi elde edersin.

Bu adım App Store/Play Store onayı gerektirmez, aynı gün yayında olur.

## 4) Gerçek native uygulama (App Store / Play Store) için

PWA yeterli değilse, aynı kodu Capacitor ile native kabuğa sarabilirsin:

```bash
npm install @capacitor/core @capacitor/cli
npx cap init "Nefes" "com.senin.nefes"
npx cap add android
npx cap add ios
npx cap copy
npx cap open android   # Android Studio'da derle ve imzala
npx cap open ios       # Xcode'da derle (yalnızca Mac'te)
```

Sonrasında:
- **Google Play**: Play Console hesabı (~25$ tek seferlik), AAB dosyası yükle, gizlilik politikası linki ekle, içerik derecelendirme formunu doldur.
- **Apple App Store**: Apple Developer hesabı (~99$/yıl), Xcode ile arşivle, App Store Connect'ten başvuru yap, gizlilik politikası zorunlu.

## 5) Yayınlamadan önce kontrol listesi

- [ ] Gizlilik politikası sayfası ekle (kullanıcı sorularının Claude API'ye gönderildiğini açıkça belirt)
- [ ] Uygulama açıklamasında içeriğin bilgilendirme amaçlı olduğunu, tek bir ocak/dede/topluluğu temsil etmediğini belirt
- [ ] `worker.js` içindeki `Access-Control-Allow-Origin: "*"` satırını kendi domain'inle sınırlandır (güvenlik için)
- [ ] Sistem promptunu bir Alevi-Bektaşi araştırmacısına veya dedeye gözden geçirt
- [ ] `icon-192.png` / `icon-512.png` dosyalarını istersen kendi tasarımınla değiştir
