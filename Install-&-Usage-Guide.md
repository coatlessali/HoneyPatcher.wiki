**Do not use prerelease versions of HoneyPatcher unless you are willing to test for and encounter bugs. You have been warned.**

# Installation

## Install on Windows:
This requires .NET framework.
1. Download `HoneyPatcher-*-Windows.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-*-Windows.zip` .
3. Enter the `HoneyPatcher-*-Windows` folder, and open `HoneyPatcher.exe`.

## Install on macOS:
Support for macOS is discontinued at this time. You can clone the repo's source code and try running it with Godot mono if you wish, or donate to help me get a Mac for development/testing.

## Install on Linux/Steam Deck (Desktop Mode):
1. Download `HoneyPatcher-*-Linux.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-*-Linux.zip`.
3. Enter the `HoneyPatcher-*-Linux` folder, and open `HoneyPatcher.x86_64`.

Note that your USRDIR may be in one of the following places, and HoneyPatcher will attempt to autodetect the best one starting with Version 8:
```
/home/deck/.config/rpcs3/dev_hdd0/game/<SERIAL>/USRDIR
/home/deck/.var/app/net.rpcs3.RPCS3/config/rpcs3/dev_hdd0/game/<SERIAL>/USRDIR
/home/deck/Emulation/storage/rpcs3/dev_hdd0/game/<SERIAL>/USRDIR
/run/media/mmcblk0p1/Emulation/storage/rpcs3/dev_hdd0/game/<SERIAL>/USRDIR
```
You can find your game's serial number in RPCS3.

<img width="488" height="39" alt="image" src="https://github.com/user-attachments/assets/f9a782f0-5e20-4c41-8f5b-b8fe26c1d0d3" />

# Usage

## Getting Started

NOTE: If you have any mods already installed, you will need a clean copy of STF before using. You can right click STF, -> "Manage Game" -> "Remove HDD Game", and then at the top left corner, "File" -> "Install packages/RAPs/EDATs...", and reinstall your STF PKG file.

### Version  __<__ 7:

1. Click "Select Game", and choose the game you wish to mod. Each will have its own backup and mod directories.
2. Click "select USRDIR", and navigate to your USRDIR. This will be inside `dev_hdd0/game/<SERIAL>`. See above for finding your serial.
3. Click the "Open Mods Folder" button, and place your mod zip files in the folder. **Do not extract them.**
4. Click "Install all mods". Note that if any mods conflict, the one lowest in alphanumerical order will take precedent.
5. To restore your game to an unmodified state, click "Restore Backup".

### Version __>__ 8:
1. Click "Select Game", and choose the game you wish to mod. Each will have its own backup and mod directories.
2. Click "select USRDIR", and navigate to your USRDIR. This will be inside `dev_hdd0/game/<SERIAL>`. See above for finding your serial. *(On macOS/Linux, HoneyPatcher will attempt to autodetect your USRDIR on first launch. You can correct it if need be.)*
3. Click the "Open Mods Folder" button, and place your mod zip files in the folder. **Do not extract them.**
4. Click "View Mods List" to choose which mods to disable/enable, if any. See below for more instructions.
5. Click "Apply Changes". Note that if any mods conflict, the one lowest in alphanumerical order will take precedent.
6. To restore your game to an unmodified state, click "Restore Backup".

## Managing Mods (Version __>__ 8)

There is now a mod list included in HoneyPatcher, and it can be accessed with the "View Mods List" button.
- Enabled mods are shown on the left side of the screen. Click mods in the list you wish to disable, if any.
- Disabled mods are shown on the right side of the screen. Click mods in the list you wish to enable, if any.
- Click "Close and Apply" to save your changes.

## Logoskip (Version __>__ 8)

Starting with Version 8, you can check the "Logoskip" switch in HoneyPatcher to enable a patch written by Seek that allows you to skip the splash logos at the beginning of Sonic the Fighters by pressing X. **This only works for Sonic the Fighters, and may not work correctly if no mods are installed alongside it.**

# Mod Creation

# Creating mods (file replacement)

## Version __<__ 7:
1. Take your `rom` folder (located in your `USRDIR`) and copy it somewhere.
2. Extract all psarc, farc, and acb files. You can do this in HoneyPatcher by clicking "Install all mods..." with no mods in the mods folder.
3. Delete any remaining psarc and farc files.
4. Replace the files you wish to modify. You can replace DDS, HCA, or pretty much any other filetype the game has.
5. Delete any remaining unmodified files.
6. Select all files in your copied `rom` folder, and send them to a compressed zip file.

## Version __>__ 8:
1. Make sure the "cleanup" switch is disabled, then click "Apply Changes" to extract all files.
2. Extract all psarc, farc, and acb files. You can do this in HoneyPatcher by clicking "Install all mods..." with no mods in the mods folder.
3. Delete any remaining psarc, farc, and acb files.
4. Replace the files you wish to modify. You can replace DDS, HCA, or pretty much any other filetype the game has.
5. Delete any remaining unmodified files.
6. Select all files in the `rom` folder, and send them to a compressed zip file.

NOTE: Patching the string_array via bytes will be deprecated in the future in favor of Skyth's DatabaseConverter tool.

## Creating rom hacks (rom patching) (Version __>__ 5)
1. Click the "Open workbench..." button.
2. Place copies of the `.bin` files located in `USRDIR/rom/*_rom/` and the `string_array_*.bin` files from `USRDIR/rom/string_array.farc` into the `original/<game>` folder, where `<game>` is the shorthand name of the game you're planning to modify. 
3. Place any modified copies in the `modified/<game>` folder.
4. Type a name in HoneyPatcher, and click "Create patches...".
5. Take any patches generated (including the `.loc` files) and send them to a compressed zip file. You can combine these with files for file replacement as well.

## Creating string patches (Version __>__ 8)
You can simply add a text file called `old_strings.txt`, and a text file called `new_strings.txt` to your zip file. Each string should be a single line, where the original string should be included in `old_strings.txt` and the replacement should be included in `new_strings.txt`, on the same numbered line. For example, if you wanted to replace all instances of the word "Arcade" with "Cheeseburger", you should ensure that "Arcade" is line 1 of the old strings, and "Cheeseburger" is line 1 of the new strings.

## Creating model replacements (Version __>__ 7)
More instructions will be given at a later date. Bekzii's tools can be used to make these, and you can join the Sonic the Fighters Community Discord to ask for help in #modding - **just read the rules and pins first, or I'll be a very sad panda.** The accepted format is a combination of a `stfmat`, `stfmdl`, and `stfuvs` file. Simply name all of these files to `XXXX_Y.Z`, where `XXXX` is the **4-digit model ID** for the model you want to replace, `Y` is the name of the model (which can be anything), and `Z` is the file extension. Zip all of the files up, and you're done.