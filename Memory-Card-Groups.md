When using virtual memory cards (VMCs) with the PlayStation 2, the standard approach is to create a fresh 8MB memory card image for each title ID that saves to a VMC. This method works well in most cases, and sidesteps a number of potential issues with using VMCs. However, there are cases where it is expected that multiple title IDs will share a single memory card. Multi-disc games are the most obvious example, but a number of single-disc titles contain features that only work if they can read save data created by other games. Any VMC implementation that wishes to maintain full compatibility with the PS2 library must account for these edge cases in it's design.

The purpose of this page is to document PlayStation 2 titles that can access save data that is not their own, and define groups of title IDs that should all be assigned to the same VMC according to these features. These groups are primarily intended to be used by XEB+ neutrino Launcher plugin, but the information gathered here may be useful for other purposes.

Within the XEB+ neutrino launcher, each VMC group is assigned to an image file that uses a naming convention similar to that of other PlayStation 2 title IDs, in order to maintain parity with single-title VMCs. Group images use the prefix _XEBP_, followed by five digits indicating it's group type and number. Images assigned to a single multi-disc title follow this naming convention: `XEBP_000.xx.bin`, and images assigned to cross-game group follow this one: `XEBP_100.xx.bin`. In both examples,`xx` is to be replaced by the group number. Each group that is documented below has it's assigned VMC "group ID" listed alongside it's number.  

Cross-game save data access among PS2 games has historically been very poorly documented. As such, the information on this page is known to be incomplete, and may contain inaccuracies. Do not hesitate to make additions or changes to this page if you know any of the information presented here to be missing, incomplete, or inaccurate. You can also contribute by helping to validate the information that is already here.

## Cross-Game Groups
The following groups contain title IDs that must all share a common PS2 memory card in order for the cross-game feature(s) of at least one game within that group to remain fully functional. A Cross-Game feature is defined as any feature that interacts with save data created by a different game.
  
In general, it assumed that every title ID a game is released under has identical compatibly when it comes to cross-game features, regardless of version or region. If this turns out not to be the case for a given title or group, (such as if certain cross-game features are dependent on region) then it can be broken into multiple groups as necessary.  

Please note that individual title IDs may only appear in one group each. For multi-disc games, the title IDs of all discs are listed together without distinction.
#### Group 01 - XEBP_100.01
| Game Title                  |Title IDs   |Cross-Game Features                                      |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Jak-X: Combat Racing        |SCES-53286, SCUS-97429, SLES-53286|Reads save data of Ratchet Deadlocked and previous Jak games to unlock bonuses.|
|Jak 3                      |SCED-52952, SCES-52460, SCKA-20040, SCUS-97330, SLES-52460, SCUS-97516||
|Jak II (Renegade)          |SCPS-15021, SCPS-15057, SCES-51608, SLES-51608, SCKA-20010, SCUS-97265||
|Jak & Daxter - The Precursor Legacy|PAPX-90223, SCES-50361, SCUS-97124|
|Ratchet Deadlocked         |SCKA-20060, SCUS-97465, SCES-53285, SLES-53285, SCPS-15100, SCAJ-20157, SCPS-19321, SCPS-19328|Easily unlock Jak as a purchaseable skin by having a Jak-X: Combat Racing save|

#### Group 02 - XEBP_100.02
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Ratchet & Clank             |PBPX-95516, SCED-51075, SCES-50916, SCKA-20120, SCPS-15037, SCUS-97199, SLES-50916|
|Ratchet & Clank: Going Commando|SCES-51607, SCKA-20011, SCPS-15056, SCPS-19317, SCUS-97268, SCUS-97513|A save file from **Ratchet & Clank** with the five returning weapons unlocked (Bomb Glove, Walloper, Decoy Glove, Tesla Claw, and Visibomb Gun), will make them available to purchase for free from the Gadgetron vendor in Vuckovar Canyon (On a per weapon basis).|
|Ratchet & Clank: Up Your Arsenal|SCES-52456, SCKA-20037, SCPS-15084, SLES-52456, SCAJ-20109, SCPS-19309, SCUS-97353|-Unlock a bonus skin if any save data from the first **Ratchet & Clank** is present. <br>-Also having a save file from the first **Ratchet & Clank** past the second hoverboard race (but not to game completion, which will reset the unlock until you get past that point again) will also unlock a 10% discount applicable on any and all purchases except ammo. <br>-Having a save file from **Ratchet & Clank:Going Commando** with the five returning weapons unlocked (Miniturret Glove, Lava Gun, Shield Charger, Bouncer, and Plasma Coil) will allow you to get them free from Slim Cognito on Aquatos (On a per weapon basis).|

#### Group 03 - XEBP_100.03
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Secret Agent Clank          |SCES-55496, SCUS-97623|Unlock bonus skins if Ratchet & Clank: Size Matters save data is present.|
|Ratchet & Clank: Size Matters|SCPS-15120, SCUS-97615||

#### Group 04 - XEBP_100.04
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Gran Turismo 4              |PBPX-95601, SCAJ-30006, SCAJ-30007, SCES-51719, SCKA-30001, SCPS-17001, SCUS-97328, SLES-51719|Carry over data from GT3 and GT4 - Prologue.|
|Gran Turismo 4 - Prologue   |PBPX-95523, PBPX-95524, SCAJ-20066, SCES-52438, SCPS-15055, SLES-52438, SCPS-19304||
|Gran Turismo 3 - A-Spec     |PBPX-95502, SCPS-15009, SCPS-55007, SCUS-97102, SCUS-97512, SCPS-72001, PBPX-95503||
|Gran Turismo - Concept 2001 Tokyo |SCPS-15010, SCPS-55005, SCPS-19208|Same deal as 2002 Tokyo-Geneva.|
|Gran Turismo - Concept 2002 Tokyo-Geneva |SCES-50858, SCPS-55902, SCPS-55903|Completion of GT Concept rewards pre-existing SAME REGION GT3 saves by granting bronze trophies to all license tests, and giving 10,000,000 cash.|
|Gran Turismo - Concept 2002 Tokyo-Seul |SCPS-56005, SCKA-20029|No clear info online, possibly same as other editions.|


#### Group 05 - XEBP_100.05
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Silent Hill 2               |SCES-50382, SLES-50382, SLPM-65051, SLUS-20228||
|Silent Hill 2 - Director's Cut|SCES-51156, SLES-51156|Load save games from Silent Hill 2.|
|Silent Hill 3               |SCES-51434, SLES-51434, SLPM-65257, SLUS-20622, SLPM-66018, SLPM-65622|Altered dialog if you have a completed Silent Hill 2 save game.|

