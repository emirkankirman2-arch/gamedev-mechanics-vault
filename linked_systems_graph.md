---
title: "Linked Systems Graph"
tags: [graph, linked-systems, architecture]
---

# 🔗 Linked Systems — Oyun Mekanikleri Bağlantı Ağı

Bu sayfa, kütüphanedeki tüm oyun mekaniklerinin birbirini nasıl beslediğini ve **Obsidian Graph View / Quartz 4** üzerinde nasıl düğüm oluşturduğunu özetler.

## Mimari Bağlantı Diyagramı (Core Mechanics Network)

```mermaid
graph LR
    First_Person_Animation_Terminal_Ballistics["First-Person Animation & Terminal Ballistics"] <--> Combat["Combat"]
    First_Person_Animation_Terminal_Ballistics["First-Person Animation & Terminal Ballistics"] <--> Hitstop_Freeze_Frames["Hitstop & Freeze Frames"]
    First_Person_Animation_Terminal_Ballistics["First-Person Animation & Terminal Ballistics"] <--> Camera_Trauma_Screenshake["Camera Trauma & Screenshake"]
    Gameplay_Systems["Gameplay Systems"] <--> Level_Design["Level Design"]
    Gameplay_Systems["Gameplay Systems"] <--> Player_Agency["Player Agency"]
    Gameplay_Systems["Gameplay Systems"] <--> Combat["Combat"]
    Hitstop_Freeze_Frames["Hitstop & Freeze Frames"] <--> Combat["Combat"]
    Hitstop_Freeze_Frames["Hitstop & Freeze Frames"] <--> Camera_Trauma_Screenshake["Camera Trauma & Screenshake"]
    Hitstop_Freeze_Frames["Hitstop & Freeze Frames"] <--> Parry_Deflect_Windows["Parry & Deflect Windows"]
    Farming_Seasonal_Loops["Farming & Seasonal Loops"] <--> Economy["Economy"]
    Farming_Seasonal_Loops["Farming & Seasonal Loops"] <--> Crafting["Crafting"]
    Farming_Seasonal_Loops["Farming & Seasonal Loops"] <--> Progression["Progression"]
    Automated_Drone_Farming_Batch_Crafting["Automated Drone Farming & Batch Crafting"] <--> Farming_Seasonal_Loops["Farming & Seasonal Loops"]
    Automated_Drone_Farming_Batch_Crafting["Automated Drone Farming & Batch Crafting"] <--> Virtual_Home_Belonging_Hubs["Virtual Home & Belonging Hubs"]
    Automated_Drone_Farming_Batch_Crafting["Automated Drone Farming & Batch Crafting"] <--> Economy["Economy"]
    Progression["Progression"] <--> Reward_Systems["Reward Systems"]
    Progression["Progression"] <--> Permadeath_Meta_Progression["Permadeath & Meta-Progression"]
    Progression["Progression"] <--> Economy["Economy"]
    Vertical_Level_Architecture["Vertical Level Architecture"] <--> Level_Design["Level Design"]
    Vertical_Level_Architecture["Vertical Level Architecture"] <--> Landmark_Guidance["Landmark Guidance"]
    Vertical_Level_Architecture["Vertical Level Architecture"] <--> Navigation["Navigation"]
    Core_Systems["Core Systems"] <--> Level_Design["Level Design"]
    Core_Systems["Core Systems"] <--> Progression["Progression"]
    Core_Systems["Core Systems"] <--> Player_Experience["Player Experience"]
    Permadeath_Meta_Progression["Permadeath & Meta-Progression"] <--> Risk_Reward["Risk & Reward"]
    Permadeath_Meta_Progression["Permadeath & Meta-Progression"] <--> Reward_Systems["Reward Systems"]
    Seasonal_Switch_Weather_Mechanics["Seasonal Switch & Weather Mechanics"] <--> Interactive_Wind_Vegetation_WPO_Shaders["Interactive Wind & Vegetation WPO Shaders"]
    Seasonal_Switch_Weather_Mechanics["Seasonal Switch & Weather Mechanics"] <--> Farming_Seasonal_Loops["Farming & Seasonal Loops"]
    Seasonal_Switch_Weather_Mechanics["Seasonal Switch & Weather Mechanics"] <--> Puzzle_Design["Puzzle Design"]
```

