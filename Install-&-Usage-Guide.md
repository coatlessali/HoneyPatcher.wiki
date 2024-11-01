# Install on Windows:
1. Download `HoneyPatcher-Windows.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
2. Extract `HoneyPatcher-Windows.zip` .
3. Enter the `HoneyPatcher-Windows` folder, and open `HoneyPatcher.exe`.

# Install on MacOS:
1. Follow the instructions for installing [Homebrew](https://brew.sh/) on MacOS. (If you have it already, you can skip this step.)
2. Open the Terminal app and type `brew install mono xdelta`, then press enter.
3. Download `HoneyPatcher-macOS.zip` from [Releases](https://github.com/coatlessali/HoneyPatcher/releases/).
4. Double click `HoneyPatcher-macOS.zip` in your Downloads folder in Finder.
5. Enter the newly created `HoneyPatcher` folder.
6. Drag `HoneyPatcher.sh` onto your terminal window. 
7. Add `chmod +x` to the beginning of the command. Then press enter. ![Screenshot 2024-10-19 at 11 28 22 PM](https://github.com/user-attachments/assets/9bd64cd5-8fec-423b-85ad-9faef65de4b8)
8. From now on, to open HoneyPatcher, open a Terminal, drag `HoneyPatcher.sh` onto the Terminal window, and press enter.

If this doesn't work, you can try running the Windows version through Whisky/WINE. WINE-Mono is required.

# Install on Linux (from source):
You can also run HoneyPatcher directly by cloning this git repo, and running the `HoneyPatcher.py` script included, using Python. You will need `tk`, `guizero`, and `mono`. This is how I personally run it on my system. You can also use the Windows version with WINE.

Note you can technically "run" HoneyPatcher on FreeBSD, but without the `psarc` tool being compatible with FreeBSD it's basically useless. If you're using FreeBSD, I'd suggest running HoneyPatcher with WINE.

# Install on Steam Deck (KDE Plasma):
The Linux version of HoneyPatcher has been pulled due to bugs, and I suggest running the Windows version through Proton. **Please read these instructions thoroughly, as missing any step can result in a broken HoneyPatcher.**
1. Enter Desktop Mode.
2. Grab the Windows version of HoneyPatcher, and extract it somewhere safe.
3. Add `HoneyPatcher.exe` to Steam as a non-steam game, and force it to run with Proton Experimental in the properties.
4. Open `HoneyPatcher.exe` with Steam to generate a WINEPREFIX, then *click the close button in Steam, and **then** click close on HoneyPatcher's window*. Do this every time you close HoneyPatcher.
5. Install Protontricks from the Discover Store, and open it. **It may ask you to provide some permissions. If it does, just follow the instructions, and then reopen it.**
6. Select "HoneyPatcher.exe", and click OK.
7. Select "Select the default wineprefix", and click OK.
8. Select "Run winecfg", and click OK.
9. Click the "Drives" tab, checkmark "Show dot files", and click Apply, then OK.
10. Close Protontricks, and reopen HoneyPatcher via Steam. Use it as usual.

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