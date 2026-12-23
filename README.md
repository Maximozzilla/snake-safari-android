# NoPop Snake Safari (Android)

A **NoPop** game — *No ads. No popups. Just play.*

An original snake game with a safari twist: steer your snake, munch apples,
mangoes and berries, dodge rocks and logs, and clear **15 levels** across
three lands (Savanna, Jungle, Desert Dusk) — plus an **Endless Safari** mode
for chasing your best length.

## The NoPop promise

- **Free and ad-free** — no ads, ever
- **No popups** during play — progress and score sit in a small corner HUD
- **No accounts, no timers, no energy** — just play
- **Fully offline** — the whole game is one self-contained HTML file

## How to play

- **Swipe** on the board, tap the **arrow pad**, or use keyboard arrows / WASD
  to steer. The snake waits until your first move, so there's no rush to start.
- Eat the **target number of fruit** in the corner HUD to finish a level.
  Every fruit makes you longer; later levels are faster and add more
  rocks and logs.
- Don't hit the **walls, rocks, logs** — or your own tail.
- A **golden mango** appears after your 3rd, 8th and 13th fruit (and every
  8 fruit in Endless) for a few seconds. Grab it for **+50 points**; it
  doesn't count towards the fruit target.
- **Stars:** ★ finish the level · ★★ finish within par time **or** eat a
  golden mango · ★★★ do **both**. Finishing under par also earns a speed
  bonus of 2 points per second to spare.
- **Endless Safari:** no target — survive, grow, and beat your best length
  and score. You speed up a little with every fruit.
- Progress, stars, best scores and the mute setting are saved on the device.
- Space / Esc / P pauses; the ⏸ button does too.

## Build

No Gradle needed — just JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/SnakeSafari-v1.0.apk`, signed with a local debug keystore
(git-ignored; set `KEYSTORE` to use an existing one). Debug-signed builds are
for sideloading/testing, not Play Store release.

- Package: `com.minhas.snakesafari`
- Label: **NoPop Snake Safari** · version 1.0 (code 1)
- minSdk 24 · targetSdk 34 · portrait, fullscreen, keep-screen-on

## Project layout

```
snake-safari-android/
├── README.md · .gitignore · build-apk.sh
└── app/src/main/
    ├── AndroidManifest.xml
    ├── assets/index.html        # the whole game (offline, no external assets)
    ├── java/com/minhas/snakesafari/MainActivity.java   # fullscreen WebView wrapper
    └── res/mipmap-*/ic_launcher.png
```

APKs are best attached to GitHub Releases rather than committed to the repo.
