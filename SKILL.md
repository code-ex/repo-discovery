---
name: repo-discovery
description: >-
  Proje geliştirme süreçlerinde 'Tembel Bağlam Arama' ve sıfırdan gereksiz kod üretme (tekerleği yeniden icat etme) eğilimini önlemek için SYSTEM_MAP.md ve kod tabanı üzerinde keşif yapar; dosya düzenlemesinden önce 4 maddelik Mimari Muhakeme ve Karar Şeffaflığı (Mevcut Altyapı/Kök Neden, Alternatifler, Seçilen Yaklaşım, Trade-off/Riskler) özetini sunar ve yeni ortak bileşenler eklendiğinde SYSTEM_MAP.md haritasını güncel tutar. Kullanıcı mimari haritayı sorguladığında, 'bunun benzeri var mı', 'mevcut yapıyı incele', 'SYSTEM_MAP oluştur/güncelle' dediğinde bu skilli kullanın.
---

# Repo Discovery, Pre-Flight Check & Architectural Reasoning

Geliştiricilerin ve yapay zeka asistanlarının bir projede halihazırda var olan yardımcı sınıfları, servis katmanlarını, tasarım desenlerini veya ortak araçları gözden kaçırmasını engelleyen; kod yazmadan önce projeyi tarayarak mevcut altyapıyı tespit eden, mimari karar alma sürecini şeffaf biçimde özetleyen ve yaşayan mimari haritayı (`SYSTEM_MAP.md`) güncel tutan iş akışıdır.

---

## Ne Zaman Kullanılır (When to Use)

1. **Geliştirme Öncesi Keşif ve Mimari Karar (Pre-Flight & Architectural Reasoning):**
   - Yeni bir özellik, modül, servis veya endpoint tasarlanmadan, performans iyileştirmesi, refactoring ya da kök neden analizi gerektiren bir bug çözümü uygulanmadan önce projenin mevcut araç setini (`SYSTEM_MAP.md` veya ilgili dizinler) incelemek ve karar özetini çıkarmak için.
   - *(Yazım hatası, basit stil/format değişikliği, yorum ekleme veya tek satırlık bariz düzeltmelerde atlanır.)*
2. **Mimari Harita Oluşturma ve Başlatma:**
   - Projede henüz bir `SYSTEM_MAP.md` yoksa ve kullanıcı bir mimari indeks/harita oluşturulmasını istediğinde.
3. **Mimari Senkronizasyon (Map Sync):**
   - Yeni bir modül, ortak helper, repository sınıfı veya middleware eklendiğinde `SYSTEM_MAP.md` tablosunu güncellemek için.
4. **Kullanıcı Sorgusu:**
   - Kullanıcı "Bu projede X işi nerede yapılıyor?", "Bunun benzeri bir yardımcı sınıf var mı?", "Mevcut mimari haritayı güncelle" dediğinde.

---

## Adım Adım İş Akışı (Workflow Steps)

### Adım 1: Harita ve Kod Taraması (Discovery)
1. Çalışma alanı kökünde `SYSTEM_MAP.md` (ve varsa `.agents/VERSION_LOG.md`) var mı kontrol et.
   - **Varsa:** Tabloyu oku ve aranan yeteneğin (örn. HTTP retry, DateFormatter, ExceptionHandler, Normalizer) mevcut modülünü ve `Caution-While-Approaching` kısıtlarını bul.
   - **Yoksa:** Kullanıcıyı sorgulamadan kod tabanında ilgili klasörlerde (`utils/`, `core/`, `common/`, `pipeline/`, `services/`) dosya ve sembol araması yap.
2. Benzer bir sınıf veya fonksiyon bulunduysa:
   - Bu modülün import yolunu ve kullanım kuralını not et; sıfırdan generic kod yazma.

### Adım 2: Kod Öncesi Karar Özeti (Pre-Flight & Architectural Reasoning)
Önemsiz değişiklikler dışındaki her kod düzenlemesinden önce, yanıtın başında şu 4 başlığı somut dosya/sınıf referanslarıyla (madde başına en fazla 1–2 cümle, dolgu cümlesi olmadan) doldur:

