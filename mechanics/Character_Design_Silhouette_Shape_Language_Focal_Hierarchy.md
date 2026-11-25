---
title: "Character Design — Silhouette, Shape Language & Focal Hierarchy"
description: "4-Bucket game design & UE5/Unity 6/Godot 4 guide for Character Design — Silhouette, Shape Language & Focal Hierarchy (Diegetic Guidance, ART). Linked systems: Volumetric Lighting & Darkness, Diegetic Guidance, Player Agency."
aliases: ["Character Design — Silhouette, Shape Language & Focal Hierarchy"]
domain: "Diegetic Guidance"
department: "ART"
bundle: "Bundle_3"
ku_count: 68
dual_core: "80% Creative / 20% Technical"
tags: [diegetic_guidance, art, bundle_3, 4-bucket-module]
linked_systems: ["Volumetric Lighting & Darkness", "Diegetic Guidance", "Player Agency", "Boss & Enemy Design — Visual Tells, Silhouettes & Phase Clarity", "Complete UI & HUD Architecture — 14-Screen Visual Hierarchy & Accessibility", "Environment Art Direction — Landmarks, Sightlines & Lighting Contrast"]
---

# Character Design — Silhouette, Shape Language & Focal Hierarchy

> **Domain:** [[Diegetic_Guidance|Diegetic Guidance]] | **Department:** `ART` | **Evidence Units:** `68` | **Dual-Core Balance:** `80% Creative / 20% Technical`  
> **Linked Systems:** [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]], [[Diegetic_Guidance|Diegetic Guidance]], [[Player_Agency|Player Agency]], [[Boss_Enemy_Design_Visual_Tells_Silhouettes_Phase_Clarity|Boss & Enemy Design — Visual Tells, Silhouettes & Phase Clarity]], [[Complete_UI_HUD_Architecture_14_Screen_Visual_Hierarchy_Accessibility|Complete UI & HUD Architecture — 14-Screen Visual Hierarchy & Accessibility]], [[Environment_Art_Direction_Landmarks_Sightlines_Lighting_Contrast|Environment Art Direction — Landmarks, Sightlines & Lighting Contrast]]

---

## 🧠 Sepet 1: Teori & Tasarım Felsefesi (Design Theory & Heuristics)

FZD School, Sinix ve Marco Bucci prensiplerinin sentezine göre oynanış odaklı karakter tasarımı üç kademede okunur: **(1) Silüet (Silhouette)** %100 saf siyah dolgu içinde bile oyuncunun karakter sınıfını ve silah menzilini 100 ms içinde tanımasıdır; **(2) Biçim Dili (Shape Language)** Daire = erişilebilir/destek, Kare = tank/stabil, Üçgen = tehlikeli/hızlı sinyali verir; **(3) Odak Hiyerarşisi & 60-30-10 Renk-Değer Dengesi** %60 nötr baz, %30 ikincil kütle, %10 yüksek kontrast odak noktası (yüz, silah ucu, pelerin tokası) sunar. Tüm kostüm, zırh ve modular ekipman yuvaları rig deformasyonuna ve LOD düşüşüne zarar vermeyecek kütle gruplamasına dayanmalıdır.

**Kütüphane Kanıtları (Corpus Insights):**
- Oyun, perma-death kurallarına sahiptir; ölüm anında tüm eşyalar sıfırlanır ve harita baştan üretilir.
- Rogue Legacy'de ölüm kalıcıdır; ancak birikmiş altın miras yoluyla yeni seçilen varisin yeteneklerini geliştirmek için aktarılır.
- Karakter tasarımı, oyuncuların karakterlerini kontrol etmelerine olanak sağlar.
- The game features a variety of independent game mechanics, design choices, and rules.
- Oyun, seviye atma sistemi ile karakterin yeteneklerini ve ekipmanlarını geliştirmesini sağlar.

---

## ⚙️ Sepet 2: Motor & Kod Mimarisi (Engine & Code — UE5 / Unity 6 / Godot 4)

- **UE5:** `USkeletalMeshComponent` üzerinde modular outfit slotları (`MasterPoseComponent` / `LeaderPoseComponent`) ve silah socket'leri (`weapon_r_socket`, `back_holster`) tanımlayın; `PostProcess` içinde gri skala değer (Value Audit) önizlemesi çalıştırın.
- **Unity 6:** `SkinnedMeshRenderer` + `MaterialPropertyBlock` ile karakter siluet rim light ve takım renk varyantlarını sıfır materyal kopyasıyla uygulayın.
- **Godot 4:** `Skeleton3D` + `BoneAttachment3D` ile silah/kalkan/kostüm eklemelerini ayrı sahne düğümleri olarak bağlayın.

**Somut Motor Parametre Tablosu:**

