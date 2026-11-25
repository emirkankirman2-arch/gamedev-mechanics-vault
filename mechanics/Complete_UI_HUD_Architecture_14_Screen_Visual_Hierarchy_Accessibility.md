---
title: "Complete UI & HUD Architecture — 14-Screen Visual Hierarchy & Accessibility"
description: "4-Bucket game design & UE5/Unity 6/Godot 4 guide for Complete UI & HUD Architecture — 14-Screen Visual Hierarchy & Accessibility (Diegetic Guidance, UI_UX). Linked systems: Character Design — Silhouette, Shape Language & Focal Hierarchy, Economy, Progression."
aliases: ["Complete UI & HUD Architecture — 14-Screen Visual Hierarchy & Accessibility"]
domain: "Diegetic Guidance"
department: "UI_UX"
bundle: "Bundle_3"
ku_count: 17
dual_core: "67% Creative / 33% Technical"
tags: [diegetic_guidance, ui_ux, bundle_3, 4-bucket-module]
linked_systems: ["Character Design — Silhouette, Shape Language & Focal Hierarchy", "Economy", "Progression", "Combat"]
---

# Complete UI & HUD Architecture — 14-Screen Visual Hierarchy & Accessibility

> **Domain:** [[Diegetic_Guidance|Diegetic Guidance]] | **Department:** `UI_UX` | **Evidence Units:** `17` | **Dual-Core Balance:** `67% Creative / 33% Technical`  
> **Linked Systems:** [[Character_Design_Silhouette_Shape_Language_Focal_Hierarchy|Character Design — Silhouette, Shape Language & Focal Hierarchy]], [[Economy]], [[Progression]], [[Combat]]

---

## 🧠 Sepet 1: Teori & Tasarım Felsefesi (Design Theory & Heuristics)

Modern oyun arayüz mimarisi **14 temel ekran/bileşenin** tamamında tutarlı tipografi, ikonografi, görsel hiyerarşi, gamepad/fare odak netliği, yerelleştirme genişleme payı (%30 metin büyümesi) ve renk körlüğü erişilebilirliği sunar: **(1) HUD** (sağlık/stamina/nişangah/pusula), **(2) Inventory** (ızgara/filtre/karşılaştırma), **(3) Crafting** (malzeme eksikliği önizleme), **(4) Skill Tree** (kilit/açık/seçili düğüm kontrastı), **(5) Quest Log**, **(6) Dialogue** (alt yazı arka plan kutusu & seçim çarkı), **(7) Shop/Vendor**, **(8) Map/Minimap**, **(9) Main Menu**, **(10) Pause Menu**, **(11) Settings** (görsel önizlemeli erişilebilirlik & tuş atama), **(12) Party/Loadout**, **(13) Boss Health Bar** (faz çizgili alt banner) ve **(14) Notification/Toast**. Kritik durumlar hiçbir zaman yalnızca kırmızı-yeşil renk farkıyla verilmemeli; şekil + ikon + metin etiketi eşleştirilmelidir.

**Kütüphane Kanıtları (Corpus Insights):**
- Oyun, açık dünya tasarımı ile başlar ve oyuncuların serbestçe dolaşabilmeleri için tasarlanmıştır.
- Seamless Open World Design — but not really much of a level select system. Mario 3 was the start of how the course clear style Mario games would be structured, where it implemented an actual level select as a collection of world
- The UI/UX wasn't very good — You should be able to jump around from puzzle to puzzle. So if a player gets stuck a player has a different thing that they can kind of jump to and a different thing that they can play. And there's go
- The game features an open-world design with a gigantic map, allowing players to explore and interact with the environment in a non-linear fashion.
- Kapı Dönme — you had to deal with. And if the Ishimura was a character, the UI became its voice. And the science fiction setting afforded us the license to use very diagetic approaches for the UI. So before I go a

---

## ⚙️ Sepet 2: Motor & Kod Mimarisi (Engine & Code — UE5 / Unity 6 / Godot 4)

- **UE5:** `CommonUI` (`UCommonActivatableWidgetStack`) ile klavye/fare vs gamepad input geçişini otomatik ikon setine (`CommonInputSubsystem`) bağlayın; HUD barlarını yalnızca değiştiğinde güncelleyen `FieldNotify` / MVVM ViewModel kullanın.
- **Unity 6:** `UI Toolkit` (UXML/USS) veya ayrıştırılmış alt-`Canvas` grupları ile envanter/skill tree kaydırmalarında tüm root canvas rebuild'ini önleyin.
- **Godot 4:** `Theme` kaynağı + `Control` Anchor/Container hiyerarşisiyle 14 ekran arasında ortak font/kontrast token'ları tanımlayın.

