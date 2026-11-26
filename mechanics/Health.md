---
title: "Health"
description: "4-Bucket game design & UE5/Unity 6/Godot 4 guide for Health (Level Design, DESIGN). Linked systems: Level Design, Player Agency, Combat."
aliases: ["Health"]
domain: "Level Design"
department: "DESIGN"
bundle: "Bundle_1"
ku_count: 19
dual_core: "50% Creative / 50% Technical"
tags: [level_design, design, bundle_1, 4-bucket-module]
linked_systems: ["Level Design", "Player Agency", "Combat"]
---

# Health

> **Domain:** [[Level_Design|Level Design]] | **Department:** `DESIGN` | **Evidence Units:** `19` | **Dual-Core Balance:** `50% Creative / 50% Technical`  
> **Linked Systems:** [[Level_Design|Level Design]], [[Player_Agency|Player Agency]], [[Combat]]

---

## 🧠 Sepet 1: Teori & Tasarım Felsefesi (Design Theory & Heuristics)

Oyun, oyuncunun karakterinin sağlık seviyesini gösterir.

**Kütüphane Kanıtları (Corpus Insights):**
- Oyun, oyuncunun karakterinin sağlık seviyesini gösterir ve oyuncunun karakterinin sağlık seviyesi azaldığında oyuncunun karakterinin ölmesine neden olur.
- Oyunun başlangıcında, oyuncunun atlaması için 'Jump button' tuşuna basması gerekir.
- D20 ve D100'ler, küresel aday sistemlerinde önemli bir rol oynayan iki temel atış sistemi olarak kullanılır.
- Oyun, oyuncunun hareket sistemini kullanmasına izin verir; oyuncunun hareket sistemi, oyuncunun karakterini kontrol etmesine olanak sağlar.
- Diver karakterinin sağlık sistemi, Boss karakterinin sağlık sistemi ve Cooldown sistemleri, tüm bu sistemler, oyunun temelini oluşturur.

---

## ⚙️ Sepet 2: Motor & Kod Mimarisi (Engine & Code — UE5 / Unity 6 / Godot 4)

- **UE5 / Unity 6 / Godot 4:** `Health` davranışını bağımsız bir bileşen (`ActorComponent` / `MonoBehaviour` / `Node`) olarak kapsülleyin ve durum geçişlerini veri odaklı (`DataAsset`/`Resource`) yönetin.

**Somut Motor Parametre Tablosu:**

| Parametre | Önerilen Değer | Veri Tipi | Uygulama Notu |
|---|---|---|---|
| `HealthSightlineAnchorDist` | `35 - 120 m` | `Float` | Primary landmark/vista visibility radius guiding Health |
| `HlodsStreamCellSize` | `64 - 128 m` | `Float` | World Partition / scene streaming grid granularity |
| `NavClearanceMargin` | `1.4x ActorWidth` | `Float` | Ensures combat & traversal corridors never trap movement |

**Parametre Güven Profili:** `AI_SYNTHESIZED`: 3

**Derlenen Uygulama Reçeteleri:**
- [Unreal] Oyun, oyuncunun karakterini kontrol etmesine izin verir: Recently though, I've been playing Hollow Knight, a game that fuses Metroidvania gameplay with direct rip offs of Dark Souls storytelling. It's really the Dark Sou | Components: `UInputComponent`
- [Unreal] Oyun, oyuncunun karakterinin sağlık seviyesini gösterir: Recently though, I've been playing Hollow Knight, a game that fuses Metroidvania gameplay with direct rip offs of Dark Souls storytelling. It's really the Dark Sou
- [Unreal] Atış düğmesi mekanik sisteminin state machine, event/delegate akışı ve çalışma mantığı
- [Unreal] Tabanca botları mekanik sisteminin state machine, event/delegate akışı ve çalışma mantığı

---

## ✨ Sepet 3: Game Juice & Duyusal Geri Bildirim (UX, VFX, Audio & Feel)

- **Health** tetiklendiğinde görsel onay (parıltı/partikül) ve dinamik ses katmanı ekleyin.
- Oyuncu girdisinin sonucunu `<= 50 ms` içinde animasyon veya kamera tepkisiyle doğrulayın.


---

## ⚠️ Sepet 4: Anti-Pattern & Tasarım Tuzakları (Pitfalls & Failure Modes)

- **Health İzolasyonu:** Bu mekaniği oyunun geri kalan ekonomisi veya risk-ödül döngüsüyle ilişkilendirmemek.
- **Geri Bildirim Eksikliği:** Mekanik arka planda çalışsa bile oyuncunun sonucu net görememesi.


---

## 🔗 Bağlantılı Sistemler (Linked Systems Graph)

- [[Level_Design|Level Design]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Player_Agency|Player Agency]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Combat]] — Çapraz sistem etkileşimi ve mekanik sinerjisi

**Kaynak Analiz Referansları:** `6_Lessons_from_Hollow_Knight_s_immersive_tutorial`, `Downwell_s_Dual_Purpose_Design`, `Making_of_BLACK_DICE_-_GMTK_Game_Jam_2022`, `Nintendo_-_Putting_Play_First`, `ONLY_2_DAYS_TO_MAKE_A_GAME_GMTK_Game_Jam_2023`

---

> [!TIP] **Bu kütüphaneyi çevrimdışı kullanmak ve kendi oyununuza uyarlamak ister misiniz?**
> Tam Obsidian Vault veritabanını, Unreal Engine 5 / Unity 6 / Godot 4 hazır parametre tablolarını, GDD şablonlarını, ChatGPT/Claude/NotebookLM sürükle-bırak paketlerini, API anahtarsız MCP Sunucusunu ve kendi anahtarınızla çalışan Yerel AI Sorgu Aracını (CLI) içeren **Supporter Pack**'i [Itch.io Supporter Pack](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp) üzerinden indirerek bu 7/24 büyüyen yaşayan kütüphaneye destek olabilirsiniz!
