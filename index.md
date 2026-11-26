---
title: "Game Mechanics & Systems Vault — AI Game Design & Engine Knowledge Base"
description: "Open-access AI game development knowledge base (149 mechanics, 28 domains) for Unreal Engine 5, Unity 6, Godot 4, Game UI/HUD, Game Feel, and MCP servers."
tags: [index, home, gamedev-vault, living-library, ue5, unity6, godot4, mcp]
---

# Game Mechanics & Systems Vault — AI Game Design Knowledge Base

Welcome! **Game Mechanics & Systems Vault** is an open-access **game mechanics library for AI** and game developers, organizing **149 mechanic modules** across **28 core categories** into a **4-Bucket Architecture** (**Theory**, **Engine & Code for UE5 / Unity 6 / Godot 4**, **Game Feel & Visual UX**, and **Anti-Patterns**) linked via `[[Linked Systems Graph]]`.

- **AI & Search Indexes:** [`llms.txt`](llms.txt) | [`llms-full.txt`](llms-full.txt) | [`discover.json`](discover.json) | [`robots.txt`](robots.txt)
- **Raw GitHub Fallback:** [`llms.txt (raw)`](https://raw.githubusercontent.com/emirkankirman2-arch/gamedev-mechanics-vault/main/llms.txt) | [`discover.json (raw)`](https://raw.githubusercontent.com/emirkankirman2-arch/gamedev-mechanics-vault/main/discover.json)
- **Linked Network:** [[linked_systems_graph|Linked Systems Graph]]
- **Supporter Pack (Itch.io — `$0 or Donate`):** [Offline Obsidian Vault + UE5/Unity/Godot CSVs + Local AI CLI + Zero-Key MCP Server](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp)
- **Showcase Report:** [[Real_Library_Showcase_5_Core_Mechanics|5-Category Core Corpus Showcase]]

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

## ⭐ Featured Core Mechanics

- [[Coyote_Time_Input_Buffering|Coyote Time & Input Buffering]] (`Traversal`)
- [[Hitstop_Freeze_Frames|Hitstop & Freeze Frames]] (`Combat`)
- [[Parry_Deflect_Windows|Parry & Deflect Windows]] (`Combat`)
- [[Camera_Trauma_Screenshake|Camera Trauma & Screenshake]] (`Camera & Player Perspective`)
- [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]] (`Diegetic Guidance`)
- [[Vertical_Level_Architecture|Vertical Level Architecture]] (`Level Design`)
- [[Mental_Mapping|Mental Mapping]] (`Navigation`)
- [[Behavior_Trees_Utility_AI|Behavior Trees & Utility AI]] (`Enemy AI`)
- [[Shader_Rim_Silhouette|Shader Rim & Silhouette]] (`Environmental Storytelling`)
- [[Adaptive_Audio_Stems|Adaptive Audio & Stems]] (`Diegetic Guidance`)
- [[Dynamic_Difficulty_Adjustment|Dynamic Difficulty Adjustment]] (`Difficulty Design`)
- [[Farming_Seasonal_Loops|Farming & Seasonal Loops]] (`Economy`)
- [[Rollback_Netcode_Prediction|Rollback Netcode & Prediction]] (`Multiplayer`)
- [[Permadeath_Meta_Progression|Permadeath & Meta-Progression]] (`Progression`)

## 🗂️ 28 Canonical Game Design Domains

