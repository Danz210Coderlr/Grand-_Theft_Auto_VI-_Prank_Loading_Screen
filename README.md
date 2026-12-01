# GTA VI Prank Loader (`game_scarlett_master.exe`)

A convincing **Grand Theft Auto VI** early-build/recompiler prank launcher built with Python, Pygame, and OpenCV. Designed to trick friends and family into thinking you have a leaked Xbox Series X (`Scarlett`) build running on PC—complete with a Rockstar loading screen, Chapter 1 gameplay (up to Brian and Jason on the boat), a live fake debug/recompiler overlay, and a realistic shader crash at the end.

---
# Danz210Coderlr OR Sumpagekker IS Mr. Havish Waghmare | He Is The Person Behind This Project! Thanks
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
## Running the Loader

```bash
game_scarlett_master.exe
```
## Disclaimer

This project is strictly a harmless prank for entertaining friends and family. It does not contain any actual Rockstar Games assets, executables, or leaked code.
