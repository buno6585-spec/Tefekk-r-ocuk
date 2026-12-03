# ideBox — Claude Code proje yapısı (MD dosyaları)

onur.builds YouTube videosunda anlatılan, **Claude Code ile bir iOS uygulamasını mimarili şekilde geliştirmek** için hazırlanmış dosyalar. Uygulamanın kendisi (Swift kodu) bu depoda yok; yalnızca Claude'a projeyi anlatan yapı var.

```
CLAUDE.md                          ← giriş kapısı: Claude oturum başında okur (kurallar, teknolojiler, mimari)
.claude/
├── settings.json                  ← izinler (bilerek geniş: dosya okuma/yazma/düzenleme ve terminal komutları SORMADAN çalışır)
├── settings.local.json            ← izin verilen komutlar ve web kaynakları
├── skills/swiftui-engineering/    ← senior SwiftUI geliştirici skill'i
├── commands/                      ← /implement-feature ve /swift-review komutları
└── docs/
    ├── README.md                  ← hangi dosya ne zaman okunur (dizin)
    ├── project/                   ← PRODUCT-SPEC, ARCHITECTURE, DATA-PERSISTENCE, DESIGN-SYSTEM, ANIMATION, PERFORMANCE
    └── apple/                     ← Xcode'daki Apple dokümanları (iOS 26) + IOS27-UPDATES.md
```

## Nasıl kullanılır
1. Bu dosyaları kendi proje klasörünüze kopyalayın.
2. Klasörde `claude` çalıştırın ve önce şunu isteyin: "MD dosyalarını oku ve bunları benim projeme göre güncelle (uygulamanın adı, özellikleri, veri yapısı…)."
3. Sonra: "MD'leri oku ve projeyi kurallarımıza uygun şekilde geliştirmeye başla."

> ⚠️ `settings.json` izinleri bilerek açık bırakıldı (`Bash(*)`, `Write(*)` …): Claude terminal komutlarını sizden onay istemeden çalıştırır. İstemiyorsanız bu dosyayı kendi ihtiyacınıza göre daraltın.