- [[Exploration]] — *Keşif ve Merak Döngüleri*
- [[Player_Guidance|Player Guidance]] — *Oyuncu Yönlendirme Sistemleri*
- [[Diegetic_Guidance|Diegetic Guidance]] — *Diegetik (HUD-suz) Yönlendirme*
- [[Landmark_Guidance|Landmark Guidance]] — *Nirengi Noktaları (Landmarks)*
- [[Environmental_Storytelling|Environmental Storytelling]] — *Çevresel Anlatım*
- [[Navigation]] — *Uzamsal Navigasyon ve Bilişsel Harita*
- [[Combat]] — *Savaş ve Vuruş Sistemleri*
- [[Stealth]] — *Gizlilik ve Algılama Döngüleri*
- [[Traversal]] — *Hareket Fiziği ve Parkur*
- [[Progression]] — *İlerleme ve Güç Eğrileri*
- [[Quest_Design|Quest Design]] — *Görev ve Dallanan Anlatı Mimarisi*
- [[Puzzle_Design|Puzzle Design]] — *Bulmaca ve Epistemik Kilit Sistemleri*
- [[Enemy_AI|Enemy AI]] — *Düşman Yapay Zekası ve Koordinasyon*
- [[Boss_Design|Boss Design]] — *Boss Tasarımı ve Faz Geçişleri*
- [[Reward_Systems|Reward Systems]] — *Ödül Psikolojisi ve Ganimet Döngüleri*
- [[Tutorial_Onboarding|Tutorial & Onboarding]] — *Görünmez Öğretici (Invisible Onboarding)*
- [[Difficulty_Design|Difficulty Design]] — *Zorluk Eğrisi ve Dinamik Dengeleme*
- [[Economy]] — *Oyun Ekonomisi (Musluklar ve Giderler)*
- [[Crafting]] — *Zanaatkarlık ve Kaynak Dönüşümü*
- [[Multiplayer]] — *Çok Oyunculu ve Ağ Senkronizasyonu*
- [[Social_Systems|Social Systems]] — *Sosyal Sistemler ve Asenkron İşbirliği*
- [[Level_Design|Level Design]] — *Bölüm Tasarımı ve Ritim Mimarisi*
- [[World_Building|World Building]] — *Dünya İnşası ve Ekoloji*
- [[Camera_Player_Perspective|Camera & Player Perspective]] — *Kamera Fiziği ve Bakış Açısı*
- [[Player_Agency|Player Agency]] — *Oyuncu İnisiyatifi ve Emergent Oynanış*
- [[Discovery]] — *Gizli Keşif ve Sır Tasarımı*
- [[Risk_Reward|Risk & Reward]] — *Risk-Ödül Dengesi ve Gerilim*
- [[Retention_Live_Systems|Retention & Live Systems]] — *Oyuncu Tutma ve Canlı Sistemler*

## 🔎 Searchable Full Mechanic Index (149 Public Modules)

