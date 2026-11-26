---
title: "Social Systems"
description: "4-Bucket game design & UE5/Unity 6/Godot 4 guide for Social Systems (Social Systems, MULTIPLAYER_ONLINE). Linked systems: Multiplayer, Retention & Live Systems, Player Agency."
aliases: ["Social Systems"]
domain: "Social Systems"
department: "MULTIPLAYER_ONLINE"
bundle: "Bundle_4"
ku_count: 8
dual_core: "35% Creative / 65% Technical"
tags: [social_systems, multiplayer_online, bundle_4, 4-bucket-module]
linked_systems: ["Multiplayer", "Retention & Live Systems", "Player Agency", "Diegetic Guidance", "Virtual Home & Belonging Hubs"]
---

# Social Systems

> **Domain:** [[Social_Systems|Social Systems]] | **Department:** `MULTIPLAYER_ONLINE` | **Evidence Units:** `8` | **Dual-Core Balance:** `35% Creative / 65% Technical`  
> **Linked Systems:** [[Multiplayer]], [[Retention_Live_Systems|Retention & Live Systems]], [[Player_Agency|Player Agency]], [[Diegetic_Guidance|Diegetic Guidance]], [[Virtual_Home_Belonging_Hubs|Virtual Home & Belonging Hubs]]

---

## 🧠 Sepet 1: Teori & Tasarım Felsefesi (Design Theory & Heuristics)

**Social Systems (Sosyal Sistemler ve Asenkron İşbirliği)**: Asynchronous bloodstains/messages, non-toxic ping wheels, shared world state, and social proof triggers. Bu sistemik yapı, tekil mekanikleri birbirine bağlayan makro oyun döngüsünün temel taşıdır; oyuncu niyeti ile çevresel/sistemik geri bildirim arasındaki netliği maksimize eder.

**Kütüphane Kanıtları (Corpus Insights):**
- Kanonik V2 tasarım derlemesinden çıkarılan sistemik prensip.

---

## ⚙️ Sepet 2: Motor & Kod Mimarisi (Engine & Code — UE5 / Unity 6 / Godot 4)

- **UE5:** `UGameplayStatics` ve `UActorComponent` tabanlı modüler `Social_SystemsComponent` üzerinde olay güdümlü (`Delegate`) mimari kurun.
- **Unity 6:** `ScriptableObject` veri tanımları + `C# EventChannel` ile sistemleri birbirinden ayrıştırın (decoupling).
- **Godot 4:** `Resource` veri sınıfları ve sinyal (`signal`) bağlantıları üzerinden veri akışını yönetin.

**Somut Motor Parametre Tablosu:**

| Parametre | Önerilen Değer | Veri Tipi | Uygulama Notu |
|---|---|---|---|
| `CoreStateTickHz` | `10 - 60 Hz` | `Fixed/Timer` | Primary update cadence for Social Systems |
| `FeedbackLatencyBudget` | `<= 50 ms` | `Millisecond` | Input-to-audiovisual response threshold |
| `TelemetrySampleRate` | `1.0 Hz` | `Analytics Event` | Tracks player friction & mastery curve |
| `DifficultyScaleClamp` | `0.80x - 1.25x` | `CurveFloat` | Balanced progression multiplier |

**Parametre Güven Profili:** `AI_SYNTHESIZED`: 4

**Derlenen Uygulama Reçeteleri:**
- Olay güdümlü (Event-Driven) modüler bileşen entegrasyonu.

---

## ✨ Sepet 3: Game Juice & Duyusal Geri Bildirim (UX, VFX, Audio & Feel)

- **Social Systems** durum geçişlerinde eşzamanlı görsel (VFX / materyal ton değişimi) ve işitsel (katmanlı SFX) vurgu.
- Oyuncu başarısını kutlayan diegetik onay işaretleri (parlama, kamera mikro tepkisi).


---

## ⚠️ Sepet 4: Anti-Pattern & Tasarım Tuzakları (Pitfalls & Failure Modes)

- **Social Systems İzolasyonu:** Bu sistemi diğer oyun döngülerinden kopuk, tek başına çalışan bir ada haline getirmek.
- **Totolojik Tasarım:** Mekaniklerin gerçek bir risk-ödül veya karar maliyeti üretmeden sadece yüzeysel etiket olarak kalması.


---

## 🔗 Bağlantılı Sistemler (Linked Systems Graph)

- [[Multiplayer]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Retention_Live_Systems|Retention & Live Systems]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Player_Agency|Player Agency]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Diegetic_Guidance|Diegetic Guidance]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Virtual_Home_Belonging_Hubs|Virtual Home & Belonging Hubs]] — Çapraz sistem etkileşimi ve mekanik sinerjisi

**Kaynak Analiz Referansları:** `Canonical_V2_Corpus`

---

> [!TIP] **Bu kütüphaneyi çevrimdışı kullanmak ve kendi oyununuza uyarlamak ister misiniz?**
> Tam Obsidian Vault veritabanını, Unreal Engine 5 / Unity 6 / Godot 4 hazır parametre tablolarını, GDD şablonlarını, ChatGPT/Claude/NotebookLM sürükle-bırak paketlerini, API anahtarsız MCP Sunucusunu ve kendi anahtarınızla çalışan Yerel AI Sorgu Aracını (CLI) içeren **Supporter Pack**'i [Itch.io Supporter Pack](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp) üzerinden indirerek bu 7/24 büyüyen yaşayan kütüphaneye destek olabilirsiniz!
