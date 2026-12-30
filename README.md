#  FIFA 98: Road to World Cup - Windows-64Bit Installer

current release: ## ⬇ [fifa98_install_windows64bit_1_1.zip](https://github.com/taratornado/tara_tor/releases/download/FIFA/fifa98_install_windows64bit_1_1.zip)

The download starts right away when you click the link above.

**Other versions:** open the [releases page](https://github.com/taratornado/tara_tor/releases), scroll all the way down to **Assets** and click the ZIP file.

Don't use the green "Code" button: it only downloads this readme, not the installer.

# README - FIFA 98 Windows-64Bit Installer
FIFA 98 Install to run the game on Windows 11
FIFA 98 – Road to the World Cup

Installer for Windows 10 / 11 (64-bit)

Tested on Windows 11 with an NVIDIA RTX 2070 SUPER and a 2560×1440 monitor. Other graphics cards and Windows 10 have not been tested. If anything goes wrong, the log files can help (see below).

WHAT YOU NEED

Your own FIFA 98 CD as an ISO file (or as a folder containing the CD files). No game files are included in this package.

Windows 10 or 11, 64-bit, approximately 400 MB of free disk space.

Internet access only for downloading dgVoodoo2 (3D acceleration).

INSTALLATION

Extract the entire ZIP archive (do not run the installer directly from inside the ZIP).

Double-click "Install FIFA 98.bat" (or "Install FIFA 98.vbs"). Only the Windows security prompt appears (administrator privileges are required and cannot be bypassed), followed by the installer window – no additional windows.
The language can be changed in the top-right corner of the installer (default: English, alternatively German).

Select the source (ISO file or folder), choose the destination folder, and click "Install".

After installation, launch the game using the "FIFA 98" shortcut.

WHAT THE INSTALLER DOES

Copies the game files from your CD into the destination folder. The original 16-bit setup program is not used because it does not run on 64-bit Windows.

Downloads dgVoodoo2 (a free Glide wrapper) and places it in the game directory. It replaces the 3dfx Voodoo graphics card with Direct3D 11 provided by your graphics card.

Sets the registry value HKLM\SOFTWARE\WOW6432Node\EA SPORTS\FIFA RTWC 98 to "3D Card" = "Voodoo". This is how the game detects the 3dfx card. The registry key is granted full access permissions for users because the game opens it with elevated permissions.

Applies a small compatibility patch to YOUR copied FIFARTWC.EXE (backup: FIFARTWC.EXE.orig).
Without this patch, the game crashes on PCs with large amounts of RAM with the error:
"initmem - INSUFFICIENT MEMORY TO CONTINUE"
The game reads the available memory as a signed number, which then becomes negative. The patch limits the reported value to 128 MB. This has nothing to do with copy protection.

Fixes several issues the game has on modern PCs (FIFARTWC.EXE and EACSND.DLL, backups: *.orig).
Each location is checked before modification. If the game's output does not match the expected pattern, the affected file remains unchanged and a warning is displayed:

Pitch: Flickering stripes and dark wedges on the playing field.

Sound: Audio dropouts (the sound data was written too shortly before playback).

Frame rate: Stuttering (the graphics driver had to share a CPU core with the game).

Pause menu: Mouse cursor trails and entries being highlighted twice.

Mouse: Cursor size now matches the image size on the monitor.

Videos: Black lines (the game interpreted fast PCs as extremely slow due to a numeric overflow and skipped every second line).

Creates the HD folder: ReShade (https://reshade.me) and a custom shader upscale menus, text, and videos. Licenses: HD\LIZENZEN.txt.

Grants write permissions to the game folder (options and save games are stored there).

Builds the launcher (FIFA98-Start.exe) using the compiler already included in Windows and creates the shortcuts.

THE LAUNCHER

"Play": Automatically mounts the ISO (if specified), starts the game, and unmounts the ISO again after the game exits.

No configuration is necessary: The best settings are enabled by default (fullscreen, smooth 3D models, sharp text, videos without lines), optimized for your graphics card. The main window shows whether these settings are still active.

"Advanced Settings": Opens a separate window containing all the options described further below. "Restore Best Settings" resets everything to its defaults.

"Configure Controller and Keys": See the next section.

CONTROLLER AND KEYBOARD SETTINGS

Default configuration (Xbox gamepad / keyboard):

Action

Gamepad

Keyboard

Pass / Switch player

A

S

Shoot / Light tackle

B

D

Cross / Slide tackle

X

A

Sprint

RB

W

Special move 1

LB

Ctrl

Special move 2

LT

Alt

Menu / Pause

Start

Esc

Movement

D-pad, stick

Arrow keys

Additional key Q

Y

Q

Additional key E

RT

E

The game also recognizes Q and E as action buttons.

A connected gamepad is detected automatically and configured accordingly. With controllers other than Xbox gamepads, the button assignments may differ. Simply change them if necessary.

To change the assignments, click "Change Gamepad" (left) or "Change Keyboard" (right), then select the action (e.g. "Sprint") and press the new button or key.
If that button or key was already assigned to another action, it will be unassigned there ("not assigned").
Finally, click "Save" or "Exit Without Saving".

To test the configuration, press a button on the gamepad. The corresponding action will light up green.

In the game's "Controller Selection" screen, press left or right to select your team. A keyboard is displayed there because the launcher translates gamepad inputs into keyboard inputs. It is best to leave "Config. 1" unchanged.

Additional gamepads (players 2–4) are detected directly by the game. Their button assignments cannot be changed in the launcher.

Remapped keyboard keys apply throughout the entire game, including when entering player names.

TROUBLESHOOTING

dgVoodoo2 download fails: Download the ZIP from https://dege.freeweb.hu/dgVoodoo2/, select it under "dgVoodoo2 ZIP" in the installer, and run the installation again.

Black screen or crash in 3D mode: In the launcher, open "Advanced Settings", toggle the DirectDraw wrapper (on ↔ off), and try again.

Error message "OPEN FAILED ON ...:\common": An old INSTALL.DAT file is located in the game folder. Delete it or run the installer again (it removes this file automatically).

The game requests a CD in a CD drive ("Please insert the FIFA 98 CD"): The launcher mounts your ISO as a virtual CD drive and writes a suitable INSTALL.DAT before each launch (German language + drive letter).
The ISO must therefore be specified in the launcher.
Launching FIFARTWC.EXE directly only works with the original CD inserted or with the ISO already mounted and a matching INSTALL.DAT file.

Software mode only: Check the 3D option in the launcher and run the installer again with the 3D option enabled.

Gamepad does not respond in the game: On the "Controller Selection" screen, press left or right until the keyboard is displayed for your team.

LOG FILES (PLEASE INCLUDE THESE WHEN REPORTING PROBLEMS)

%TEMP%\FIFA98-Installer.log

After installation: FIFA98-Installer.log in the game folder.

UNINSTALLATION

Windows Settings > Apps > "FIFA 98 – Road to the World Cup", or use the "Uninstall FIFA 98" shortcut in the Start Menu.

This also deletes saved games.

BACKGROUND (BASED ON ANALYSIS OF YOUR CD)

Game executable: FIFARTWC.EXE (German version), 32-bit, uses DirectDraw and WinMM joystick support, and loads 3dfx Glide 2.x (glide2x.dll) dynamically when required.

3dfx is activated through the registry value "3D Card" (Voodoo / Voodoo Rush).

The command-line parameter -no3dx disables 3D (the launcher uses this when "3D Off" is selected).

The file AUDIO\PHRS\PHRS.PBK (approximately 50 MB) is copied directly from your ISO.

TROUBLESHOOTING: BLACK SCREEN / FREEZING

The launcher creates the following files in the game folder:

FIFA98-Start.log – Launcher activity (options, CD drive, game start, game exit).

FIFA98-Game-Debug.log – Messages generated by the game itself (graphics/initialization steps).

In the launcher, select "Advanced Settings", then "Open Log Files".

Emergency exit: Press Ctrl+Alt+F12 to terminate the game immediately (as long as Windows still responds to keyboard input).
If the game does not respond for 20 seconds, the launcher terminates it automatically.

According to the original README, the game disables Alt-Tab in 3D mode. During a freeze, this may also block Task Manager.
With the "3D Acceleration" option disabled, the game starts with -no3dx, without this restriction.

Recommended troubleshooting sequence:

Enable windowed mode.

Toggle the DirectDraw wrapper.

Disable 3D.

After each step, check FIFA98-Start.log and FIFA98-Game-Debug.log.

Original game controls (original README):

ESC: Pause

F1–F7: Camera views

F11: Quit game

F12: Leave match

1–8: Screens/radar

T/Z: Toggle details on/off

FIFA98-Game-Debug.log is only generated when "Diagnostic Log" is enabled in the launcher. Please enable this only for troubleshooting.

The 1998 game uses its own threads, which can only work together reliably when running on a single CPU core.
A memory dump showed that all threads were waiting for one another (deadlock).
Therefore, the "Keep Game Threads on One CPU Core" option (enabled by default) keeps the game's threads on a single core.
The graphics driver is free to use the remaining cores; otherwise, the image may stutter.

IMAGE AND SOUND (LAUNCHER, "ADVANCED SETTINGS")

"4:3 Image with Black Bars": On 16:9 monitors, black bars appear on the left and right. The image is not distorted. Without this option, the image is stretched to fill the entire width.

"Upscale Menus and Videos (HD)": Enabled by default.
Menus, text, the license screen, and videos are available only in 640×480 or 320×240 resolution.
A small neural network running on your graphics card smooths edges and text.
Save-game screens and messages displayed over the gameplay are also smoothed; the actual 3D scene remains unchanged.
Less powerful graphics cards automatically use a more lightweight network.
The process cannot invent missing details, so videos will remain somewhat soft.
This option is not active in windowed mode, without 3D acceleration, or when a fixed 3D resolution that does not match the configuration is selected.
If problems occur (black screen or crash during startup), disable this option first.

"3D Resolution" and "Anti-Aliasing" are set to "Automatic".
The launcher selects the settings based on the memory of the graphics card driving the primary monitor:

4 GB or more: Full monitor resolution, 8x anti-aliasing.

2 GB or more: Full monitor resolution, 4x anti-aliasing; 1280×960 on 4K monitors.

Below 2 GB: Same as above, but with 2x anti-aliasing (including integrated graphics).

The 3D models are actually rendered at this resolution, not merely upscaled.
If performance is poor on a less powerful PC, select "Original (640×480)" and "Off".

True widescreen (16:9 with additional visible content) is not possible with this game.

"Hide 3dfx Logo": Sets 3DfxWatermark = false.

All these values are written to dgVoodoo.conf by the launcher before every game start.
The log (FIFA98-Start.log) shows which settings were detected.

ADDITIONAL LAUNCHER OPTIONS ("ADVANCED SETTINGS")

"Emulate Voodoo Direct Frame Buffer Access" (ForceEmulatingTruePCIAccess):
Default: Off.
No longer required because the game now uses regular Glide functions.

"Force Filtering for Everything": Default: Off.
Otherwise, overlaid text may appear blurry.

"Emulated 3dfx Card": Voodoo 2 / Voodoo 1 / Voodoo Rush.
This selection does not affect the halftime menu. Voodoo 2 is the default.

"CPU Core": The game runs on exactly one core (automatic selection or manual core selection).

Borderless/true fullscreen, V-Sync, texture smoothing, and 2D smoothing: see the launcher menu.

The game also runs reliably without 3D acceleration (software rendering mode).

"Lock Mouse" (default: Off): Keeps the mouse cursor in the corner of the screen.
However, the game needs the mouse for its menus, so only use this as a last resort.
The lock is released as soon as you leave the game window or exit the game.
