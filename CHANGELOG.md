# Changelog

All user-facing updates and release notes for NAUQ Arch3D are documented here.

---

## [1.11.0] - 2026-12-07

### New Features
- **FPS Walkthrough**: Interactive first-person walk/fly navigation with floor & stair following and quick Scene capture.
- **Stone Ledge Tool**: Eyedropper + 1-click stone ledge and coping extrusion.
- **Borderless Minimalist UI & 3D Preview**: Compact floating panels with real-time 3D previews directly in the viewport.
- **Bilingual Interface (`VI | EN`)**: Instant Vietnamese / English language switching.
- **In-App Bug Reporter**: Submit bug reports directly inside SketchUp.

### Improvements
- **Faster Startup & Progress**: On-demand tool loading and non-blocking status-bar progress.

---

## [1.10.0] - 2026-11-30

### New Features
- **New 3D Door & Window Generator**: Generates sharper doors and windows (swing, 2-track sliding, awning, arched, and fixed glass) at any size without distorting frame profiles.
- **Auto Door Placement Improvements**: Prioritizes sliding doors on wide openings and supports batch door creation from selected walls.
- **Walls-Only Build Option**: Added a checkbox in the 3D Build dialog to build walls and openings without generating 3D doors, plus integrated CAD layer/block settings in the same window.
- **Mirror & Glass Reflection Tool**: Added a tool to apply realistic reflections onto mirror or glass faces with adjustable opacity (1-100%).
- **Modular Staircase Steps**: Separated stair steps into reusable components so you can change step materials across the whole stair at once.
- **2K QHD Viewport Snapshot**: Simplified the 3D Snapshot tool to capture directly at 2K resolution to your clipboard.
- **Updated Toolbar Icons & Info Dialog**: Refreshed the toolbar icon set and replaced the Settings icon with a cleaner Info & Update window.

### Improvements & Bug Fixes
- Improved DWG import, wall/opening detection accuracy, and exterior door orientation.
- Improved Resize Tool synchronization with surrounding walls.
- General performance optimizations and stability fixes.

---

## [1.9.16] - 2026-09-28

### Performance & Usability
- **Instant DWG Import**: Background pre-warming of SketchUp's native CAD importer eliminates the initial loading freeze on first import.
- **In-App Auto-Update & Progress Display**: Seamless update checking and one-click downloading with real-time progress bar directly inside Settings Dialog.
- **Dynamic Block Detection**: Restored seamless detection and 3D generation for dynamic CAD door blocks with arch swings.

### Geometry & Architecture
- **Trimble Signed Extension Loading**: Fixed startup load failure on Trimble-signed releases by ensuring encrypted `.rbe` modules decrypt and initialize cleanly without extension mismatch.
- **Jamb & Lintel Alignment**: Opening tops and lintels automatically straighten to a clean rectangular cross-section even when jambs connect to columns or offset walls.
- **Precision Tolerance**: Calibrated door opening tolerances to prevent false-alarm positioning warnings on 90-degree door swing variants.
- **Enhanced Diagnostics**: Clear status indicators during drawing analysis to help verify detected door and window counts.

---

## [1.9.14] - 2026-09-24

### Rebranding & New Identity
- Extension officially renamed to **NAUQ Arch3D** (`nauq_arch3d`).
- Upgraded installer package to Trimble SketchUp extension standards.

### Door & Window Enhancements
- **Real Aluminum Profile Thickness**: Door leaf thickness now automatically adapts to the actual dimensions of your selected aluminum profile (Slim systems, Xingfa systems, or standard profiles).
- **Accurate Frame Rebate Fitting**: Door leaves now sit flush against the standard 20mm frame rebate, ensuring seamless alignment with outer frames.
- **Glass Centering**: Window and door glass panels are automatically centered along the leaf thickness.
- **Consistent 3D Preview**: Hardware positions (handles, locks, hinges) on front, back, or center faces now match 1:1 between the interactive 3D preview window and the 3D model in SketchUp.
- **Window Sill Preservation**: 4-sided window frames now maintain proper lower sills matching floor elevation.