## Ana Sistem Düğümleri ve WikiLinks Bağlantıları

- **[[First_Person_Animation_Terminal_Ballistics|First-Person Animation & Terminal Ballistics]]** (`Combat`) -> [[Combat]], [[Hitstop_Freeze_Frames|Hitstop & Freeze Frames]], [[Camera_Trauma_Screenshake|Camera Trauma & Screenshake]], [[Parry_Deflect_Windows|Parry & Deflect Windows]], [[Rollback_Netcode_Prediction|Rollback Netcode & Prediction]]
- **[[Gameplay_Systems|Gameplay Systems]]** (`Level Design`) -> [[Level_Design|Level Design]], [[Player_Agency|Player Agency]], [[Combat]], [[Enemy_Design|Enemy Design]]
- **[[Hitstop_Freeze_Frames|Hitstop & Freeze Frames]]** (`Combat`) -> [[Combat]], [[Camera_Trauma_Screenshake|Camera Trauma & Screenshake]], [[Parry_Deflect_Windows|Parry & Deflect Windows]], [[Adaptive_Audio_Stems|Adaptive Audio & Stems]], [[First_Person_Animation_Terminal_Ballistics|First-Person Animation & Terminal Ballistics]]
- **[[Farming_Seasonal_Loops|Farming & Seasonal Loops]]** (`Economy`) -> [[Economy]], [[Crafting]], [[Progression]], [[Reward_Systems|Reward Systems]], [[World_Building|World Building]], [[Virtual_Home_Belonging_Hubs|Virtual Home & Belonging Hubs]]
- **[[Automated_Drone_Farming_Batch_Crafting|Automated Drone Farming & Batch Crafting]]** (`Crafting`) -> [[Farming_Seasonal_Loops|Farming & Seasonal Loops]], [[Virtual_Home_Belonging_Hubs|Virtual Home & Belonging Hubs]], [[Economy]], [[Crafting]], [[Progression]]
- **[[Progression]]** (`Progression`) -> [[Reward_Systems|Reward Systems]], [[Permadeath_Meta_Progression|Permadeath & Meta-Progression]], [[Economy]], [[Difficulty_Design|Difficulty Design]], [[Dynamic_Difficulty_Adjustment|Dynamic Difficulty Adjustment]], [[Farming_Seasonal_Loops|Farming & Seasonal Loops]]
- **[[Vertical_Level_Architecture|Vertical Level Architecture]]** (`Level Design`) -> [[Level_Design|Level Design]], [[Landmark_Guidance|Landmark Guidance]], [[Navigation]], [[Traversal]], [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]], [[Mental_Mapping|Mental Mapping]]
- **[[Core_Systems|Core Systems]]** (`Level Design`) -> [[Level_Design|Level Design]], [[Progression]], [[Player_Experience|Player Experience]], [[Player_Progression|Player Progression]], [[The_Many_Dimensions_Of_Kirby|The Many Dimensions Of Kirby]], [[The_Making_Of_Divinity_Original_Sin_2|The Making Of Divinity Original Sin 2]]
- **[[Permadeath_Meta_Progression|Permadeath & Meta-Progression]]** (`Progression`) -> [[Progression]], [[Risk_Reward|Risk & Reward]], [[Reward_Systems|Reward Systems]], [[Difficulty_Design|Difficulty Design]], [[Procedural_World_Generation|Procedural World Generation]]
- **[[Seasonal_Switch_Weather_Mechanics|Seasonal Switch & Weather Mechanics]]** (`World Building`) -> [[Interactive_Wind_Vegetation_WPO_Shaders|Interactive Wind & Vegetation WPO Shaders]], [[Farming_Seasonal_Loops|Farming & Seasonal Loops]], [[Puzzle_Design|Puzzle Design]], [[World_Building|World Building]], [[Exploration]]
- **[[Parry_Deflect_Windows|Parry & Deflect Windows]]** (`Combat`) -> [[Combat]], [[Hitstop_Freeze_Frames|Hitstop & Freeze Frames]], [[Boss_Design|Boss Design]], [[Enemy_AI|Enemy AI]], [[Camera_Trauma_Screenshake|Camera Trauma & Screenshake]], [[Rollback_Netcode_Prediction|Rollback Netcode & Prediction]]
- **[[Dynamic_Difficulty_Adjustment|Dynamic Difficulty Adjustment]]** (`Difficulty Design`) -> [[Difficulty_Design|Difficulty Design]], [[Progression]], [[Risk_Reward|Risk & Reward]], [[Enemy_AI|Enemy AI]], [[Reward_Systems|Reward Systems]]
- **[[Game_Design|Game Design]]** (`Level Design`) -> [[Level_Design|Level Design]], [[Sound_Effects|Sound Effects]], [[Combat]], [[Exploration]], [[Resource_Management|Resource Management]], [[Game_Maker_S_Toolkit_In_2019|Game Maker S Toolkit In 2019]]
- **[[Environment_Art_Direction_Landmarks_Sightlines_Lighting_Contrast|Environment Art Direction — Landmarks, Sightlines & Lighting Contrast]]** (`Level Design`) -> [[Volumetric_Lighting_Darkness|Volumetric Lighting & Darkness]], [[Vertical_Level_Architecture|Vertical Level Architecture]], [[Character_Design_Silhouette_Shape_Language_Focal_Hierarchy|Character Design — Silhouette, Shape Language & Focal Hierarchy]], [[Art_Direction_Style_Pipelines_Stylized_PBR_Pixel_Art_Anime_Cel_Dark_Fantasy|Art Direction Style Pipelines — Stylized PBR, Pixel Art, Anime Cel & Dark Fantasy]]
- **[[Level_Design|Level Design]]** (`Level Design`) -> [[Navigation]], [[Landmark_Guidance|Landmark Guidance]], [[Traversal]], [[Vertical_Level_Architecture|Vertical Level Architecture]], [[Coyote_Time_Input_Buffering|Coyote Time & Input Buffering]], [[Procedural_World_Generation|Procedural World Generation]]
- **[[Point_And_Click_Puzzle_Design|Point And Click Puzzle Design]]** (`Level Design`) -> [[Level_Design|Level Design]], [[Player_Agency|Player Agency]], [[Combat]]
- **[[Boss_Enemy_Design_Visual_Tells_Silhouettes_Phase_Clarity|Boss & Enemy Design — Visual Tells, Silhouettes & Phase Clarity]]** (`Boss Design`) -> [[Character_Design_Silhouette_Shape_Language_Focal_Hierarchy|Character Design — Silhouette, Shape Language & Focal Hierarchy]], [[Combat]], [[Diegetic_Guidance|Diegetic Guidance]]
- **[[Combat]]** (`Combat`) -> [[Parry_Deflect_Windows|Parry & Deflect Windows]], [[Hitstop_Freeze_Frames|Hitstop & Freeze Frames]], [[Enemy_AI|Enemy AI]], [[Boss_Design|Boss Design]], [[Camera_Trauma_Screenshake|Camera Trauma & Screenshake]], [[Coyote_Time_Input_Buffering|Coyote Time & Input Buffering]]

---

> [!TIP] **Bu kütüphaneyi çevrimdışı kullanmak ve kendi oyununuza uyarlamak ister misiniz?**
> Tam Obsidian Vault veritabanını, Unreal Engine 5 / Unity 6 / Godot 4 hazır parametre tablolarını, GDD şablonlarını, ChatGPT/Claude/NotebookLM sürükle-bırak paketlerini, API anahtarsız MCP Sunucusunu ve kendi anahtarınızla çalışan Yerel AI Sorgu Aracını (CLI) içeren **Supporter Pack**'i [Itch.io Supporter Pack](https://emirkankirman2353.itch.io/game-mechanics-systems-vault-ue5-unity-6-godot-4-aimcp) üzerinden indirerek bu 7/24 büyüyen yaşayan kütüphaneye destek olabilirsiniz!
