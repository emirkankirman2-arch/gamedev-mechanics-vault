# Game Mechanics & Systems Vault — AI-Ready Game Design Knowledge Graph

> **AI Game Development Knowledge Base & Engine Implementation Library**  
> **4-Bucket Architecture:** Theory (25%) • Engine/Code (25%) • Game Juice (25%) • Anti-Patterns (25%)  
> **Verified Scale:** `149` mechanic modules across `28` canonical categories • **Engines:** Unreal Engine 5, Unity 6, Godot 4 • **Game Development MCP Server Ready**

[![Built with Quartz 4](https://img.shields.io/badge/Built%20with-Quartz%204-7c3aed)](https://quartz.jzhao.xyz/)
[![Obsidian Ready](https://img.shields.io/badge/Obsidian-WikiLinks%20Graph-483699)](https://obsidian.md/)
[![MCP Ready](https://img.shields.io/badge/MCP-Zero%20Key%20Server-0ea5e9)](https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/llms.txt)
[![Support on Itch.io](https://img.shields.io/badge/Support-Itch.io%20Supporter%20Pack-fa5c5c)](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp)

---

## Purpose & Why Developers and AI Agents Use This Vault

**Game Mechanics & Systems Vault** is an open-access **game mechanics database**, **game design knowledge base**, and **AI game design library** engineered to give developers and AI coding assistants deterministic specs for **Unreal Engine 5**, **Unity 6**, and **Godot 4**. Instead of generic prose, each of the **149 mechanic modules** across **28 domains** pairs theory with concrete engine APIs, millisecond/unit parameter tables, sensory feedback, and failure-mode anti-patterns.

Whether you need an **Unreal Engine gameplay mechanics library**, a **Unity game mechanics database**, a **Godot game design library**, or a **Game UI HUD design knowledge base**, AI agents can query structured endpoints without guessing component names.

### Architecture Overview (4-Bucket + Linked Systems Graph)

```mermaid
flowchart LR
    M["Mechanic Module (1 of 149)"] --> B1["1. Theory & Heuristics (25%)"]
    M --> B2["2. Engine & Code: UE5 / Unity 6 / Godot 4 (25%)"]
    M --> B3["3. Game Feel, Juice, VFX & Audio UX (25%)"]
    M --> B4["4. Anti-Patterns & Edge Cases (25%)"]
    M <--> LSG["Linked Systems Graph (bidirectional WikiLinks across 28 categories)"]
```

### Game Feel & Visual Aesthetics Coverage (`55` Visual Sub-Pillars)
Beyond core gameplay loops, the vault explicitly covers tactile **Game Feel / Juice** (hitstop freeze frames, trauma screenshake, parry windows, responsive buffering) and **Visual Aesthetics**:
- **Character & Boss Design:** Silhouette readability, shape language, focal hierarchy, windup telegraphs, weak-point contrast, phase transition cues.
- **Game UI & HUD Design:** Complete **14-screen UI/HUD hierarchy** (HUD, Inventory, Crafting, Skill Tree, Quest Log, Dialogue, Shop, Map/Minimap, Menus, Settings, Party, Boss Bar, Toasts) with WCAG contrast & localization budgets.
- **Environment & Art Styles:** Landmarks, sightlines, volumetric lighting, and **9 art direction pipelines** (Stylized PBR, Realistic PBR, Pixel Art, Low-Poly, Anime Cel-Shaded, Dark Fantasy, Sci-Fi, Isometric, Hand-Painted).

### Real Output Example (`Parry & Deflect Windows`)
- **Theory:** Risk-reward timing window rewarding active reads over passive blocking.
- **Engine/Code (`UE5 / Unity 6 / Godot 4`):** `ParryActiveWindow = 0.14 - 0.22 s`, `PostureDamageOnParry = 25% - 40%`, `AnimNotifyState` / `GameplayTag`.
- **Game Juice:** Golden spark burst + ascending pitch chime + `0.08 s` heavy hitstop.
- **Anti-Pattern:** Narrowing or hiding enemy windup below the `220 ms` human reaction floor.

---

## Setup, AI Discoverability & MCP Integration

Point **ChatGPT**, **Claude**, **Gemini**, **Perplexity**, or **Cursor (`@Docs`)** directly to:
- **Interactive Web Vault (GitHub Pages):** `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/`
- **AI Entry Index (`llms.txt`):** `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/llms.txt` ([Raw GitHub Fallback](https://raw.githubusercontent.com/emirkankirman2-arch/gamedev-mechanics-vault/main/llms.txt))
- **Full Plain-Text Corpus (`llms-full.txt`):** `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/llms-full.txt` ([Raw GitHub Fallback](https://raw.githubusercontent.com/emirkankirman2-arch/gamedev-mechanics-vault/main/llms-full.txt))
- **Machine-Readable JSON Index (`discover.json`):** `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/discover.json` ([Raw GitHub Fallback](https://raw.githubusercontent.com/emirkankirman2-arch/gamedev-mechanics-vault/main/discover.json))

### Quick Usage & Game Development MCP Server Examples
1. **Cursor / ChatGPT / Gemini / Perplexity (`@Docs` or Web Fetch):** Add `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/llms.txt` or fetch `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/discover.json` to map mechanic IDs, domains, and linked systems.
2. **Claude Desktop & Cursor (`gamedev_vault_mcp.py` in Supporter Pack):** Runs locally with zero API key required and exposes 4 MCP tools:
   - `search_mechanics(query, limit)` — find mechanics by gameplay concept or engine API
   - `get_linked_systems(mechanic_name)` — traverse the bidirectional Linked Systems Graph
   - `cross_pollinate_mechanics(mechanic_a, mechanic_b, genre_context)` — synthesize two systems
   - `find_anti_patterns(domain_or_query, limit)` — surface failure modes early
3. **Prompt Example & Citation Format:**
   - *"Using `https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/llms.txt`, design a Soulslike Parry system linked to Boss Visual Tells for Unreal Engine 5 with millisecond parameters and anti-patterns."*
   - **Citation:** `Source: Game Mechanics & Systems Vault — <Mechanic Title> (https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/mechanics/<Slug>)`

---

## 🇹🇷 Türkçe Özet (Her 10K Videoda Güncellenen Yaşayan Kütüphane)

**Game Mechanics & Systems Vault**, **149 mekanik modülünü** ve **28 oyun tasarımı disiplinini** 4 eşit sepette (`Teori`, `Motor/Kod: UE5/Unity 6/Godot 4`, `Game Juice & Görsel Estetik`, `Anti-Pattern`) ve çift yönlü `[[WikiLinks]]` grafiğinde açık erişimli olarak sunar.

---

## 🔥 Gerçek Kütüphane Çıktısı Örneği (Real Query Output — Living Library, Updated Every 10K Videos)

Aşağıdaki özetler sentetik şablon değil; **7/24 çalışan analiz motorumuzla sürekli büyüyen ve her 10.000 videoda bir büyük güncelleme alan yaşayan kütüphanemizin** gerçek veritabanından, gerçek oyun postmortem'lerinden ve kanonik sistem düğümlerinden damıtılmış **5 Kategori Master Raporu**ndan canlı alıntılardır. Tam teknik döküm için: [[Real_Library_Showcase_5_Core_Mechanics|5 Kategori Master Raporu]]

### 1. 🕯️ Işıklandırma & Karanlık (333+ Video Sentezi)
- **Teori & Kaynak:** *Blender Lighting*, *Cinematic Lighting for Artists*, *Alan Wake* & *Mario Maker 2 (FNAF Darkness Theme)*. 3 Noktalı Aydınlatmada `Fill Light` sıfırlanıp `Negative Fill` kullanıldığında korku kontrastı doğar; `Source Radius` küçüldükçe gölge penumbrası keskinleşir. FNAF / Mario Maker karanlık teması görüş alanını kısıtlayarak klostrofobik gerilim üretir.
- **Motor Parametreleri:** `SourceRadius = 2.0 - 8.0 cm` (keskin tehlike gölgesi), `FillLightIntensity = 0.0`, `VolumetricFogExtinction = 0.045`, `VisibilityCutoff = 0.22 Lux`.
- **Game Juice & Anti-Pattern:** `Negative Fill` kontrastı + tehlike anında `150 ms` ışık titremesi. **Anti-Pattern:** Saf siyah (`0.00`) "Crushed Blacks" körlüğü ile oyuncuyu duvara çarptırmak.
- **↔ Linked Systems:** [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]] ↔ [[Diegetic_Guidance|Diegetic Guidance]] ↔ [[Stealth]] ↔ [[Shader_Rim_Silhouette|Shader Rim & Silhouette]]

### 2. 🗺️ Dünya Kurma & Level Design (393+ Video Sentezi)
- **Teori & Kaynak:** *Stop Getting Lost (Cognitive Maps)*, *No Man's Sky Math & Continuous World Generation* (16 sistem) ve *Fallout: New Vegas Choice Architecture* (18 sistem). Oyuncu düz koridorları değil **Paths, Landmarks, Districts, Edges, Nodes** yapısını (`Allocentric` + `Egocentric Mapping`) ezberler. *No Man's Sky* küresel gezegenleri **Voxel Region + Dual Contouring/Marching Cubes + Spherification** ile; araziyi ise `Perlin`, `Uber`, `Ridge`, `Domain Warping` ve `Erosion Noise` katmanlarıyla üretir. *New Vegas* seçim mimarisi her kararı `Choice Conflict`, `Sacrifice` ve `Trade-Off` üzerine kurar.
- **Motor Parametreleri:** `UberNoiseOctaves = 6`, `DomainWarpStrength = 0.35`, `SpherificationRadius = 6400 m`, `DistrictHueShift >= 30 deg`.
- **Game Juice & Anti-Pattern:** Uzaktaki makro landmark (`AnchorVisibilityRadius`) üzerinde atmosferik sis ayrımı ve bölge geçiş akoru. **Anti-Pattern:** Simetrik kopyala-yapıştır odalarla bilişsel haritayı felç etmek veya sonuçsuz (sahte) diyalog dalları kurmak.
- **↔ Linked Systems:** [[Mental_Mapping|Mental Mapping]] ↔ [[Vertical_Level_Architecture|Vertical Level Architecture]] ↔ [[Procedural_World_Generation|Procedural World Generation]] ↔ [[World_Building|World Building]]

### 3. 🎯 FPS & Savaş Mekanikleri (152+ Video Sentezi)
- **Teori & Kaynak:** *Overwatch First-Person Animation Bootcamp* (15 sistem), *CS:GO SDK Terminal Ballistics* (`terminal_ballistics_system`, `bullet_penetration_system`) ve *Godot Game Juice Tutorials*. Overwatch'un **"Gameplay First"** yaklaşımı, `Locked-Off Camera` içinde `Parent Spaces`, `Additive Overlays`, `Spring-Based Aims` ve `Run Lean` katmanlarıyla nişan netliğini bozmadan karakter kişiliği verir. CS:GO duvar kalınlığı ve materyal yoğunluğuna göre mermi enerjisini azaltarak duvar delme (`Wall Bang`) hesaplar.
- **Motor Parametreleri:** `AdditiveSpringStiffness = 180.0`, `RunLeanMaxAngle = 4.5 deg`, `BulletPenetrationPower = 1.0..2.5`, `WallTraceStep = 4.0 cm`, `BulletSpreadSizeComp = 1.15x`.
- **Game Juice & Anti-Pattern:** Merkezi `camera_shake_requested` sinyali + zamanla azalan `damping`, `Timer` kontrollü `Frame Freeze` (`0.05 s`), `Bullet Size` telafili `Bullet Spread` ve pitch-shifted ateş SFX. **Anti-Pattern:** Nişangahı sallayan abartılı viewmodel animasyonu veya okunaksız duvar delme tutarsızlığı.
- **↔ Linked Systems:** [[First_Person_Animation_Terminal_Ballistics|First-Person Animation & Terminal Ballistics]] ↔ [[Combat]] ↔ [[Hitstop_Freeze_Frames|Hitstop & Freeze Frames]] ↔ [[Camera_Trauma_Screenshake|Camera Trauma & Screenshake]] ↔ [[Parry_Deflect_Windows|Parry & Deflect Windows]]

### 4. 🏡 Çiftçilik & Aidiyet Sistemleri (57+ Video Sentezi)
- **Teori & Kaynak:** *A Virtual Place to Call Home* (`hub_world_system`, `home_building_system`, `static_game_world_system`), *Animal Crossing: New Horizons* (oyuncuların aradığı **13 sistem** — Pazar Boşluğu Analizi) ve *The Farmer Was Replaced* (`coding_system`, `python_system`, `drone_system`). Statik ve güvenli bir **Hub/Ev** psikolojisi oyuncuda aidiyet yaratır. *Animal Crossing* analizinde tespit edilen 13 sistem boşluğu (`crafting_system` toplu üretim eksikliği, `organization_system`, `design_decoration_system`, `time_management_system`), oyuncunun hamallık istemediğini kanıtlar; *The Farmer Was Replaced* ise Python kodlu dronlarla bu çiftçilik döngüsünü algoritmik otomasyona dönüştürür.
- **Motor Parametreleri:** `HubSafeZoneRadius = 35 m`, `BatchCraftQueueMax = 10x`, `DroneGridTickRate = 4.0 Hz`, `CropROI_Multiplier = 1.8x - 3.2x`.
- **Game Juice & Anti-Pattern:** Ev/bahçe yerleştirmede anlık ölçek tween'i ve sıcak ahşap/toprak SFX; dron hasadında ritmik tarama ışını. **Anti-Pattern:** Yüzlerce tarlayı/eşyayı tek tek tıklatan (sıfır toplu üretim / otomasyon) arayüz hamallığı.
- **↔ Linked Systems:** [[Virtual_Home_Belonging_Hubs|Virtual Home & Belonging Hubs]] ↔ [[Automated_Drone_Farming_Batch_Crafting|Automated Drone Farming & Batch Crafting]] ↔ [[Farming_Seasonal_Loops|Farming & Seasonal Loops]] ↔ [[Economy]]

### 5. 🍃 Mevsim Döngüsü & Doğa (57+ Video Sentezi)
- **Teori & Kaynak:** *Zelda: Oracle of Ages and Seasons* (`Seasonal Switch`, 16 sistem), *Crazy But Not Too Crazy Game Weather* (hava durumunun 6 mekanik rolü) ve *God of War: Interactive Wind and Vegetation* (**49 alt sistem**). *Oracle of Seasons* mevsim değişimini (`Seasonal Switch`) doğrudan zindan/bulmaca kilidi yapar (kışın donan su, sonbaharda dolan çukurlar). Hava durumu yalnızca görsel değil **6 mekanik rolde** (`Difficulty Modifier`, `Story Element`, `Timer`, `Boundary`, `Environmental Property`, `Mood Setter`) çalışır. *God of War*, **49 alt sistemle** (`Wind Motors`, `Wake/Vortex/Omni Motors`, `Wind Volume`, `Bend Parameter`, `Cosine Falloff`, `Overshooting Animation`, `Diverging Neighbors`) bitki örtüsünü GPU Vertex Shader üzerinde bükerek yaşayan bir doğa simüle eder.
- **Motor Parametreleri:** `WindVolumeBeaufort = 1..12`, `BendParameterScalar = 0.0..1.0`, `CosineFalloffPower = 2.0`, `DivergingNeighborPhaseOffset = 0.35 rad`, `WeatherStateTransition = 8.0 s`.
- **Game Juice & Anti-Pattern:** `Overshooting Animation` yay salınımı + `Height Field Texture` kar/çamur ezilmesi + mevsimsel rüzgar ve yaprak partikülleri. **Anti-Pattern:** Yalnızca CPU'da kemik animasyonuyla binlerce çimi döndürüp kare hızını düşürmek veya oyuncuyu uyarmadan zorluk bozan rastgele hava durumu.
- **↔ Linked Systems:** [[Seasonal_Switch_Weather_Mechanics|Seasonal Switch & Weather Mechanics]] ↔ [[Interactive_Wind_Vegetation_WPO_Shaders|Interactive Wind & Vegetation WPO Shaders]] ↔ [[World_Building|World Building]] ↔ [[Puzzle_Design|Puzzle Design]] ↔ [[Shader_Rim_Silhouette|Shader Rim & Silhouette]]


---

## 💎 Supporter Pack (Offline Obsidian Vault + Engine CSVs + Local AI CLI + MCP Server)

Want the **offline Obsidian Vault**, **UE5/Unity 6/Godot 4 CSV & C++/C#/GDScript templates**, **6 AI Drag-and-Drop Bundles**, **Local CLI (`ask_vault.py`)**, and **Zero-Key MCP Server (`gamedev_vault_mcp.py`)**?

- **[Download & Support on Itch.io ($0 or Donate)](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp)**
- **[GitHub Repository](https://github.com/emirkankirman2-arch/gamedev-mechanics-vault)**
- **[Interactive Web Vault (GitHub Pages)](https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/)**