#### Group 06 - XEBP_100.06
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Final Fantasy X             |SCES-50490, SCES-50491, SCES-50492, SCES-50493, SCES-50494, SLES-50490, SLES-50491, SLES-50492, SLES-50493, SLES-50494, SLPS-25050, SLUS-20312, SLKA-25214, SLPM-66677, SLPM-66124, SLPM-65115, SLPM-67513, SLPS-25088||
|Final Fantasy X-2           |SCAJ-25012, SCES-51815, SCES-51816, SCES-51817, SCES-51818, SCES-51819, SLAJ-25012, SLES-51815, SLES-51816, SLES-51817, SLES-51818, SLES-51819, SLKA-25144, SLPS-25250, SLUS-20672, SLPM-66678, SLPM-66125, SCAJ-20068, SLPM-65478|Import save data from Final Fantasy X.|

#### Group 07 - XEBP_100.07
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Ico                         |SCAJ-20099, SCCS-40005, SCED-50844, SCES-50760, SCPS-11003, SCPS-55001, SCPS-56001, SCUS-97113, SLES-50760, SCKA-20028, SCPS-19103, SCPS-19151||
|Shadow of the Colossus      |SCAJ-20196, SCAJ-20146, SCES-53326, SCUS-97472, SLES-53326|Aggro will have the Ico "I" on his forehead if an Ico save file is present.|

#### Group 08 - XEBP_100.08
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|  
|.hack//Part 1 - Infection   |SLKA-25080, SCES-52237, SLES-52237, SLUS-20267, SCPS-55029, SLPS-25121, SLPS-73230||
|.hack//Part 2 - Mutation    |SLKA-25138, SCES-52467, SLES-52467, SLUS-20562, SLPS-73231, SCPS-55042, SLPS-25143|Import save data from .hack//Part 1|
|.hack//Part 3 - Outbreak    |SLKA-25145, SCES-52469, SLES-52469, SLUS-20563, SCAJ-20004, SLPS-25158, SLPS-73232|Import save data from .hack//Part 2|
|.hack//Part 4 - Quarantine  |SCES-52468, SLES-52468, SLUS-20564, SLKA-25174, SLPS-73233, SCAJ-20024, SLPS-25202|Import save data from .hack//Part 3|
|.hack//G.U. Vol.1 - Rebirth |SLUS-21258, SLUS-29199, SLPS-25651, SLPS-73259, SLPS-25755|Receive bonus e-mails if a previous .hack or .hack//frägment save file is present.<br>Begin the game at level 35 if a .hack//G.U. Vol.2 or Vol.3 save file is present.|
|.hack//G.U. Vol.2 - Reminisce|SLPS-25655, SLPS-73266, SLUS-21488|Import save data from .hack//G.U. Vol.1<br>Begin the game at level 70 if a .hack//G.U. Vol.3 save file is present.|
|.hack//G.U. Vol.3 - Redemption|SLPS-25656, SLPS-73267, SLUS-21489|Import save data from .hack//G.U. Vol.2|
|.hack//G.U. Terminal Disc   |SLPS-25652, SLPS-25756, SLUS-21480|Read save data of .hack//G.U. Vol. 1, 2, and 3.|
|.hack//frägment             |SLPS-25527, SLPM-68521||

#### Group 09 - XEBP_100.09
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|  
|Castlevania: Curse of Darkness|SLUS-21168, SCES-53755, SLES-53755, SLKA-25328|The Moai Statue will be at the start of the game if Lament of Innocence save data is present.|          
|Castlevania: Lament of Innocence|SCES-52118, SLES-52118, SLPM-65444, SLUS-20733, SLKA-25082, SLPM-66325, SLPM-65406||

#### Group 10 - XEBP_100.10
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|LEGO Star Wars              |SCES-53194, SLES-53194, SLUS-21083, SLPS-20423||
|LEGO Star Wars II           |SCES-54221, SLES-54221, SLPM-66572, SLUS-21409|Import extras from LEGO Star Wars.|

#### Group 11 - XEBP_100.11
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Resident Evil Outbreak      |SCES-51589, SLES-51589, SLUS-20765|Unlock items purchased in RE Outbreak - File #2.|
|Resident Evil Outbreak - File #2|SCES-53319, SLES-53319, SLUS-20984|Import save data from Resident Evil Outbreak.||

#### Group 12 - XEBP_100.12
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Devil May Cry 3             |SLKA-25265, SLPM-65880, SLUS-20964, SCES-53038, SLES-53038||
|Devil May Cray 3 - Special Edition|SCES-54186, SLES-54186, SLUS-21361, SLPM-74268, SLPM-66160, SLPM-74242|Load save games from Devil May Cry 3.|

#### Group 13 - XEBP_100.13
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Suikoden Tactics            |SCES-53769, SLES-53769, SLUS-21245|Altered dialog and two extra characters unlocked if Suikoden IV save data is present.|
|Suikoden IV                 |SCES-52913, SLES-52913, SLUS-20979, SLPM-74213, SLPM-65600, SLPM-65599||

#### Group 14 - XEBP_100.14
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Dragon Ball Z Budokai Tenkaiachi|SCES-53200, SLES-53200, SLUS-21227, SLPS-25560||
|Dragon Ball Z Budokai Tenkaiachi 2|SLUS-21441, SCES-54164, SLES-54164, SLPS-25690|Receive 100,000 Zenny if a DBZ Budokai Taenkaiachi save file is present.|

#### Group 15 - XEBP_100.15
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Dragon Ball Z Budokai       |SCES-51233, SLES-51233, SLPS-25174, SLUS-20591||
|Dragon Ball Z Budokai 2     |SCES-51839, SLES-51839, SLPS-25330, SLUS-20779, SLPM-68513|Unlock the Silver Membership Card if a DBZ Budokai save file is present.|
|Dragon Ball Z Budokai 3     |SCES-52730, SLES-52730, SLUS-20998, SCES-53346, SLES-53346, SLUS-21123|Unlock the Silver Membership Card if a DBZ Budokai 2 save file is present.|

#### Group 16 - XEBP_100.16
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Growlanser II               |SLPM-62206, SLUS-20758, SLPS-20106, SLPS-20105||
|Growlanser III              |SLPM-62207, SLPM-62208, SLUS-20759, SLPM-62440|Add characters from Growlanser II to your party if a save file is present.|

