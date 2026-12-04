# F-14 Coastal Intercept (Unity HDRP)

A playable F-14 Tomcat coastal-intercept fighter jet game built in **Unity 2022.3.40f1 (HDRP)** by **MiniMax M4**, featuring volumetric clouds, dynamic variable-sweep wings, working flight control surfaces, retractable landing gear, radar lock-on with rail-launched missiles, cannon fire, free-look camera, and an island airfield for takeoff and landing.

## Downloads

Go to the **[Latest Release](https://github.com/lassebindependentresearch-byte/f14-coastal-intercept/releases/latest)** to download:

### 1. Playable Build — Linux x64 (No Unity Required)
Download **`F14-Coastal-Intercept-Linux.zip`**, unzip it, and run:
```bash
chmod +x F14Game.x86_64
./F14Game.x86_64
```

### 2. Full Unity Project — Windows / macOS / Linux
Download **`F14-Coastal-Intercept-Unity-Project.zip`** (clean `Assets/`, `Packages/`, and `ProjectSettings/` — no `Library/` cache bloat):
1. Install **Unity Hub** and **Unity `2022.3.40f1`** (HDRP and required packages are auto-resolved via `Packages/manifest.json`).
2. Unzip `F14-Coastal-Intercept-Unity-Project.zip`.
3. In Unity Hub, click **Add → Add project from disk** and select the unzipped `f14-coastal-intercept` folder.
4. Open `Assets/Scenes/F14Game.unity` and press **Play**, or use **File → Build Settings** to build for Windows, macOS, or Linux.

## Controls

| Key | Action |
|---|---|
| `W` / `S` or `Up` / `Down` | Pitch (`S` pulls up) |
| `A` / `D` or `Left` / `Right` | Roll |
| `Q` / `E` | Rudder & nose-wheel steering |
| `Shift` / `Ctrl` | Throttle up / down (hold `Shift` to accelerate to 150 kt for takeoff) |
| `Space` | Fire missile |
| `F` or `Left Mouse` | Gun |
| `Tab` | Cycle missile type |
| `G` | Toggle landing gear |
| `B` | Speed brake (hold) |
| `X` | Wheel brakes (hold) |
| `V` | Wing sweep mode |
| `C` | Switch camera |
| `Right Mouse` | Free-look camera |
| `R` | Restart |
| `P` / `Esc` | Pause |
| `H` | Toggle in-game controls help |
