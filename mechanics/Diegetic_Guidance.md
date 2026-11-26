---
title: "Diegetic Guidance"
description: "4-Bucket game design & UE5/Unity 6/Godot 4 guide for Diegetic Guidance (Diegetic Guidance, UI_UX). Linked systems: Player Guidance, Volumetric Lighting & Darkness, Environmental Storytelling."
aliases: ["Diegetic Guidance"]
domain: "Diegetic Guidance"
department: "UI_UX"
bundle: "Bundle_3"
ku_count: 8
dual_core: "55% Creative / 45% Technical"
tags: [diegetic_guidance, ui_ux, bundle_3, 4-bucket-module]
linked_systems: ["Player Guidance", "Volumetric Lighting & Darkness", "Environmental Storytelling", "Adaptive Audio & Stems", "Mental Mapping", "Shader Rim & Silhouette"]
---

# Diegetic Guidance

> **Domain:** [[Diegetic_Guidance|Diegetic Guidance]] | **Department:** `UI_UX` | **Evidence Units:** `8` | **Dual-Core Balance:** `55% Creative / 45% Technical`  
> **Linked Systems:** [[Player_Guidance|Player Guidance]], [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]], [[Environmental_Storytelling|Environmental Storytelling]], [[Adaptive_Audio_Stems|Adaptive Audio & Stems]], [[Mental_Mapping|Mental Mapping]], [[Shader_Rim_Silhouette|Shader Rim & Silhouette]]

---

## 🧠 Sepet 1: Teori & Tasarım Felsefesi (Design Theory & Heuristics)

**Diegetic Guidance (Diegetik (HUD-suz) Yönlendirme)**: In-world spatial guidance using wind currents, volumetric god rays, pulsing emissives, NPC gaze, and spatialized audio cues. Bu sistemik yapı, tekil mekanikleri birbirine bağlayan makro oyun döngüsünün temel taşıdır; oyuncu niyeti ile çevresel/sistemik geri bildirim arasındaki netliği maksimize eder.

**Kütüphane Kanıtları (Corpus Insights):**
- Kanonik V2 tasarım derlemesinden çıkarılan sistemik prensip.

---

## ⚙️ Sepet 2: Motor & Kod Mimarisi (Engine & Code — UE5 / Unity 6 / Godot 4)

- **UE5:** `UGameplayStatics` ve `UActorComponent` tabanlı modüler `Diegetic_GuidanceComponent` üzerinde olay güdümlü (`Delegate`) mimari kurun.
- **Unity 6:** `ScriptableObject` veri tanımları + `C# EventChannel` ile sistemleri birbirinden ayrıştırın (decoupling).
- **Godot 4:** `Resource` veri sınıfları ve sinyal (`signal`) bağlantıları üzerinden veri akışını yönetin.

**Somut Motor Parametre Tablosu:**

| Parametre | Önerilen Değer | Veri Tipi | Uygulama Notu |
|---|---|---|---|
| `CoreStateTickHz` | `10 - 60 Hz` | `Fixed/Timer` | Primary update cadence for Diegetic Guidance |
| `FeedbackLatencyBudget` | `<= 50 ms` | `Millisecond` | Input-to-audiovisual response threshold |
| `TelemetrySampleRate` | `1.0 Hz` | `Analytics Event` | Tracks player friction & mastery curve |
| `DifficultyScaleClamp` | `0.80x - 1.25x` | `CurveFloat` | Balanced progression multiplier |

**Parametre Güven Profili:** `AI_SYNTHESIZED`: 4

**Derlenen Uygulama Reçeteleri:**
- Olay güdümlü (Event-Driven) modüler bileşen entegrasyonu.

---

## ✨ Sepet 3: Game Juice & Duyusal Geri Bildirim (UX, VFX, Audio & Feel)

- **Diegetic Guidance** durum geçişlerinde eşzamanlı görsel (VFX / materyal ton değişimi) ve işitsel (katmanlı SFX) vurgu.
- Oyuncu başarısını kutlayan diegetik onay işaretleri (parlama, kamera mikro tepkisi).


---

## ⚠️ Sepet 4: Anti-Pattern & Tasarım Tuzakları (Pitfalls & Failure Modes)

- **Diegetic Guidance İzolasyonu:** Bu sistemi diğer oyun döngülerinden kopuk, tek başına çalışan bir ada haline getirmek.
- **Totolojik Tasarım:** Mekaniklerin gerçek bir risk-ödül veya karar maliyeti üretmeden sadece yüzeysel etiket olarak kalması.


---

## 🔗 Bağlantılı Sistemler (Linked Systems Graph)

- [[Player_Guidance|Player Guidance]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Environmental_Storytelling|Environmental Storytelling]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Adaptive_Audio_Stems|Adaptive Audio & Stems]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Mental_Mapping|Mental Mapping]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Shader_Rim_Silhouette|Shader Rim & Silhouette]] — Çapraz sistem etkileşimi ve mekanik sinerjisi

**Kaynak Analiz Referansları:** `Canonical_V2_Corpus`

---

> [!TIP] **Bu kütüphaneyi çevrimdışı kullanmak ve kendi oyununuza uyarlamak ister misiniz?**
> Tam Obsidian Vault veritabanını, Unreal Engine 5 / Unity 6 / Godot 4 hazır parametre tablolarını, GDD şablonlarını, ChatGPT/Claude/NotebookLM sürükle-bırak paketlerini, API anahtarsız MCP Sunucusunu ve kendi anahtarınızla çalışan Yerel AI Sorgu Aracını (CLI) içeren **Supporter Pack**'i [Itch.io Supporter Pack](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp) üzerinden indirerek bu 7/24 büyüyen yaşayan kütüphaneye destek olabilirsiniz!