#### Group 17 - XEBP_100.17
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Xenosaga - Episode I        |SLUS-20469, SLPS-29002, SLPS-73901, SLPS-29001, SLPS-29005, SCPS-55901, SCAJ-30001||
|Xenosaga - Episode II       |SCAJ-20086, SLPS-25368, SCAJ-20087, SLPS-25369, SLPS-73224, SLPS-73225, SLPS-25366, SLPS-25367, SLES-82034, SLES-82035, SLUS-20892, SLUS-21133|Transfer stats and unlock bonus items if you have a completed Xenosaga I file when starting a new game.|
|Xenosaga - Episode III      |SLUS-21389, SLUS-21417, SCAJ-20179, SLPS-25640, SCAJ-20180, SLPS-25641|Receive the Vector uniform if Xenosaga II save data is present when starting a new game.|

#### Group 18 - XEBP_100.18
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Persona 3                   |SLES-55018, SLUS-21569, SCKA-20099, SLPM-66445||
|Persona 3 FES               |SLES-55354, SLUS-21621, SLPM-66689, SLPM-83770|Load Persona 3 save data.|

#### Group 19 - XEBP_100.19
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Phantasy Star Universe      |SCES-54308, SLES-54308, SLPM-66031, SLUS-21194, SLPM-74244||
|Phantasy Star Universe: Ambition of the Illuminus|SLES-54892, SLPM-66663, SLUS-21631|Load Phantasy Star Universe save data.|

#### Group 20 - XEBP_100.20
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Shin Megami Tensei: Digital Devil Saga|SCES-53458, SLES-53458, SLUS-20974, SCAJ-20095, SLPM-65597, SLPM-66372||
|Shin Megami Tensei: Digital Devil Saga 2|SCES-54555, SLES-54555, SLUS-21152, SCAJ-20120, SLPM-65795, SLPM-66373|Unlock hard mode if you have a completed Digital Devil Saga save file.|

#### Group 21 - XEBP_100.21
Only the Japanese regional versions of Dance Dance Revolution have cross game save data features. Unlocking requires going to the settings of each game and selecting System Data Support. There are no known bonuses for having a previous game's save file, just the ability to unlock everything. For more information, see [JP DDR CS System Data Support](https://remywiki.com/JP_DDR_CS_System_Data_Support).
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|DDRMAX: Dance Dance Revolution 6th MIX|SLPM-62154||
|DDRMAX2: Dance Dance Revolution 7th MIX|SLPM-65277|Modifies the DDRMAX save file so all content is unlocked.|
|Dance Dance Revolution EXTREME|SLPM-65358|Modifies the DDRMAX2 save file so all content is unlocked.|
|Dance Dance Revolution Party Collection|SLPM-62427|Modifies DDRMAX, MAX2, or EXTREME save data to unlock all content.|
|DDR FESTIVAL|SLPM-65775|Modifies DDR Party Collection save data to unlock all content.|
|DDR STRIKE|SLPM-66242|Modifies DDR FESTIVAL save data to unlock all content.|
|DanceDanceRevolution SuperNOVA|SLPM-66609|Modifies DDR STRIKE save data to unlock almost all content.|
|DanceDanceRevolution SuperNOVA 2|SLPM-66930|Modifies SuperNOVA save data to unlock almost all content.|
|DanceDanceRevolution X|SLPM-55090|Modifies SuperNOVA 2 save data to unlock almost all content.|
|Guitar Freaks V & DrumMania V|SLPM-66313|Unlock a bonus song if DDR STRIKE or Pop'N Music 12 save data is present.|
|Pop'N Music 12 - Iroha       |SLPM-66314||

#### Group 22 - XEBP_100.22
See these videos for more details: https://www.youtube.com/watch?v=xK-peWcfcvo and https://www.youtube.com/watch?v=wNOQ7ErevX0
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|ATV Offroad Fury            |SCUS-97104, SCES-50293, SLES-50293||
|ATV Offroad Fury 2          |SCUS-97211, SLES-51814, SCUS-97510, SCUS-97369|Unlocks the G-Ride ATV, gear, helmet, goggles, gloves, and boots if ATV Offroad Fury save data is found.|
|ATV Offroad Fury 3          |SCUS-97405, SLES-53754, SCES-53754, SCUS-97514, SLUS-97405|Unlocks the G-Ride ATV if ATV Offroad Fury 2 save data is found.|

#### Group 23 - XEBP_100.23
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Midnight Club 3: DUB Edition|SCES-52942, SLES-52942, SLUS-21029||
|Midnight Club 3: DUB Edition Remix|SCES-53717, SLES-53717, SLUS-21355|Import save data from Midnight Club 3: DUB Edition.|

#### Group 24 - XEBP_100.24
A number of EA Sports titles released between 2003-2004 contain a feature called EA Sports Bio. This allows players to reuse the same profile and earn experience points across all supported games.<br>
This is a large memory card group. The total space required for all save files is 19MB, so a special condition must be created to to use a 32MB VMC image with this group. All games need to be tested to ensure they work with such a large card.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Madden NFL 2004             |SCES-51797, SLES-51797, SLUS-20752|EA Sports Bio.<br>Import draft class from NCAA Football 2004.|
|Madden NFL 2005             |SCES-52581, SLES-52581, SLUS-21000|EA Sports Bio.<br>Import draft class from NCAA Football 2005.|
|Madden NFL 2005 - Collector's Edition|SLUS-21025|EA Sports Bio.<br>Import draft class from NCAA Football 2005.|
|NCAA Football 2004          |SLUS-20719   |EA Sports Bio.|
|NCAA Football 2005          |SLUS-20991   |EA Sports Bio.|
|Tiger Woods PGA Tour 2004   |SCES-51887, SLES-51887, SLUS-20757|EA Sports Bio.|
|NASCAR Thunder 2004         |SLUS-20754, SLUS-20824|EA Sports Bio.|
|MVP Baseball   2004         |SLUS-20868   |EA Sports Bio.|
|FIFA Soccer 2004            |SLUS-20750, SCES-51953, SCES-51963, SCES-51964, SLES-51953, SLES-51963, SLES-51964|EA Sports Bio.<br>Play as additional teams from Total Club Manager 2004.|
|Fight Night 2004            |SCES-52374, SLES-52374, SLPM-65587, SLUS-20906|EA Sports Bio.|
|NHL 2004                    |SCES-51798, SLES-51798, SLUS-20756|EA Sports Bio.|
|Total Club Manager 2004     |SLES-52022|Export teams to FIFA 2004|

