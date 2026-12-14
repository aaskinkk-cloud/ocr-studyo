# OCR Stüdyo

**1.23** (04.12.2026) — Bozuk / silik belgelerde tanıma (çoklu geçiş)
- **Yeni ön işleme hattı:** 3×3 medyan (tuz-biber gürültüsü, leke), **CLAHE** (silik mürekkebi döşeme döşeme belirginleştirir), **Sauvola uyarlamalı eşikleme** (gölgeli/lekeli zeminde yazıyı ayırır), **tablo/form çizgisi silme** (uzun yatay-dikey çizgiler; harflere dokunmaz), küçük puntoda **×2 büyütme**. Mevcut kenar kırpma, perspektif, ışık dengeleme, kontrast, netleştirme ve eğim/yön düzeltme yerinde.
- **Çoklu geçiş:** sayfa güveni %82'nin altındaysa sayfa 3–4 farklı ön işlemeyle yeniden okunur; sözlük uyumu + güven puanı en yüksek sonuç seçilir. Çöp metnin "kazanmaması" için seçilen sonucun güveni de yükselmiş olmalı. Hangi hattın seçildiği sayfa notlarında yazar. Ayar: OCR ayarları › **Bozuk / silik belge modu** (açık gelir; kapatılırsa eski davranış).
- **Türkçe sözlük düzeltmesi** (150 bin kelime) seçilen sonuca uygulanır (eskisi gibi yalnız güveni düşük ve sözlükte olmayan kelimeler).
- **Düşük güvenli kelimeler işaretli:** güveni %55'in altındaki (ve sözlükle düzeltilmemiş) kelimeler metinde turuncu noktalı alt çizgiyle görünür ("kontrol et"). Dışa aktarılan Word/Excel/metin/PDF'te işaret yoktur.
- **Ölçüm (sentetik test seti, 9 belge, karakter doğruluğu, önce → sonra):** silik 100 → 100 · bulanık 74,3 → 74,3 · gürültülü 57,0 → **100** · gölgeli 100 → 100 · eğik 100 → 100 · küçük puntolu 100 → 100 · tablo çizgili 59,2 → **100** · fotokopi+JPEG 24,7 → **67,0** · ağır hasar (gürültü + gölge + bulanık + silik + JPEG) okunamadı → okunamadı. Ortalama süre artışı yalnız düşük güvenli sayfalarda (1–45 sn/sayfa).
- **Sınır (açıkça):** ağır hasarlı belgelerde ücretsiz yerel motorla (Tesseract) %100'e yakın sonuç garanti edilemez; bulanık belgede satır kaybı sürüyor (güven yüksek çıktığı için çoklu geçiş tetiklenmiyor). Gerçek belgelerle ölçüm için 5–10 örnek gerekir.
- Klasör Gözat'ın arka plan OCR'ı değişmedi (hız için).

