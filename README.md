LLUNA UI Menu Template

Modern, sleek, and free GameSense-inspired desktop overlay UI template built with C# & WPF.

.NET 10
WPF
UI Only

Preview
<img width="728" height="595" alt="image" src="https://github.com/user-attachments/assets/5a9bcc4e-20dc-4654-8010-73b7c7e16b86" />



Features
Modern Dark GUI — Classic beveled multi-layer border, subtle carbon-weave surface, rainbow top accent line, draggable & resizable frame, smooth open/close animations, and customizable accent color.
7 Sidebar Tabs — Aimbot, Agents & Utility, Triggerbot & FOV, Visuals & ESP, Miscellaneous, Skins, and Match / Lobby.
Visual Skin Changer — 18 weapons and 58 skins with category tabs, live search, variant/level editor popup, and automatic skins/ image loading (.png / .jpg / .jpeg) with vector fallback.
Live Previews & Overlay Visuals — Interactive ESP preview, scaled crosshair & FOV preview, customizable FOV circle (Solid / Dashed / RGB / Filled), center crosshair, animated background particles (Snow / Constellation / Off), dim backdrop, watermark, and optional Keybinds HUD.
Custom Cursor & 0ms Follow Ring — Embedded imlec.cur applied across all windows, controls, and popups, paired with a zero-latency cursor-following circle with configurable color & opacity.
Loader & System Tray — Animated cosmetic loader window with preview or window-attach mode, global toggle hotkey (default INSERT), and quick system tray controls.
Presets & Settings — Save, load, and reset configuration presets, adjust menu opacity, and toggle Hide from OBS (screen-capture exclusion).
Getting Started
Requirements
Windows 10 / 11
.NET 10 SDK (Windows Desktop)
Build
powershell
git clone https://github.com/<d3xter-develop>/LLUNA-Cheat-Menu-Template.git
cd LLUNA-Cheat-Menu-Template
dotnet build -c Release

The compiled executable will be in:

text
bin/Release/net10.0-windows/GameSenseMenu.exe

Place optional weapon/skin PNGs inside the skins/ folder using the format <weapon>_<skin>.png (e.g. vandal_kuronami.png).

Disclaimer

This repository is strictly a UI-only interface template created for design and educational purposes. It contains no game modification, memory reading/writing, hooks, or injection functionality.