#### Group 25 - XEBP_100.25
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Madden NFL 2002               |SCES-50422, SLES-50422, SLUS-20263, SLPS-25079|Import draft class from NCAA Football 2002.|
|NCAA Football 2002            |SLUS-20241   ||

#### Group 26 - XEBP_100.26
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Madden NFL 2003               |SCES-51154, SLES-51154, SLUS-20529, SLPS-25157|Import draft class from NCAA Football 2003.|
|NCAA Football 2003            |SLUS-20530   ||

#### Group 27 - XEBP_100.27
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Madden NFL 06               |SLPM-66204, SLUS-21213|Import custom players from NCAA Football 06 and NFL Street 2.|
|NCAA Football 06            |SLUS-21214   ||
|NFL Street 2                |SCES-52982, SLES-52982, SLUS-21118||
|Burnout 3: Takedown         |SCES-52584, SCES-52585, SLAJ-25053, SLES-52584, SLES-52585, SLPM-65719, SLUS-21050, SLPM-65958, SLPM-66962, SLKA-25206||
|Burnout Revenge             |SCES-53506, SCES-53507, SLES-53506, SLES-53507, SLPM-66108, SLUS-21242, SLKA-25304, SLAJ-25066, SLPM-66652, SLPM-55004|Unlock the Dominator Assassin if Burnout 3 save data is present.<br>Unclock the Madden Bus if Madden '06 Save data is present<br>Unlock the Black Elite Racer early if Black save data is present.|
|Black                      |SCES-53886, SCES-54030, SLAJ-25078, SLES-54030, SLPM-66354, SLUS-21376, SLUS-29180, SLPM-66731, SLPM-66961, SLES-53886||

#### Group 28 - XEBP_100.28
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Madden NFL 07               |SCES-54248, SLES-54248, SLPM-66600, SLUS-21476, SLUS-21477|Import custom players from NCAA Football 07.|
|NCAA Football 07            |SLUS-21459   ||
|NFL Head Coach              |SLUS-21407   |Edit teams from Madden 07.|

#### Group 29 - XEBP_100.29
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Madden NFL 08               |SLPM-66837, SLUS-21638|Import custom players from NCAA Football 08.|
|NCAA Football 08            |SLUS-21620   ||

#### Group 30 - XEBP_100.30
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Madden NFL 09               |SLUS-21770   |Import custom players from NCAA Football 09.|
|NCAA Football 09            |SLUS-21752   ||

#### Group 31 - XEBP_100.31
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Madden NFL 10               |SLUS-21893   |Import custom players from NCAA Football 10.|
|NCAA Football 10            |SLUS-21892   ||

#### Group 32 - XEBP_100.32
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|NBA 2K3                     |SCES-51340, SLAJ-25007, SLES-51340, SLPM-65269, SLUS-20476|Import players from NCAA Basketball 2k3.|
|NCAA College Basketball 2k3 |SLUS-20538   ||

#### Group 33 - XEBP_100.33
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|NFL 2K3                     |SCES-51339, SLES-51339, SLPM-65224, SLUS-20457|Import players from NCAA Football 2k3.|
|NCAA College Football 2k3   |SLUS-20453   ||

#### Group 34 - XEBP_100.34
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|NBA Live 2004               |SCES-52008, SLES-52008, SLPS-25297, SLUS-20755, SLPM-65666|Import draft class from NCAA March Madness 2004.|
|NCAA March Madness 2004     |SLUS-20771   ||

#### Group 35 - XEBP_100.35
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Dyanasty Warriors 4         |SCES-51661, SCES-51662, SCES-51663, SCES-51664, SCES-51665, SLES-51661, SLES-51662, SLES-51663, SLES-51664, SLES-51665, SLUS-20653, SLKA-25339||
|Dynasty Warriors 4: Xtreme Legends|SCES-52171, SCES-52172, SCES-52174, SCES-52175, SLES-52171, SLES-52172, SLES-52173, SLES-52174, SLES-52175|Import save data from Dynasty Warriors 4.|
|Dynasty Warriors 4: Empires |SCES-52591, SCES-52592, SCES-52593, SLES-52591, SLES-52592, SLES-52593, SLUS-20938, SLKA-25340, SLKA-25417|Import save data from Dynasty Warriors 4 and Xtreme Legends.|

#### Group 36 - XEBP_100.36
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Dyanasty Warriors 5         |SCES-53339, SLES-53339, SLUS-21153||
|Dynasty Warriors 5: Xtreme Legends|SCES-53860, SCES-53861, SCES-53862, SLES-53860, SLES-53861, SLES-53862, SLUS-21299|Import save data from Dynasty Warriors 5.|
|Dynasty Warriors 5: Empires |SCES-54095, SCES-54096, SCES-54097, SLES-54095, SLES-54096, SLES-54097, SLUS-21398|Import save data from Dynasty Warriors 5 and Xtreme Legends.|
|Romance of the Three Kingdoms IX|SLUS-20879, SLPM-65423, SLPM-66172, SLKA-25266, SLPM-66813, SLPM-66523, SLPM-66971||
|Romance of the Three Kingdoms X|SLUS-21202, SLPM-65891, SLPM-66560|Unlock 6 new portraits if ROTK IX save data is present.<br>Unlock scenario 9 if Dynasty Warriors 5 save data is present.|
|Romance of the Three Kingdoms XI|SLUS-21584, SLPM-66549, SLPM-66701|Unlock 2 extra scenarios if ROTK X save data is present.|

#### Group 37 - XEBP_100.37
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Samurai Warriors            |SCES-52551, SCES-52553, SCES-52555, SLUS-20878||
|Samurai Warriors: Xtreme Legends|SLPM-62535, SLUS-21080, SLES-53002, SLES-53003, SLES-53004|Import save data from Samurai Warriors.|
|Kessen III                  |SCES-53119, SCES-53120, SCES-53121, SLAJ-25057, SLES-53119, SLES-53120, SLES-53121, SLPM-65781, SLPM-74223, SLPM-62573, SLPM-74231, KOEI-00021, SLPM-65780|Load characters from Samurai Warriors and Xtreme Legends.|

#### Group 38 - XEBP_100.38
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Samurai Warriors 2          |SCES-54340, SLES-54340, SLUS-21462, SLES-54624||
|Samurai Warriors 2: Xtreme Legends|SLES-55108, SLUS-21726|Import save data from Samurai Warriors 2.|
|Samurai Warriors 2: Empires |SLES-54624, SLUS-21585|Unlock extra characters and artwork if Samurai Warriors 2 save data is present.|

