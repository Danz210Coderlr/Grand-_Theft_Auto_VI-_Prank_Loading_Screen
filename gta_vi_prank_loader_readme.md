# GTA VI Prank Loader (`game_scarlett_master.exe`)

A convincing **Grand Theft Auto VI** early-build/recompiler prank launcher built with Python, Pygame, and OpenCV. Designed to trick friends and family into thinking you have a leaked Xbox Series X (`Scarlett`) build running on PC—complete with a Rockstar loading screen, Chapter 1 gameplay (up to Brian and Jason on the boat), a live fake debug/recompiler overlay, and a realistic shader crash at the end.

---

## How the Prank Works

1. **Disguised Asset Archive (`.rpf`):**  
   The script loads a renamed `.zip` file (`media.rpf`) containing your gameplay video and audio, extracting them silently to a temporary folder at runtime so nothing looks suspicious in the directory.
2. **Convincing Window & Branding:**  
   Launches a `1280x720` window titled `game_scarlett_master.exe` with a custom-drawn generic executable icon (replacing the default Pygame snake icon).
3. **Fake Recompiler Debug Overlay (`Sumpa's Recompiler`):**  
   Overlays live telemetry on top of the footage to sell the illusion of a real Xbox-to-PC static recompiler:
   - **Simulated FPS & Frame Drops:** Smoothly fluctuates between `22` and `49 FPS` with periodic, realistic stutters dipping down to `6–15 FPS`.
   - **Stalled Render Progress:** Climbs steadily and locks at `87%`.
   - **Shader Translation Counter:** Counts up from `12,999` to `25,948 / 26,503` (`D3D12.X TO VULKAN`).
   - **Fake Stream Cells:** Displays `mission_prologue_dtabse.cut`, `mission_prologue_clip.ycd`, and `mission_prologue_audio.awc`.
4. **The "Crash" Punchline:**  
   Right as the footage ends (e.g., at the Chapter 1 boat scene with Brian and Jason), the window closes and triggers a native Windows error popup:
   > **Error - Sumpa's ReCompiler**  
   > `Failed to convert shader from D3D12.X to VULKAN. For More Details Check The Command Prompt`

---

## Requirements

- Python 3.8+
- `pygame`
- `opencv-python`
- `tkinter` (included with standard Python installations on Windows)

Install the dependencies:
```bash
pip install pygame opencv-python
```

---

## Setup & Folder Structure

1. Prepare your footage (e.g., Rockstar loading screen + Chapter 1 boat gameplay) as a video file (`.mp4`, `.avi`, `.mov`, or `.mkv`) and its matching audio track (`.mp3`, `.wav`, or `.ogg`).
2. Compress both files into a standard `.zip` archive.
3. Rename the archive to **`media.rpf`**.
4. Place `media.rpf` either directly next to `Loader.py` (or the compiled `.exe`), or inside a `Data3/` subfolder:

```text
GTA_VI_Build/
├── Loader.py          # (or compiled game_scarlett_master.exe)
└── Data3/
    └── media.rpf      # Renamed .zip containing 1 video + 1 audio file
```

---

## Running the Loader

```bash
python Loader.py
```

### Optional: Compiling to an `.exe` (Recommended for the Prank)
To make it look even more legitimate on a friend's PC, bundle `Loader.py` into a standalone executable using PyInstaller:

```bash
pip install pyinstaller
pyinstaller --onefile --noconsole --name "game_scarlett_master" Loader.py
```

Move `game_scarlett_master.exe` out of the `dist/` folder and place it next to `media.rpf` (or your `Data3/` folder).

---

## Configuration

You can tweak the fake telemetry and window settings at the top of `Loader.py`:

| Constant | Default | Description |
| :--- | :--- | :--- |
| `WINDOW_WIDTH` / `WINDOW_HEIGHT` | `1280` / `720` | Window resolution |
| `MAX_DURATION_MS` | `60000` | Duration (ms) used to pace the shader counter and render % |
| `SHADER_START` / `SHADER_END` | `12999` / `25948` | Starting and ending shader compilation numbers |
| `SHADER_TOTAL` | `26503` | Total shader count displayed |
| `RENDER_CAP_PERCENT` | `87` | Percentage where the fake render progress stalls |

---

## Disclaimer

This project is strictly a harmless prank for entertaining friends and family. It does not contain any actual Rockstar Games assets, executables, or leaked code.