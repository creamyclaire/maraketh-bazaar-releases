# Maraketh Bazaar

A companion app for Path of Exile 2 on Windows: price check with Alt+E, an in-game campaign and XP panel,
a speedrun timer, a vendor regex builder and an economy overview.

## Install
1. Open **[Releases](../../releases/latest)** and download `Maraketh-Bazaar-Setup-<version>.exe`.
2. Run it and follow the steps: accept the notice, choose who it's for (just you needs no admin rights), the folder, and whether it gets a desktop shortcut and starts with Windows.
   Running it again later offers **Repair / Update** or **Uninstall**.
3. Windows SmartScreen may warn about an unknown publisher: click **More info → Run anyway**.

The app starts with Windows and waits in the tray (bottom right, by the clock). Click its icon to open it.

## Updates
When a new version is out, the version button in the app (sidebar, and the in-game panel bar) lights up:
click it to download, click again to restart into the new version.

## Uninstall
Windows Settings → Apps → Installed apps → Maraketh Bazaar → Uninstall (or run the installer again and choose Uninstall). It asks whether to also delete your settings and progress; by default they're kept.
Your settings and progress stay in `%APPDATA%\Maraketh Bazaar`; delete that folder to remove them too.

## Fair play
The app never touches the game: it reads the game's log file and the clipboard, and each hotkey press does one thing.

Not affiliated with or endorsed by Grinding Gear Games.