#### Group 39 - XEBP_100.39
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Warriors Orochi             |SCES-54845, SLES-54845, SLUS-21662||
|Warriors Orochi 2           |SLUS-21662, SLUS-21803|Start the game with unlocked character abilities if Warriors Orochi save data is present.|

#### Group 40 - XEBP_100.40
This is the single largest memory card group, both in terms of number of games and amount of data used. Each game uses an average of 1.3MB of memory card space, so a special condition must be created to to use a 32MB VMC image with this group. All games need to be tested to ensure they work with such a large card.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Pro Evolution Soccer        |SCES-50412, SCES-50462, SLES-50412, SLES-50462||
|Pro Evolution Soccer 2      |SLES-51114, SCES-51114|Import options file from PES 1|
|Pro Evolution Soccer 3      |SCES-51912, SCES-51915, SLES-51912, SLES-51915|Import data from PES 1 & 2|
|Pro Evolution Soccer 4      |SCES-52760, SCES-52800, SLES-52760, SLES-52800|Import data from PES 3|
|Pro Evolution Soccer 5      |SCES-53444, SCES-53544, SCES-53545, SLES-53444, SLES-53544, SLES-53545|Import data from PES 4|
|Pro Evolution Soccer 6      |SCES-54203, SCES-54204, SCES-54360, SCES-54361, SCES-54362, SLES-54203, SLES-54204, SLES-54360, SLES-54361, SLES-54362|Import data from PES 5|
|Pro Evolution Soccer 2008   |SLES-54913, SLUS-21685|Import data from PES 6|
|Pro Evolution Soccer 2009   |SLES-55406, SLUS-21821|Import data from PES 2008|
|Pro Evolution Soccer 2010   |SLES-55587   |Import data from PES 2009|
|Pro Evolution Soccer 2011   |SLES-55636   |Import data from PES 2010|
|Pro Evolution Soccer 2012   |SLES-55656   |Import data from PES 2011|
|Pro Evolution Soccer 2013   |SLES-55666   |Import data from PES 2012|
|Pro Evolution Soccer 2014   |SLES-55673   |Import data from PES 2013|
|Pro Evolution Soccer Management|SCES-53899, SLES-53899|Import and edit data from PES 4 & 5|

#### Group 41 - XEBP_100.41
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Twisted Metal Black         |SCES-50360, SCUS-97101, SLES-50360||
|War of the Monsters         |SCES-51224, SCUS-97197, SLES-51224, SLPM-65412|Unlock Sweet Tooth skin if Twisted Metal Black save file is present.|


#### Group 42 - XEBP_100.42
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Monster Hunter              |SCES-52707, SLES-52707, SLPM-65495, SLUS-20896||
|Monster Hunter G            |SLPM-74248, SLKA-25219, SLPM-65869|Unlock 4th gallery if a Monster Hunter save file that has been online is present.|

#### Group 43 - XEBP_100.43
Nickelodeon Cross-Save was a feature present in four Nicktoons games from 2005. The bonuses unlocked in each game are determined by the total number of other Nickelodeon Cross-Save files present.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Barnyard                    |SCES-54376, SCKA-20096, SLES-54376, SLUS-21277|Nickelodeon Cross-Save.|
|Tak - The Great JuJu Challenge|SCES-53418, SCES-53695, SLES-53418, SLES-53695, SLUS-21218|Nickelodeon Cross-Save.|
|Spongebob Squarepants - Lights, Camera, PANTS!|SCES-53494, SCES-53496, SLES-53494, SLES-53496, SLUS-21252|Nickelodeon Cross-Save.|
|Nicktoons Unite!            |SLUS-21284, SLES-53634|Nickelodeon Cross-Save.|

#### Group 44 - XEBP_100.44
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Naruto: Ultimate Ninja      |SCES-54163, SLPS-25293, SLES-54163, SLUS-21358, SLPS-73212||
|Naruto: Ultimate Ninja 2    |SLPS-25398, SLPS-73221, SLES-54878, SLUS-21575|Start the game with 340 ninja cards and 50,000 ryō if Ultimate Ninja save data is present.|
|Naruto: Ultimate Ninja 3    |SLES-55237, SLUS-21727, SLPS-73251, SLPS-25589|Start the game with 607 ninja cards and 50,000 ryō if Ultimate Ninja 2 save data is present.|
|Naruto Shippūden: Ultimate Ninja 4|SLPS-25768, SLUS-21862|Start the game with 100,000 ryō if Ultimate Ninja 3 save data is present.|
|Naruto Shippūden: Ultimate Ninja 5|SLES-55605, SLPS-25837|Receive letters from Aio if Ultimate Ninja 4 save data is present.|

#### Group 45 - XEBP_100.45
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Need For Speed Underground 2|SCES-52725, SLES-52725, SLUS-21065, SLUS-29118, SLPM-66960, SLPM-65766, SLPM-66051||
|Need For Speed Most Wanted  |SCES-53557, SCES-53558, SCES-53559, SLES-53557, SLES-53558, SLES-53559, SLPM-66232, SLUS-21267, SLPM-66562|Start the game with an extra $10,000 if NFSU2 save data is present.|
|Need For Speed Most Wanted - Black Edition|SCES-53857, SLAJ-25075, SLES-53857, SLUS-21351|Start the game with an extra $10,000 if NFSU2 save data is present.|
|Need For Speed Carbon       |SLPM-66869, SCES-54321, SCES-54322, SCES-54323, SCES-54324, SLAJ-25091, SLES-54321, SLES-54322, SLES-54323, SLES-54324, SLPM-66617, SLUS-21493, SCES-54402, SCES-54492, SCES-54493, SLES-54402, SLES-54492, SLES-54493, SLUS-21494|Start the game with an extra $10,000 if NFS Most Wanted (not Black Edition) save data is present.|
|Need For Speed ProStreet    |SLPM-66932, SLUS-21658, SLES-55002, SLPM-55151|Start the game with an extra $10,000 if NFS Carbon save data is present.|

#### Group 46 - XEBP_100.46
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Avatar - The Last Airbender  |SLUS-21395, SLES-54188||
|Avatar - The Burning Earth  |SLES-54840, SLUS-21588|Unlock a bonus mission if Avatar - The Last Airbender save data is present.|

