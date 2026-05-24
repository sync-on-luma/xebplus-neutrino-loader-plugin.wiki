# neutrino Launcher Compatibility List.

This page is to document the compatibility of commercially released PS2 games with this plugin, and by extension, the neutrino back-end that it uses. Compatibility is typically similar to that of OPL, but there are enough differences that it's worth maintaining a separate list just for neutrino.

Feel free to add to this list by editing this page. Please try to keep entries sorted alphabetically by title.
Multiple devices and title IDs can be listed in their respective columns for each title. If settings for a title differ between devices or title IDs, create a second entry in the table for the same title.

| Title                      |Title ID   |Works?|Device|Fast Reads|Synchronous Reads|Unhook Syscalls|Boot Logo|Fix Buffer Overrun|Notes|
| :-------------------------:|:---------:|:----:|:----:|:------------:|:-------------:|:-------------:|:-------:|:-------:|:-----------------------------:|
|Aggressive Inline           |SLUS_203.27|✅    |HDD    | ❌           |❌             |❌             | ❌       | ❔||
|Aggressive Inline           |SLUS_203.27|✅    |MX4SIO USB| ✅           |❌             |❌             | ❌       |❔ ||
|Ape Escape 2                |SLUS_206.85|✅    |UDPBD  | ✅         |❌             |❌             | ❌       |❔ ||
|Ape Escape 3                |SCUS_975.01|✅    |MX4SIO  | ✅         |❌             |❌             | ✅       | ❔||
|Arcana Hearts               |SLUS_217.20|✅    |UDPBD  | ✅         |❌             |❌             | ❌       |❔ ||
|ATV Offroad Fury            |SCUS_971.04|✅    |HDD     | ❌        |❌            |❌             | ❌       | ❌||
|ATV Offroad Fury 2          |SCUS_972.11|✅    |HDD UDPBD| ✅        |❌            |❌             | ❌       | ❔||
|ATV Offroad Fury 3          |SCUS_975.14|✅    |HDD    | ✅         |❌             |❌             | ❌       | ❔||
|Auto Modellista             |SLUS_206.42|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Avatar: The Last Airbender |SLUS_213.95|✅    |MX4SIO| ✅           |❌             |❌             | ❌       | ❌||
|Avatar: The Last Airbender |SLUS_213.95|✅    |USB| ❌           |✅             |❌             | ❌       | ❌||
|Avatar: The Last Airbender - The Burning Earth|SLUS_215.88|✅    |MX4SIO |❌            |✅             |❌             | ❌       | ❔||
|Biohazard - Outbreak        |SLPM_654.28|✅    |MX4SIO  | ✅         |❌             |❌             | ✅       | ❔||
|Biohazard - Outbreak - File 2        |SLPM_656.92|✅  |MX4SIO  | ✅         |❌             |❌             | ✅    |  ❔ | |
|Black                       |SLES_538.86|✅    |USB UDPBD  | ✅         |❌             |❌             | ❌       | ❌||
|Bloody Roar 3               |SLUS_202.12 SLPM-620.55|✅    |HDD UDPBD| ✅         |❌             |❌             | ❌       | ❔||
|Bomberman Land 3            |SLPM_626.43|✅   |USB | ✅         |❌             |❌             | ❌       | ❌||
|Breath of Fire Dragon Quarter|SLUS_204.99|✅   |MX4SIO | ✅         |❔             |❔             | ❔       | ❔||
|Call of Duty: Finest Hour    |SLUS_207.25|✅    |UDPBD  | ❌         |❌             |❌             | ❌       | ❌|Emulate DVD-DL if game gets stuck loading.|
|Capcom vs SNK 2             |SLUS_202.46|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Castlevania Lament of Innocence |SLUS_207.33|✅|MX4SIO | ❔         |❔             |❔             | ❔       | ❔||
|Crazy Taxi                  |SLUS_202.02|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Cy Girls                    |SLES_820.18 SLES_820.19|❌    |UDPBD  |❌          |❌             |❌             | ❌       | ❌|Game boots but it won't reach the title screen (NTSC SCPH-90010)|
|Dave Mirra Freestyle BMX 2|SLES_502.17|✅   |UDPBD| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.7|
|Devil May Cry               |SLUS_202.16 SLES_503.58|✅    |UDPBD  |❌          |❌             |❌             | ✅| ❌      | |
|Devil May Cry 2             |SLUS_204.84 SLUS_206.27 SLES_820.11 SLES_820.12|✅    |UDPBD  | ✅        |❌             |❌             | ✅  |  ❌   | |
|Devil May Cry 3 (SPECIAL EDITION)|SLUS_213.61 SLES_541.86|✅    |UDPBD  | ✅         |❌             |❌             | ✅    |❌   | |
|Dragon Ball Z Infinite World      |SLUS_218.42|✅    |MX4SIO  | ✅         |❌             |❌             | ✅       |❔| |
|Dragon Ball Z Budokai Tenkaichi 3 |SLUS_216.78|✅    |MX4SIO  | ✅         |❌             |❌             | ✅       | ❔||
|Dragon Ball Z Budokai Tenkaichi 3 |SLES_549.43|✅    |UDPBD USB| ✅          |❌             |❌             | ✅       |❔| |
|Dragon Ball Z Budokai Tenkaichi 3 |SLES_549.43|✅    |HDL| ❌          |❌             |❌             | ❌       |❌| |
|Downhill Domination         |SCUS_971.77|✅    |UDPBD USB| ❌         |❌             |❌             | ✅       |❌ |Disable Fast reads to prevent crashes.|
|Echo the Dolphin            |SLUS_203.94|✅  |USB|❌          |❌             |❌          | ❌     |❌||
|Family Guy Video Game!      |SLUS_215.60|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|The Fast and the Furious    |SLUS_214.49|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|FIFA Street|SLES_530.64|✅   |UDPBD| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.7|
|Garfield                    |SLES_528.43|✅    |MX4SIO| ❌        |❌             |❌             | ❌       |❔| |
|The Getaway                 |SCUS_971.33|✅    |HDD    | ✅         |❌             |❌             | ❌       | ❔||
|GigaWing Generations        |SLES_535.48|✅    |HDD| ❌         |❌             |❌             | ❌ |❌      | |
|God of War                  |SCUS_973.99 SCES_531.33|✅    |UDPBD USB| ✅        |❌             |❌             | ❌| ❔      | |
|Grand Theft Auto III        |SLUS_200.62 SLES_507.93 SLES_503.30|✅    |HDD UDPBD MMCE|  ✅         |❌             |❌             | ❌| ❔      | |
|Grand Theft Auto: San Andreas|SLUS_209.46|✅    |UDPBD USB| ✅         |  ❌           |❌             | ❌       |❌ ||
|Gran Turismo 3: A-Spec      |PBPX_955.03|✅    |UDPBD  | ✅         |❌             |❌             | ❌       |❔|Emulate DVD-DL must be enabled.|
|Gran Turismo 3: A-Spec      |SCES-50294|✅    |UDPBD  | ✅         |❌             |❌             | ❌       |❔||
|Gran Turismo 4              |SCUS_973.28|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❌||
|Gran Turismo Concept: 2002 Tokyo-Geneva|SCES_508.58|✅    |UDPBD  | ✅         |❌             |❌             |✅|❔|Tested on PAL PS2.|
|Guilty Gear XX Accent Core  |SLUS_216.52|✅    |HDD UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Half-Life                   |SLUS_200.66|✅    |HDD    | ❌          |❌             |❌             | ❌       | ❔||
|Half-Life                   |SLUS_200.66|✅    |UDPBD USB| ✅         |❌             |❌             | ✅       |❌ ||
|Harvey Birdman: Attorney at Law|SLUS_216.80|✅    |HDD  | ✅         |❌             |❌             | ❌       | ❔||
|Headhunter                  |SLUS_204.16|✅    |MX4SIO | ❌         |❌             |❌             | ❌       | ❔|Little FMVs stuttering|
|Hitman: Blood Money         |SLUS_211.08|✅    |MX4SIO MMCE USB| ❌         |❌             |❌             | ❌       | ❌||
|Hot Shots Tennis|SCUS_976.10|❌    |MX4SIO  | ❌         |✅             |❌             | ✅      |❔ |If enabled, boot logo will show, but game will fail to load.|
|Hyper Street Fighter II: The Anniversary Edition|SLES_524.44|✅    |UDPBD  | ❌         |❌             |❌             | ❌       | ❌||
|Ico                         |SCUS_971.13 SCES_507.60|✅    |MX4SIO UDPBD USB|❌            |   ❌          |❌            |  ✅      |❌||
|Initial D - Special Stage (EN Tr) |SLPM_652.68|✅  |USB|❌          |❌             |❌          | ❌     |❌||
|Jak & Daxter                |SCUS_971.24|✅    |HDD MX4SIO UDPBD USB|✅         |   ❌          |✅             |  ✅      |❌| |
|Jak II                      |SCUS_972.65|✅    |UDPBD USB| ✅         |❌             |✅             | ✅       |❌||
|Jak 3                       |SCUS_973.30|✅    |UDPBD USB| ✅         |❌             |✅             | ✅       |❌||
|Jak-X: Combat Racing        |SCUS_974.29|✅    |HDD    |✅            |   ❌          |❌            |  ❌      |❔||
|Jet X2O                     |SCUS_971.73|✅    |HDD MX4SIO| ✅           |❌             |❌             | ❌       |❌| |
|Kidou Senshi Gundam Ver 1.5       |SLPS_250.61|✅    |MX4SIO  | ✅         |❌             |❌             | ✅    |❔   | |
|King Arthur                 |SLUS_210.46|✅    |USB    | ✅           |❌             |❌             | ❌       |❔ ||
|King of Fighters 2000       |SLUS_208.34|✅    |MX4SIO  | ✅         |❌             |❌             | ✅       |❔ ||
|King of Fighters: Maximum Impact|SLES_528.98|✅    |MMCE USB | ❌          |❌             |❌             | ❌        |❌  ||
|Kingdom Hearts              |SLUS_203.70|✅    |UDPBD  | ✅         |❌             |❌             | ❌       |❔ ||
|Kingdom Hearts Final Mix    |SLPS_251.98|✅    |UDPBD  | ✅         |❌             |❌             | ✅       |❔ ||
|Kingdom Hearts II Final Mix |SLPM_666.75|✅    |UDPBD  | ✅         |❌             |❌             | ✅       | ❔||
|Kingdom Hearts: Re:Chain of Memories|SLUS_217.99|✅    |UDPBD  | ✅         |❌             |✅             | ✅   |❔    ||
|Killzone                    |SCUS_974.02 SCES_520.04|✅    |MX4SIO UDPBD USB| ✅           |❌             |❌             | ❌       | ❌||
|Klonoa 2                    |SLUS_201.51 SCES_503.54|✅    |HDD UDPBD USB| ❌           |❌             |❌             | ❌       |❌|Fast reads cause audio issues.|
|LEGO Star Wars              |SLUS_210.83|✅    |MX4SIO | ✅           |❌             |❌             | ❌       | ❔||
|LEGO Star Wars              |SLUS_210.83|✅    |MMCE   | ✅           | ✅             |❌             | ❌       | ❌ ||
|Marvel vs Capcom 2          |SLUS_204.86|✅    |HDD UDPBD| ✅         |❌             |❌             | ❌       | ❌||
|MegaMan Anniversary Collection|SLUS_208.33|✅  |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|MegaMan X Collection        |SLUS_213.70|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Melty Blood: Act Cadenza    |SLPM_664.38|✅   |UDPBD | ✅ |❌|❌|❌|❔||
|Metal Gear Solid 2: Substance|SLUS_205.54 SLES_820.09|✅    |UDPBD  | ✅         |❌             |❌             | ✅       | ❌|NTSC ONLY: Emulate DVD-DL must be enabled.|
|Metal Gear Solid 3: Subsistence|SLUS_213.59 SLUS_212.43 SLES_820.48 SLES_820.49|✅    |UDPBD  |✅          |❌             |❌             | ✅| ❌      | |
|Mortal Kombat Armageddon|SLES_541.56|✅   |UDPBD| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.7|
|Mortal Kombat Deadly Alliance|SLES_507.17|✅   |UDPBD| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.7|
|Mortal Kombat Deception|SLES_527.05|✅   |UDPBD| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.7|
|Namco Museum                |SLUS_202.73|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Namco Museum 50th Anniversary|SLUS_202.73GH|✅ |UDPBD  | ✅         |❌             |❌             | ❌       | ❌||
|NASCAR Thunder 2004          |SLUS_208.24|✅    |MX4SIO  | ✅         |❌             |❌             |✅        |❔ ||
|NBA Street Vol. 2|SLUS_206.51|✅   |UDPBD MMCE| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.6.6|
|Need for Speed: Underground 2|SLUS_210.65|✅    |MX4SIO | ✅           |❌             |❌             | ❌       | ❌||
|Need for Speed: Most Wanted: Black Edition|SLUS_213.51|✅ |UDPBD USB| ✅         |❌             |❌             | ✅       |❔ ||
|Need for Speed: Carbon      |SLUS_214.93|✅    |MX4SIO | ✅           |❌             |❌             | ❌       | ❔||
|Need for Speed: ProStreet   |SLUS_216.58|✅    |MX4SIO | ✅           |❌             |❌             | ❌       | ❔||
|NiGHTS into Dreams          |SLPM_669.26|✅    |USB|❌          |❌             |❌          | ❌     |❌||
|The Operative: No One Lives Forever|SLUS_200.28|✅    |MX4SIO MMCE USB| ❌         |❌             |❌             | ❌       | ❌||
|Outrun 2006                 |SLUS_212.74|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Pac-Man World 2             |SLUS_202.24|✅    |MX4SIO | ✅           |❌             |❌             | ❌       | ❔||
|Pirates of the Caribbean: At World's End|SLUS_215.45|✅    |USB|❌         |❌             |❌             | ❌       |❌| |
|The Plan                    |SLUS-21466 |✅    |HDD    | ✅         |❌             |❌             | ❌       | ❔||
|Pipo Sarou 2001          |SCPS_110.34|✅    |MX4SIO  | ✅         |❌             |❌             |✅        | ❔||
|Primal                      |SCUS_971.42|✅    |UDPBD USB| ✅         |❌             |❌             | ✅       |❌| |
|Pro Evolution Soccer 2014   |SLES_556.76|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Pro Evolution Soccer Managment|SLES_538.99|✅  |HDD    | ✅         |❌             |❌             | ❌       | ❔||
|Ratchet & Clank             |SCUS_971.99|✅    |HDD UDPBD USB|  ❌          |   ❌          |✅             |  ✅    | ❌ | |
|Ratchet & Clank - Going Commando|SCUS_972.68|✅    |UDPBD USB| ✅         |❌             |❌             | ✅      | ❌| |
|Ratchet & Clank – Up Your Arsenal|SCUS_973.53|✅    |UDPBD USB| ✅         |❌             |❌             | ✅      | ❌| |
|Ratchet & Clank 3|SCES_524.56|❌    |UDPBD| ❌         |❌             |❌             | ❌      | ❌| |
|Ratchet: Deadlocked         |SCUS_974.65|✅    |HDD UDPBD USB| ✅         |❌             |❌             | ✅        | ❌| |
|Resident Evil 4             |SLUS_211.34|✅    |UDPBD  | ✅         |❌             |✅             | ✅       | ❌| |
|Road Trip                   |SLUS_203.98|✅    |UDPBD  |❔         |❌             |✅             |❌       |❔|Avoid crashes with Unhook Syscalls (especially with widescreen cheat active).|
|Rule of Rose                |SLUS_214.48|✅    |MX4SIO| ❌         |❌             |❌             | ❌       |❔| |
|Rygar: The Legendary Adventure|SLUS_204.71|✅    |HDD   | ❌         |❌             |❌             | ❌       |❌| |
|Saru! Get You! Million Monkeys         |SCPS_151.15|✅    |MX4SIO| ✅         |❌             |❌             | ✅     |❔  
|Sega Ages 2500 Series Vol 04: Space Harrier   |SLPM_623.84|✅    |USB|❌          |❌             |❌          | ❌     |❌||
|Sega Ages 2500 Series Vol 08: Virtua Racing   |SLPM_624.43|✅    |MX4SIO  |❌         |❌             |❌             |✅  | ❔     |Only works if accurate reads is turned on.|
|Sega Ages 2500 Series Vol 13: Outrun          |SLPM_624.47|✅    |MX4SIO USB | ✅         |❌             |❌             |✅        |❔| |
|Sega Ages 2500 Series Vol 16: Virtua Fighter 2|SLPM_625.47|✅    |MX4SIO  | ✅         |❌             |❌             |✅| ❔       | |
|Sega Ages 2500 Series Vol 20: Space Harrier 2 |SLPM_626.91|✅    |USB|❌          |❌             |❌          | ❌     |❌||
|Sega Ages 2500 Series Vol 27: Panzer Dragoon  |SLPM_627.18|✅    |USB|❌          |❌             |❌          | ❌     |❌||
|Sega Ages 2500 Series Vol 31: Cyber Troopers Virtual On |SLPM_627.67|✅    |MX4SIO  | ✅         |❌             |❌             |✅        |❔ ||
|Sega Classics Collection    |SLUS_210.09|✅    |MX4SIO  |✅         |❌             |❌             |✅        | ❔||
|Sega Rally 2006             |SLPM_662.12|✅    |USB|❌          |❌             |❌          | ❌     |❌||
|Shadow of the Colossus      |SCUS_974.72 SCES_533.26|✅    |UDPBD USB| ✅         |❌             |❌             | ❌ |❌      | |
|Shadow Man 2 - The Second Coming|SLUS_204.13|✅    |HDD| ❌         |❌             |❌             | ❌ |❌      | |
|Shin Megami Tensei: Persona 3 FES|SLES_553.54|✅    |UDPBD|✅    |✅    |❔|✅|❔|
|Shox                        |SLUS_205.33 |✅    |HDD UDPBD  | ✅         |❌             |❌             | ❌       |❔ ||
|Slipheed: The Lost Planet   |SLUS_200.85|✅    |HDD| ❌         |❌             |❌             | ❌ |❌      | |
|Singstar 90's               |SCUS_976.26 |✅    |HDD    | ✅         |❌             |❌             | ❌       |❔ ||
|Singstar Boy Bands vs Girl Bands|SCES_551.78|✅    |HDD    | ✅         |❌             |❌             | ❌       |❔| |
|Sly Cooper / Sly Raccoon    |SCUS_971.98 SCES_509.17|✅    |UDPBD  | ✅         |❌             |❌             | ❌ |❌      | |
|Sly 2 - Band of Thieves     |SCES_525.29|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❌||
|Sly 3 - Honor Among Thieves |SCES_534.09|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❌||
|SOCOM: U.S. Navy SEALs      |SCUS_972.30 SCES_509.28|✅    |UDPBD USB| ✅         |❌             |❌             | ✅  |❌     | |
|SOCOM II: U.S. Navy SEALs   |SCUS_972.75 SCES_519.04|✅    |UDPBD USB| ✅         |❌             |❌             | ✅   | ❌   | |
|SOCOM 3: U.S. Navy SEALs    |SCUS_974.74 SCES_533.00|✅    |UDPBD USB| ✅         |❌             |❌             | ✅    |  ❌ | |
|SOCOM: U.S. Navy SEALs: Combined Assault|SCUS_975.45 SCES_544.77|✅    |UDPBD USB| ✅         |❌             |❌             | ✅ |❌      | |
|Sonic Gems Collection       |SLES_533.50|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Sonic Mega Collection Plus  |SLUS_209.17|✅    |UDPBD  | ✅         |❌             |❌             | ✅       | ❌||
|Sonic Heroes                |SLUS_207.18|✅    |UDPBD  | ✅         |❌             |❌             | ✅       | ❌||
|Sonic Unleashed             |SLUS_218.46|✅    |UDPBD USB| ✅         |✅             |❌             | ✅       | ❔|UDPBD: Needed synchronous reads to avoid freeze on an Apotos werehog stage.|
|Street Fighter Anniversary Collection|SLUS_209.49|✅    |UDPBD  | ✅        |❌             |❌             | ❌    |❔   | |
|Street Fighter Alpha Anthology|SLUS_213.17|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Tekken 5                    |SLUS_210.59|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Test Drive                  |SCUS_202.13|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Tiger Woods PGA Tour 2004   |SLUS_207.57|✅    |MX4SIO | ✅         |❌             |❌             | ❌       | ❔||
|Tim Burton's The Nightmare Before Christmas - Oogie's Revenge|SLUS_208.60|✅|MX4SIO | ❔|❔ |❔      | ❔       | ❔||
|Thunder Force VI            |SLPM_550.96|✅  |USB|❌          |❌             |❌          | ❌     |❌||
|TNA Impact!|SLES_551.50|✅   |UDPBD| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.6.6|
|Tokyo Xtreme Racer Zero     |SLUS_201.89|✅    |UDPBD  | ❌         |✅             |✅             | ❌       | ❔||
|Tony Hawk's Pro Skater 3|SLES_504.35|✅   |UDPBD MMCE| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.6.6|
|Tony Hawk's Pro Skater 4|SLES_511.30|✅   |UDPBD MMCE| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.6.6|
|Tony Hawk's Underground|SLES_518.48|✅   |UDPBD| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.7|
|Tourist Trophy              |SCUS_975.02|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|Twisted Metal Black         |SCUS_971.01|✅    |HDD    | ❌           |❌             |❌             | ❌       |❔ ||
|Ultimate Spider-Man         |SLUS_212.85|✅    |UDPBD  | ✅         |❌             |❌             | ❌       | ❔||
|War of the Monsters         |SCUS_971.97|✅    |HDD    | ✅        |❌             |❌             | ❌       | ❔||
|Whiplash                    |SLUS_206.84|✅    |HDD MX4SIO| ✅        |❌             |❌             | ❌       |❔| |
|Wallace & Gromit: Curse of the Ware-Rabbit|SLES_536.21|✅ |UDPBD|✅ |❌             |❌             | ❌       | ❌||
|WRC: World Rally Championship|SCES_501.39|✅   |UDPBD  | ✅           |❌             |❌             | ❌       | ❔||
|WRC II Extreme              |SCES_509.34|✅   |UDPBD  | ✅           |✅             |❌             | ❌       | ❌ ||
|WWE SmackDown! Here Comes the Pain|SLES_520.36|✅   |UDPBD MMCE| ❌           |❌             |❌             | ❌       | ❌|Tested using default settings on 2.6.6|
|Xenosaga Episode I          |SLUS_204.69|✅    |MX4SIO| ❌        |❌             |❌             | ❌       |❔| |
|Xenosaga Episode IIII       |SLUS_213.89 SLUS_214.17|✅    |MMCE USB   | ❌        |❌             |❌             | ❌       |❌ | |
|XIII                        |SLES_512.44|✅    |UDPBD USB| ✅         |❌             |❌             | ❌       | ❔||
|Yakuza                      |SLUS_213.48 SLES_541.71|✅    |UDPBD  | ✅         |❌             |❌             | ❌ |❌      | |
|Yakuza 2                    |SLUS_217.69 SLES_552.42|✅    |UDPBD  | ✅         |❌             |❌             | ❌  |❌     |Emulate DVD-DL must be enabled.|