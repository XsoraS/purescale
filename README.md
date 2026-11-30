<div align="center">

# PureScale

**Upscaling & frame generation for Minecraft — no ReShade required.**

![Version](https://img.shields.io/badge/version-1.3.6-72a7ff?style=flat-square)
![Minecraft](https://img.shields.io/badge/Minecraft-1.3.2_to_26.4-67b96b?style=flat-square)
![Loaders](https://img.shields.io/badge/loaders-Fabric_%2F_Quilt_%2F_NeoForge_%2F_Forge-d6b26b?style=flat-square)
![Platform](https://img.shields.io/badge/native_runtimes-Windows_x64-555555?style=flat-square)

[Download Mods](https://github.com/XsoraS/purescale/tree/main/mods) · [Native Runtimes](https://github.com/XsoraS/purescale/releases/tag/dlss_fsr_fg_neural_rendering) · [Discord](https://discord.gg/XgH4EpyPD2) · [Showcase Video](https://www.youtube.com/watch?v=xIIHwB45ZEw)

</div>

---

**PureScale** renders Minecraft's 3D world at a lower internal resolution (or higher for SSAA) and reconstructs it to your display's native resolution. The HUD, menus, inventory text, and icons stay native so the UI always remains crisp.

- **Built-in upscalers & frame generation** work out of the box with no extra downloads.
- **PureScale Modern** adds native **NVIDIA DLSS Super Resolution / DLAA**, **DLSS Frame Generation**, **AMD FSR 4.1**, and experimental **Neural Rendering** directly through the mod's native runtimes.

> **Tip:** Start with the **Quality** preset and play. PureScale shines most when your GPU is the bottleneck — especially at 1440p/4K or with heavy shader packs.

---

## Installation

1. Download the matching JAR for your Minecraft version and mod loader from [mods](https://github.com/XsoraS/purescale/tree/main/mods) and place it in your instance's `mods` folder (make sure required loader dependencies such as Fabric API are installed if needed).
2. Launch Minecraft and press **F9** to open the PureScale menu.
3. Pick an upscaler:
   - **Built-in modes** work immediately.
   - **Native modes (DLSS / FSR 4.1 / Neural Rendering)** require the native runtimes. Click **Get** in-game to download them automatically, or install them manually below.
4. Restart Minecraft after the runtimes finish installing.

---

## Native Runtimes (Windows x64)

### Recommended: All-in-One Bundle

Download everything (DLSS SR/DLAA, DLSS FG, FSR 4.1, and experimental Neural Rendering) in a single archive:

- [**Download PureScale Natives All-in-One (Windows x64 ZIP)**](https://github.com/XsoraS/purescale/releases/download/dlss_fsr_fg_neural_rendering/PureScale-Natives-AMD-NVIDIA-Windows-x64.zip)

### Individual Packages (also used by in-game **Get**)

| Runtime | Direct download |
| :--- | :--- |
| **DLSS Super Resolution** | [Download DLSS SR for Windows x64](https://github.com/XsoraS/purescale/releases/latest/download/purescale-modern-dlss-win64.zip) |
| **DLSS Frame Generation** | [Download DLSS SR + FG for Windows x64](https://github.com/XsoraS/purescale/releases/latest/download/purescale-modern-dlss-fg-win64.zip) |
| **FSR 4.1** | [Download FSR 4.1 for Windows x64](https://github.com/XsoraS/purescale/releases/latest/download/purescale-modern-fsr41-win64.zip) |
| **Neural Rendering** *(experimental)* | [Download experimental NR runtime for Windows x64](https://github.com/XsoraS/purescale/releases/latest/download/purescale-modern-dlss-nr-win64.zip) |

### Manual installation

1. Download the All-in-One ZIP (or the specific runtime ZIP you need) from above or from the [release page](https://github.com/XsoraS/purescale/releases/tag/dlss_fsr_fg_neural_rendering).
2. Open your Minecraft instance folder and locate `purescale_natives` (create it if it does not exist).
3. Extract the contents of the ZIP into `purescale_natives`, keeping all subfolders intact.
4. Restart Minecraft.

See [NATIVE-PACKAGES.md](NATIVE-PACKAGES.md) for the exact file layout, or browse [all releases](https://github.com/XsoraS/purescale/releases) if you need an older package.

---

## Native Feature Requirements

| Feature | Requirements |
| :--- | :--- |
| **DLSS Super Resolution / DLAA** | Compatible NVIDIA RTX GPU, native runtime, OpenGL backend |
| **DLSS Frame Generation** | Compatible NVIDIA GPU & driver, native runtime *(backend support varies by build)* |
| **FSR 4.1** | Compatible AMD Radeon GPU, native runtime |
| **Neural Rendering** | Optional experimental feature; requires compatible hardware & native runtime |

- Native runtimes currently target **Windows x64**.
- Unsupported modes automatically fall back to a built-in upscaler. Selecting a native mode does not guarantee it is active — check the in-game status indicator and log if the image looks unchanged (e.g., DLSS SR may fall back on Vulkan).
- **Neural Rendering** is experimental and does not represent full DLSS 5 support. **FSR 4.1** output is still undergoing Radeon hardware validation.

---

## Troubleshooting

If something looks wrong or a native mode isn't activating:

1. Verify your **Minecraft version**, **mod loader**, and **renderer/backend**.
2. If you use shaders, test the same scene once **without shaders** to isolate the issue.
3. Check the selected backend and runtime status inside the **F9** panel.

When reporting an issue on [Discord](https://discord.gg/XgH4EpyPD2) or GitHub, please include:
- Minecraft version & mod loader
- GPU model & driver version
- PureScale settings (a screenshot of the **F9** menu helps a lot)
- Relevant `latest.log`

---

## License

PureScale's original work is released under [CC0 1.0](LICENSE.md). NVIDIA and AMD runtime binaries retain their respective licenses — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and the [licenses](licenses) directory for details.
