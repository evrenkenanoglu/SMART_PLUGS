I am developing a 4-Channel Smart Power Bar (Pro V1). Here is the current project status and technical context. Please use this as the baseline for our discussion.
1. Project Overview
Goal: 220V AC / 20A Total Load Smart Power Bar.
Core: ESP32-DevKitC V4.
Tool: Altium Designer.
Manufacturing: PCBWay/JLCPCB (Turnkey Assembly).
Status: Design Frozen. Schematic verified, Layout complete, BOM finalized. Ready for ordering.
2. Hardware Architecture & Critical Specs
PCB: 2-Layer, 2oz Copper (Required), Blue Solder Mask.
Power Handling: No manual busbars. High-current paths use massive top/bottom polygons with 2oz copper.
Power Input/Output: Switched from Wurth Green to Cixi Kefa KF7.62 Barrier Blocks (Black).
Reason: Higher current rating (24A).
Layout Note: Drill holes enlarged to 1.8mm to fit these pins.
Relay Logic: NPN Low-side switch.
CRITICAL FIX: Transistor Base Resistors (R31-R34) are set to 1kΩ (NOT 10kΩ) to ensure proper saturation for the 72mA relay coil.
3. Finalized BOM (LCSC Sourced)
Relays: Hongfa HF105F-1/005D-1HST (5V Coil, PCB Mount).
Transistors: S8050 (LCSC Part: C2150). Replaced SS8050DBU due to shortage.
Terminals: KF7.62-3P (Input) and KF7.62-2P (Output).
Capacitors:
Electrolytic: Rubycon YXJ (Long Life). Footprint Pitch: 2.0mm.
Ceramic: TDK X7R. Footprint Pitch: 5.0mm.
Buttons: XKB TS-1102-7.3 (7.3mm Height, Through-Hole).
Resistors: Metal Film 1%, all standardized to AXIAL-0.3 footprint.
4. Design Rules & Workflow
Design Rules: Added exception for S8050 Transistor (TO-92) to allow 0.167mm solder mask sliver (Standard rules are 0.254mm).
Automation: I use a Python script (package_gerbers.py) that recursively scans Altium output folders (Gerber, NC Drill, BOM, Pick Place) and zips them for release.