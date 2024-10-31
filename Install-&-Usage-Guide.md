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

# Install on Steam Deck (KDE Plasma):
The Linux version of HoneyPatcher has been pulled as it required installing external dependencies and was generally buggy. This is not something I'm comfortable asking the users of HoneyPatcher to do. Instead, you should run it with Proton using the instructions below.
1. Enter Desktop Mode.
2. Open RPCS3, and right click Sonic the Fighters. Then, `Open Folder` -> `Open HDD Game Folder`. This will open the game folder in Dolphin file manager.
3. Drag and drop the `USRDIR` folder onto your Desktop, and click "Link Here".
4. Grab the Windows version of HoneyPatcher, and extract it somewhere safe.
5. Add `HoneyPatcher.exe` to Steam as a non-steam game, and force it to run with Proton in the properties.
6. Open `HoneyPatcher.exe` with Steam.
7. Click "Select USRDIR", and go to `Z:\home\deck\Desktop\USRDIR`, and select it.
8. Use HoneyPatcher as usual.

# Install on Linux (from source):
You can also run HoneyPatcher directly by cloning this git repo, and running the `HoneyPatcher.py` script included, using Python. The dependencies are: `tk`, and `guizero`.

Note you can technically "run" HoneyPatcher on FreeBSD, but without the `psarc` tool being compatible with FreeBSD it's basically useless. If you're using FreeBSD, I'd suggest running HoneyPatcher with WINE.