**1.22** (01.12.2026) — Klasör Gözat arama ve mahalle düzeni
- **Kaçırılan dosyalar düzeldi (kök neden):** içerik taramasında PDF kapatılması beklenmediği için ortak PDF okuyucu kapanıyor, sonraki dosyalar hata verip "metinsiz" sayılıyor ve aranmıyordu. Dizin artık kendi ayrı okuyucusuyla çalışır.
- **Tam dizin:** seçilen klasör + tüm alt klasörlerdeki her PDF'in **tüm sayfaları** okunur (önceden ilk 6). Metin katmanı yoksa, anlamsızsa ya da tarayıcının görünmez (hatalı) katmanıysa sayfa **kendiliğinden OCR'lanır** — önce metin katmanları, OCR arka planda. İlerleme çubuğu, ⏸ Durdur / ▶ Devam; okunan metin cihazda saklanır (IndexedDB `ki_dizin`), değişmeyen dosya yeniden okunmaz.
- **Arama:** Türkçe harf (İ/ı/i, ş/s, ç/c, ğ/g, ö/o, ü/u) ve büyük/küçük harf duyarsız; ad-soyad sırası serbest, arada fazladan kelime olabilir (en çok 8 kelime); OCR hatalarına benzerlik eşleşmesi (1-2 harf, l/ı/1, 0/o, rn/m); bölünmüş kelime ("AR SLAN"); TC ile arama (boşluklu/noktalı yazım da). Hassasiyet: Sıkı / Normal / Geniş.
- **🔎 Ara → Sonuçlar sekmesi** (liste sütununda 📁 Liste | 🔎 Sonuçlar): skor, klasör yolu, kaynak (dosya adı / metin / OCR / tarayıcı katmanı) ve sayfa, bulunan metin parçası vurgulu. Sonuca tıklayınca dosya ilgili sayfasında açılır. Toplu seçim, 📋 Kopyala… / 📦 Taşı… (başka klasöre, önizlemeli), ⬇ CSV. Eski liste süzgeci de yeni bulunanları gösterir.
- **📊 İstatistik** (Sonuçlar'da, açılır): PDF/klasör sayısı, boyut, toplam sayfa, metin katmanından / OCR'la okunan, OCR bekleyen, tarayıcı katmanlı, okunamayan dosya/sayfa; aramada bulunan sayısı, skor bantları, kaynağa ve klasöre göre dağılım.
- **🏘 Mahallelere Ayır** (araç çubuğu): PDF metninde "… Mahallesi / Mah. / Köyü" (ya da "Mahalle: …") ile geçen Kabataş mahallesi bulunur (OCR hatalarına toleranslı). Birden fazla mahalle geçen ya da hiç bulunamayan PDF **Belirsiz**'e gider. Önizleme tablosu: mahalleye göre süzme, satır satır hedef değiştirme, seçilileri toplu atama, dosya önizleme, önizleme CSV. Mahalle klasörleri seçilen ana klasörün içinde oluşturulur; zaten doğru klasördeki dosyaya dokunulmaz. Mahalle listesi düzenlenebilir (varyantlar "=" sonrasında).
- **Güvenli taşıma:** önce önizleme + onay; kopyala → boyut doğrula → kaynağı sil; aynı adlı dosyanın üzerine yazılmaz ("ad (2).pdf"); her işlem ana klasördeki `_tasima_gunlugu.csv`'ye yazılır; **↩ Taşımayı Geri Al** son işlemi geri alır (klasör yeniden açılsa da). Yazma izni yoksa açık uyarı (telefon tarayıcıları klasöre yazamaz — bilgisayarda Chrome/Edge).
- "Metinsizleri OCR'la" düğmesi gerekmedi: OCR artık kendiliğinden yapılır.

**1.21** (06.11.2026) — İş ekranında sayfa seçimi: "Sayfa seç" açıkken kutucuklara tıklayarak (ya da her zaman Ctrl/⌘ + tık; Shift + tık aralık) birden çok sayfa seçilir; Tümü / Hiçbiri / seçili sayısı. "Seçilenler" menüsü: Excel – Sayfa Sayfa (her sayfa ayrı sekme), Excel – Tek Sayfada Alt Alta, Word / Excel / metin / aranabilir PDF / metin PDF / EPUB (yalnız seçili sayfalar — aralık alanı kendiliğinden dolar), seçilenleri yeniden tanı. Seçim varken üstteki Dışa Aktar da yalnız seçili sayfaları alır.

**1.20** (06.11.2026) — Kayıtlı işler listesinde seçim kutuları ve toplu işlem çubuğu (Tümünü seç · Seçimi kaldır · seçili sayısı). **Toplu kaydet:** seçili işler mevcut biçimlerin herhangi biriyle (Word, Excel, metin, aranabilir PDF, metin PDF, EPUB) ayrı dosyalar hâlinde, mevcut adlandırmayla; klasör seçilebilen tarayıcıda aynı adlı dosyanın üzerine yazılmaz, "(2)" eklenir. **Excel'e aktar:** Sayfa Sayfa (her belge ya da her sayfa ayrı sekme, Excel sekme adı kurallarına uygun) / Tek Sayfada Alt Alta (belge başlığı + sayfa başlıkları, metin kaydırma, satır yüksekliği). İlerleme yüzdesi, durdurma, hatalı belgeler diğerlerini durdurmaz; sonunda başarılı/hatalı sayısı ve hata listesi.

**1.19** (30.10.2026) — Açılış ekranındaki "Dosya seç" düğmesinde simge görünür (önceden düğme rengiyle aynıydı), simge ve yazı düğmede ortalı.

## 1.18 (23.10.2026) — Tam ekran düğmesi geri
- Kurulu uygulamada gizlenen tam ekran düğmesi yeniden görünür ve çalışır. Düğmeye basınca Chrome kendi "Tam ekrandan çıkmak için…" uyarısını bir kez gösterir (tarayıcı kuralı). Dokununca kendiliğinden tam ekran isteği gönderilmez.

## 1.17 (22.10.2026) — Kurulu uygulamada tam ekran düğmesi
- Ana ekrandan yüklenen uygulama baştan tam ekran açıldığı için tam ekran düğmesi gizlendi ve basılsa da tam ekran isteği gönderilmez. Önceden düğmeye basınca uyarı çıkıyor, sayfa yeniden diziliyor, yazılar kayboluyor / sayfa değişiyordu.

## 1.16 (22.10.2026) — Tam ekran uyarısı kesin çözüm
- Sayfanın kendiliğinden tam ekrana geçme istekleri (ilk dokunuşta, açılışta, dosya seçiciden dönünce) **tamamen kaldırıldı**; Chrome'un "Tam ekrandan çıkmak için…" uyarısı ekrana dokununca artık çıkmaz. Tam ekran isteği yalnız tam ekran düğmesine basınca gönderilir. Ana ekrandan yüklenen uygulama zaten tam ekran açılır.

## 1.15 (22.10.2026) — Açılışta tam ekran
- Ana ekrandan açılınca uygulama **doğrudan tam ekran** gelir (`manifest.webmanifest`: `"display": "fullscreen"`). Tarayıcı içinden tam ekran isteği gönderilmediği için Chrome'un "Tam ekrandan çıkmak için…" uyarısı da çıkmaz.
- Daha önce yüklenmiş simge eski ayarla açılabilir: simgeyi kaldırıp Chrome › ⋮ › **Uygulamayı yükle** ile yeniden yükle.

## 1.14 (22.10.2026) — Sessiz ekran
- **Tam ekran uyarısı:** Ana ekrandan açılan (kurulu, tam ekran) uygulamada içeriden tam ekran isteği gönderilmez → Chrome'un "Tam ekrandan çıkmak için yukarıdan sürükleyip…" uyarısı çıkmaz. Chrome sekmesinde tam ekrana her girişte bu uyarıyı tarayıcı kendisi gösterir; sayfa kapatamaz.
- **Kelimeye dokununca Google paneli:** Chrome'un "Dokunarak ara" paneli açılmasın diye sayfa (ve içindeki çerçeveler) dokunuşu kendisi karşılar. Uzun basıp seçme çalışır.
- Blok `/* SESSİZ EKRAN */` adıyla `index.html`'in başındadır; tüm uygulamalarda aynıdır.

Taranmış belge ve fotoğraftaki yazıyı metne çevirir (Türkçe OCR) — telefonda, dosyalar cihazdan çıkmaz.

**Uygulamayı aç:** https://aaskinkk-cloud.github.io/ocr-studyo/

Milli Emlak uygulamasının **OCR Stüdyo** modülü de buradan gelir: Milli Emlak açılışta bu sayfanın sürümünü (`sw.js`) okur, değişmişse yeni sürümü kendiliğinden indirir. Drive'a modül yüklemek gerekmez.

## Klasör İşleri (1.1)

Üst çubuktaki **📂 Klasör İşleri** düğmesi:

- **Toplu isimlendirme:** Klasördeki PDF'lerin ilk sayfasından *Adı Soyadı* ve *T.C. Kimlik No* okunur (TC doğrulamalı), dosyalar "Ad Soyad - TC" biçiminde yeniden adlandırılır (İsim+TC / yalnız isim / yalnız TC).
- **Ön izleme:** Klasör seçilince PDF listesi çıkar; ada tıklayınca işlemeden önce sayfalar görülür, istenmeyen dosyanın işareti kaldırılır (işlenmez).
- **Klasör Gözat:** PDF'leri tek tek gör; adı/TC'yi dosya adında ve belgenin tüm sayfalarında (OCR dahil) ara, sonuçları skor ve metin parçasıyla gör (🔎 Sonuçlar), PDF'leri mahalle klasörlerine ayır (🏘), güvenli taşı/kopyala ve geri al; bilgileri düzelt, alan seçip yalnız o bölgeyi oku, kaydet / geri al, incelendi işareti, tekrarlayan TC süzgeci, listeyi Excel'e aktar.
- **Cevabi yazı + tutanak:** Gelen yazının tarih, sayı ve kurumunu okuyup cevabi yazı ve tutanak taslağı hazırlar. A4 kâğıt görünümünde, sekmeli (Cevabi yazı / Tutanak); tutanak A4'e 2 adet basılır, tam ortada kesik çizgi; imza adları/unvanları düzenlenir, hatırlanır; tarih son cümlenin sonuna aynı satıra eklenir.
- **Tablolar:** Sayfadaki tabloları bulur; Excel / Word / panoya aktarır.
- **Ek alanlar:** İstediğin başlıkları yaz (ör. *Yüzölçümü, Ada / Parsel, Mahalle*); her belgede o başlığın değeri bulunur, sonuç tablosunda sütun olur, Excel'e aktarılır, istersen dosya adına eklenir. Başlıklar hatırlanır.

OCR, OCR Stüdyo'nun kendi okuma hattıyla yapılır (internet gerekmez). Klasörde yeniden adlandırma için Chrome/Edge'de **bilgisayardan** aç (telefon tarayıcıları klasöre yazma izni vermez).

## Ortak OCR motoru (`motor/`)

`motor/` klasörü OCR Stüdyo'nun gömülü tanıma motorunun ayrı dosyalarıdır (tesseract, çekirdek, Türkçe model). **Okur** taranmış kitapları bu dosyalarla okur; böylece iki uygulama aynı motoru kullanır. OCR Stüdyo kendi kopyasını `index.html` içinde taşımaya devam eder (internetsiz çalışması için). Motor güncellenirse bu klasör de aynı dosyalarla yenilenmeli.

## Kurulum

Chrome'da adresi aç → menü → **Ana ekrana ekle**. İnternetsiz de çalışır.

## Gizlilik

Dosyalar yalnız cihazında işlenir; hiçbir sunucuya gönderilmez.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `index.html` | Uygulamanın tamamı (tek dosya) |
| `sw.js` | Çevrimdışı önbellek ve sürüm (`V=P+'…'` — Milli Emlak buradan okur) |
| `manifest.webmanifest`, `icon.svg` | Ana ekran simgesi ve uygulama bilgileri |

## Sürüm

**1.13** — Cevabi yazı ve tutanakta kurum adları resmî yazışma kuralına göre yazılır: tamamı büyük harfle okunan kelimelerin yalnız baş harfi büyük kalır ("ÇAYBAŞI KAYMAKAMLIĞI Milli Emlak Şefliği" → "Çaybaşı Kaymakamlığı Milli Emlak Şefliği"); T.C., A.Ş., DSİ, TEDAŞ gibi kısaltmalar korunur, "ve" küçük yazılır. Metin düzenleme belirginleşti: **✎ Düzenle** düğmesi, kâğıt üzerinde düzenleme çerçevesi, tutanağın alt nüshasına tıklayınca üst nüsha düzenlenir, uzun tutanak kaydırılabilir; **↺ Yeniden oluştur** elle yapılan düzeltmeleri silip metni belgeden tekrar üretir.  
1.12 — Tutanak 2. imzacısı Milli Emlak parametrelerinden (Komisyon Üye 1 / Üye 2 ve unvanları) otomatik gelir, ikisinden biri seçilir. "İçerikte de ara" varsayılan açık; tarama 3 kat paralel, ilerleme liste başlığında.  
1.11 — Klasör Gözat'ta **İçerikte de ara**: ad dosya adında olmasa da PDF'in içinde geçiyorsa bulunur (tarayıcı OCR katmanı dahil, 1-2 harf OCR hatasına toleranslı, Türkçe karakter/boşluk duyarsız); okunan metin cihazda saklanır; metni olmayan PDF'ler istenirse OCR'lanır. Ön izleme penceresinin Kapat düğmesi düzeldi. Tutanakta 2. imzacı komisyon üyelerinden seçilir (Hasan AKÇAY / Halil AİŞEOĞLU).  
1.10 — Cevap/tutanak sayfasındaki Yazdır düğmesi çalışıyor (açılır pencere engellenirse sayfa içinden yazdırır); tutanakta imzalar 2 satır yukarıda (tarihle imza arası daraldı).  
1.9 — Tutanak başlığı ortalı, büyük (16 pt) ve kalın; ekranda ve çıktıda. Kopyalanınca metnin başına eklenir.  
1.8 — Tutanakta tarih son cümlenin sonunda, noktadan sonra bir boşlukla aynı satırda (…imza altına alınmıştır. 19.01.2026); ekranda ve çıktıda.  
1.7 — Cevabi yazı + tutanak sayfası yenilendi: A4 kâğıt, sekmeler, tutanak A4'e 2 adet (ortada kesik çizgi), imza alanı.  
1.6 — Bilgisayarda oluşturulmuş PDF'lerin metni □□ / bozuk görünmüyor (yazı tipi sorunu giderildi; bu belgelerin OCR'ı da düzeldi); klasör seçilince dosya listesi + ön izleme + işleme dahil/hariç.  
1.5 — Klasör İşleri OCR Stüdyo tasarımında (sade kartlar, aynı renkler, koyu tema); ek alanlar; sonuçları Excel'e aktarma; Klasör Gözat'ta dosya açılınca otomatik okuma.  
1.4 — Taranmış PDF'lerde tarayıcının (ör. Canon MF Toolbox) gömdüğü görünmez, hatalı OCR katmanı kullanılmaz; sayfa OCR Stüdyo motoruyla okunur. Dijital PDF'lerin metni aynen kullanılır.  
1.3 — Klasör İşleri sayfaları OCR Stüdyo'nun kendi okuma hattıyla okur (görüntü iyileştirme + gömülü Türkçe model + sözlüklü düzeltme): ana ekranda çıkan metnin aynısı. Ad/TC bulunamazsa ikinci geçiş ve eski okuma da denenir.  
1.2 — Klasör İşleri: ad sanılan cümle parçaları ("tapu kütüklerinin", "hanesinde belirtilen" vb.) elenir; emin olunamayan ad boş kalır, dosya yanlış adla adlandırılmaz.  
1.1 — Klasör İşleri eklendi (PDF toplu isimlendirme, Klasör Gözat, cevabi yazı + tutanak, tablo tarama).  
1.0 — GitHub'a taşındı (Milli Emlak 124 ile birlikte).


## milliemlak/ klasörü

Milli Emlak uygulamasının telefondan güncelleme paketi (şifreli). OCR Stüdyo ile ilgisi yoktur; ayrıntı `milliemlak/OKUBENI.md`.

Güncel paket: **Milli Emlak 208** (14.12.2026) — önceki paket 184'tü. Çalışma kuralları: `CLAUDE.md`, dersler: `tasks/lessons.md`.

## me/ — Milli Emlak tam ekran açılış sayfası (20.10.2026)

`https://aaskinkk-cloud.github.io/ocr-studyo/me/` — Milli Emlak (Apps Script) uygulamasını Google'ın uyarı bandı ve
tarayıcı çubuğu olmadan, ana ekrandan tam ekran açar. **Veri içermez**; uygulama adresi yalnız telefonun tarayıcısında
(localStorage) saklanır, depoya yazılmaz. Kendi `sw.js`'i yalnız `me/` klasörünü kapsar, önbellek tutmaz.
