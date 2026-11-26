---
title: "Global Candidate"
description: "4-Bucket game design & UE5/Unity 6/Godot 4 guide for Global Candidate (Level Design, DESIGN). Linked systems: Level Design, Player Agency, Combat."
aliases: ["Global Candidate"]
domain: "Level Design"
department: "DESIGN"
bundle: "Bundle_1"
ku_count: 43
dual_core: "50% Creative / 50% Technical"
tags: [level_design, design, bundle_1, 4-bucket-module]
linked_systems: ["Level Design", "Player Agency", "Combat"]
---

# Global Candidate

> **Domain:** [[Level_Design|Level Design]] | **Department:** `DESIGN` | **Evidence Units:** `43` | **Dual-Core Balance:** `50% Creative / 50% Technical`  
> **Linked Systems:** [[Level_Design|Level Design]], [[Player_Agency|Player Agency]], [[Combat]]

---

## 🧠 Sepet 1: Teori & Tasarım Felsefesi (Design Theory & Heuristics)

Metroid serisinde küresel aday sistemleri, oyuncunun farklı Metroid oyunlarında deneyimlerini ve yeteneklerini birleştirerek daha güçlü bir karakter haline getirmesine izin verir.

**Kütüphane Kanıtları (Corpus Insights):**
- Metroid serisinde küresel aday sistemleri, oyuncunun farklı Metroid oyunlarında deneyimlerini ve yeteneklerini birleştirerek daha güçlü bir karakter haline getirmesine izin verir.
- Cuphead, Contra 3, Gunstar Heroes ve Super Meat Boy gibi oyunlar, zorlu platformlar ve düşmanlarla dolu küresel aday sistemini kullanır.
- Bu oyunlar, zorlu platformlar ve düşmanlarla dolu küresel aday sistemini kullanır.
- Küresel Aday Sistemleri, oyuncunun zamanla daha zorlu görevler ve düşmanlarla karşılaşmasına olanak tanır.
- Küresel Aday Sistemleri, genellikle bir karakterin veya ekibin farklı görevleri veya misyonları yerine getirmesine odaklanır.

---

## ⚙️ Sepet 2: Motor & Kod Mimarisi (Engine & Code — UE5 / Unity 6 / Godot 4)

- **UE5 / Unity 6 / Godot 4:** `Global_Candidate` davranışını bağımsız bir bileşen (`ActorComponent` / `MonoBehaviour` / `Node`) olarak kapsülleyin ve durum geçişlerini veri odaklı (`DataAsset`/`Resource`) yönetin.

**Somut Motor Parametre Tablosu:**

| Parametre | Önerilen Değer | Veri Tipi | Uygulama Notu |
|---|---|---|---|
| `GlobalCandidateSightlineAnchorDist` | `35 - 120 m` | `Float` | Primary landmark/vista visibility radius guiding Global Candidate |
| `HlodsStreamCellSize` | `64 - 128 m` | `Float` | World Partition / scene streaming grid granularity |
| `NavClearanceMargin` | `1.4x ActorWidth` | `Float` | Ensures combat & traversal corridors never trap movement |

**Parametre Güven Profili:** `AI_SYNTHESIZED`: 3

**Derlenen Uygulama Reçeteleri:**
- [Unreal] Metroid serisinde küresel aday sistemleri, oyuncunun farklı Metroid oyunlarında deneyimlerini ve yeteneklerini birleştirerek daha güçlü bir karakter haline getirmesine izin verir: Earlier this month, Nintendo and Mercury
- [Unreal] Oyunlar, zorlu platformlar ve düşmanlarla dolu küresel aday sistemini kullanır: But what you might not realise is that it also pays a huge debt of influence to run and gun video games of the 1990s, like Contra 3 and Guns
- [Unreal] Oyunlar, zorlu platformlar ve düşmanlarla dolu küresel aday sistemini kullanır: position or slowly chase you around for a bit. Some of these are naturally more difficult to avoid than others, and of course each of these 
- [Unreal] Oyunlar, zorlu platformlar ve düşmanlarla dolu küresel aday sistemini kullanır: These cats always split into four mice, never three, never five, or was four. And this means that a big part of a boss battle is just learni

---

## ✨ Sepet 3: Game Juice & Duyusal Geri Bildirim (UX, VFX, Audio & Feel)

- **Global Candidate** tetiklendiğinde görsel onay (parıltı/partikül) ve dinamik ses katmanı ekleyin.
- Oyuncu girdisinin sonucunu `<= 50 ms` içinde animasyon veya kamera tepkisiyle doğrulayın.


---

## ⚠️ Sepet 4: Anti-Pattern & Tasarım Tuzakları (Pitfalls & Failure Modes)

- **Global Candidate İzolasyonu:** Bu mekaniği oyunun geri kalan ekonomisi veya risk-ödül döngüsüyle ilişkilendirmemek.
- **Geri Bildirim Eksikliği:** Mekanik arka planda çalışsa bile oyuncunun sonucu net görememesi.


---

## 🔗 Bağlantılı Sistemler (Linked Systems Graph)

- [[Level_Design|Level Design]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Player_Agency|Player Agency]] — Çapraz sistem etkileşimi ve mekanik sinerjisi
- [[Combat]] — Çapraz sistem etkileşimi ve mekanik sinerjisi

**Kaynak Analiz Referansları:** `How_AM2R_and_Samus_Returns_remade_Metroid_2`, `How_Cuphead_s_Bosses_Try_to_Kill_You`, `The_GMTK_Game_Jam_2026_Theme_is...`, `What_Makes_a_Good_Detective_Game`, `A_puzzle_game_where_you_decipher_languages`

---

> [!TIP] **Bu kütüphaneyi çevrimdışı kullanmak ve kendi oyununuza uyarlamak ister misiniz?**
> Tam Obsidian Vault veritabanını, Unreal Engine 5 / Unity 6 / Godot 4 hazır parametre tablolarını, GDD şablonlarını, ChatGPT/Claude/NotebookLM sürükle-bırak paketlerini, API anahtarsız MCP Sunucusunu ve kendi anahtarınızla çalışan Yerel AI Sorgu Aracını (CLI) içeren **Supporter Pack**'i [Itch.io Supporter Pack](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp) üzerinden indirerek bu 7/24 büyüyen yaşayan kütüphaneye destek olabilirsiniz!
