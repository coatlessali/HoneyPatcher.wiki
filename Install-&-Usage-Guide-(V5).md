# Install on Windows:
This requires .NET framework.
1. Download `HoneyPatcher-V5-Windows.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-V5-Windows.zip` .
3. Enter the `HoneyPatcher-V5-Windows` folder, and open `HoneyPatcher.exe`.

# Install on MacOS:
1. Download `HoneyPatcher-V5-macOS.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-V5-macOS.zip` by double clicking it.
3. Enter the `HoneyPatcher-V5-macOS` folder, right click HoneyPatcher.app, and click "Open". 
4. Allow the app through Gatekeeper.

# Install on Linux/Steam Deck (Desktop Mode):
1. Download `HoneyPatcher-V5-Linux.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-V5-Linux.zip`.
3. Enter the `HoneyPatcher-V5-Linux` folder, and open `HoneyPatcher.x86_64`.

Note that your USRDIR may be in one of the following places:
```
/home/deck/.config/rpcs3/dev_hdd0/game/NPUB30927/USRDIR
/home/deck/.var/app/net.rpcs3.RPCS3/config/rpcs3/dev_hdd0/game/NPUB30927/USRDIR
/home/deck/Emulation/storage/rpcs3/dev_hdd0/game/NPUB30927/USRDIR
/run/media/mmcblk0p1/Emulation/storage/rpcs3/dev_hdd0/game
```
And your serial number may be different from `NPUB30927`, if your game is EU/JP.

# Usage

NOTE: If you have any mods already installed, you will need a clean copy of STF before using. You can right click STF, -> "Manage Game" -> "Remove HDD Game", and then at the top left corner, "File" -> "Install packages/RAPs/EDATs...", and reinstall your STF PKG file.

1. Click "select USRDIR", and navigate to your USRDIR. This will be inside `dev_hdd0/game/NPUB30927`. If you have a EU/JP copy of Sonic the Fighters, the Serial may be different.
2. Click the "Open Mods Folder" button, and place your mod zip files in the folder. Do not extract them. (Sample mods are provided on the releases page as "Sample Mods.zip". Simply open it and drag any mod zips you'd like into the folder.)
3. Click "Install all mods". Note that if any mods conflict, the one lowest in alphanumerical order will take precedent.
4. To restore Sonic the Fighters to an unmodified state, click "Restore Backup".

# Creating mods (file replacement)
1. Take your `rom` folder (located in your `USRDIR`) and copy it somewhere.
2. Extract all psarc and farc files. You can do this in HoneyPatcher by clicking "Install all mods..." with no mods in the mods folder.
3. Delete any remaining psarc and farc files.
4. Replace the files you wish to modify. For HD UI textures, you'll need to run them through `fixheader.py` first.
5. Delete any remaining unmodified files.
6. Select all files in your copied `rom` folder, and send them to a compressed zip file.

# Creating rom hacks (rom patching)
1. Click the "Open workbench..." button.
2. Place copies of the following files in the `original` folder: `rom_code1.bin`, `rom_data.bin`, `rom_ep.bin` `rom_pol.bin` `rom_tex.bin`, `string_array_en.bin`.
3. Place any modified copies in the `modified` folder.
4. Type a name in HoneyPatcher, and click "Create patches...".
5. Take any patches generated (including the `.loc` files) and send them to a compressed zip file.