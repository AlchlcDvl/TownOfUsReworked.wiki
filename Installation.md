## Requirements
- Among Us
- Steam or Epic Games
- Windows/Linux operating system

To start off any installation, [download](https://github.com/AlchlcDvl/TownOfUsReworked#releases) the Town of Us Reworked zip file corresponding to the installed Among Us version.

## Windows Steam Guide
1. Go to your Steam library.
2. Right-click Among Us > click `Manage` > click `Browse local files`.
3. In the File Explorer, delete the entire `Among Us` folder.
4. Go back to your Steam library.
5. Right-Click Among Us > click `Properties...` > click `LOCAL FILES`.
6. Click on `VERIFY INTEGRITY OF GAME FILES...`.
7. Wait for Steam to download a clean version of Among Us.
8. Duplicate the new Among Us Folder and rename it to `Among Us - Reworked`.
9. Extract the contents of the zip file into the new folder.
10. Finally, launch `Among Us.exe` from that folder.

## Windows Epic Games Guide
1. [Download](#releases) the Town of Us version corresponding to the installed Among Us version.
2. Go to your Epic Games library.
3. Find Among Us and click on the 3 dots `...` > click `Uninstall`.
4. Confirm you want to Uninstall Among Us.
5. In the Epic library, click on Among Us to install.
6. Copy the Folder Path.
7. Uncheck Auto-Update.
8. Click on Install.
9. Click Yes on the Windows popup.
10. Paste the folder path in Windows search bar.
11. Click on Enter.
12. Copy all the Among Us files and put them in a new folder on your desktop or anywhere else.
13. Paste the contents of the town of us zip in the new folder.
14. Download the exe file [here](https://github.com/whichtwix/EpicGamesStarter/releases/latest) and place it in your among us folder.
15. Open the ```EpicGamesStarter.exe``` by double clicking it to start the game in the copy.
16. Add the folder as a exclusion for any antivirus you have and for windows defender.

## Linux Steam Guide
1. Extract the contents of the zip file to ~/.steam/steam/steamapps/common/Among Us
2. Enable `winhttp.dll` via the proton winecfg; [here's how](https://docs.bepinex.dev/articles/advanced/steam_interop.html#open-winecfg-for-the-target-game)
3. Launch the game via Steam

## Results
Your game folder should look something like this.

![Image](https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Folder.png)

The first launch will take a while, so be patient if it doesn't launch immediately.

## Troubleshooting

If the mod does not work, install [vc_redist](https://aka.ms/vs/16/release/vc_redist.x86.exe) and try again.

If that still does not work, then confirm if you have the right Among Us version corresponding to the version of the Reworked that you are using. Downgrade to the required version by following the respective steps.

### Steam
1. Go to Among Us in your Steam library.
2. Click the gears icon or right click among us and then go into properties.
3. Go to betas and select "public-previous" in the drop box.
4. Reinstall the game and redo the mod installation, recreate your copy of the game if necessary.

### Epic Games
1. Download the latest DowngradeEpic.ps1 script [here](https://github.com/whichtwix/EpicGamesDowngrader/releases/latest).
2. Right click the file and click "run with powershell". If it does not open or instantly closes do the following:
    - Search powershell in your windows search bar and open it.
    - Navigate to the folder the script is in, by doing for example ```cd downloads``` or ```cd desktop```.
    - Write ```Set-ExecutionPolicy Unrestricted -Scope Process``` and click enter.
    - Write ```./DowngradeEpic.ps1``` and click enter.
3. Click the y key the couple times it prompts, and look above the prompt at the 'install path' to see where among us is getting installed.
4. After its finished reinstall the mod to that path
5. Open the game using a .cmd file that gets created in the same folder the script is, it will have the version of among us in its name. Do not use the epic launcher.

If there any problems with the script please check the [faq](https://github.com/whichtwix/EpicGamesDowngrader/tree/main#common-issues), and make contact with the discord server or in a issue [here](https://github.com/whichtwix/EpicGamesDowngrader/issues/new).

## Issues
If you still have issues installing Town of Us Reworked, you can join our [Discord](https://discord.gg/cd27aDQDY9) to receive help or make an [issue](https://github.com/AlchlcDvl/TownOfUsReworked/issues/new).

## Fatal Error in GC
This is a small issue that you do not need to worry about. Just close and restart the game and it should go away. If it keeps persisting then let me know.

## Uninstallation

For Epic Games and Linux users, delete these files and you're good to go!

![Delete](https://github.com/AlchlcDvl/TownOfUsReworked/blob/master/Images/Delete.png)

For Steam users, delete the `Among Us - Reworked` that you created.