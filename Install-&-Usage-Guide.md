# Install on Windows:
This requires .NET framework.
1. Download `HoneyPatcher-V7-PRERELEASE-Windows.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-V7-PRERELEASE-Windows.zip` .
3. Enter the `HoneyPatcher-V7-PRERELEASE-Windows` folder, and open `HoneyPatcher.exe`.

# Install on macOS:
Support for macOS is discontinued at this time. You can clone the repo's source code and try running it with Godot mono if you wish.

# Install on Linux/Steam Deck (Desktop Mode):
1. Download `HoneyPatcher-V7-PRERELEASE-Linux.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-V7-PRERELEASE-Linux.zip`.
3. Enter the `HoneyPatcher-V7-PRERELEASE-Linux` folder, and open `HoneyPatcher.x86_64`.

Note that your USRDIR may be in one of the following places:
```
/home/deck/.config/rpcs3/dev_hdd0/game/<SERIAL>/USRDIR
/home/deck/.var/app/net.rpcs3.RPCS3/config/rpcs3/dev_hdd0/game/<SERIAL>/USRDIR
/home/deck/Emulation/storage/rpcs3/dev_hdd0/game/<SERIAL>/USRDIR
/run/media/mmcblk0p1/Emulation/storage/rpcs3/dev_hdd0/game/<SERIAL>/USRDIR
```
You can find your game's serial number in RPCS3.

<img width="488" height="39" alt="image" src="https://github.com/user-attachments/assets/f9a782f0-5e20-4c41-8f5b-b8fe26c1d0d3" />

# Usage

NOTE: If you have any mods already installed, you will need a clean copy of STF before using. You can right click STF, -> "Manage Game" -> "Remove HDD Game", and then at the top left corner, "File" -> "Install packages/RAPs/EDATs...", and reinstall your STF PKG file.

1. Click "Select Game", and choose the game you wish to mod. Each will have its own backup and mod directories.
2. Click "select USRDIR", and navigate to your USRDIR. This will be inside `dev_hdd0/game/<SERIAL>`. See above for finding your serial.
3. Click the "Open Mods Folder" button, and place your mod zip files in the folder. **Do not extract them.**
4. Click "Install all mods". Note that if any mods conflict, the one lowest in alphanumerical order will take precedent.
5. To restore your game to an unmodified state, click "Restore Backup".

# Creating mods (file replacement)
1. Take your `rom` folder (located in your `USRDIR`) and copy it somewhere.
2. Extract all psarc, farc, and acb files. You can do this in HoneyPatcher by clicking "Install all mods..." with no mods in the mods folder.
3. Delete any remaining psarc and farc files.
4. Replace the files you wish to modify. You can replace DDS, HCA, or pretty much any other filetype the game has.
5. Delete any remaining unmodified files.
6. Select all files in your copied `rom` folder, and send them to a compressed zip file.

NOTE: Patching the string_array via bytes will be deprecated in the future in favor of Skyth's DatabaseConverter tool.

# Creating rom hacks (rom patching) (Version 5)
1. Click the "Open workbench..." button.
2. Place copies of the `.bin` files located in `USRDIR/rom/*_rom/` and the `string_array_*.bin` files from `USRDIR/rom/string_array.farc` into the `original/<game>` folder, where `<game>` is the shorthand name of the game you're planning to modify. 
3. Place any modified copies in the `modified/<game>` folder.
4. Type a name in HoneyPatcher, and click "Create patches...".
5. Take any patches generated (including the `.loc` files) and send them to a compressed zip file. You can combine these with files for file replacement as well.

# Creating model replacements (Version 7AAX)
More instructions will be given at a later date. Bekzii's tools can be used to make these. The accepted format is a combination of a `stfmat`, `stfmdl`, and `stfuvs` file. Simply name all of these files to `XXXX_Y.Z`, where `XXXX` is the **4-digit model ID** for the model you want to replace, `Y` is the name of the model, and `Z` is the file extension. Zip all of the files up, and you're done.