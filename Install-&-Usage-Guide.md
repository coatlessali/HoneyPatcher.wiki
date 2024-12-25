# Install on Windows:
This requires .NET framework.
1. Download `HoneyPatcher-Windows.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-Windows.zip` .
3. Enter the `HoneyPatcher-Windows` folder, and open `HoneyPatcher.exe`.

# Install on MacOS:
1. Download `HoneyPatcher-macOS.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-macOS.zip` .
3. Enter the `HoneyPatcher-macOS` folder, and right click `HoneyPatcher.app`, then click "Open".
4. Allow the app through Gatekeeper.

If this doesn't work, you can try running the Windows version through Whisky/WINE. WINE-Mono is required.

# Install on Linux/Steam Deck (Desktop Mode):
1. Download `HoneyPatcher-Linux.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-Linux.zip`.
3. Enter the `HoneyPatcher-Linux` folder, and open `HoneyPatcher.x86_64`.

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
2. Drag any mods you wish to install into the `mods` folder. There are some in `sample_mods` for you to try.
3. Click "Install all mods". Note that if any mods conflict, the one lowest in alphanumerical order will take precedent.
4. To restore Sonic the Fighters to an unmodified state, click "Restore Backup".