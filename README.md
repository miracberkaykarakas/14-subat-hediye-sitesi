# 14 Şubat Hediye Sitesi ♥

Sevdiklerin için tek sayfalık, romantik bir 14 Şubat hediye sayfası. Özelleştir, yayınla, linki paylaş.

[![Örnek site](https://img.shields.io/badge/♥_Örnek_site-Canlı_önizleme-ff69b4?style=for-the-badge)](https://tempaltelove.rf.gd)

![Örnek görsel](./örnek%20görsel.png)

---

## Ne var?

- **Tek dosya:** Sadece `index.html` — sunucu veya build gerekmez.
- **Hazır tasarım:** Pembe tonlar, yüzen kalpler, kartlar, mobil uyumlu.
- **Kolay özelleştirme:** Metinleri kendi cümlenle değiştir; online editör yeterli.
- **Ücretsiz yayınlama:** [InfinityFree](https://www.infinityfree.com) ile bedava hosting.

---

## Hızlı başlangıç

1. Repoyu indir veya `git clone` ile al.
2. `index.html` dosyasını tarayıcıda aç (önizleme).
3. Metinleri özelleştir ve [InfinityFree](https://www.infinityfree.com) ile yayınla — adımlar aşağıda.

---

## Nasıl özelleştirilir ve yayınlanır?

Bu sayfa, web sitesi kurmayı bilmeyen herkes için hazırlandı. Sadece **online editör** ile metinleri değiştirip, **ücretsiz hosting** ile yayınlayabilirsin.

### 1. Metinleri nasıl değiştiririm? (Online editör ile)

Web sitesi kurmak zorunda değilsin. Tarayıcıda açıp düzenleyebilirsin.

#### Adım 1: Dosyayı online editörde aç

- **[CodePen](https://codepen.io)** veya **[CodeSandbox](https://codesandbox.io)** gibi sitelere git.
- Yeni bir "Pen" veya "Project" oluştur.
- Sol tarafta **HTML** bölümüne tıkla.
- Bilgisayarındaki `index.html` dosyasını bir metin editörüyle (Not Defteri, VS Code vb.) aç, **tüm içeriği kopyala** ve online editörün HTML kısmına **yapıştır**.

#### Adım 2: Değiştirmek istediğin yerler

`index.html` içinde şu bölümleri arayıp kendi sözlerinle değiştir:

| Aranacak metin | Ne işe yarar? |
|----------------|----------------|
| `Senin İçin` | Sayfa başlığı (üstte görünen) |
| `Bu sayfa senin için hazırlandı` | Alt başlık |
| `Benim İçin` | İlk kartın başlığı |
| `Sevgili Günü'nde sana özel...` | Ana mesajın — **bunu mutlaka kendi cümlenle değiştir** |
| `Seni çok seviyorum...` | İkinci paragraf |
| `Sana Not` | İkinci kart başlığı |
| `İstersen bu metni...` | Not kartındaki açıklama |

- Sadece tırnak veya `>` `</` arasındaki **Türkçe metinleri** değiştir.
- `class="..."`, `id="..."`, `<p>`, `</p>` gibi kodlara dokunma.

#### Adım 3: Önizleme

- CodePen / CodeSandbox'ta **Preview** (Önizleme) butonuna tıkla.
- Beğendiğin hâle getirdikten sonra:
  - CodePen'de: **Export** → **Export .zip** ile indirip `index.html` dosyasını alabilirsin.
  - Ya da tüm HTML'i kopyalayıp Not Defteri'ne yapıştırıp `index.html` olarak kaydedebilirsin.

---

### 2. Siteyi ücretsiz yayınlamak (InfinityFree)

Siteni **bedava** ve **reklamsız** yayınlamak için [InfinityFree](https://www.infinityfree.com) kullanabilirsin.

#### InfinityFree nedir?

- **Ücretsiz** web hosting (PHP, MySQL destekler).
- **Sitenize reklam koymazlar** — sayfa tamamen sizin.
- **Ücretsiz alt alan adı** (örn. `seninadi.rf.gd`) veya kendi domain'ini bağlayabilirsin.
- Kayıt için kredi kartı gerekmez.

#### Adım 1: Kayıt ol

1. [https://www.infinityfree.com](https://www.infinityfree.com) adresine git.
2. **Register** / **Sign Up** ile e-posta ile hesap oluştur.
3. E-postadaki linke tıklayıp hesabı aktifleştir.

#### Adım 2: Hosting oluştur

1. Giriş yaptıktan sonra **Create Account** veya **New Hosting** benzeri bir buton görürsün.
2. **Free** planı seç.
3. Site adı / domain kısmında:
   - **Ücretsiz subdomain** seçersen: `seninadi.rf.gd` veya `seninadi.great-site.net` gibi bir adres verirler.
   - İstersen sonra **kendi domain'ini** (başka yerden aldığın) bu hesaba ekleyebilirsin.
4. Oluşturmayı bitir; birkaç dakika içinde "Active" olur.

#### Adım 3: Dosyaları yükle

1. Kontrol panelinde **Login to cPanel** veya **Control Panel** ile panele gir.
2. **File Manager** (Dosya Yöneticisi) aç.
3. `htdocs` (bazen `public_html`) klasörüne gir — sitenin ana klasörü burası.
4. Bu klasörün içine **tek dosya** yükle: düzenlediğin `index.html`.
   - Eğer zip ile export ettiysen, zip'i yükleyip panelde "Extract" ile aç; içinden `index.html`'i `htdocs` içine taşı.

#### Adım 4: Kontrol et

- Tarayıcıda şunu aç: `https://seninadi.rf.gd` (kendi verdiğin subdomain ne ise).
- 14 Şubat sayfan orada görünüyor olmalı.

---

### 3. Özet

1. **Metinleri değiştir:** Online editör (CodePen / CodeSandbox) ile `index.html` içindeki Türkçe cümleleri kendi sözlerinle değiştir.
2. **Yayınla:** [InfinityFree](https://www.infinityfree.com) ile ücretsiz hesap aç, `index.html` dosyasını `htdocs` içine yükle.

---

## Dosyalar

| Dosya | Açıklama |
|-------|----------|
| `index.html` | Hediye sayfası (tek sayfa, tüm stil ve script dahil) |
| `README.md` | Repo tanıtımı + nasıl özelleştirilir ve yayınlanır |

---

**Yapan:** [Miraç Berkay Karakaş](https://github.com/miracberkaykarakas) — 14 Şubat'ta herkes mutlu olsun ♥
