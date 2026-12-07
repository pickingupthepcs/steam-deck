# Clive Barker's Jericho

[![Clive Barker's Jericho (PC DVD) | Steam Deck](https://img.youtube.com/vi/hdG-3eHT8Vk/maxresdefault.jpg?)](https://youtu.be/hdG-3eHT8Vk)

## Install Guide - Steam Deck

This guide outlines how to install the PC DVD (Mastertronic) version of Clive Barker's Jericho on a factory reset Steam Deck in Desktop Mode. Note that there may be steps that aren't applicable if you have already installed ProtonUp-Qt, Protontricks etc.

### Install Requirements
- Clive Barker's Jericho (PC DVD - Mastertronic)
- External DVD Drive
- ProtonUp-Qt
- Protontricks

### 1. Prepare Clive Barker's Jericho DVD (Desktop Mode)
Clive Barker's Jericho can be installed using any of the following 4 methods:<br>
`Method 1`: Mount the Clive Barker's Jericho DVD and install directly from the DVD<br>
`Method 2`: Mount the Clive Barker's Jericho DVD and copy the contents to a dedicated folder<br>
`Method 3`: [Mount the Clive Barker's Jericho ISO](#mounting-an-iso-in-steamos) and install directly from the ISO<br>
`Method 4`: [Mount the Clive Barker's Jericho ISO](#mounting-an-iso-in-steamos) and copy contents to a dedicated folder

### 2. [Optional] Install ProtonUp-Qt and GE-Proton10-34 (Desktop Mode)
> [!NOTE]
> **🚩 This is only required if the default Proton doesn't work.**<br>
> **🚩 GE-Proton10-34 was tested for install and also worked for gameplay (start to finish).**<br>
1. Open `Discover` and search 'ProtonUp-Qt'
2. Install and launch `ProtonUp-Qt`
3. Select `Add version`, `GE-Proton10-34` and `Install` to start downloading GE-Proton10-34
4. Upon completing the download, close `ProtonUp-Qt`

### 3. Install Clive Barker's Jericho (Desktop Mode)
#### 1. Setup.Now.exe
1. Open the Clive Barker's Jericho DVD directory
2. Right-click on `Setup.Now.exe`
3. Select `Add to Steam`
4. Open `Steam`
5. Select `LIBRARY`
6. Select `Setup.Now.exe`
7. [Optional] Select `Manage` > `Properties...` > `Compatibility` > Select compatibility tool: GE-Proton10-34
8. Select `PLAY` to launch Clive Barker's Jericho Setup
#### 2. Adobe Flash Player ActiveX Setup
1. Select `AutoFix` to fix Adobe Flash(tm) Player
2. Select `OK` after closing Internet applications
3. Select `Close` on completion
#### 3. Clive Barker's Jericho Setup
1. Select `INSTALL` to begin installation
2. Select `Next` if EULA accepted
3. Select `No` on HelpBox Assistance
#### 4. InstallShield Wizard
1. Select `Next` to continue installation
2. Select `Yes` if License Agreement accepted
3. Select `Custom` to change installation directory, otherwise select `Automatic` (Micro SD card also installation works)
4. Select `Next` to confirm setup type
5. Select `Install` to start installation
6. Select `Finish` on completion
#### 5. Clive Barker's Jericho Setup
1. Select `EXIT` to end setup

### 4. [Optional] Install Protontricks (Desktop Mode)
> [!NOTE]
> **🚩 Only applicable if 'Automatic' install was selected and the installation directory can't be located.**<br>
1. Open `Discover` and search 'Protontricks'
2. Install and launch `Protontricks`
3. Locate 'Non-Steam shortcut: Setup.Now.exe: $prefix' and take note of the value of $prefix
4. Open `/home/deck/.steam/steam/steamapps/compatdata/$prefix/pfx/drive_c/Program Files (x86)/Codemasters/Clive Barker's Jericho/bin/` (substituting $prefix with the recorded value)
5. Confirm `Jericho.exe` is located within this directory

### 5. Update properties for Clive Barker's Jericho (Desktop Mode)
1. Open `Steam` and select `LIBRARY` > `Setup.Now.exe` > `Manage` > `Properties...`
    1. In `Shortcut` > Rename shortcut from 'Setup.Now.exe' to 'Clive Barker's Jericho'
    2. In `Shortcut` > `TARGET` > `Browse...` and open `.../Clive Barker's Jericho/bin/Jericho.exe`
    3. In `Shortcut` > `START-IN` > `Browse...` and open `.../Clive Barker's Jericho/bin/`
2. Update Steam artwork
3. Close `Steam`
4. Select `Return to Gaming Mode` on the desktop

### 6. Launch Clive Barker's Jericho (Gaming Mode)
1. In Gaming Mode, go to `Library` > `NON-STEAM` > `Clive Barker's Jericho` and select `Play`
> [!NOTE]
> **🚩 If volume control isn't working with wired headphones, unplug and plug them back in.**<br>
> **🚩 If volume control doesn't work in general, restart your Steam Deck.**<br>

## Appendix

### [SteamGridDB](https://www.steamgriddb.com/game/1317)

### Mounting an ISO in SteamOS
1. Open `Dolphin File Manager`
2. Select `Settings` > `Configure` > `Configure Dolphin` > `Context Menu` > `Download Services...`
3. Locate 'Mount Unmount ISO by tazihad' and select `Install`
4. Right-click on an ISO file and mount functionality will now be available: `Mount/Unmount iso image` > `Mount`
