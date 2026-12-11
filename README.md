# AutoFishing 26.2 — client-side prototype

A Fabric client mod prototype for the server-specific fishing timing minigame shown in the supplied screenshot.

## Controls
- **F8**: enable/disable automation.
- **F7**: toggle console debug messages.

## Important prototype limitations
- This is a first-pass image detector, not yet a verified release. The server's custom UI can use different colors, positions, or cursor styles depending on resource packs, GUI scale, window size, and shaders.
- It uses `java.awt.Robot` to capture the desktop and send a real right-click. Minecraft must be the active window; the game should not be minimized. Some operating systems / Java builds may restrict desktop automation.
- The first-pass detector is tuned for a 1920×1080 desktop and GUI Scale 3: it first searches for the long orange/cyan minigame bar, then checks green ticks and the gold cursor only near that bar. The supplied reference image is not a native 1920×1080 capture, so thresholds still require in-game validation; use F7 console logs during testing. Do not leave it unattended until tested.
- It casts once when enabled, clicks at most once per detected minigame round when the detected marker appears inside the green interval, then waits for the minigame to disappear before attempting the next cycle. If the server's minigame has a different start/result sequence, the state logic must be adjusted.
- It does not bypass server anti-cheat. Check the server rules before using automation.

## Build requirements
- Minecraft Java **26.2**
- Fabric Loader **0.19.3 or newer**
- Java / JDK **25**
- Gradle wrapper distribution **9.5.1**
- Fabric Loom **1.17**
- Fabric API **0.161.1+26.2**

The build environment used to prepare this project had Java 21 and no network access, so a compiled and verified JAR could not be produced here. Build it on a machine with JDK 25 and internet access after adding a Gradle 9.5.1 wrapper, or open the project in IntelliJ IDEA and let it import Gradle.

## Build
From this folder, with Gradle 9.5.1 available:

```bash
gradle build
```

Output JAR should be in `build/libs/`.

## Install
Copy `build/libs/autofishing-0.1.0.jar` to the client's `.minecraft/mods` folder. Install a matching Fabric API for Minecraft 26.2 as well.
