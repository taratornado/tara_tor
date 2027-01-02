#  FIFA 98: Road to World Cup - Windows-64Bit Installer

## ⬇ Current release: [fifa98_install_windows64bit_1_3_3.zip](https://github.com/taratornado/tara_tor/releases/download/FIFA/fifa98_install_windows64bit_1_3_3.zip)

The download starts right away when you click the link above.

**Other versions:** open the [releases page](https://github.com/taratornado/tara_tor/releases), scroll all the way down to **Assets** and click the ZIP file.

Don't use the green "Code" button: it only downloads this readme, not the installer.

# README - FIFA 98 - Road to World Cup  |  Installer 1.3.2 for Windows 10 / 11 (64-bit)
==========================================================================

Tested on Windows 11 with an NVIDIA RTX 2070 SUPER and a 2560x1440 monitor. Other
graphics cards and Windows 10 have not been tested. If something goes wrong, the log
files help (see below).

WHAT YOU NEED
- Your own FIFA 98 CD as an ISO file (or as a folder with the files from the CD).
  The package does not contain any game files.
- Windows 10 or 11, 64-bit, about 400 MB of free space
- No internet: everything needed is in the package or part of Windows.

NEW IN VERSION 1.3.2
- The 1999 re-release (Europe, 6 languages) now works too. Before, it stopped with
  "initmem - INSUFFICIENT MEMORY TO CONTINUE" because its FIFARTWC.EXE is built differently.
  Tested: the German and the Italian CD from 1997 and this re-release.
- Other editions: the installer and the graphics driver now search the game for the places
  they need. If something is not found, the installer tells you and leaves it unchanged.
  There is no guarantee that every edition works.
- Replays (after goals and instant replay) run smoothly, without judder and without double
  outlines around the players. The speed has not changed.
- Sound in the intro: when the graphics driver switches the monitor to 60 Hz, it now waits
  until the sound device is ready again. This mainly affects sound over HDMI or DisplayPort.

NEW IN VERSION 1.3.1
- Launcher: the choice between the original version and a modified version is described in
  more detail. The game and the graphics driver have not changed.

NEW IN VERSION 1.3
- Smoother picture: the game now calculates 60 instead of 30 steps per second, exactly in
  time with the frames. Before, the camera moved after one, two or three frames, which
  looked jerky when it panned. The speed of the game is unchanged.
- The monitor is set to 60 Hz while you play and set back afterwards (can be turned off
  under "Advanced settings...").
- Mods: in the launcher you can choose whether the original game or a mod starts.

NEW IN VERSION 1.2.1
- The Start menu shortcuts, the entry under "Apps" in Windows and the uninstaller use the
  language you chose during installation (the names used to be German in every case).

NEW IN VERSION 1.2
- dgVoodoo2 and ReShade are no longer needed. The package comes with its own graphics
  driver (glide2x.dll and ddraw.dll), which only uses the Direct3D 11 built into
  Windows. Nothing is downloaded.
- To update an older version, simply install over it (same folder). Saved games, key
  assignments and settings are kept, the dgVoodoo2 and ReShade files are removed.

INSTALLATION
1. Extract the whole ZIP (do not start it from inside the ZIP).
2. Double-click "Install FIFA 98.bat" (or "Install FIFA 98.vbs"). Only the Windows
   security prompt appears (administrator rights are required), then the installer
   window - no other windows.
   The language can be changed at the top right (default: English, or German).
3. Choose the source (ISO file or folder), choose the target folder, click "Install".
4. Then start the game with the "FIFA 98" shortcut.

WHAT THE INSTALLER DOES
- Copies the game files from your CD to the target folder. The old original 16-bit
  setup is not used, it does not run on 64-bit Windows.
- Copies the graphics driver to the game folder. glide2x.dll replaces the 3dfx Voodoo
  card with Direct3D 11 on your graphics card and upscales menus, text and videos.
  ddraw.dll displays the picture when 3D acceleration is turned off.
  The source code is in Treiber\Quelltext, licenses: Treiber\LIZENZEN.txt.
- Sets the registry value  HKLM\SOFTWARE\WOW6432Node\EA SPORTS\FIFA RTWC 98
  "3D Card" = "Voodoo". This is how the game detects the 3dfx card. Users get full
  access to this key because the game opens it with full rights.
- Applies a small compatibility patch to YOUR copy of FIFARTWC.EXE (backup:
  FIFARTWC.EXE.orig). Without it, the game stops on PCs with a lot of RAM with
  "initmem - INSUFFICIENT MEMORY TO CONTINUE": it reads the free memory as a signed
  number, which then becomes negative. The patch limits the reported value to 128 MB.
  This has nothing to do with copy protection.
- Fixes bugs the game has on today's PCs (FIFARTWC.EXE and EACSND.DLL, backups:
  *.orig). Every location is checked first. If your edition of the game does not match,
  the file concerned stays unchanged and a message appears:
    Pitch        flickering stripes and dark wedges on the playing field
    Sound        dropouts (the sound was written too shortly before playback)
    Frame rate   stuttering (the graphics driver had to share a CPU core with the game)
    Pause menu   trails of the mouse pointer, entries highlighted twice
    Mouse        the pointer position now matches the size of the picture on the monitor
    Videos       black lines (because of a number overflow, the game took fast PCs for
                 very slow ones and left out every other line)
