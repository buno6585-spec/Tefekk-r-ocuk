# Tefekkür Bahçesi — Expo'ya aktarım notu

Bu klasör, web prototipinden Expo (React Native) uygulaması üretmek için kaynak dosyaları içerir.

## Dosyalar
- `prototip.html` — çalışan web prototipi. Ekran düzeni, renkler, animasyonlar ve oyun mantığı burada. Dosyanın sonundaki `<script type="text/x-dc">` bloğundaki `class Component` oyun mantığının tamamıdır.
- `icerik.json` — 250 soru (`sorular.g1` … `sorular.g5`, her biri 50 soru; sıra = 10 bölüm × 5 soru), Esma kartları, nesne adları, boya renkleri, sahneler.
- `cizimler.json` — 67 nesnenin çizim tarifi. Her nesne 100×100 kutuda parçalardan oluşur: `l,t,w,h` (konum/boyut), `r` (border-radius), `bg` (renk), isteğe bağlı `tf` (transform), `bd` (border), `sh` (box-shadow), `an` (animasyon).

## Hedef
- Expo + TypeScript, yatay (landscape) yönlendirme, tasarım tuvali 844×390 ve ekrana orantılı ölçekleme.
- Ekranlar: Bahçe (ana), Bölüm haritası (oyun başına 10 bölüm), 5 oyun ekranı, Rozet/nakarat, Rozetlerim.
- Oyunlar: g1 ihtiyaç→nimet sürükleme, g2 simetri boyama, g3 nimeti Esma kartına sürükleme, g4 gölge eşleme, g5 doğru rengi sürükleme.
- Seviye: bölüm 1–4 Seviye 1, 5–8 Seviye 2, 9–10 Seviye 3.
- Yanlışta nazik yönlendirme; 2. yanlışta İpucu Kelebeği. Seçenek sırası soru numarasına göre tohumlu karıştırılır (`mix` fonksiyonu).

## Web → React Native karşılıkları
- Sürükle-bırak: `react-native-gesture-handler` + `react-native-reanimated`.
- Sesli okuma (`speechSynthesis`): `expo-speech`, dil `tr-TR`.
- İlerleme kaydı (`localStorage`): `@react-native-async-storage/async-storage`.
- Yazı tipi Baloo 2: `@expo-google-fonts/baloo-2`.
- Renkler `oklch(...)` biçiminde; React Native desteklemiyorsa hex'e çevrilmeli.
- Çizimler iç içe `View`'lerle yapılabilir; `box-shadow` inset ve `filter: brightness(0)` (gölge silüeti) için `react-native-svg` ya da ayrı siyah silüet çizimi gerekir.