#### Group 47 - XEBP_100.47
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Katamari Damacy              |PAPX-90234, SCAJ-20079, SCKA-20025, SLPS-25360, SLUS-21008, SLPS-73210, SLPS-73240||
|We Love Katamari             |SLPS-25467, SCAJ-20135, SCKA-20051, SLPS-73241, SLUS-21230|View Katamari Damacy constellations if a save file is present.|

#### Group 48 - XEBP_100.48
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Total Club Manager 2005      |SLES-52674  |Export teams to FIFA 2005|
|FIFA Football 2005           |SCES-52563, SLES-52563, SLES-52559, SCES-52559, SLES-52562, SCES-52562, SLES-52561, SCES-52561, SLES-52560, SCES-52560||

#### Group 49 - XEBP_100.49
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Onimusha 3: Demon Siege     |SLPM-65413, SCES-51914, SLES-51914, SLUS-20694|Unlock costumes if Onimusha Blade Warrior save data is present.|
|Onimusha Blade Warrior      |SCES-51913, SLES-51913, SLPM-65411, SLUS-20710|Unlock Gargant if Onimusha 3 save data is present.|

#### Group 50 - XEBP_100.50
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Guilty Gear XX - Accent Core Plus|SLPM-66965||
|Guilty Gear XX - Accent Core Plus - Append Edition|SLPM-66964|Game will not start without a save file from a Japanese copy of Guilty Gear XX - Accent Core Plus being present.|

#### Group 51 - XEBP_100.51
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Metal Gear Solid 3 - Subsistance            |SLES-82042, SLES-82044, SLES-82046, SLES-82048, SLES-82050, SLES-82052, SLES-82043, SLES-82045, SLES-82047, SLES-82049, SLES-82051, SLES-82053, SLKA-25353, SLKA-25354, SLUS-21243, SLPM-66223, SLPM-66224, SLPM-66220, SLPM-66221, SLPM-66222, SLUS-21359, SLUS-21360, SLPM-66117, SLPM-66118, SLPM-66119|
|Metal Gear and Metal Gear 2 Solid Snake|SLPM-55237, SLPM-66795, SLPM-66799, SLPM-74258|Unlock boss survival mode if a completed MGS3 - Substance save file is present.|

#### Group 52 - XEBP_100.52
This group may be incomplete and / or need to be split into multiple groups. English-language information about this series is sparse and often poorly translated.
| Game Title                  |Title IDs   |Cross-Game Features                                     | 
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Mahou Sensei Negima! 1-Jikanme Okochama Sensei wa Mahoutsukai!|SLPM-65870, SLPM-66258, SLPM-65871||
|Mahou Sensei Negima! 2-Jikanme Tatakau Otometachi! Mahora Daiundokai SP|SLPM-66062, SLPM-66063|Alternate costume if trust level is at 9999 and a Negima Part 1 save file is present.|
|Mahou Sensei Negima! Kagai Jugyou Otome no Dokidoki Beachside|SLPM-66329||
|Negima!? 3-Jikanme Koi to Mahou to Sekaiju Densetsu|SLPM-66592, SLPM-66593|Unlock swimsuits if Negima Doki Doki beachside save file is present.|
|Negima!? Dream Tactic Yumemiru Otome Princess|SLPM-66704, SLPM-66705|Unlockable items tied to the presence of another save file. Most likely from another game in this group, but unable to verify.|

#### Group 53 - XEBP_100.53
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Yakuza                      |SLUS-21348, SLKA-25342, SLPM-66168, SLPM-74253, SLPM-74234||
|Yakuza 2                    |SLES-55242, SLPM-66602, SLPM-66603, SLKA-25280, SLKA-25281, SLPM-74301, SLPM-74302|Unlock a number of extra items if Yakuza save data is present when starting a new game.|

#### Group 54 - XEBP_100.54
There is comparatively little information about the Sakura Taisen series available in English, so this group may be inaccurate or incomplete. 
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Sakura Taisen V Episode 0: Kouya no Samurai Musume|SCAJ-25045, SLAJ-25045, SLPM-65531, SLKA-25207, SLPM-66208|Unlock Erica's Kobu F if ST Mysterious Paris save data is present.|
|Sakura Taisen Monogatari: Mysterious Paris|SLAJ-25034, SLPM-65515||
|Sakura Wars: So Long, My Love|SLUS-21927, SLAJ-35001|Alternate dialog if ST V Episode 0 save data is present<br>Teikoku Kagekidan Hanagumi bromides available if ST - Atsuki Chishio Ni save data is present.|
|Sakura Taisen: Atsuki Chishio Ni|SLKA-35003, SLPM-67003, SLAJ-35003||

#### Group 55 - XEBP_100.55
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Shadow Hearts               |SLPS-73418, SCES-50677, SCES-50822, SLES-50677, SLES-50822, SLPS-25041, SLUS-20347||
|Shadow Hearts - Covenant    |SLES-82030, SLES-82031, SLUS-21041, SLUS-21044, SLPS-25317, SLPS-73214, SLPM-60214, SLPM-60226, SLPM-73214|Start the game with 3 bonus cards if Shadow Hearts save data is present.|

#### Group 56 - XEBP_100.56
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Midnight Club: Street Racing|SCES-50054, SLES-50054, SCES-50071, SLES-50071, SLPS-20068, SLUS-20063, SLPM-62189|Unlock the Baja Buggy if Smuggler's Run save data is present.|
|Smuggler's Run              |SCES-50055, SCES-50061, SLES-50055, SLES-50061, SLUS-20065||

#### Group 57 - XEBP_100.57
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|TOCA Race Driver 2          |SLUS-21039, SLPM-66498, SCES-52637, SLES-52637, SCES-52638, SLES-52638, SCES-52639, SLES-52639||
|TOCA Race Driver 3          |SCES-53087, SLES-53087, SLUS-21182, SLPM-66881, SLPM-55046, SLUS-29178, SCES-53088, SLES-53088, SCES-53089, SLES-53089|Unlock 4WD challenge if TOCA 2 save data is present.|

#### Group 58 - XEBP_100.58
The cross-game features in this group are region-locked.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Disgaea: Hour of Darkness   |SCES-52458, SLES-52458||
|Disgaea 2                   |SCES-54454, SLES-54454|Unlock Lady Samurai if Disgaea save data is present.|

#### Group 59 - XEBP_100.59
The cross-game features in this group are region-locked.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Disgaea: Hour of Darkness   |SLUS-20666||
|Disgaea 2                   |SLUS-21397|Unlock Lady Samurai if Disgaea save data is present.|