- Gives the game folder write access (options and saved games are stored there).
- Builds the launcher (FIFA98-Start.exe) with the compiler that is already part of
  Windows, and creates shortcuts.

THE LAUNCHER
- "Play": mounts the ISO automatically (if one is entered), starts the game, and
  unmounts the ISO again after the game.
- There is nothing to set up: the best settings are active by default (fullscreen,
  smooth 3D players, sharp text, videos without scanlines), adapted to your graphics
  card. The main window shows whether this is still the case.
- "Which version would you like to play?": original or mod, see the section MODS.
- "Advanced settings...": separate window with all the options described further below.
  "Restore best settings" resets everything.
- "Set up controller and keys...": see the next section.

MODS
- IMPORTANT: I was not able to test modified versions and fan patches (mods) very much. A
  mod may work without any problems, but errors or crashes are also possible. It is up to
  the modder to make sure that their mod works with my version.
- In the launcher, click "Modified version" and choose the folder of the mod, then "Play".
  The mod must be extracted. Its folder contains folders such as COMMON, FEPACK, INGAME.
- "Original version" is always selected when the launcher opens. The folder of the mod is
  remembered.
- Nothing is copied or overwritten: the game reads the files that exist in the mod
  directly from its folder, and all others from the original. So do not delete or move
  the folder of the mod while you use it.
- Each mod has its own saved games and options (folder USER-Mods in the game folder). The
  saved games of the original are not touched.
- If the mod only contains English names and texts, the game starts in English with it.
- Mods that come with their own FIFARTWC.EXE or DLL files: these files are not used.
- Tested with "FIFA 98 Mod 2022-2023" by dLoad87. The mod is not part of the package.

CONTROLLER AND KEYS
- Defaults (Xbox gamepad / keyboard):
    Pass / switch player          A                      S
    Shoot / light tackle          B                      D
    Cross / slide tackle          X                      A
    Sprint                        RB                     W
    Special move 1                LB                     Ctrl
    Special move 2                LT                     Alt
    Menu / pause                  Start                  Esc
    Run                           D-pad, stick           Arrow keys
    Extra button Q                Y                      Q
    Extra button E                RT                     E
  The game also knows Q and E as action keys.
- A connected gamepad is detected automatically and set up like this. On gamepads that
  are not Xbox gamepads the buttons may be in different places: simply change them.
- To change: click "Change gamepad" (left) or "Change keyboard" (right), then the action
  (e.g. "Sprint"), then press the new button or key. If it was already used for another
  action, it is removed there ("not assigned"). Finally click "Save" or "Close without
  saving".
- To test: press a button on the gamepad, the matching action lights up green.
- In the game, on the controller selection screen, press left or right to choose your
  team. A keyboard is shown there because the launcher translates the gamepad into
  keys. It is best to leave controller configuration 1 selected there.
- The game detects further gamepads (players 2 to 4) by itself. Their buttons cannot be
  changed in the launcher.
- Changed keyboard keys apply to the whole game, including when typing names.

IF SOMETHING DOES NOT WORK
- Black screen or crash in 3D mode: in the launcher, under "Advanced settings...", first
  turn off "Upscale menus and videos (HD)", then try windowed mode.
- Message "OPEN FAILED ON ...:\common": there is an old INSTALL.DAT in the game folder.
  Delete the file or run the installer again (it removes the file automatically).
- The game asks for a CD in a CD drive when it starts. For this, the launcher mounts
  your ISO as a virtual CD drive and writes a matching INSTALL.DAT before every start
  (language + drive letter). The ISO must be entered in the launcher for this.
  Starting FIFARTWC.EXE directly only works with the CD inserted, or with the ISO
  already mounted plus a matching INSTALL.DAT.
- Only software mode: check the 3D acceleration box in the launcher.
- The gamepad does not respond in the game: on the controller selection screen, press
  left or right until the keyboard is next to your team.

LOG FILES (please include them when reporting problems)
- %TEMP%\FIFA98-Installer.log  and, after the installation, FIFA98-Installer.log
  in the game folder.
- The log files of the launcher, the graphics driver and the game are listed under
  "Troubleshooting" below.

UNINSTALLING
- Windows Settings > Apps > "FIFA 98 - Road to World Cup", or the shortcut
  "Uninstall FIFA 98" in the Start menu. This also deletes saved games.
- If you installed in German, the names are "FIFA 98 - Die WM-Qualifikation" and
  "FIFA 98 deinstallieren".
