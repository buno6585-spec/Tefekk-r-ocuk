# Tefekkür Bahçesi (Android)

4–8 yaş arası çocuklar için yatay ekranda oynanan, Jetpack Compose + Kotlin ile geliştirilmiş eğitici tefekkür oyun uygulaması. Beş oyun, oyun başına 10 bölüm × 5 soru ve bölüm sonu rozetleri içerir.

## Özellikler

- **Bahçe (Ana Ekran):** Üç tema grubunda beş oyun kartı, animasyonlu bulutlar, rehber kelebek ve toplam rozet göstergesi (`X / 50`).
- **Bölüm Haritası:** Her oyun için 3 seviyeye ayrılmış 10 bölüm (`Seviye 1 · tanı`, `Seviye 2 · ilişkilendir`, `Seviye 3 · düşün`).
- **Beş Oyun:**
  1. **Susamış Çiçek (`g1`):** İhtiyaç sahibine doğru nimeti sürükle-bırak eşleştirmesi.
  2. **Kelebek Kanadı (`g2`):** Simetri tamamlama, doğa dönüşüm sıralaması ve renk eşleştirme.
  3. **İsimlerle Tanış (`g3`):** Nimeti doğru Esma-i Hüsna kartıyla eşleştirme; kartlara dokununca sesli okuma.
  4. **Gölgesini Bul (`g4`):** Nesneleri siyah silüet gölgeleriyle eşleştirme.
  5. **Mevsimleri Boya (`g5`):** Mevsim sahnesindeki nesneyi doğru renkle boyama ve dökülen mevsim taneleri.
- **İpucu Kelebeği ve Sesli Okuma:** 2 yanlış denemede İpucu Kelebeği ve sarı parıltı yardımı; Android `TextToSpeech` (`tr-TR`) ile Türkçe sesli anlatım.
- **Ödül ve Rozetler:** Bölüm sonunda konfeti, rozet ve Risale-i Nur vecizesi; Jetpack DataStore ile kalıcı ilerleme kaydı.
