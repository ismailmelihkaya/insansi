# Agent'lar için rehber

Bu dosya İnsansı'yı paketini ve komutunu bozmadan nasıl değiştireceğinizi anlatır.

## Repoda ne var

İnsansı Markdown ile yazılmış bir agent skill'idir. Derleme adımı yoktur.

- `SKILL.md` agent'ın okuduğu ana komuttur ve tek doğru kaynaktır.
- `profiller/*.md` meslek profilleridir. `SKILL.md` metin türüne göre ilgili profili okumayı söyler.
- `README.md` kurulumu, kullanımı ve kalıpları anlatır.
- `.claude-plugin/`, `.cursor-plugin/`, `package.json` ve `agents/openai.yaml` farklı agent'lar için paket dosyalarıdır.

## Değişiklik kuralları

- **Kalıplar:** 1'den başlayıp boşluksuz numaralanır, güçlüden zayıfa sıralanır. Kalıp ekler, siler veya yeniden numaralarsanız README tablolarını, README bölüm başlığını ve tüm § göndermelerini güncelleyin.
- **Profiller:** Yeni profil eklerken hem `SKILL.md` içindeki profil tablosuna hem README'deki tabloya satır ekleyin. Profil yapısı: kapsam, önce uygulanacak kurallar, tipik izler, doğru ses, önce/sonra örneği, kontrol listesi.
- **Sürüm:** `SKILL.md` içindeki `metadata.version`, `CHANGELOG.md` ilk başlığı, `.claude-plugin/plugin.json` ve `.cursor-plugin/plugin.json` aynı sürümü taşır.
- **Uzunluk:** `SKILL.md`'nin her kelimesi her kullanımda okunur. Kelime ekleyen değişiklik bunu hak etmeli. Mesleğe özgü kurallar `SKILL.md`'ye değil profillere gider.
- **Örnekler:** Örneklerde gerçek kişi ve şirket adı kullanmayın. Her "Sonra" yalnızca "Önce" metninde veya örneğin "Kullanıcının verdiği bilgi" satırında bulunan bilgiyi kullanır. Modeller kurallardan çok örnekleri taklit eder; bilgi ekleyen tek bir örnek "uydurma" kuralını boşa çıkarır.
- **Kontroller:** Yayınlamadan önce `npx skills add . --list` ve `claude plugin validate .` çalıştırın.

## Yazım üslubu

Bu repodaki her metin İnsansı'nın kendi kurallarına uymalı: kararla başla, sade kelime, etken çatı, kısa cümle, uzun tire yok.