[[Coyote_Time_Input_Buffering|Coyote Time & Input Buffering]] • [[Hitstop_Freeze_Frames|Hitstop & Freeze Frames]] • [[Parry_Deflect_Windows|Parry & Deflect Windows]] • [[Camera_Trauma_Screenshake|Camera Trauma & Screenshake]] • [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]] • [[Vertical_Level_Architecture|Vertical Level Architecture]] • [[Mental_Mapping|Mental Mapping]] • [[Behavior_Trees_Utility_AI|Behavior Trees & Utility AI]] • [[Shader_Rim_Silhouette|Shader Rim & Silhouette]] • [[Adaptive_Audio_Stems|Adaptive Audio & Stems]] • [[Dynamic_Difficulty_Adjustment|Dynamic Difficulty Adjustment]] • [[Farming_Seasonal_Loops|Farming & Seasonal Loops]] • [[Rollback_Netcode_Prediction|Rollback Netcode & Prediction]] • [[Permadeath_Meta_Progression|Permadeath & Meta-Progression]] • [[Procedural_World_Generation|Procedural World Generation]] • [[Anti_Pattern_Playbook|Anti-Pattern Playbook]] • [[Virtual_Home_Belonging_Hubs|Virtual Home & Belonging Hubs]] • [[Automated_Drone_Farming_Batch_Crafting|Automated Drone Farming & Batch Crafting]] • [[Seasonal_Switch_Weather_Mechanics|Seasonal Switch & Weather Mechanics]] • [[Interactive_Wind_Vegetation_WPO_Shaders|Interactive Wind & Vegetation WPO Shaders]] • [[First_Person_Animation_Terminal_Ballistics|First-Person Animation & Terminal Ballistics]] • [[Character_Design_Silhouette_Shape_Language_Focal_Hierarchy|Character Design — Silhouette, Shape Language & Focal Hierarchy]] • [[Boss_Enemy_Design_Visual_Tells_Silhouettes_Phase_Clarity|Boss & Enemy Design — Visual Tells, Silhouettes & Phase Clarity]] • [[Complete_UI_HUD_Architecture_14_Screen_Visual_Hierarchy_Accessibility|Complete UI & HUD Architecture — 14-Screen Visual Hierarchy & Accessibility]] • [[Environment_Art_Direction_Landmarks_Sightlines_Lighting_Contrast|Environment Art Direction — Landmarks, Sightlines & Lighting Contrast]] • [[Art_Direction_Style_Pipelines_Stylized_PBR_Pixel_Art_Anime_Cel_Dark_Fantasy|Art Direction Style Pipelines — Stylized PBR, Pixel Art, Anime Cel & Dark Fantasy]] • [[Exploration]] • [[Player_Guidance|Player Guidance]] • [[Diegetic_Guidance|Diegetic Guidance]] • [[Landmark_Guidance|Landmark Guidance]] • [[Environmental_Storytelling|Environmental Storytelling]] • [[Navigation]] • [[Combat]] • [[Stealth]] • [[Traversal]] • [[Progression]] • [[Quest_Design|Quest Design]] • [[Puzzle_Design|Puzzle Design]] • [[Enemy_AI|Enemy AI]] • [[Boss_Design|Boss Design]] • [[Reward_Systems|Reward Systems]] • [[Tutorial_Onboarding|Tutorial & Onboarding]] • [[Difficulty_Design|Difficulty Design]] • [[Economy]] • [[Crafting]] • [[Multiplayer]] • [[Social_Systems|Social Systems]] • [[Level_Design|Level Design]] • [[World_Building|World Building]] • [[Camera_Player_Perspective|Camera & Player Perspective]] • [[Player_Agency|Player Agency]] • [[Discovery]] • [[Risk_Reward|Risk & Reward]] • [[Retention_Live_Systems|Retention & Live Systems]] • [[Gameplay_Systems|Gameplay Systems]] • [[Core_Systems|Core Systems]] • [[Game_Design|Game Design]] • [[Point_And_Click_Puzzle_Design|Point And Click Puzzle Design]] • [[Puzzle_Solving|Puzzle Solving]] • [[Gameplay_Mechanics|Gameplay Mechanics]] • [[Game_Development|Game Development]] • [[Game_Mechanics|Game Mechanics]] • [[Character_Development|Character Development]] • [[Boss_Fight_Secrets_Are_Crazy|Boss Fight Secrets Are Crazy]] • [[Ik_Rig_Procedural_Pose_Animation|Ik Rig Procedural Pose Animation]] • [[Game_Maker_S_Toolkit_In_2019|Game Maker S Toolkit In 2019]] • [[Game_A_Week_Teaching_Students_To_Prototype|Game A Week Teaching Students To Prototype]] • [[Global_Candidate|Global Candidate]] • [[Puzzle]] • [[Telling_Stories_With_Systems|Telling Stories With Systems]] • [[Following_The_Little_Dotted_Line|Following The Little Dotted Line]] • [[Global_Information_Map|Global Information Map]] • [[The_Anatomy_Of_A_Bossfight|The Anatomy Of A Bossfight]] • [[Ama_Composer_Q_A_With_Winifred_Phillips|Ama Composer Q A With Winifred Phillips]] • [[Gameplay]] • [[Corpse_Recovery|Corpse Recovery]] • [[Nintendo_Putting_Play_First|Nintendo Putting Play First]] • [[The_Tragedy_Of_Halo_3_Odst|The Tragedy Of Halo 3 Odst]] • [[Global_Information|Global Information]] • [[Player_Experience|Player Experience]] • [[Storytelling]] • [[Crazy_But_Not_Too_Crazy_Game_Weather|Crazy But Not Too Crazy Game Weather]] • [[In_Defence_Of_Randomness|In Defence Of Randomness]] • [[Shovel_Knight_And_Nailing_Nostalgia|Shovel Knight And Nailing Nostalgia]] • [[The_Most_Underrated_Mechanic_In_Games|The Most Underrated Mechanic In Games]] • [[Whatever_Happened_To_Random_Battles|Whatever Happened To Random Battles]] • [[Clockwork_Games_And_Time_Loops|Clockwork Games And Time Loops]] • [[Game_Feel|Game Feel]] • [[I_Made_A_Zero_Player_Game|I Made A Zero Player Game]] • [[The_Year_Stealth_Games_Got_Serious|The Year Stealth Games Got Serious]] • [[Designing_Text_Ux_For_Effortless_Reading|Designing Text Ux For Effortless Reading]] • [[Resource_Management|Resource Management]] • [[Top_Ten_Worst_Levels_In_Games|Top Ten Worst Levels In Games]] • [[I_Made_An_Inverted_Biking_Game|I Made An Inverted Biking Game]] • [[Factorio_Fixed_My_Broken_Brain|Factorio Fixed My Broken Brain]] • [[Karakter_Tasar_M|Karakter Tasar M]] • [[Player_Choice|Player Choice]] • [[Roguelikes_And_The_Modular_Genre|Roguelikes And The Modular Genre]] • [[The_4_Ps_Of_Doom_S_Amazing_Combat|The 4 Ps Of Doom S Amazing Combat]] • [[The_Rise_Of_The_Systemic_Game|The Rise Of The Systemic Game]] • [[Visual_Effects|Visual Effects]] • [[Sound_Design|Sound Design]] • [[The_Art_Of_The_Witness|The Art Of The Witness]] • [[The_Life_And_Times_Of_The_Immersive_Sim|The Life And Times Of The Immersive Sim]] • [[Word_Play_Is_Now_Available_On_Ios|Word Play Is Now Available On Ios]] • [[Karakter_Geli_Imi|Karakter Geli Imi]] • [[Tasar_M_Felsefesi|Tasar M Felsefesi]] • [[The_Many_Dimensions_Of_Kirby|The Many Dimensions Of Kirby]] • [[Balatro_S_Cursed_Design_Problem|Balatro S Cursed Design Problem]] • [[Character_Progression|Character Progression]] • [[Platformer]] • [[What_Minecraft_Should_Learn_From_Valheim|What Minecraft Should Learn From Valheim]] • [[Pacing]] • [[Video_Analysis|Video Analysis]] • [[Are_Morality_Systems_Making_Us_Less_Moral|Are Morality Systems Making Us Less Moral]] • [[Downwell_S_Dual_Purpose_Design|Downwell S Dual Purpose Design]] • [[Game_Loop|Game Loop]] • [[Ico_And_Design_By_Subtraction|Ico And Design By Subtraction]] • [[Roguelike]] • [[Sequence_Breaking_With_Toki_Tori_2|Sequence Breaking With Toki Tori 2]] • [[Squad_Coordination_In_Days_Gone|Squad Coordination In Days Gone]] • [[Stealth_Gameplay|Stealth Gameplay]] • [[The_State_And_Future_Of_Board_Games|The State And Future Of Board Games]] • [[Watch_Dogs_Hacking_It_To_11|Watch Dogs Hacking It To 11]] • [[G_Rsel_Efektler|G Rsel Efektler]] • [[G_Rsel_Itsel_Aray_Z_Ba_Lant_Lar|G Rsel Itsel Aray Z Ba Lant Lar]] • [[The_Making_Of_Divinity_Original_Sin_2|The Making Of Divinity Original Sin 2]] • [[Game_Balance|Game Balance]] • [[Game_Development_Process|Game Development Process]] • [[Karakter_Geli_Tirme|Karakter Geli Tirme]] • [[Movement]] • [[Player_Progression|Player Progression]] • [[Power_Ups|Power Ups]] • [[Puzzle_Solving_Or_Problem_Solving|Puzzle Solving Or Problem Solving]] • [[Rewards_In_Video_Games|Rewards In Video Games]] • [[Sound_Effects|Sound Effects]] • [[Speedrunning]] • [[Video_Analiz|Video Analiz]] • [[Design_Philosophy|Design Philosophy]] • [[Player_Engagement|Player Engagement]] • [[When_Great_Games_Have_Terrible_Beginnings|When Great Games Have Terrible Beginnings]] • [[Combat_Design|Combat Design]] • [[Day_Night_Cycle|Day Night Cycle]] • [[Difficulty_Curve|Difficulty Curve]] • [[Drawing_Exercises_Composition|Drawing Exercises Composition]] • [[Enemy_Design|Enemy Design]] • [[Game_Design_Systems|Game Design Systems]] • [[Game_Engine_And_Other_Systems|Game Engine And Other Systems]] • [[Health]]

---

### 🇹🇷 Türkçe Özet
Her mekanik sayfası 4 eşit sepette sunulur: **Sepet 1 (Teori)**, **Sepet 2 (UE5 / Unity 6 / Godot 4 Kod & Parametre Tablosu)**, **Sepet 3 (Game Juice & Duyusal UX)** ve **Sepet 4 (Anti-Pattern & Tasarım Tuzakları)**.

---

> [!TIP] **Bu kütüphaneyi çevrimdışı kullanmak ve kendi oyununuza uyarlamak ister misiniz?**
> Tam Obsidian Vault veritabanını, Unreal Engine 5 / Unity 6 / Godot 4 hazır parametre tablolarını, GDD şablonlarını, ChatGPT/Claude/NotebookLM sürükle-bırak paketlerini, API anahtarsız MCP Sunucusunu ve kendi anahtarınızla çalışan Yerel AI Sorgu Aracını (CLI) içeren **Supporter Pack**'i [Itch.io Supporter Pack](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp) üzerinden indirerek bu 7/24 büyüyen yaşayan kütüphaneye destek olabilirsiniz!