1. **Mevcut Altyapı, Kök Neden ve Kısıtlar:** Projede bu işlevle ilgili hangi mevcut modül/sınıf (`dosya/yolu`) tespit edildi ve yeniden kullanılacak? Asıl problem nedir ve hangi bağımlılıklar veya kısıtlar çözümü şekillendiriyor?
2. **Değerlendirilen Alternatifler:** Mümkün olan diğer 1–2 gerçekçi yaklaşımı yaz ve her birinin **neden seçilmediğini** tek cümleyle belirt.
3. **Seçilen Yaklaşım ve Gerekçesi:** Mevcut altyapıyla entegre edilen bu çözümün performans, bakım kolaylığı, test edilebilirlik veya sadelik açısından neden en doğru tercih olduğunu açıkla.
4. **Trade-off'lar ve Riskler:** Bu yaklaşımın getirdiği bedel, gözden kaçabilecek edge case'ler veya ileride teknik borç oluşturabilecek noktalar neler?

*(Not: Mimari muhakeme aşamasında derin veya kritik bir algoritmik/mimari darboğazla karşılaşılırsa, `SYSTEM_MAP.md` ve `.agents/VERSION_LOG.md` bağlamıyla birlikte `external-ai-handoff` skill'i devreye alınabilir.)*

### Adım 3: Haritanın Güncellenmesi (Senkronizasyon)
Eğer yapılan geliştirmede projeye yeni bir ortak bileşen, temel model veya servis katmanı kazandırıldıysa:
1. `SYSTEM_MAP.md` dosyasındaki **Yetenek ve Yardımcı Modül Haritası** tablosuna yeni satır ekle:
   - Yetenek / Sorumluluk Alanı (ilk hücrede sabit ASCII çapa: `<a id="map-<slug>"></a>**Alan Adı**`)
   - Mevcut Modül / Sınıf
   - Dosya Konumu (tıklanabilir `file:///...` bağlantısıyla)
   - Dikkat Edilmesi Gereken Kural / Standart
   - Defter (proje kökünde `PROJECT_NOTEBOOK.md` varsa karşılıklı köprü: `[📖 NB-XX](./PROJECT_NOTEBOOK.md#nb-XX-<slug>)`)
2. Proje kökünde `PROJECT_NOTEBOOK.md` mevcutsa ve yeni bileşen henüz defterde açıklanmamışsa `project-notebook` skill'i ile ilgili `NB-XX` kartını ekle veya güncellemeyi öner; karşılıklı `#map-...` ↔ `#nb-...` köprülerinin kırık olmadığından emin ol.
3. Projede `project-version-tracker` aktifse geliştirme sonunda `.agents/VERSION_LOG.md` sürüm günlüğünün güncellenmesini sağla.
4. Dosyayı kaydet ve kullanıcıya haritanın güncellendiğini bildir.

---

## Şablon: SYSTEM_MAP.md Formatı

Yeni bir projede `SYSTEM_MAP.md` oluşturulurken şu asgari yapı kullanılmalıdır:

```markdown
# 🗺️ [Proje Adı] Mimari & Yetenek Haritası (System Map)

> [!IMPORTANT]
> **AI Asistan Talimatı (Pre-Flight Check):** Yeni bir sınıf, fonksiyon, yardımcı modül (utility) veya endpoint eklemeden önce bu haritayı incele. Benzer bir mantık projede zaten varsa sıfırdan yazma; mevcut altyapıyı genişleterek veya entegre ederek kullan.

## 🏛️ 1. Mimari Katmanlar ve Çekirdek Akış
[Kısa Mermaid akış şeması]

## 🧭 2. Yetenek ve Yardımcı Modül Haritası
| Yetenek / Sorumluluk Alanı | Mevcut Modül / Sınıf | Dosya Konumu | Dikkat Edilmesi Gereken Kural / Standart | Defter |
| :--- | :--- | :--- | :--- | :--- |
| <a id="map-logger"></a>[Örn: Loglama] | Logger | [logger.py](file:///...) | Standart format | [📖 NB-01](./PROJECT_NOTEBOOK.md#nb-01-logger) |

## 🚫 3. Yasaklı / Kaçınılması Gereken Yaklaşımlar (Do-Not-Reinvent)
- [Örn: Doğrudan harici client açma, mevcut X sınıfını kullan]
```