#### Group 60 - XEBP_100.60
The cross-game features in this group are region-locked.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Makai Senki Disaea          |SLPS-20251, SLPS-20250, SCAJ-10001, SLPS-73103||
|Makai Senki Disgaea 2       |SLPS-73103, SLPS-25608, SLPS-25607, SLPS-73254|Unlock Lady Samurai if Makai Senki Disaea save data is present.|

#### Group 61 - XEBP_100.61
Armored Core Memory Card Group 1
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Armored Core 2              |SCES-50079, SLES-50079, SLPS-25007, SLUS-20014||
|Armored Core 2 - Another Age|SCCS-40011, SCES-50905, SCPS-55024, SLES-50905, SLPS-25040, SLUS-20249, SLPS-73411|Continue an Armored Core 2 save (does not work in PAL versions).|
|Armored Core 3              |SCES-51399, SCPS-55014, SLES-51399, SLPS-25112, SLUS-20435, SCAJ-20011, SLPS-25169, SLPS-73420, SLPS-73417|Toggle First Person View - Load from a memory card with an Armored Core 2 and/or Armored Core 2: Another Age saved game on it. Pause the game during a mission, arena battle or VS battle, and simultaneously keep pressed (in this order) the L1, R2, down, Square and X. The point of view switches to first person. Pause and then Unpause to go back to default view. |
|Silent Line: Armored Core	 |SLUS-20644, SLPS-25169, SLKA-25041, SLES-52203|Continue an Armored Core 3 save|


#### Group 62 - XEBP_100.62
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Sonic Heroes                |SLUS-20718, SLES-51950, SLPM-65431, SLKA-25122||
|Sonic Mega Collection Plus  |SLUS-20917, SLES-52998, SLPM-65758, SLKA-25233|Have a save of Sonic Heroes on your memory card (Any save. You dont have to beat the game). After that, play SMC+ and go to the games section. This unlocks Comic Zone and The Ooze.|
|Sonic Gems Collection       |SLES-53350, SLPM-66074|Have a Sonic Heroes or SMC+ save file to unlock Vectorman.|

#### Group 63 - XEBP_100.63
The cross-game features in this group are region-locked.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Ace Combat 04 - Shattered Skies|SLUS-20152, SLPS-25052, SCES-50410||
|Ace Combat 5: The Unsung War|SLUS-20851, SLPS-25418, SCKA-20042, SCES-52424||
|Ace Combat Zero: The Belkan War|SLUS-21346, SLPS-25629, SCKA-20070, SCES-54041|-The **X-02** can be unlocked automatically if an **AC04** save file is on your memory card, without which it requires completing two campaigns with different ace styles on any difficulty (Earning any two regular ace style medals).<br>-The **Falken** can be unlocked easier with an **AC5** save file and additionally completing three campaigns with different ace styles (Having the AC5 save file removes the usual “supreme” ace style requirement.).<br>-Both AC04 and AC5 save files can be completely empty — no progress or completion are needed.|

#### Group 64 - XEBP_100.64
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|The Mark of Kri             |SCUS-97140, SCUS-97201||
|Rise of the Kasai           |SCUS-97416|Have a save file from the Mark of Kri to unlock various costumes from the start.|

#### Group 65 - XEBP_100.65
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Shinobi                     |SLUS-20459, SCES-51428, SLPM-65200, SLKA-25021||
|Nightshade                  |SLUS-20810, SLES-52238, SLPM-65447, SLKA-25135|Have a save file of a completed game from Shinobi. Then, successfully complete the game on the normal difficulty setting to unlock Hotsuma.|

#### Group 66 - XEBP_100.66
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Arc The Lad - End of Darkenss|SLUS-21165, SCAJ-20108, SCPS-15058 |Unlock Lillia if you have a completed Twilight of the Spirits save file.|
|Arc the Lad - Twilight of the Spirits|SCUS-97231, SCAJ-20019, SCAJ-20038, SCES-51910, SLES-51910, SCCS-40007, PAPX-90230, PCPX-96330||

#### Group 67 - XEBP_100.67
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Virtua Pro Football         |SCES-54153, SLES-54153, SLPM-66442|Import teams from Let's Make A Soccer Team!|
|Let's Make A Soccer Team!   |SCES-54151, SLES-54151|Import custom players from Virtua Pro Football.|

#### Group 68 - XEBP_100.68
The cross-game features in this group are region locked.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Dragon Sisters              |SLES-54460   ||
|Zombie Hunters 2            |SLES-54569   |Unlock Hana and Kiku if a Dragon Sisters save file is present.|

#### Group 69 - XEBP_100.69
The cross-game features in this group are region locked.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Simple 2000 Series Vol. 87: The Senko (also known as The Nadeshiko)|SLPS-20441||
|Simple 2000 Series Vol.101: The Oanechan Pon|SLPS-20466|Unlock Hana and Kiku if a Simple Series 87 save file is present.|

#### Group 70 - XEBP_100.70
The cross-game features in this group are region locked.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Zombie Zone                 |SCES-53398, SLES-53398||
|Zombie Hunters  (also known as Zombie Zone: Other Side)             |SCES-54461, SLES-54461|Unlock Saki, and Aya's outfits if a Zombie Zone save file is present.|

#### Group 71 - XEBP_100.71
The cross-game features in this group are region locked.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Simple 2000 Series Vol.61: The OaneChapara|SLPM-62525, SLKA-15045||
|Simple 2000 Series Vol.80: The O-Ane-Chan Puruu|SLPM-62638|Unlock Saki, and Aya's outfits if a Simple Seris 61 save file is present.|

#### Group 72 - XEBP_100.72
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Saru! Get You! 2|SCPS-15025, SCPS-19206, SCPS-19308, SCPS-55035||
|Saru! Get You! 2: Ukki Ukki Disc|PAPX-90330|Edit Saru! Get You! 2 save data to unlock the Saru Buster.|

#### Group 73 - XEBP_100.73
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|King of Colosseum: Shin Nihon x Zen Nihon x Pancrase Disc|SLPM-65176|Referred to as King Of Colosseum Red due to its red cover|
|King of Colosseum: Noah x Zero-One Disc|SLPM-65206|Referred to as King Of Colosseum Green due to its green cover.  Has new game modes and a different roster, but can use a convoluted process to import save from King Of Colosseum Red to unlock all of its content in the green release as well as additional Events (more tournament and league options). Save combining guide: https://www.thesmackdownhotel.com/games/king-of-colosseum-green 
.|

