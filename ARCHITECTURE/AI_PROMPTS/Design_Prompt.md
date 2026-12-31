# PCB DESIGN AI PROMPT

A PCB Design for a Professional Product of smart switches or plugs (power bar).

{NUMBER_OF_OUTPUTS} = 4

## HW Requirements

- ESP32 with 8 MB Flash
- MCP23x17 IO expander
- {NUMBER_OF_OUTPUTS} Buttons
- {NUMBER_OF_OUTPUTS} Relays
- {NUMBER_OF_OUTPUTS} LEDs
- Indicator Leds should be connected to the output signals going to relays, so no additional pins should be used for that.
-

## AI Prompt Requirements

- Everything will be text based. All the diagrams that you should provide.
- System Architecture Diagrams may be shown with Kroki and so on.

Step 1. Show roughly Blueprint of project

Step 2: The Detailed Schematic (Text-Based/Netlist) utilizing this structure? Create a human-readable, formatted version of `HW/DOCS/design_notes/GENERAL_DESIGN_NOTES/FOUR_CHANNEL_SMART_POWER_BAR_SCHEMATIC_WIRELIST.txt`.

Step 3: PCB Layout Strategy (Stackup, Track Width Calculator, and Component Placement)?

Step 4: Create Main Block list for pcb design
Sheet 01: Power Entry & Regulation (AC/DC) [DONE]
Sheet 02: MCU Core (ESP32) [TODO]
Sheet 03: IO Expansion & User Input [TODO]
Sheet 04: Output Power Channel (Instantiated 4 times) [TODO]
