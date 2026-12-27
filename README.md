<p align="center"><img src="pictures/icon.png" width="96" alt=""></p>
<h1 align="center">Marrow Launcher</h1>
<p align="center">A free, unofficial Windows launcher for the Steam versions of BONELAB, Gorilla Tag and Beat Saber.<br>Install mods, start your games and save clips in one app.</p>

<p align="center"><img src="pictures/home.png" width="860" alt="The Home screen, with Play, Open files and Delete"></p>

> **Test version.** You can [download it](../../releases), but expect rough edges. Mods on another disk haven't been tried in the real game yet, so start with one small map.

## What it does

- **Mods without copying files.** Browse Thunderstore and mod.io, and install a mod with everything it needs, including MelonLoader.
- **You pick the disk.** Put each map, avatar or item on the disk you want, and move it later.
- **Profiles.** Keep several sets of mods and switch between them. Vanilla runs the game without the mods you installed here.
- **Clips and photos.** Save the last 30 seconds with a key or a VR controller button, then watch and trim them.
- **Gorilla Tag has its own page.** Install BepInEx and a short list of mods with one click, and turn them all off with one switch. The code of every file on [the list](gorilla-tag.json) was looked through first, but nobody can promise that a mod is safe. Mods can get you banned, so use them in modded or private lobbies. For help with mods, there is the [Gorilla Tag Modding Group](https://discord.gg/monkemod) on Discord, which isn't connected to this launcher.
- **Beat Saber has one too.** One button sets up the mod loader and custom songs. Then pick from the mods that [BeatMods](https://beatmods.com) approved for your version of the game, and search, hear and download songs from [BeatSaver](https://beatsaver.com). It comes with 42 custom sabers made for this launcher, and you can add your own `.saber2` files too. Sabers need Beat Saber 1.44.2 or newer. After a game update, the page shows which mods are ready again.
- **Delete what you don't want.** For BONELAB: choose mods, saves or the game. Saves are backed up first, and you can restore them.
- **Your look.** Three themes, your own pictures and a liquid glass option.

| Browse mods | Pick a disk |
| --- | --- |
| ![Browsing Thunderstore](pictures/browse.png) | ![Picking the disk for a map](pictures/disk.png) |

The mods in the second picture are made-up examples.

![Some of the 42 sabers for Beat Saber](pictures/sabers.png)

## What you need

- Windows 10 or 11, and BONELAB, Gorilla Tag or Beat Saber on Steam
- For BONELAB's code mods: Microsoft's .NET 6 Runtime (x64). The launcher tells you if it's missing.
- For mod.io: a free account and an access token with read access, made on <https://mod.io/me/access>
- For clips: a graphics card that can record video, which nearly all can. The game's sound needs Windows 10 version 2004 or newer.

This is an early version. The VR controller buttons haven't been tested with a headset yet, and most mods on the Gorilla Tag list haven't been tried one by one in the game. Beat Saber's mods, songs and sabers load in the real game, but so far that was only tried on one PC, with version 1.47.0.

## Install

1. Download `MarrowLauncher-…-setup.exe` from [the newest release](../../releases).
2. Windows may say **Windows protected your PC**, because this project has no paid certificate. First check that you have the real file: open PowerShell in your downloads folder, run this, and compare the result with the SHA-256 on the release page.

   ```powershell
   Get-FileHash .\MarrowLauncher-*-setup.exe
   ```

3. If they match, choose **More info**, then **Run anyway**. If they don't, delete the file.

It installs for your user only and needs no administrator. This version can't update itself, so look here for newer ones.

To uninstall, use Apps in Windows' settings. Your mods, clips and photos stay.

## Privacy

- It has no ads and sends no usage data. It goes online for mods, songs and pictures.
- Your mod.io token is kept in Windows Credential Manager, and the launcher only reads from your account.
- Clips record only the window and sound of BONELAB, Gorilla Tag or Beat Saber, and only while it runs. The microphone is off until you turn it on.

## Something not working?

[Open an issue](../../issues/new/choose). In the launcher, **Settings** has **Save report**, which makes a text file you can attach. Read it before you share it: it holds versions, your mod list and recent errors, not your token or user name.

Never post your mod.io token.

---

Not affiliated with or endorsed by Stress Level Zero, Another Axiom, Beat Games, BeatMods, BeatSaver, mod.io or Thunderstore. BONELAB, its logo and its pictures belong to Stress Level Zero, Gorilla Tag to Another Axiom, and Beat Saber to Beat Games. Mods and songs belong to the people who made them.
