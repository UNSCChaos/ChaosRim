# ChaosRim: Reality Reforged

![ChaosRim](ChaosRim.webp)

ChaosRim is a complete Skyrim setup you install with [Wabbajack](https://www.wabbajack.org): action combat, new lands, quests and followers, on a fair Adept difficulty. It has its own starts, its own soundtrack and full distant LOD.

**ChaosRim is labeled NSFW.** It has mature themes and nudity from its body mods. It has no sex mods.

**Help, news and bug reports:** [ChaosRim Discord](https://discord.gg/Uhv9BgSFqa)

## What you need

- Skyrim Special Edition on Steam, version 1.7.104, in English
- All the Anniversary Edition content, downloaded in the game
- About 225 GB of free space, on an SSD if you can: 65 GB for downloads, the rest for the game
- 32 GB of memory is what ChaosRim was built and tested with
- A [Nexus Mods](https://www.nexusmods.com) account. With Premium, more than 500 downloads run by themselves. Without it, you click through each one.

## Before you install

1. Install Skyrim through Steam, outside Program Files.
2. Start it once from Steam. Let it detect your graphics settings.
3. At the main menu, download all the Creation Club content it offers, then quit.
4. Get Wabbajack from [wabbajack.org](https://www.wabbajack.org) and put it in its own folder, such as `C:\Wabbajack`.
5. In Wabbajack, open **Settings** and log in to Nexus.

## Install

1. Restart your PC and close your browser. The install uses a lot of memory.
2. In Wabbajack, go to **Browse lists**, turn on both unofficial and NSFW lists, and pick **ChaosRim**.
3. For the installation location, pick a new, empty folder such as `C:\ChaosRim`. Don't use Program Files, OneDrive, the Desktop or your Skyrim folder.
4. For the downloads location, pick another folder, such as `C:\ChaosRim Downloads`.
5. Click **Install** and let it finish. If it stops, start it again with the same folders. It keeps what it already downloaded.

## Update

Install the new version into the same two folders as before. Wabbajack keeps your saves and downloads, and only fetches mods that changed. It removes mods you added yourself and resets files you changed, so note your own settings first. Check the release notes to see whether the new version needs a new game.

## Play

1. Open `ModOrganizer.exe` in your ChaosRim folder. Always start the game from here, never from Steam. The first time, a message says it can't find the Development profile and is switching to ChaosRim. That's normal, so click OK.
2. Pick the SKSE entry at the top right and click **Run**.
3. If the picture doesn't fit your screen, set your resolution in Mod Organizer under **Tools**, **INI Editor**, `SkyrimPrefs.ini` (`iSize W` and `iSize H`).
4. Start a **new** game. Older saves won't work.
5. After you arrive, wait a minute or two while the mods set themselves up.

Two starts were made for ChaosRim. **High Roller** begins at a table with a hooded stranger and a d20. **Roll of Chaos** drops you somewhere random with a random kit, a blessing and a curse.

## Keys

| Key | What it does |
| --- | --- |
| F1 | Mod settings (SKSE menu) |
| F7 | Photo mode |
| F8 | Custom skills |
| F9 | Helmet on or off |
| F10 | Body presets |
| X | Dodge. Double-tapping W, A, S or D also dodges that way. |
| G (hold) | Pick up everything nearby |
| C | Inspect the selected item up close, in your inventory |
| End | Graphics settings (Community Shaders) |

## Good to know

- **Save by hand.** Autosaves are off when you travel, wait or rest. Press F5 to quicksave as soon as your character is made, so you have a save to return to if you die.
- **Don't use the Sets of Skills page** in the mod settings. Use F8 instead. The page can break your skills.
- **Don't update, add or remove mods.** The list was tested as it is, and changes can break your save.
- **Mod settings are already tuned.** You can change them, but you don't have to.
- **Ready-made faces are in RaceMenu's presets**, sorted by sex and race. Many sit in a folder named after the character, so open the folder and load the file inside.
- **Pick your race and sex first, then load a face preset.** Presets add extra face shapes that stay when you change the sex afterwards. If a face looks broken, try loading another preset made for that sex.
- **Body paints or tattoos missing from the character menu?** Finish the menu and save. Then open the console (the ~ key), type `showracemenu` and press Enter. They should be listed the second time.

## Known issues

- Switching away with Alt+Tab at the main menu or for a long time can freeze the game. End it in Task Manager and start again.
- Sometimes the game goes to the main menu after you die, instead of loading your last save. Your saves are fine. Just load the newest one.
- On some PCs the health, magicka and stamina bars run off the screen. Open the Mod Configuration menu, go to TrueHUD and then Player Widget, and set Health X to 0.39, Magicka X to 0.03, Stamina X to 0.78 and each Y to 0.94. Adjust from there until they fit.
- Health bars can disappear in rare cases. There is no known fix yet, so please report what happened just before.
- Helmets clip through the head for a moment while you take them off.
- Weapons can poke through capes.
- Bird reflections on water can repeat in a line.
- Some stairs in Dwemer ruins stop you at the top. Jump to get past.

## Report a problem

Post in the [ChaosRim Discord](https://discord.gg/Uhv9BgSFqa). Say what you were doing, where you were and whether it happens again after a reload. If the game crashed, include the newest crash log.

## Credits

ChaosRim exists because of the authors of every mod in it. Wabbajack downloads their work from their own pages, so please endorse the mods you enjoy.

- Original music by Chaos, made with Suno AI
- Some RaceMenu faces were adjusted to fit this list. Those included directly, with thanks to their authors:
  - [Mega's HPH Racemenu Presets](https://www.nexusmods.com/skyrimspecialedition/mods/183282)
  - [AW Female Presets for Lost Races of Nirn](https://www.nexusmods.com/skyrimspecialedition/mods/150462)
  - [AW Maormer Female Presets, Part 2](https://www.nexusmods.com/skyrimspecialedition/mods/154309)
  - [AW Maormer and Snow Elf Male Presets](https://www.nexusmods.com/skyrimspecialedition/mods/154942)
  - [High Poly Female Presets vol. 1](https://www.nexusmods.com/skyrimspecialedition/mods/41552)
