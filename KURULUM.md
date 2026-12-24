# Ripiltex sitesi: kurulum

Site şu an deneme modunda çalışır. Gerçek Google girişi ve herkesin göreceği kalıcı kayıtlar için Firebase bağlanmalıdır. Kod ücretsiz Spark planına göre yazıldı: görseller ayrı bir depolama hizmeti yerine Firestore veritabanında tutulur.

## 1. Proje ve veritabanı
1. https://console.firebase.google.com adresinde bir proje açın.
2. **Firestore Database** bölümünden veritabanı oluşturun (production mode, konum olarak Avrupa).
3. **Rules** sekmesine `firestore.rules` dosyasının tamamını yapıştırıp **Publish** deyin. Yetkiyi asıl koruyan bu dosyadır, atlamayın.

## 2. Google girişi
1. **Authentication > Sign-in method** bölümünde yalnızca **Google**'ı açın.
2. **Authentication > Settings > Authorized domains** listesine sitenin alan adlarını ekleyin (`ripiltex.com` ve `www.ripiltex.com`).

## 3. Siteye bağlama
1. **Project settings > Your apps** altında bir **Web app** ekleyin.
2. Verilen `firebaseConfig` değerini `index.html` dosyasının başındaki `FIREBASE_CONFIG = null` satırına yazın:

```js
const FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  appId: "..."
};
```

Bu bilgiler gizli değildir, sayfada durması normaldir.

## 4. Yayınlama
`index.html` dosyasını ve `panel` klasörünü alan adının kök dizinine yükleyin (cPanel'de `public_html`). Ek sunucu ayarı gerekmez. Firebase Hosting kullanacaksanız `firebase deploy` yeterlidir.

## 5. İlk kontrol
1. `ripiltex.com/panel` adresine izinli bir Gmail ile girin.
2. İzinsiz bir hesapla deneyin; reddedilmelidir.
3. Bir referans ekleyip siteyi başka bir cihazdan açın.

İlk referansı ekleyene kadar sitede örnek referanslar görünür; ilk kayıttan sonra kendiliğinden kaybolurlar.

## Varsayılan yöneticileri değiştirme
Adresler hem `index.html` hem `firestore.rules` içinde yazılıdır; ikisini birlikte değiştirin.