#### Group 74 - XEBP_100.74
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|The Suffering|SLUS-20636, SLES-52531, SLED-52488, SLES-52439, SLES-51693||
|The Suffering: Ties That Bind|SLUS-21189, SLES-53528, SLES-53526, SLES-53527, SLED-53627, SLES-53626|Completed save(s) from The Suffering (first game) can carry over to Ties That Bind, which will affect your starting morality and dialogue in the sequel. Game saves of the different endings of The Suffering allows you to decide with which morality to start with|

#### Group 75 - XEBP_100.75
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Champions of Norrath|SLUS-20565, SLES-52373, SLES-52325||
|Champions: Return to Arms|SLUS-20973, SLUS-20973, SLES-53039|Characters from the first game Champions of Norrath can be imported into the sequel Champions: Call to Arms with their levels and items, by pressing Triangle to scan memory card at the character creation screen.|

#### Group 76 - XEBP_000.01
Armored Core Memory Card Group 2  
Note: Previously a multi disc group for Armored Cored: Nexus. Group ID maintained for compatibility.
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Armored Core: Nexus|SLES-82036, SLPS-25338, SCAJ-20076, SLUS-20986, SLKA-25201, SLPS-73202, SLPS-25339, SLES-82037, SLUS-21079, SLKA-25202, SCAJ-20077, SLPS-73203|
|Armored Core: Nine Breaker|SLUS-21200, SCKA-20047, SLPS-25408, SLES-53819|Import an Armored Core: Nexus save using the "CONVERT" option. As per manual "Only those parts that were available in your Armored Core: Nexus GARAGE are carried over. Parts that were never earned, discovered or purchased from the SHOP in Armored Core: Nexus do not carry over"|
|Armored Core: Last Raven|SLUS-21338, SLPS-25730, SLPM-68520, SLPS-25462, SLES-53820|Import an Armored Core: Nexus **or** Armored Core: Nine Breaker save using the "CONVERT" option.As per manual "Only those parts that were available in your Armored Core: Nexus or Armored Core: Nine Breaker GARAGE are carried over. Parts that were never earned, discovered or purchased from the SHOP in Armored Core: Nexus or Armored Core: Nine Breaker do not carry over. Tuned parts are reverted to their default status. All converted parts are considered as "Used" and have a reduced sell price. Credits are not carried over."|

#### Group 77 - XEBP_100.76
| Game Title                  |Title IDs   |Cross-Game Features                                     |
|:--------------------------:|:-----------:|:-------------------------------------------------------:|
|Yoshitsune Eiyuuden                 |SLPS-25454||
|Yoshitsune Eiyuuden Shura             |SLPS-25553|Import items and character development from Yoshitsune Eiyuuden, note that some items have been renamed, if character development is less developed then default they will become default, and items that don't exist won't be transferred.|

## Multi-Disc Games
The following is a list of multi-disc games that do not appear in any of the above groups. All title IDs for all discs are listed in the Title IDs field, and together form a single memory card group.

| Game Title                                 |Title IDs    |Group ID    |
|:------------------------------------------:|:-----------:|:-----------:|
|Ayumi Hamasaki Dome Tour 2001 - A Visual Mix|SLPM-65086, SLPM-65087|XEBP_000.02|
|Basic Studio                                |SLPS-20084, SLPS-20085|XEBP_000.03|
|beatmania IIDX 16 EMPRESS + PREMIUM BEST|SLPM-55221, SLPM-55222|XEBP_000.04|
|Bravo Music - Chou-Meikyokuban Limited Edition|SCPS-11019, SCPS-11020|XEBP_000.05|
|Cy Girls / COOL GIRL (JAPAN)                   |SLES-82021, SLES-82020, SLUS-20697, SLUS-20854, SLES-82021, SLPM-65506, SLPM-65507, SLPM-65742, SLPM-65743, SLPM-65504, SLPM-65505|XEBP_000.06|
|Devil May Cry 2                             |SLES-82011, SLPM-65232, SCCS-40002, SLUS-20484, SCCS-40003, SLUS-20627, SLES-82012, SLPM-65233|XEBP_000.07|
|Dream Audition Super Hit                    |SLPS-20140, SLPS-20141|XEBP_000.08|
|The Fear                                    |SLPM-65040, SLPM-65041, SLPM-65042, SLPM-65043|XEBP_000.09|
|Grandia III                                 |SCAJ-20141, SLPM-65976, SLPM-85976, SLUS-21334, SLUS-21345|XEBP_000.10|
|Love Story/0 Story                          |SLPM-65002, SLPM-65003|XEBP_000.11|
|Ryu ga Gotoku 2                             |SLPM-66602, SLKA-25280, SLKA-25281, SLPM-74301|XEBP_000.12|
|Onimusha - Dawn of Dreams                   |SLES-82038, SLES-82039, SLUS-21180, SLUS-21362, SCKA-20086, SCKA-20087, SLPM-66275, SLPM-66276, SLPM-74251, SLPM-74232|XEBP_000.13|
|Shin Sangoku Musou 5 Special                |SLAJ-25104, SLAJ-25105, SLAJ-35007, SLAJ-35008, SLKA-35005, SLKA-35006, SLPM-55082, SLPM-55083, SLPM-74286, SLPM-74287|XEBP_000.14|
|Space Channel 5 - Special Edition           |SLUS-20806, SLUS-20807|XEBP_000.15|
|Star Ocean 3 - Till the End of Time         |SCPS-55019, SLES-82028, SLES-82029, SLUS-20488, SLUS-20891, SLPM-66478, SLPM-66479, SCAJ-20070, SLPM-65438, SLPM-65439, SLPM-65209|XEBP_000.16|
|Stepping Selection                          |SLPS-20018, SLPS-20019|XEBP_000.17|
|Ribbit King Plus                            |SLUS-20837, SLUS-20914|XEBP_000.18|
|D.C. II P.S. - Da Capo II - Plus Situation  |SLPM-66924, SLPM-66925, SLPM-66922, SLPM-66923, SLPM-55171, SLPM-55172|XEBP_000.20|
|Densha de go! 3                             |SLPM-62049, SLPM-62050|XEBP_000.21|
|Galaxy Angel II - Mugen Kairou no Kagi      |SLPM-66779, SLPM-66780|XEBP_000.22|
|Galaxy Angel II - Eigou Kaiki no Toki       |SLPM-55118, SLPM-55119|XEBP_000.23|
