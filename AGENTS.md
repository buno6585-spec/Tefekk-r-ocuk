# Tefekkür Bahçesi

4–8 yaş için, yatay ekranda oynanan Expo (SDK 58) + TypeScript oyun uygulaması. Beş oyun, oyun başına 10 bölüm × 5 soru. Web prototipinden (`tefekkur-kaynak/prototip (1).html`) aktarıldı; beş oyun ve Rozetlerim ekranı hazır.

## Mimari

- **Tuval:** Her ekran `Sahne` içinde çizilir. 844×390 tasarım tuvali ekrana orantılı ölçeklenir; içerideki bütün ölçüler prototipteki piksel değerleridir. Ölçek `useOlcek()` ile okunur.
- **Çizim:** Görsel dosyası yok. Nesneler `cizimler.json` içindeki parça tariflerinden `View`'lerle çizilir (`Cizim`, `Parcalar`). `oklch(...)` renkleri yüklenirken `renkleriCevir` ile çevrilir.
- **Soru akışı:** `src/app/oyun/[oyun]/[bolum].tsx` soru sırasını, yanlış sayısını, ipucunu ve sesli okumayı yönetir; oyun bileşenine bir `Akis` nesnesi verir (`yanlisYap`, `araBasari`, `coz`). Oyun bileşeni yalnızca kendi sahnesini ve bırakma kurallarını bilir.
- **Sürükle-bırak:** `Suruklenen` (gesture-handler v3 `usePanGesture` + reanimated). Bırakılan nokta tuval koordinatında gelir; hedef `bolgeBul` ile bulunur.
- **Yanlış / ipucu:** Yanlışta nazik bir cümle; `AYAR.ipucuSonrasi` (2) yanlışta `IpucuKelebegi` ve `Parilti` doğru parçayı gösterir.
- **Animasyon:** Reanimated CSS animasyonları (`animationName` anahtar kareleri).
- **Kalıcılık ve ses:** İlerleme AsyncStorage'da (`tb_prog_v1`, oyun başına biten bölüm sayısı). Sesli okuma `expo-speech`, `tr-TR`.
- **Bölüm sonu:** `bolumuBitir` → `/odul/[oyun]/[bolum]`; rozet ve o bölümün vecizesi gösterilip okunur.

## Klasör yapısı

```
src/
  app/                      Expo Router ekranları
    _layout.tsx             yazı tipi, yatay kilit, sağlayıcılar
    index.tsx               Bahçe (ana ekran, 5 oyun kartı)
    harita/[oyun].tsx       bölüm haritası
    oyun/[oyun]/[bolum].tsx soru akışı; oyuna göre bileşen seçer
    odul/[oyun]/[bolum].tsx rozet + vecize
    rozetler.tsx            kazanılan rozetler (oyun başına 10 nokta)
  oyun/                     oyun sahneleri: SusamisCicek (g1), KelebekOyunu (g2), IsimlerleTanis (g3), GolgesiniBul (g4), MevsimleriBoya (g5)
  components/               temel.tsx (Sahne, Yazi, Bas…), oyun.tsx (Suruklenen, UstSerit, ipucu), Cizim.tsx, Kelebek.tsx
  lib/                      ilerleme.tsx, renk.ts, ses.ts
  veri/                     icerik.json, cizimler.json, index.ts (tipler + yardımcılar)
  oyunlar.ts                oyun listesi, renkler, TUVAL, AYAR, HAZIR_OYUNLAR
tefekkur-kaynak/            prototip ve aktarım notu (yalnızca kaynak; uygulama okumaz)
```

## `src/veri/icerik.json` şeması

| Anahtar | İçerik |
| --- | --- |
| `sorular.g1`…`g5` | Oyun başına 50 soru. Sıra = bölüm × 5 + soru. |
| `esma` | 18 isim: `{ n: ad, m: anlam, bg: kart rengi, ic: simge nesnesi }` |
| `nesneAdlari` | nesne anahtarı → Türkçe ad (sesli okuma için) |
| `boyalar` | renk anahtarı → `{ c: renk, n: Türkçe ad }` |
| `boyananParcalar` | nesne → boyanacak parça indisleri (g5) |
| `sahneler` | `spring, summer, autumn, winter, night, day` → `{ sky, gr, sun, fall }` (g5 zemini) |
| `vecizeler` | 6 Risale-i Nur vecizesi. **Kelimesi kelimesine korunur; sadeleştirme, düzeltme yapılmaz.** |
| `bolumVecizeleri` | oyun → 10 bölüm için `vecizeler` indisi |

