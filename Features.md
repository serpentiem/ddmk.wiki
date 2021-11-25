# Devil May Cry



## Actor

### Fixes

**Enable Force Edge Fixes**

Unlocks Stinger and Round Trip for Force Edge.

**Enable Sparda Fixes**

Unlocks the full potential of Sparda. You may need to re-equip it and change rooms once. If you want to keep using Sparda, save at the mission end screen. Saving during the mission will not work!

**Enable Yamato Fixes**

Allows Dante to use Yamato. Click on Get Yamato while playing as Dante to unlock it.

![dmc1_dante_yamato](https://user-images.githubusercontent.com/38213025/143439643-de2e248c-ec15-4c7e-af9f-cf2751276cde.png)

### Air Hike

**Core Ability**

Makes Air Hike available for all melee weapons.

### Round Trip

**Infinite Round Trip**

**Enable Return Controller**

### Melee Weapon Switch Controller

Allows you to switch melee weapons on demand. To make this work it's necessary to update internal pointers and refresh the screen. That's why you often see an empty frame when switching.

![dmc1_melee_weapon_switch_controller](https://user-images.githubusercontent.com/38213025/143439644-4edf0f86-2957-43f2-9be8-a182aeab4e17.png)

### Ranged Weapon Switch Controller

Allows you to switch ranged weapons on demand. Be careful: Switching while projectiles are on screen can freeze the game.

![dmc1_ranged_weapon_switch_controller](https://user-images.githubusercontent.com/38213025/143439646-10e3ccd9-bb97-4b7b-90f9-93c7d0317fd7.png)

### Reset State Controller

Resets the actor's state which allows you to immediately follow up with another action.

### Charge Controller

Allows you to charge ranged weapons while being active.



## Arcade

![dmc1_new_arcade](https://user-images.githubusercontent.com/38213025/143440601-fda420f9-e0d8-4403-b34f-e66e9ec56eef.png)



## Boss Rush

![dmc1_boss_rush](https://user-images.githubusercontent.com/38213025/143442746-99380e38-9c73-4585-950b-89457eebdac4.png)



## Key Bindings

![dmc1_key_bindings](https://user-images.githubusercontent.com/38213025/143442946-b29032ad-df01-4f1f-88c6-f5c3581ca7bd.png)



## Mission Select

![dmc1_mission_select](https://user-images.githubusercontent.com/38213025/143481386-62265632-15fe-4903-aa53-ef7c57da3b06.png)

Keep in mind that, unlike later entries in the series, your progress is not automatically adjusted for the selected mission. So depending on your overall progress the game may behave unexpectedly. Some areas may not be accessible, earlier items may still be available later in the game, etc.



## Overlays

Display various information. You can also move the overlay with the mouse.

![dmc1_overlay](https://user-images.githubusercontent.com/38213025/143443350-06f888bb-3bf9-49a6-83f4-474d75769a61.png)

![dmc1_overlay_settings](https://user-images.githubusercontent.com/38213025/143443348-c5fb21c5-b86f-4c71-ba3a-32201b0c10b6.png)



## System

![dmc1_system](https://user-images.githubusercontent.com/38213025/143481686-de6ca2b0-5951-400c-b7be-46fc5b5e4594.png)



## Teleporter

Can be used while in-game.

![dmc1_teleporter](https://user-images.githubusercontent.com/38213025/143443947-13d52895-cb83-4832-93b0-3598cf0f1512.png)



### Training

![dmc1_training](https://user-images.githubusercontent.com/38213025/143481988-85fcc24a-f9dc-493a-8227-b5ee3dff8cf5.png)



# Devil May Cry 2



## Key Bindings

![dmc2_key_bindings](https://user-images.githubusercontent.com/38213025/143467928-213aba15-0850-4afb-bab6-9849fc64df15.png)



## Overlays

![dmc2_overlay](https://user-images.githubusercontent.com/38213025/143467875-9d842c72-e6f2-4c26-814c-60c4a93305a8.png)

![dmc2_overlay_settings](https://user-images.githubusercontent.com/38213025/143467873-ec002f74-fd5e-48cb-9788-137e69059c79.png)



## System

![dmc2_system](https://user-images.githubusercontent.com/38213025/143481836-218d3667-1e84-4885-8ebc-ef22a61d381d.png)

### Input

**Hide Mouse Cursor**

Only works during startup.



# Devil May Cry 3



## Actor

![dmc3_actor](https://user-images.githubusercontent.com/38213025/143469485-2fe290cc-ebe9-46af-becd-d40f3a909f50.png)

The following contains the items, that are not immediately obvious or require further explanation.

### Player Tab

**Collision Group**

Cannot be changed for Player 1.

**Button**

Multi-purpose button. Main purpose is to switch characters. While Doppelganger is active it's used to control the clone's state. Hold the button and switch style or weapon to trigger the action for the clone.

### Character Tab

Different values can be set for the main and clone character. Clone as in the clone you summon when you activate Doppelganger.

**Character**

Bob is Vergil from Mission 19.

Player 1 cannot select boss characters.

**Costume**

**Ignore**

Ignores your setting and uses the global value.

**Force Files**

Forces specific model and textures.

**Linear / Arbitrary**

Linear is the default mode. You cycle through the weapons until you reach the last weapon and then start again. Hold the taunt button during the switch to go back instead of forward.

In Arbitrary mode a weapon wheel is shown as long as you hold the weapon switch button. You can then use the right stick to select any weapon from it.

Changes to this setting require at least a room reload to take effect.

Can only be set for player 1.

### Remove Busy Flag

Removes the actor's busy flag which allows you to do insane combos or just look stupid.

**Update Lock-Ons**

By default the lock-on system only works for 1 player actor. Well 2, if you count Doppelganger, but that's the exception. However, with the mod you can now create multiple actors and they all require working lock-ons. So I copied and modified what is used by default to update the lock-on and apply that to the other player actors as well.

It works perfectly fine except for Artemis' Multi-Lock on the ground. If you absolutely need to use this move you can disable this option and it'll work again. Of course this will then break lock-on for the other player actors.

Since this is the only issue I'm aware of, **Update Lock-Ons** remains enabled by default.

**Force Sync Hit & Magic Points**

Hit and magic points can sometimes go out of sync due to too many interactions, especially during multiplayer. This alleviates it.

**Reset Permissions**

Sometimes an actor can freeze, for example during a character switch. If enabled, you can press the taunt button to reset the actor's permissions.

**Enable Boss Fixes**

Required when you play a boss character. Keep in mind that they are applied globally. That means also to the boss you're fighting.

**Enable PVP Fixes**

Required for PVP.



## Arcade

![dmc3_arcade](https://user-images.githubusercontent.com/38213025/143472151-1d2202e6-ca40-4a8e-a07c-f8ccbe112628.png)



## Bars

![dmc3_bars](https://user-images.githubusercontent.com/38213025/143472714-66ef2ce1-e2dd-4cae-a744-9dacfe3dfac5.png)

![dmc3_bars_settings](https://user-images.githubusercontent.com/38213025/143472713-9c23284b-a065-4115-8882-c07cf852c28b.png)



## Boss Rush

![dmc3_boss_rush](https://user-images.githubusercontent.com/38213025/143472926-7411a46c-3a4c-4b1f-a415-e32f6d7f6fdd.png)



## Camera

![dmc3_camera](https://user-images.githubusercontent.com/38213025/143473164-a8009bcf-d115-4a6e-a202-38c73f7f65e0.png)



## Cosmetics

![dmc3_cosmetics](https://user-images.githubusercontent.com/38213025/143497995-25b4862d-868d-4b9d-bdd5-48336369ed97.png)



## Damage

You can set multipliers for received damage for both player and enemy actors.

You can also set the minimum required style rank from which enemy actors start receiving damage.



## Dante

### Air Hike

**Core Ability**

Make Air Hike available for all melee weapons.

### Royalguard

**Force Just Frame Release**

### Rebellion

**Infinite Sword Pierce**

**Enable Air Stinger**

**Enable New Drive**

Press Lock-On + Left + Melee Attack.

**Enable Quick Drive**

While in Swordmaster, hold Style Action and press Melee Attack twice.

![dmc3_dante_rebellion](https://user-images.githubusercontent.com/38213025/143473689-24b5d582-2a65-4e79-937e-59495fefd5a4.png)

### Cerberus

**Enable Air Revolver**

### Nevan

**Enable New Vortex**

While in devil form, press any direction + Melee Attack.

### Ebony & Ivory

**Foursome Time**

Make Twosome Time fire 2 additional shots.

**Infinite Rain Storm**

### Artemis

**Swap Normal Shot and Multi Lock**

**Instant Full Charge**



## Enemy

![dmc3_enemy](https://user-images.githubusercontent.com/38213025/143473365-373ad2c1-1372-48a8-8e04-2c7dff8f2bac.png)

Create enemies on demand.

**Auto Spawn**

Create all enemies directly after a room has been loaded.

**Kill All Ladies**

Select Lady and set variant to 1. Now instead of fighting against you she will fight alongside you! But she still counts as an enemy. Which is why this button is required to progress through enemy waves.



## Jukebox

![dmc3_jukebox](https://user-images.githubusercontent.com/38213025/143482447-0e10c121-86a5-4aa4-b4a8-905ed7c05ac0.png)

Play tracks on demand.

You can also enter a custom filename and play that.



## Key Bindings

![dmc3_key_bindings](https://user-images.githubusercontent.com/38213025/143474047-a26eb302-5139-46ce-a264-ce3a29607f58.png)



## Lady

![dmc3_lady](https://user-images.githubusercontent.com/38213025/143474239-e4fc8c4d-9dfc-4f31-abb3-6fe9e29f0bda.png)



## Mobility

![dmc3_mobility](https://user-images.githubusercontent.com/38213025/143474410-62331591-d95a-43ae-94b4-727943aaf711.png)

Left : Human

Right: Devil



## Other

![dmc3_other](https://user-images.githubusercontent.com/38213025/143475090-9faff31f-adc8-4a4d-9b73-efda744184e7.png)

**Dot Shadow**

[Default](https://user-images.githubusercontent.com/38213025/143474664-092c6a7a-60c5-4910-aeb3-65da1d609f61.png)

[Disable](https://user-images.githubusercontent.com/38213025/143474675-b1aefefd-b2b5-4383-b200-49d569cdc957.png)

[Disable Player Actors Only](https://user-images.githubusercontent.com/38213025/143474685-c37b6d1e-1d2d-4837-bbdb-6519ba45b1d2.png)



## Overlays

![dmc3_overlay](https://user-images.githubusercontent.com/38213025/143480540-0a4cfcc6-b27e-4aec-8eb0-7d8ec0dbdb3d.png)

![dmc3_mission_overlay](https://user-images.githubusercontent.com/38213025/143480539-023e4183-0c06-47ea-9e42-fe6fe344402d.png)

![dmc3_overlay_settings](https://user-images.githubusercontent.com/38213025/143480711-403d11d2-72fb-407a-a2f3-c8982fdd4ca9.png)



## Repair

![dmc3_repair](https://user-images.githubusercontent.com/38213025/143480162-c7cc2fde-174b-4a14-b418-dd9e4c5d2a0e.png)



## Speed

![dmc3_speed](https://user-images.githubusercontent.com/38213025/143480164-0a3c20d1-473c-4520-96bb-b197c8a27368.png)



## System

![dmc3_system](https://user-images.githubusercontent.com/38213025/143476448-abb908d8-3d42-490c-820c-1f671c15aab5.png)

### Files

**Prefer Local Files**

Prefer local files over archived ones.

### Sound

**Ignore Enemy Data**

Do not look at enemy data when updating the global indices. Most, if not all enemies will lose their sound effects if enabled. Intended as a workaround for playable bosses when the sound effect interferences from other enemies get too annoying.



## Teleporter

![dmc3_teleporter](https://user-images.githubusercontent.com/38213025/143476905-4541e90b-4f6e-4ec4-95f1-2f11597994c0.png)



## Textures

![dmc3_textures](https://user-images.githubusercontent.com/38213025/143475728-416b266b-e0ca-44dc-a842-e848ee363d89.png)



## Training

![dmc3_training](https://user-images.githubusercontent.com/38213025/143477023-b6504494-145f-465c-9add-c79f2ed90630.png)



## Vergil

### Yamato

**Enable New Judgement Cut**

Press Lock-On + Left + Melee Attack.

![dmc3_vergil_yamato](https://user-images.githubusercontent.com/38213025/143477267-81182503-0114-49be-a65a-dc0dc76f27ed.png)

### Beowulf

**Enable Air Rising Sun**

![dmc3_vergil_beowulf](https://user-images.githubusercontent.com/38213025/143477268-ff16ed59-0a5e-4f20-827c-9905259d3ddb.png)

**Enable Air Lunar Phase**

### Yamato & Force Edge

**Infinite Round Trip**

**Enable New Combo Part 4**

Press Lock-On + Right + Melee Attack.

**Enable Air Stinger**

**Enable New Round Trip**

Press Lock-On + Left + Melee Attack.

![dmc3_vergil_yamato_force_edge](https://user-images.githubusercontent.com/38213025/143477264-b5dcb3f2-440a-489d-ad09-a835f0675b72.png)

### Summoned Swords

**Chrono Swords**

Summoned Swords stay in the air while Quicksilver is active.

https://user-images.githubusercontent.com/38213025/143497378-bc5bc788-571e-47c7-b90a-642f06bf8f68.mp4

**Dergil**

Handle red Boss Vergil textures.



# Devil May Cry 4



## Actor

![dmc4_actor](https://user-images.githubusercontent.com/38213025/143478469-02674fe0-dcaf-4c8b-9709-21834dbdeec8.png)



## Arcade

![dmc4_arcade](https://user-images.githubusercontent.com/38213025/143478582-dd8e626c-1fa5-4002-9b84-100443c1e794.png)



## Bars

![dmc4_bars](https://user-images.githubusercontent.com/38213025/143478823-4b1e4d14-cc62-4743-a40e-9659bb29f9a8.png)

![dmc4_bars_settings](https://user-images.githubusercontent.com/38213025/143478820-7a059d13-c4c7-4649-bfd1-8f63b5a193b7.png)



## Camera

![dmc4_camera](https://user-images.githubusercontent.com/38213025/143478966-7326a533-4291-44c7-95b8-95b72f512989.png)



## Key Bindings

![dmc4_key_bindings](https://user-images.githubusercontent.com/38213025/143479043-16350ed0-0e04-461e-b481-b54b5178aa04.png)



## Overlays

![dmc4_overlay](https://user-images.githubusercontent.com/38213025/143479231-512d4f62-8d52-4d82-a698-9ead3eaa40af.png)

![dmc4_overlay_settings](https://user-images.githubusercontent.com/38213025/143479229-897e2890-6aa6-43e5-9d2a-b8af929bb25e.png)



## Speed

![dmc4_speed](https://user-images.githubusercontent.com/38213025/143479371-5d61627a-5a1c-4e0f-99e6-0ea598dc35a1.png)



## System

![dmc4_system](https://user-images.githubusercontent.com/38213025/143479466-95622628-54d9-4647-a678-40c4cf5b871b.png)

### Input

**Hide Mouse Cursor**

Only works during startup.



## Teleporter

![dmc4_teleporter](https://user-images.githubusercontent.com/38213025/143479565-ad43eaca-8c21-4511-aaad-f3caee082e35.png)



## Training

![dmc4_training](https://user-images.githubusercontent.com/38213025/143479662-201305f1-e6aa-4c3f-9327-c1ebbe4d87d8.png)
