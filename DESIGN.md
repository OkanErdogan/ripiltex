# DESIGN.md: Ripiltex

> İyi dikilmiş bir iş ceketi gibi: sade, sağlam, ayrıntısı işçiliğinde.

[xiaopu-ai/web-design](https://github.com/xiaopu-ai/web-design) skilinin 9 bölümlük şablonuna göre hazırlandı.

## 1. Görsel tema

**Stil:** Kurumsal, terzilik dilinde. **Anahtar kelimeler:** dimi dokusu, dikiş, klapa, reflektif bant, sakin.
**Ton:** Ciddi ve yumuşak. Sert, parlak veya oyuncu DEĞİL.
**Etkileşim seviyesi:** L2. **Bağımlılık:** yok.

**Logo:** R monogramı. Gövde dimi dokulu kumaş, kıvrım dikişli yaka, bacak klapa; reflektif bant ikisini aynı hizada keser. 40 pikselden küçük kullanımda ayrıntısız `ripiltex-ikon` kullanılır. Dosyalar `logo/` klasöründe.

## 2. Renkler

```css
:root{
  --ink:#2b4055; --ink-rgb:43,64,85;   /* arduvaz lacivert: metin, logo */
  --deep:#22323f;                       /* gece sahnesi, alt bilgi */
  --ink2:#52677a; --mut2:#8296a5; --mut:#cbd6de; --line:#dbe3e9;
  --bg:#f3f5f6; --white:#fff;
  --pow:#dbe5eb; --tw:#c6d5de;          /* sisli mavi zemin ve dimi çizgisi */
  --hon:#d6b985; --honl:#f2ece1;        /* kum: dikiş, bant, vurgu */
  --btn:#456a86; --btnh:#365770;        /* düğme ve hover */
  --red:#a8443d;                        /* silme, hata */
}
```

- Kum rengi yalnızca çizgi ve bant olarak kullanılır, metin rengi değildir.
- Düğme metni beyazdır; kontrast en az 4,5:1.

## 3. Tipografi

**Onest** (değişken, `font/onest.css`), yedek `system-ui, sans-serif`.

| Rol | Boyut | Kalınlık | Satır | Harf arası |
|---|---|---|---|---|
| Slayt başlığı | 2.5–5rem | 650 | 1.02 | -.03em |
| Bölüm başlığı | 2.3–4.3rem | 650 | 1.06 | -.03em |
| Kart başlığı | 1.4–1.85rem | 650 | 1.15 | -.03em |
| Gövde | 17px | 400 | 1.6 | 0 |

## 4. Bileşenler

- **Düğme:** 4px köşe. Normal `--btn`, hover `--btnh` ve 2px yukarı, odak 3px çerçeve, pasif %45 opaklık.
- **Slider:** solda metin, sağda fotoğraf, arkada dimi dokulu panel. Kum rengi bant her slaytta yer değiştirir. 7 sn, durdurulabilir.
- **Referans kartı:** 7/5 sütunlu ızgara, ince çerçeve, 4px köşe.
- **Form alanı:** 1.5px çerçeve, 4px köşe.

## 5. Yerleşim

12 sütun. Yan boşluk `clamp(18px,4.6vw,76px)`. Bölüm dolgusu 80–150px.

## 6. Derinlik

Gölge yok. Derinlik kumaş dokusu ve zemin tonuyla kurulur.

## 7. Hareket ve performans

Hareketlerde yalnızca `opacity` ve `transform` değişir.

- **Gece sahnesi:** ışık fareyi, telefonda kaydırmayı izler. Gece fotoğrafı sabittir; her karede yalnızca 260px'lik ışık dairesi çizilir, üç reflektif bant ışığa uzaklığına göre parlar. Işık durunca döngü de durur.
- **Ürünler:** sahne sabit, beş grup kaydırdıkça değişir.
- Kaydırırken yerleşim ölçülmez; ölçüler yalnızca boyut değişince alınır.
- Görseller ayrı WebP dosyalarıdır, gerektikçe yüklenir; telefona `img/s/` sürümü gider.
- Hedef: 4 kat yavaşlatılmış işlemcide kare başına 16,7 ms.
- `prefers-reduced-motion` açıkken sahneler sabit ve okunur kalır.

## 8. Yapılacaklar ve yapılmayacaklar

**Yap:** gerçek ürün fotoğrafı kullan; dokuyu küçük alanda ve soluk kullan; bölüm başına tek fikir ver; renkleri değişkenden al.

**Yapma:**
- ❌ Doygun, sert veya neon arayüz rengi
- ❌ Çizgi film tarzı kıyafet çizimi, balon köşe, emoji
- ❌ Büyük alanda `clip-path`, `mask` veya `filter` animasyonu
- ❌ Sayfaya gömülü (base64) fotoğraf
- ❌ Doğrulanmamış sayı, sertifika veya müşteri yorumu
- ❌ Ürün üzerine sonradan logo eklemek
- ❌ Logoyu eğmek, parçalarını ayırmak, rengini değiştirmek

## 9. Uyarlanabilirlik

| Genişlik | Değişiklik |
|---|---|
| > 1000px | Tam menü, 7/5 kart ızgarası |
| 821–1000px | Tam ekran menü, tek sütun kart |
| ≤ 820px | Görsel üstte metin altta, süreç dikey |

Dokunma hedefi en az 44×44px. Yatay taşma yoktur.
