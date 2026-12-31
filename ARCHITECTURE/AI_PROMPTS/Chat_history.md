🚀 PROJECT HANDOVER: 4-Channel 20A Smart Plug
Status: Design Active (Logic Updated to Discrete SMD / Power Verified)
PCB Spec: 2-Layer, 2oz Copper (70µm), Blue Solder Mask.
1. Electrical Logic & Schematic (Current State)
Controller: ESP32-DevKitC V4.
IO Expansion: MCP23017-E/SS (SMD SSOP-28) handling Button Inputs and Relay Outputs via I2C.
Relay Driver Logic (Discrete):
Switching: SS8050 NPN Transistors (SOT-23).
Protection: 1N4148W Flyback Diodes (SOD-123) across Relay Coils.
Base Resistors: 1kΩ (0805 SMD).
Power Supply:
Module: HLK-10M05 (10W / 2A). Correctly sized for 4x Relays.
Logic Regulator: AMS1117-3.3 (3.3V LDO) for ESP32/MCP23017.
Protection: F1 (Fuse) + RV1 (MOV) on AC Input.
2. High Current & Power Path (The "20A" Spec)
Relays: Hongfa HF105F-1/005D-1HST (High Power Industrial).
Connectors:
Logic AC Input: KF7.62-3P (J1). Powers the HLK-10M05 only.
Load Switching: 8x Faston Tabs (Part 726386-2).
Wiring: Polygon Pours required between Relay Pins and Tabs.
Routing Strategy:
AC Lines: NO TRACES. Must use Solid Copper Polygons with Solder Mask Openings (Busbar approach).
Isolation: Minimum 3.0mm air gap between High Voltage AC and Low Voltage DC.
3. Component Form Factor Changes
Resistors: Now 0805 SMD (Easier for automated assembly, cleaner look).
Transistors: SOT-23-3 (SMD).
Diodes: SOD-123 (SMD).
Capacitors:
Ceramic: Through-Hole (Pitch 5.0mm).
Electrolytic: Through-Hole (Rubycon logic).
4. Validated Design Rules (2oz Copper)
These rules are calculated for 2oz Copper to handle the loads defined in your Peak Data analysis.
Net Function	Load (Peak)	Recommended Width Rule	Notes
AC_LOAD_20A	30.0 A	POLYGON + SOLDER	CRITICAL: Do not route with traces. Fill the area.
DC_MAIN_5V	1.7 A	0.80 mm	Main rail from HLK-10M05.
DC_3V3_RAIL	0.6 A	0.40 mm	Output of AMS1117 to ESP32.
DC_RELAY_GND	0.9 A	0.60 mm	Return path for all 4 relay coils.
DC_SIGNAL	0.05 A	0.25 mm	Standard logic (I2C/GPIO).
5. Pending Tasks / Checks for Next Session
Diode Check: Verify 1N4148W (300mA continuous) is robust enough for the HF105F coil kickback. (Usually fine, but 1N4007 is safer for big relays. We will stick with 1N4148W if space is tight, but ensure thermal relief).
Polygon Pours: Ensure the AC side polygons are drawn and the solder mask is opened on top.
Placement: Confirm HLK-10M05 (PS1) distance from KF7.62 (J1) is sufficient for screwdriver access (P&P data suggests they are spaced okay now).
Documentation: Regenerate the Markdown Engineering Report with the new Discrete Transistor logic data.