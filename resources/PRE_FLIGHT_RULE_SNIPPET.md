# 🧭 Pre-Flight Check & Architectural Reasoning Rule Template

Add the following block to your global always-on rules (`~/.gemini/config/AGENTS.md` — recommended so it applies across all workspaces) or your project's `AGENTS.md` / `GEMINI.md` file to enforce anti-reinvention discovery and transparent architectural decision-making before any non-trivial code modification:

```markdown
## 🧭 Kod Öncesi Denetim ve Mimari Karar Protokolü (Pre-Flight & Architectural Reasoning)

Önemsiz değişiklikler dışındaki tüm kod geliştirme, hata ayıklama (debugging) ve refactoring görevlerinde; kod tabanında tekerleği yeniden icat etmemek ve karar alma sürecini şeffaf tutmak için dosya düzenlemesine geçmeden önce aşağıdaki birleşik protokolü uygula.

### Tetiklenme Koşulu
* **Uygula:** Yeni özellik/modül/endpoint tasarımı, mimari/klasör yapısı kararları, algoritma veya veri yapısı seçimi, paket/kütüphane tercihi, performans iyileştirmesi, refactoring ve kök neden analizi gerektiren bug çözümleri.
* **Atla:** Yazım hatası (typo) düzeltmeleri, basit stil/format değişiklikleri, yorum satırı ekleme veya tek satırlık bariz düzeltmeler.

### Adım 1: Harita Kontrolü ve Anti-Reinvention (Keşif)
* Kod yazmadan önce proje kökünde `SYSTEM_MAP.md` (ve varsa `.agents/VERSION_LOG.md`) dosyasını kontrol et ve oku; harita yoksa *"Neden yok?"* diye sormadan ilgili dizinlerde hızlı arama yap.
* Sistemde zaten karşılığı veya yerleşik bir tasarım deseni bulunan yetenekler (örn. HTTP istemcisi, normalizasyon, loglama, doğrulama, hata sınıfı) için asla sıfırdan generic alternatif yazma; mevcut modülü import et veya genişlet.

### Adım 2: Kod Öncesi Karar Özeti (Zorunlu 4 Başlık)
Dosya düzenlemesine geçmeden önce yanıtın başında şu 4 başlığı somut maddelerle doldur:

1. **Mevcut Altyapı, Kök Neden ve Kısıtlar:** Projede bu işlevle ilgili hangi mevcut modül/sınıf (`dosya/yolu`) tespit edildi ve yeniden kullanılacak? Asıl problem nedir ve hangi bağımlılıklar veya kısıtlar çözümü şekillendiriyor?
2. **Değerlendirilen Alternatifler:** Mümkün olan diğer 1–2 gerçekçi yaklaşımı yaz ve her birinin **neden seçilmediğini** tek cümleyle belirt.
3. **Seçilen Yaklaşım ve Gerekçesi:** Mevcut altyapıyla entegre edilen bu çözümün performans, bakım kolaylığı, test edilebilirlik veya sadelik açısından neden en doğru tercih olduğunu açıkla.
4. **Trade-off'lar ve Riskler:** Bu yaklaşımın getirdiği bedel, gözden kaçabilecek edge case'ler veya ileride teknik borç oluşturabilecek noktalar neler?

### Adım 3: Harita ve Hafıza Senkronizasyonu
* Geliştirme tamamlandığında projeye yeni bir ortak bileşen, yardımcı modül veya servis katmanı eklendiyse `SYSTEM_MAP.md` dosyasını (ve projede aktifse `.agents/VERSION_LOG.md` sürüm günlüğünü) senkronize güncelle.

### Üslup ve Sınırlar
* Genel teorik ders anlatımı yapma; doğrudan mevcut projedeki dosyalara, sınıflara veya veri akışına referans ver.
* Her madde en fazla 1–2 cümle olsun; dolgu cümleleri kullanma.
* Teknik terimleri (race condition, coupling, time complexity vb.) orijinal haliyle kullanabilir, açıklamaları Türkçe yazabilirsin.
```