| Parametre | Önerilen Değer | Veri Tipi | Uygulama Notu |
|---|---|---|---|
| `SilhouetteReadabilityMs` | `<= 120 ms` | `UX Budget` | Instant player/class recognition from flat black cutout |
| `PaletteBalanceRatio` | `60% / 30% / 10%` | `Color Budget` | Primary neutral, secondary mass, 10% focal accent |
| `HeroFocalContrastDelta` | `>= 28% Luminance` | `Value Delta` | Face/weapon focal zone vs torso midtone separation |
| `RigDeformJointCap` | `<= 75 Active Bones` | `Int32` | Maintains 60fps skinning budget for modular props & outfits |

**Parametre Güven Profili:** `SOURCE_VERIFIED`: 4

**Derlenen Uygulama Reçeteleri:**
- [Unreal] Diogetic UI mekanik sisteminin temel tasarım amacı ve işlevi: Brothers. You can see it on his side, but most of the time the characters in Smash are way too small and the gameplay is way too chaotic to even notice that i
- [Unreal] Empty Space mekanik sisteminin temel tasarım amacı ve işlevi: Brothers. You can see it on his side, but most of the time the characters in Smash are way too small and the gameplay is way too chaotic to even notice that i
- [Unreal] Menu Design mekanik sisteminin temel tasarım amacı ve işlevi: Brothers. You can see it on his side, but most of the time the characters in Smash are way too small and the gameplay is way too chaotic to even notice that i
- [Unreal] 2D to 3D conversion: Welcome back to another installment of Good Design Bad Design, where we look at how games approach graphic design. While there's a lot of overlap between the two, good graphic design isn't exactly th

---

## ✨ Sepet 3: Game Juice & Duyusal Geri Bildirim (UX, VFX, Audio & Feel)

- Pelerin, atkı ve kemer aksesuarları (`secondary motion`) hareket başlangıcı ve duruşunda 2-3 kare gecikmeli salınım üreterek canlılık katar.
- Yakın dövüş silahı ve el odakları hareket halindeyken ince `Fresnel` kenar ışığı ve hareket izi (trail) ile okunaklı kalır.


---

## ⚠️ Sepet 4: Anti-Pattern & Tasarım Tuzakları (Pitfalls & Failure Modes)

- **Detay Gürültüsü (Noisy Micro-Detail):** Karakterin tüm gövdesini eşit frekansta kemer, dikiş ve plaka ile doldurup dinlenme (rest/negative space) alanı bırakmamak.
- **Oynanış Affordance İhlali:** Ağır yavaş zırhlı görünen karakterin hafif kırılgan büyücü gibi davranması.


---

## 🔗 Bağlantılı Sistemler (Linked Systems Graph)

- [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Diegetic_Guidance|Diegetic Guidance]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Player_Agency|Player Agency]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Boss_Enemy_Design_Visual_Tells_Silhouettes_Phase_Clarity|Boss & Enemy Design — Visual Tells, Silhouettes & Phase Clarity]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Complete_UI_HUD_Architecture_14_Screen_Visual_Hierarchy_Accessibility|Complete UI & HUD Architecture — 14-Screen Visual Hierarchy & Accessibility]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Environment_Art_Direction_Landmarks_Sightlines_Lighting_Contrast|Environment Art Direction — Landmarks, Sightlines & Lighting Contrast]] — Çapraz sistem etkileşimi ve mekanik sinerjisi

**Kaynak Analiz Referansları:** `Good_Design_Bad_Design_Vol._13_with_JoCat_-_Advance_Wars_Chicory_Astroneer_and_More_~_Design_Doc`, `Good_Design_Bad_Design_Vol._4_-_The_Best_and_Worst_of_Video_Game_Graphic_Design_~_Design_Doc`, `Good_Design_Bad_Design_Vol._9_-_The_Graphic_Design_of_Animal_Crossing_Resident_Evil_2_and_More`, `Weird_Gaming_Moments_9_-_El_Shaddai_-_Armaros_Fight`, `Final_Fantasy_IX_-_How_to_Pace_a_Game_~_Design_Doc`

---

> [!TIP] **Bu kütüphaneyi çevrimdışı kullanmak ve kendi oyununuza uyarlamak ister misiniz?**
> Tam Obsidian Vault veritabanını, Unreal Engine 5 / Unity 6 / Godot 4 hazır parametre tablolarını, GDD şablonlarını, ChatGPT/Claude/NotebookLM sürükle-bırak paketlerini, API anahtarsız MCP Sunucusunu ve kendi anahtarınızla çalışan Yerel AI Sorgu Aracını (CLI) içeren **Supporter Pack**'i [Itch.io Supporter Pack](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp) üzerinden indirerek bu 7/24 büyüyen yaşayan kütüphaneye destek olabilirsiniz!