- Only files that belong to FIFA 98 are removed (list: FIFA98-Files.txt in the game
  folder). Other files in the same folder are kept.
- If the chosen target folder already contains other files, the installer uses the
  subfolder "FIFA 98".
- Installed with version 1.0? Then do NOT uninstall it directly: the old uninstaller
  deletes the whole folder. Install this version into the same folder first.

BACKGROUND (from analysing the CD)
- Game: FIFARTWC.EXE (32-bit, 1997 and 1999 differ), uses DirectDraw and WinMM joystick, and
  loads 3dfx Glide 2.x (glide2x.dll) by itself when needed.
- 3dfx is activated by the registry value "3D Card" (Voodoo / Voodoo Rush).
- The command line option "-no3dx" turns 3D off (the launcher uses it when 3D is off).
- The file AUDIO\PHRS\PHRS.PBK (about 50 MB) is copied directly from your ISO.


TROUBLESHOOTING: BLACK SCREEN / FREEZES
- These files are written to the game folder:
    FIFA98-Start.log        what the launcher did (options, CD drive, start, end)
    FIFA98-Grafik.log       messages of the graphics driver (card, resolution, errors)
    FIFA98-Grafik2D.log     the same without 3D acceleration
    FIFA98-Mod.log          files the game has read from the mod
    FIFA98-Game-Debug.log   messages of the game itself (graphics and start-up steps)
  In the launcher: "Advanced settings...", then "Open log files...".
- Emergency: Ctrl+Alt+F12 closes the game immediately (as long as Windows still accepts
  keys). If the game does not respond for 20 seconds, the launcher closes it.
- According to the original README, the game blocks Alt-Tab in 3D mode. During a freeze
  this can also block the Task Manager. With 3D acceleration turned off, the game starts
  with -no3dx and without this block.
- Try in this order: 1) HD off, 2) windowed mode on, 3) 3D off. After each step, look at
  FIFA98-Start.log and FIFA98-Grafik.log.
- Game keys (original README): ESC pause, F1-F7 cameras, F11 quit the game, F12 leave
  the match, 1-8 screens/radar, T/Z details on/off.
- FIFA98-Game-Debug.log is only written if "Debug log" is ticked in the launcher. Please
  turn it on only for troubleshooting.
- The game (1998) uses several threads that only work together safely on one processor
  core. A memory dump showed all threads waiting for each other (deadlock). The option
  "Keep the game threads on 1 CPU core" (default: on) therefore keeps the threads of the
  game on one core. The graphics driver may use the other cores, otherwise the picture
  stutters.


PICTURE (launcher, "Advanced settings...")
- "Keep 4:3 picture with black bars": on 16:9 there are black bars on the left and right,
  the picture is not distorted. If it is not ticked, the picture is stretched to the
  full width.
- "Upscale menus and videos (HD)": default: on. Menus, text, the license screen and
  videos only exist in 640x480 or 320x240. A small neural network on the graphics card
  smooths edges and text. The score and messages shown over the match are smoothed too,
  the 3D scene itself stays unchanged. Weaker cards automatically get a lighter network.
  It cannot invent missing details, so the videos stay a little soft. Not active in
  windowed mode, without 3D, or with a fixed 3D resolution that does not fit.
  If there are problems (black picture, crash at the start), turn this off first.
- "3D resolution" and "Anti-aliasing" are set to "Automatic". The launcher chooses by the
  memory of the graphics card that drives the main screen:
    4 GB or more   full monitor size, anti-aliasing 8x
    2 GB or more   full monitor size, anti-aliasing 4x; 1280x960 on 4K monitors
    less           as with 2 GB, anti-aliasing 2x (also for onboard graphics)
  The players are really rendered in this resolution, not upscaled.
  If the game does not run smoothly on a weak PC: choose "Original (640x480)" and "Off".
- Real widescreen (16:9 with more of the pitch visible) is not possible with this game.
- The launcher writes all these values to FIFA98-Grafik.ini before every start.
- The game runs at 60 frames per second, as with a real 3dfx card. It is designed for
  this rate.
- "Set the monitor to 60 Hz while playing": default: on. On monitors with for example 100,
  144 or 165 Hz, 60 frames cannot be spread evenly, so the picture jerks slightly. When
  the game ends, Windows restores the previous refresh rate, even after a crash of the
  game. Not used in windowed mode or without 3D.
- Network and modem games still use 30 steps per second, so that all computers stay in
  step.

MORE LAUNCHER OPTIONS ("Advanced settings...")
- "Force filtering for everything": default: off. It makes on-screen text blurry.
- "CPU core": the game runs on exactly one core (automatic or your choice).
- Fullscreen is always borderless, the Windows resolution is not changed (only the
  refresh rate, see above).
- The game also runs without 3D acceleration (software mode).
- "Lock mouse" (default: off): parks the mouse in the corner of the screen. The game
  needs the mouse for its menus, so use this only as a last resort. The lock ends as
  soon as you leave the game window or quit the game.