Soru biçimleri:

- **g1:** `{ s, s2?, q, nd, ok, op[], d, e }` — ihtiyaç sahibi, çözülünce dönüştüğü nesne, soru, yanlışta söylenen ihtiyaç, doğru nimet, seçenekler, doğru mesajı, esma anahtarı.
- **g2:** `tur` alanına göre üç tür:
  - `A` Basit Simetri: `{ sekiller: [{ s: daire|kare|ucgen|elmas, c: boya }], iz, q, d }`
  - `B` Dönüşüm Sıralaması: `{ sira: [nesne ×3], q, d }` (`sira` doğru sıradır)
  - `C` Renk Eşleştirme: `{ renkler: [boya ×2–3], q, d }`
- **g3:** `{ n: nimet, q, a: doğru esma, op: [esma ×3], ok: doğru mesajı }`
- **g4:** `{ it: [nesne ×3–4], d }` — soru metni yok, sabit giriş cümlesi kullanılır.
- **g5:** `{ o: nesne, sc: sahne, tag, q, ok: doğru boya, pal: [boya ×4], d }`

Nesne anahtarları `cizimler.json` → `nesneler` içinde, boya anahtarları `boyalar` içinde bulunmalıdır. İçerik değişince `src/veri/index.ts` içindeki tipleri de güncelle.

## Oyunlar

Her oyun: `src/oyun/` altında bileşen, `veri/index.ts`'te soru tipi, `oyun/[oyun]/[bolum].tsx`'te oyun seçimi ve zemin rengi, `HAZIR_OYUNLAR`'da anahtar. Mantık için prototipteki `drop` ve çizim bölümlerine bak.

- **g3 — İsimlerle Tanış:** Solda tek nimet, sağda `op`'tan tohumla karışık 3 Esma kartı (ad, anlam, simge). Nimet doğru karta sürüklenir. Yanlışta kartın adı ve anlamı söylenir; karta dokununca okunur.
- **g4 — Gölgesini Bul:** Üstte siyah silüetler, altta nesneler; iki sıra ayrı tohumla karışık (`tohum`, `tohum + 7`). Her nesne kendi gölgesine sürüklenir, hepsi eşleşince soru biter. Silüet `Cizim`'in `siluet` seçeneğiyle çizilir (prototipteki `filter: brightness(0)` karşılığı); eşleşen gölge yerinde renklenir. Soru metni: "Her eserin bir gölgesi var. Her birini kendi gölgesine sürükle."
- **g5 — Mevsimleri Boya:** `sahneler[sc]` zemini üzerinde boyanmamış büyük nesne ve 4 renk damlası. Doğru renk nesneye sürüklenince `boyananParcalar[o]` parçaları boyanır (`Cizim`'in `boya`/`boyanan` özellikleri); `fall` rengi varsa yağan taneler gösterilir.

## Çalışma kuralları

- Yeni görev bitmeden önce `npx tsc --noEmit` ve `npx expo lint` temiz geçmeli.
- Paket eklerken `npx expo install <paket>` kullan; sürümü SDK'ya göre o seçer.
- Expo, EAS ya da React Native API'sine dokunmadan önce `package.json`'daki `expo` sürümüne uyan belgeyi oku (`https://docs.expo.dev/versions/v58.0.0/`, dizin: `https://docs.expo.dev/llms.txt`); ezberden yazma. Bu projede gesture-handler v3 ve reanimated 4 kullanılıyor, eski API'ler geçerli değil.
- Gezinme yalnızca Expo Router ile; rota olmayan kod `src/app/` dışında durur. Dinamik rotalara `{ pathname, params }` biçiminde git (yazılı rotalar açık).
- `ios/` ve `android/` klasörleri elle oluşturulmaz; yerel ayarlar `app.json` üzerinden yapılır.
- Expo Go yalnızca kendi içindeki yerel modülleri çalıştırır; yerel kod içeren yeni bir kütüphane geliştirme derlemesi gerektirir.
- Kod içi adlar ve yorumlar Türkçedir; aynı şekilde devam et.
