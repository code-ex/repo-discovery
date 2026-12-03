# Repo Discovery, Pre-Flight Check & Architectural Reasoning - Antigravity Skill

[![Antigravity Skill](https://img.shields.io/badge/Antigravity-Skill-blue.svg)](https://github.com/code-ex/repo-discovery)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Yapay zeka asistanlarının (Google Antigravity vb.) kod tabanında halihazırda var olan yardımcı sınıfları, servis katmanlarını veya mimari desenleri gözden kaçırıp **"Tembel Bağlam Arama" (Lazy Context Retrieval)** veya **"Üretim Önyargısı" (Generation Bias)** ile tekerleği sıfırdan icat etmesini önleyen; aynı zamanda önemsiz değişiklikler dışındaki her kodlama görevinden önce **4 maddelik Mimari Muhakeme ve Karar Şeffaflığı** sunmasını sağlayan **Antigravity Agent Skill**'idir.

---

## 🎯 Çözülen Temel Problem

Yapay zeka asistanları kod yazarken iki yaygın refleks gösterir:
1. Var olan kodu arayıp anlamaktansa sıfırdan bildikleri generic bir yöntemi üretmeyi daha "ucuz" bulurlar (kod tabanında özel bir `DateHelper` veya `ResilientHttpClient` varken standart kütüphane açmak gibi).
2. Hangi alternatifleri elediklerini, hangi kısıtlara takıldıklarını ve olası edge case risklerini açıklamadan doğrudan dosya düzenlemeye geçerler.

**`repo-discovery`**, bu iki sorunu tek bir **Kod Öncesi Denetim ve Mimari Karar Kapısı (Pre-Flight & Architectural Reasoning Gate)** altında birleştirir.

---

## 🚀 Temel Yetenekler

1. **Yaşayan Mimari Haritası (`SYSTEM_MAP.md`):**
   - Projenin kök dizininde yer alan, kod içermeyen; sadece modül, ortak yardımcı sınıf, veri sözleşmesi ve kuralları indeksleyen hafif bir yetenek haritası tutar.
2. **Birleşik Pre-Flight & Mimari Karar Özeti (4 Zorunlu Başlık):**
   - Önemsiz değişiklikler (typo, yorum, basit format) dışındaki tüm özellik, bug fix, refactoring ve performans görevlerinde kod yazmadan önce şu 4 başlığı somut dosya referanslarıyla sunar:
     1. **Mevcut Altyapı, Kök Neden ve Kısıtlar** (Anti-Reinvention tespiti + problem analizi)
     2. **Değerlendirilen Alternatifler** (1–2 gerçekçi seçenek ve elenme nedenleri)
     3. **Seçilen Yaklaşım ve Gerekçesi** (performans, bakım, sadelik ve mevcut altyapıyla uyum)
     4. **Trade-off'lar ve Riskler** (edge case'ler ve olası teknik borçlar)
3. **Sıfırdan Yazma Yasağı (Anti-Reinvention):**
   - Projede mevcut bir karşılık varsa asla bağımsız generic çözümler üretilmez; var olan yapı import edilir veya genişletilir.
4. **Çift Yönlü Harita Senkronizasyonu:**
   - Projeye yeni bir ortak yetenek veya yardımcı modül eklendiğinde `SYSTEM_MAP.md` tablosu (ve varsa `PROJECT_NOTEBOOK.md` `#map-... ↔ #nb-...` çapaları) otomatik güncellenir.
5. **Esnek Denetim:**
   - Projede `SYSTEM_MAP.md` yoksa kullanıcı bloklanmaz veya *"Neden harita yok?"* diye sorgulanmaz; mevcut dosyalarda hızlı arama yapılarak yola devam edilir.

---

## 📁 Dizin Yapısı

```text
repo-discovery/
├── SKILL.md                          # Ana skill talimatları ve iş akışı
├── README.md                         # Tanıtım ve kullanım rehberi
├── LICENSE                           # MIT Lisansı
└── resources/
    ├── SYSTEM_MAP_TEMPLATE.md        # Yaşayan mimari harita şablonu
    └── PRE_FLIGHT_RULE_SNIPPET.md    # Global/proje AGENTS.md kural parçacığı
```

---

## 💻 Kurulum

### Yöntem 1: Global Kurulum (Tüm Projeler İçin - Önerilen)

Tüm Antigravity projelerinizde aktif olması için global yetenek dizinine klonlayın:

```bash
# Windows (PowerShell)
git clone https://github.com/code-ex/repo-discovery.git "$env:USERPROFILE\.gemini\config\skills\repo-discovery"

# Linux / macOS
git clone https://github.com/code-ex/repo-discovery.git ~/.gemini/config/skills/repo-discovery
```

### Yöntem 2: Çalışma Alanı (Workspace) Kurulumu

Yalnızca tek bir repoda geçerli olmasını isterseniz:

```bash
mkdir -p .agents/skills
git clone https://github.com/code-ex/repo-discovery.git .agents/skills/repo-discovery
```

---

## ⚙️ Kural Entegrasyonu (Always-On Global / Proje Kuralı)

Skill dosyaları (`SKILL.md`) bağlama isteğe bağlı (on-demand) yüklendiğinden; **Pre-Flight Check + Mimari Muhakeme** protokolünün her bug fix, refactoring ve yeni özellik görevinde koşulsuz (`always_on`) çalışması için `resources/PRE_FLIGHT_RULE_SNIPPET.md` içindeki kural bloğunu global `~/.gemini/config/AGENTS.md` (tüm projeler için) veya proje kökündeki `AGENTS.md` / `GEMINI.md` dosyasına ekleyin:

```markdown
## 🧭 Kod Öncesi Denetim ve Mimari Karar Protokolü (Pre-Flight & Architectural Reasoning)

### Tetiklenme Koşulu
* **Uygula:** Yeni özellik/modül/endpoint tasarımı, mimari/klasör yapısı kararları, algoritma veya veri yapısı seçimi, paket/kütüphane tercihi, performans iyileştirmesi, refactoring ve kök neden analizi gerektiren bug çözümleri.
* **Atla:** Yazım hatası (typo) düzeltmeleri, basit stil/format değişiklikleri, yorum satırı ekleme veya tek satırlık bariz düzeltmeler.

### Adım 1: Harita Kontrolü ve Anti-Reinvention (Keşif)
* Kod yazmadan önce proje kökünde `SYSTEM_MAP.md` (ve varsa `.agents/VERSION_LOG.md`) dosyasını kontrol et; harita yoksa sormadan ilgili dizinlerde hızlı arama yap.
* Sistemde zaten karşılığı olan yetenekler için sıfırdan generic alternatif yazma; mevcut modülü import et veya genişlet.

### Adım 2: Kod Öncesi Karar Özeti (Zorunlu 4 Başlık)
1. **Mevcut Altyapı, Kök Neden ve Kısıtlar:** Tespit edilen mevcut modül/sınıf, asıl problem ve bağımlılıklar.
2. **Değerlendirilen Alternatifler:** 1–2 gerçekçi alternatif ve her birinin neden seçilmediği.
3. **Seçilen Yaklaşım ve Gerekçesi:** Performans, bakım, test edilebilirlik ve sadelik gerekçesi.
4. **Trade-off'lar ve Riskler:** Bedel, edge case'ler ve olası teknik borç noktaları.

### Adım 3: Harita ve Hafıza Senkronizasyonu
* Geliştirme tamamlandığında yeni ortak bileşen eklendiyse `SYSTEM_MAP.md` (ve aktifse `.agents/VERSION_LOG.md`) dosyasını güncelle.
```

---

## 🔗 Antigravity Mühendislik Ekosistemi (Birlikte Daha İyi Çalışır)

Bu repo tek başına kullanılabildiği gibi, aşağıdaki tamamlayıcı Antigravity skill repolarıyla **doğrudan bağlantı noktalarına** sahiptir ve birlikte kurulduğunda uçtan uca bir yapay zeka mühendislik iş akışı oluşturur:

```mermaid
flowchart LR
    A["1. Oturum Başlangıcı\nproject-version-tracker\n(.agents/VERSION_LOG.md)"] --> B["2. Keşif & Mimari Karar\nrepo-discovery\n(SYSTEM_MAP.md + 4 Başlık)"]
    B -- "Derin darboğaz / kritik karar" --> C["3. Dış Model Desteği\nexternal-ai-handoff\n(Self-Contained Paket & Entegrasyon)"]
    C --> B
    B --> D["4. Kodlama & Senkronizasyon\nSYSTEM_MAP.md + VERSION_LOG.md"]
```

| Repo | Rolü | `repo-discovery` ile Bağlantı Noktası |
| :--- | :--- | :--- |
| **[repo-discovery](https://github.com/code-ex/repo-discovery)** *(Bu Repo)* | Kod öncesi keşif, Anti-Reinvention, 4 maddelik Mimari Muhakeme ve `SYSTEM_MAP.md` | İş akışının karar ve mimari harita merkezidir. |
| **[project-version-tracker](https://github.com/code-ex/project-version-tracker)** | Semantik versiyonlama (`vX.Y.Z`), `.agents/VERSION_LOG.md` AI hafızası ve `Caution-While-Approaching` regresyon kalkanı | `repo-discovery` kod öncesi taramada `.agents/VERSION_LOG.md` içindeki regresyon kalkanı kısıtlarını okur; geliştirme bittiğinde ise yeni modül `SYSTEM_MAP.md`'ye, sürüm kaydı `VERSION_LOG.md`'ye senkronize işlenir. |
| **[external-ai-handoff](https://github.com/code-ex/external-ai-handoff)** | Karmaşık mimari/algoritmik problemleri dış AI modellerine aktarma ve gelen çözümü koda entegre etme | `repo-discovery`'nin Mimari Muhakeme aşamasında çözülemeyen derin bir engel tespit edildiğinde, `SYSTEM_MAP.md` mimari bağlamıyla handoff paketi hazırlanır; dönen çözüm mevcut modülleri ezmeden (Anti-Reinvention) projeye uygulanır. |

---

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) kapsamında lisanslanmıştır.
