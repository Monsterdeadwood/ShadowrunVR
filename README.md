# Shadowrun (2007) VR

> **[Download Shadowrun VR 0.1.29](https://github.com/Monsterdeadwood/ShadowrunVR/releases/download/v0.1.29/ShadowrunVR-0.1.29.zip)** · [Release notes](https://github.com/Monsterdeadwood/ShadowrunVR/releases/tag/v0.1.29)

An experimental PCVR mod for the Windows version of *Shadowrun* (2007). It brings stereoscopic OpenXR, head tracking and tracked controller input to the original game.

[Flat2VR Modding Discord](https://discord.gg/P4q9zt7ek) · [Report a playtest issue](https://github.com/Monsterdeadwood/ShadowrunVR/issues)

## Play VR launcher

[![Shadowrun RE with the OpenXR Play VR button](assets/launcher/shadowrun-re.jpg)](assets/launcher/shadowrun-re.jpg)

The prototype adds **Play VR** to the Shadowrun RE desktop launcher. It was developed against the 32-bit Windows game executable **1.1.1.0** with Shadowrun RE **1.5.1.1**. Testers need a compatible game installation and an active PC OpenXR runtime.

Connect the headset through Meta Horizon Link and extract the entire ZIP. Run `RUN.bat -Check` to check the installed game and 32-bit Meta OpenXR runtime. Start with `RUN.bat`. Keep the extracted folder so `RUN.bat -Rollback` can restore the DLL backup.

## What’s in the prototype

- Stereo rendering through the game’s Direct3D 9 renderer.
- Tracked hands and weapon aiming, with headset movement independent of the aiming hand.
- Controller navigation for the native buy menu and quick-select slots.

[![Left and right eye views in Shadowrun’s Temple Grounds](assets/gameplay/temple-grounds-stereo.jpg)](assets/gameplay/temple-grounds-stereo.jpg)

Temple Grounds stereo pair captured during an XR Sim test.

## Other VR mods

More PCVR projects by MonsterDeadWood.

| Game | What to look for |
| --- | --- |
| [Alone in the Dark (2008) VR](https://github.com/Monsterdeadwood/AloneInTheDark2008VR) | Tracked flashlight, item handling and stereo rendering. |
| [American McGee’s Alice OpenXR](https://github.com/Monsterdeadwood/American-McGees-Alice-OpenXR) | Wonderland in stereo and a stained-glass launcher for campaign presets. |
| [Assassin’s Creed 1 VR](https://discord.com/channels/747967102895390741/1561892823492595742) | Altaïr’s movement, first-person views and cinematic experiments. |
| [Battlefield 3 VRevamp](https://github.com/Monsterdeadwood/Battlefield-3-VRevamp) | Campaign VR, tracked weapon handling and day/night testing. |
| [Burnout Paradise Remastered VR](https://github.com/Monsterdeadwood/BUrnOutPvr) | Stereo driving, VR camera and controller input for steering and boost. |
| [CS:GO Legacy VR](https://github.com/Monsterdeadwood/CSGOVR) | Windows launcher, bot matches, LAN play and tracked weapon handling. |
| Counter-Strike: Source VR | Early research into stereo rendering and head tracking. Private project. |
| [Crysis 2 VR](https://github.com/Monsterdeadwood/C2VR) | Tracked weapon handling, telekinesis and time-of-day transitions. |
| Insurgency VR | Early PCVR research project. Private project. |
| [Metro 2033 (2010) VR](https://github.com/Monsterdeadwood/Metro2033VR) | The original PC release with VR weapon and physics experiments. |
| [Rainbow Six Siege VR](https://github.com/Monsterdeadwood/SiegeVR) | Shadow Legacy PCVR alpha with a Windows launcher, solo PvE and LAN testing. |
| [Splinter Cell: Double Agent VR](https://github.com/Monsterdeadwood/DoubleAgentVR) | Original Xbox campaign, OpenXR and a launcher that imports your disc image. |
| [Star Wars: The Force Unleashed II VR](https://github.com/Monsterdeadwood/TFU2VR) | Tracked lightsabers and Force-grab experiments. |
| [TimeShift VR](https://github.com/Monsterdeadwood/TimeShiftVR) | Slow, stop and reverse time from the VR controllers. |
| [Titanfall 1 VR](https://github.com/Monsterdeadwood/Titanfall1VR) | Pilot gameplay and Titan cockpits, using the R1Delta launcher. |
| [You Are Empty VRedux](https://github.com/Monsterdeadwood/YouAreEmptyAEVR) | A rework of the original game with an OpenXR playtest and atmospheric changes. |
