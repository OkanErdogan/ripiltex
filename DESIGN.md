# DESIGN.md: Ripiltex

> İş kıyafetindeki reflektif bant gibi: sade bir zemin, uzaktan fark edilen tek bir işaret.

[xiaopu-ai/web-design](https://github.com/xiaopu-ai/web-design) skilinin 9 bölümlük şablonuna göre hazırlandı.

## 1. Görsel tema

**Stil:** Endüstriyel, kurumsal. **Anahtar kelimeler:** reflektif, katlı bant, sağlam, net, yön.
**Ton:** Güven veren ve doğrudan. Lüks veya süslü DEĞİL.
**His:** Gece sahada bir farın yeleğe değdiği an.
**Etkileşim seviyesi:** L2 (kaydırmaya bağlı iki sabit sahne içerir). **Bağımlılık:** yok, yalnızca CSS ve tarayıcı JS'i.

**Logo:** 22 birimlik bir bant 45° katlanarak R harfini oluşturur. R'nin karnı bir ok ucudur; sitedeki tüm kenar ve geçişler bu ok ucundan türer. Bant parçaları arasında 5 birim dikiş payı vardır. Dosyalar `logo/` klasöründedir.

## 2. Renkler

```css
:root{
  --ink:#0f1b3d; --ink-rgb:15,27,61;      /* ana lacivert: metin, koyu bölümler */
  --deep:#0a1230;                          /* gece sahnesi, alt bilgi */
  --ink2:#4b556e;                          /* ikincil metin */
  --mut:#a9b1c1; --line:#d3d8e0;           /* pasif öğe, çizgi */
  --bg:#eef0f3; --white:#fff; --white-rgb:255,255,255;
  --sil:#c9ced8;                           /* reflektif gümüş */
  --gold:#ff5a1f; --goldh:#ff7a47;         /* ikaz turuncusu ve hover (ad eski sürümden) */
  --gold2:#d9430c; --goldtx:#ab3205;       /* odak çizgisi, beyaz üstünde turuncu metin */
  --red:#a3231b;                           /* silme, hata */
}
```

- Turuncu yalnızca işaret, yön ve eylem içindir. Tek tam turuncu bölüm iletişimdir.
- Turuncu zemin üstünde metin laciverttir, beyaz değildir (kontrast).
- Beyaz üstünde turuncu metin gerekiyorsa `--goldtx` kullanılır.

## 3. Tipografi

Yazı tipleri sayfaya gömülüdür, dış istek yoktur. Yedek: `'Arial Narrow'` / `system-ui`.

| Rol | Yazı tipi | Boyut | Kalınlık | Satır |
|---|---|---|---|---|
| Slayt başlığı | Sofia Sans Extra Condensed | 3.2–7.6rem, BÜYÜK | 850 | .88 |
| Bölüm başlığı | Sofia Sans Extra Condensed | 2.9–6.4rem, BÜYÜK | 850 | .9 |
| Kart başlığı | Sofia Sans Extra Condensed | 1.9–2.9rem | 850 | .95 |
| Gövde | Sofia Sans | 17px | 400 | 1.55 |

- `lang="tr"` zorunludur; aksi halde büyük harfte i → I olur.
- Başlıklarda gradyan ve gölge yoktur.

## 4. Bileşenler

- **Düğme:** sağ kenarı ok ucu biçiminde kesik. Normal: turuncu zemin, lacivert metin. Hover: `--goldh`. Basılı: 1px aşağı. Odak: 3px `--gold2` çerçeve. Pasif: %45 opaklık. Fare ile hafif çekim.
- **Slider:** solda metin, sağda ok uçlu görsel. Geçişte turuncu ve gümüş bant ekranı süpürür. 7 sn, durdurulabilir.
- **Referans kartı:** 7/5 sütunlu eşit olmayan ızgara. Hover'da sol kenardan ok girer.
- **Form alanı:** 2px lacivert çerçeve, köşesiz.

## 5. Yerleşim

12 sütun. Yan boşluk `clamp(18px,5vw,76px)`. Bölüm dolgusu 72–150px. Slider ve sabit sahneler ekran yüksekliğindedir.

## 6. Derinlik

Gölge kullanılmaz. Derinlik; renk katmanı, ok uçlu kesim ve öne kayan bantla kurulur.

## 7. Hareket

| An | Hareket |
|---|---|
| Açılış | Logo bandı katlanır, harfler dizilir, perde ok ucuyla açılır |
| Slider | Çift bant süpürmesi, satır satır yükselen başlık |
| Gece sahnesi | Kaydırma veya fare bir ışık taşır, reflektif bantlar parlar |
| Ürünler | Sahne sabit kalır, beş grup kaydırdıkça değişir |
| Süreç | Mezura açılır, adımlar sırayla belirir |
| Alt bilgi | Dev yazıda ışık fareyi izler |

Kaydırma işleri tek `requestAnimationFrame` içinde toplanır. `prefers-reduced-motion` açıkken sahneler sabit ve okunur kalır.

## 8. Yapılacaklar ve yapılmayacaklar

**Yap:** ok ucunu hep sağa (telefonda aşağı) yönelt; gerçek ürün fotoğrafı kullan; bölüm başına tek fikir ver; metni kısa tut; tüm renkleri değişkenden al.

**Yapma:**
- ❌ Altın, metalik gradyan veya parlama efektli logo
- ❌ Yuvarlak köşeli kart, gölge, cam efekti
- ❌ Turuncu üstünde beyaz gövde metni
- ❌ Doğrulanmamış sayı, sertifika veya müşteri yorumu
- ❌ Ürün üzerine sonradan logo eklemek
- ❌ Logoyu eğmek, parçalarını ayırmak, rengini değiştirmek
- ❌ İki sabit sahneden fazlası
- ❌ Emoji ikon

## 9. Uyarlanabilirlik

| Genişlik | Değişiklik |
|---|---|
| > 1000px | Tam menü, 7/5 kart ızgarası |
| 821–1000px | Tam ekran menü, tek sütun kart |
| ≤ 820px | Ok uçları aşağı döner, görsel üstte metin altta, mezura dikey |

Dokunma hedefi en az 44×44px. Yatay taşma yoktur.
