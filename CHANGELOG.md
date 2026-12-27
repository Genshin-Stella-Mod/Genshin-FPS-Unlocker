# Changelog

## 4.3.4.0

1. Reduced the size of both packages by about 26 MB (uncompressed) by removing unused Windows libraries.
2. Updated the built-in .NET Runtime in the self-contained package to 10.0.16, which includes security fixes.
3. Updated `Microsoft.Extensions.DependencyInjection` to the latest version.

## 4.3.3.0

1. **NEW!** Added the `--data-dir` launch argument, which sets where the configuration file and `UnlockerStub.dll` are stored.
2. Updated dependencies to the latest versions.

## 4.3.2.0

1. Updated dependencies to the latest versions.

## 4.3.1.0

1. Fixed the game sometimes launching on the wrong monitor - it now maps to the correct entry in the ordered monitor list instead of the raw Windows display number.
2. **NEW!** The Monitor dropdown in Settings is now disabled (with a notification) when a manual `-monitor` argument is set in Additional Command Line, to avoid conflicting values.
3. Removed the unused `SuspendLoad` option.
4. Removed dead code and unused Win32 API declarations.
5. Updated some old URLs to their new addresses.
6. Updated `Microsoft.Extensions.DependencyInjection` to the latest version.

## 4.3.0.0

1. Added an update checker that notifies users when a new version is available (excluding Genshin Stella Mod users).

## 4.2.0.0

1. **NEW!** Added a "-- Not selected --" option to the monitor list in Settings - lets the game decide which monitor to launch on instead of forcing one.
2. **NEW!** The application now shows a system notification and automatically updates the saved monitor, resolution, and refresh rate if the previously selected monitor is no longer connected, instead of silently launching the game with mismatched settings.
3. Fixed cases where the game could launch on the wrong monitor instead of the previously defined one.
4. **NEW!** Added a "Refresh" button next to the monitor selector in Settings to rescan connected monitors without needing to reopen the window.
5. Rebuilt the application icon as a proper multi-resolution `.ico` file (16px up to 256px) instead of a single low-resolution frame - fixes blurry/pixelated icons in the system tray, toast notifications, and Windows Explorer.
6. Improved monitor name detection - the application now shows the actual monitor model whenever possible, instead of a generic name like "Generic PnP Monitor".
7. **NEW!** Settings now shows the config version and when it was last updated.
8. Fixed the generated launch command preview in Settings not updating immediately after changing the selected monitor.
9. The main (Primary) monitor is now always listed first in the monitor list in Settings.
10. Updated `unlocker.config.example.json` to reflect the current configuration file format.
11. The system tray icon is now consistent with the application icon.
12. Added a hint in Settings letting users know that hovering over a setting shows more information about it.
13. Added a note in Settings indicating the app is available in 18 languages and where to change it.
14. Fixed known issues.

## 4.1.5.0

1. **NEW!** FPS Unlocker now remembers the monitor by its unique identifier instead of only its position/index on the list - so if the order of connected monitors changes (e.g., unplugging and reconnecting a cable, using a docking station), the app will correctly select the same monitor and keep its settings (resolution, refresh rate).
2. Changed how the application requests administrator privileges on startup.
3. Fixed known issues.
