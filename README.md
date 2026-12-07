# DEAD BOLT

**Three locks. One way out.**

A bad homage to Resident Evil that takes about 5 minutes to beat. It has speedrun mechanics baked into it: a run
timer, splits for every key and puzzle, and end-of-run stats. Comedy ensues, presumably.

## Download

Go to **[Releases](../../releases)** and grab the zip for your computer.

### Windows: `DeadBolt-v3.0-windows.zip`

1. Unzip the whole folder anywhere (don't run it from inside the zip).
2. Double-click `DeadBolt.exe`.
3. Windows will probably say "Windows protected your PC", because the game isn't code-signed. Click **More info**, then **Run anyway**.

Windows 10/11, 64-bit, and a graphics card that supports Vulkan.

### Mac: `DeadBolt-v3.0-mac.zip`

1. Unzip it. You get a folder called `Dead Bolt`; keep everything inside it together.
2. Double-click `Play Dead Bolt.command`. macOS says it can't verify the file: click **Done**.
3. Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to the message about `Play Dead Bolt.command`. (On macOS 14 or older: right-click the file, choose **Open**, then **Open**.)
4. A Terminal window opens and the game starts. Leave that window open while you play.

After the first time, just double-click `Play Dead Bolt.command`. Intel Macs on macOS 11 or newer, Apple Silicon Macs on macOS 13 or newer.
The Mac version hasn't been tested on a real Mac yet. If it doesn't start, the launcher writes `dead-bolt-log.txt` in the `Dead Bolt` folder: please send it in.

## Controls

WASD move · mouse look · right mouse aim · left mouse fire · R reload · mouse wheel switch gun · B fire mode ·
Shift sprint · Space jump · F flashlight · E use/open · Tab inventory · H hide controls · Esc pause

## Versions

- **v3.0**: a new creature, the Reaper, much faster and relentless; faster dogs that crash in through the windows; every enemy attacks 25% faster; dying adds 45 seconds to your time.
- **v2.0**: a puzzle in each wing, two new enemies (the Ballast and zombie dogs), harder hits, a map, seven speedrun splits, all-new sound, and a Mac version.
- **v1.0**: the version from the stream. Three keys, one mansion.

## Disclaimer

This game was vibecoded by an idiot (me). It is provided as-is, with no warranty and no liability of any kind.

Claude has performed a self-audit of the code and assures me of the following: no network code at all, so it can't
"phone home" or send reports about anything; it doesn't collect any personal or sensitive information; and the only
files it writes are its own saves, best times, and logs, in one folder on your PC
(`%APPDATA%\Godot\app_userdata\Dead Bolt` on Windows, `~/Library/Application Support/Godot/app_userdata/Dead Bolt` on a Mac).

On a Mac, the launcher also removes the download block from the game folder, signs the game for that Mac, and writes
`dead-bolt-log.txt` in the game folder. If the game fails to start, that log includes the Mac's crash report and
system messages about the game, so it can be sent in. It stays on your Mac unless you send it.