**Somut Motor Parametre Tablosu:**

| Parametre | Önerilen Değer | Veri Tipi | Uygulama Notu |
|---|---|---|---|
| `MinAccessibleContrast` | `>= 4.5 : 1 (AA)` | `Ratio` | All body text, dialogue subtitles & HUD telemetry pass WCAG AA |
| `UIHUDMaxScreenCoverage` | `<= 12% Viewport` | `Area Ratio` | Preserves world focal clarity across 16:9 / 21:9 |
| `LocalizationTextHeadroom` | `+35% Container Width` | `Layout Margin` | Prevents German/Turkish/Russian text truncation |
| `MinSubtitleFontScalePx` | `24 - 36 px @ 1080p` | `Font Size` | Readable on couch 10-foot UI and handheld Steam Deck |

**Parametre Güven Profili:** `SOURCE_VERIFIED`: 4

**Derlenen Uygulama Reçeteleri:**
- [Unreal] Seamless Open World Design: Mario 64 had no overworld map. Instead, it had one of the first immersive hub worlds, where menu and core gameplay were fused together. If selecting level nodes, you find portals the stages in
- [Unreal] Level Select System: Mario 64 had no overworld map. Instead, it had one of the first immersive hub worlds, where menu and core gameplay were fused together. If selecting level nodes, you find portals the stages in a cast
- [Unreal] Hub World Style: Mario 64 had no overworld map. Instead, it had one of the first immersive hub worlds, where menu and core gameplay were fused together. If selecting level nodes, you find portals the stages in a castle f
- [Unreal] Seamless Open World Design: but not really much of a level select system. Mario 3 was the start of how the course clear style Mario games would be structured, where it implemented an actual level select as a collection o

---

## ✨ Sepet 3: Game Juice & Duyusal Geri Bildirim (UX, VFX, Audio & Feel)

- Odaktaki düğümde net parlak kenar çerçevesi + `1.04x` mikro ölçeklenme; sekme geçişlerinde yön uyumlu yatay kayma (`0.14 s`) ve hafif ahşap/metalik tık SFX.
- Toast ve bildirim kartları oynanış nişangahını kapatmayacak üst-köşe kuyruğunda akıp 3.5s içinde sessizce kapanır.


---

## ⚠️ Sepet 4: Anti-Pattern & Tasarım Tuzakları (Pitfalls & Failure Modes)

- **Yalnızca Renkle Kodlama:** Kilitli/açık veya dost/düşman ayrımını şekil ya da ikon olmadan sadece kırmızı/yeşile bağlamak.
- **Ekran Dışına Taşan Tooltip & Monolitik Menü:** Envanter, shop ve skill tree öğelerinde gamepad odak yolunun (`Focus Navigation`) kopması veya metnin taşması.


---

## 🔗 Bağlantılı Sistemler (Linked Systems Graph)

- [[Character_Design_Silhouette_Shape_Language_Focal_Hierarchy|Character Design — Silhouette, Shape Language & Focal Hierarchy]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Economy]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Progression]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Combat]] — Çapraz sistem etkileşimi ve mekanik sinerjisi

**Kaynak Analiz Referansları:** `Good_Design_Bad_Design_Vol._12_-_Video_Game_Graphic_Design_at_its_Best_and_Worst`, `The_Kine_Postmortem`, `Legend_of_Zelda_-_Breath_of_the_Wild_-_An_Open_World_Adventure`, `Crafting_Destruction_-_The_Evolution_of_the_Dead_Space_User_Interface`, `How_Do_Games_Design_Around_No_Damage`

---

> [!TIP] **Bu kütüphaneyi çevrimdışı kullanmak ve kendi oyununuza uyarlamak ister misiniz?**
> Tam Obsidian Vault veritabanını, Unreal Engine 5 / Unity 6 / Godot 4 hazır parametre tablolarını, GDD şablonlarını, ChatGPT/Claude/NotebookLM sürükle-bırak paketlerini, API anahtarsız MCP Sunucusunu ve kendi anahtarınızla çalışan Yerel AI Sorgu Aracını (CLI) içeren **Supporter Pack**'i [Itch.io Supporter Pack](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp) üzerinden indirerek bu 7/24 büyüyen yaşayan kütüphaneye destek olabilirsiniz!
