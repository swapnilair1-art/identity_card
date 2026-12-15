# identity_card
It is an identity card with NFC(Near Field Communication) technoogy.The IC used in the project is ST25DV04KC-IE6S3.You can see the documentation of the IC here :https://www.google.com/url?sa=t&amp;source=web&amp;rct=j&amp;opi=89978449&amp;url=https://www.st.com/resource/en/datasheet/st25dv04kc.pdf
ST25DV04KC Battery-Free NFC Identity-card — Engineering Log & Design Documentation

Project: Custom NFC Digital Business Card with Energy Harvesting, Custom PCB, and Rust Firmware (planned)
Toolchain: KiCad 10, Arch Linux, i3, KiCAD, ngspice,
Part: STMicroelectronics ST25DV04KC-IE6S3 (SO-8)
Status: Schematic complete, PCB routed, ERC 0 errors, DRC 0 errors / 0 warnings / 0 unrouted nets
1. Project Overview

A battery-free NFC digital business card built from scratch: custom PCB, custom 13.56 MHz antenna coil, ST25DV04KC dynamic NFC/RFID tag IC, and investigation into RF energy harvesting to potentially power a separate Rust-programmed MCU. The passive NFC business-card function must work without any MCU: a smartphone generates a 13.56 MHz field, the card's antenna receives energy via inductive coupling, and the ST25DV04KC exposes NDEF data from EEPROM (ISO/IEC 15693, NFC Forum Type 5).
2. Architecture

Four functional sections:

    A. Custom NFC Antenna — PCB spiral coil tuned to 13.56 MHz, matched to the IC's internal tuning capacitance.

    B. ST25DV04KC — dynamic NFC/RFID tag IC (not an MCU), with EEPROM, RF interface, I²C interface, energy-harvesting output V_EH, GPO open-drain interrupt, and mailbox.

    C. Energy Harvesting / Power Management — V_EH investigation; not a regulated supply; requires conditioning, storage, regulation, supervision; power budget must precede MCU selection.

    D. Optional Separate MCU — Rust no_std, selected only after energy budget is validated (startup current, active current, sleep modes, I²C, GPIO, package size, Rust support).

3. Development Environment (Arch Linux)

Planned tools: KiCad (schematic/PCB), FreeCAD (mechanical), ngspice (simulation), Rust/Cargo, rust-analyzer, Git, probe-rs.

Installation commands used/planned:
bash

sudo pacman -Syu
sudo pacman -S --needed base-devel git cmake ninja python \
  rustup rust-analyzer kicad freecad ngspice
sudo pacman -S --needed kicad-library kicad-library-3d
rustup default stable
rustup component add rustfmt clippy rust-src
cargo install probe-rs-tools --locked

Project layout:
text

nfc-digital-business-card/
├── nfc-digital-business-card.kicad_pro
├── nfc-digital-business-card.kicad_sch
├── nfc-digital-business-card.kicad_pcb
└── libraries/
    ├── NFC_Components.kicad_sym
    └── ST25DV04KC.pretty/

4. Component Selection & Package Decision

    ST25DV04KC — dynamic NFC/RFID tag, 4 Kbit EEPROM, ISO/IEC 15693, NFC Forum Type 5, I²C, V_EH, GPO.

    Package: Initially TSSOP-8 (-IE6T3), later switched to SO-8 (-IE6S3) for easier hand soldering (1.27 mm pitch vs 0.65 mm).

    Pinout (SO-8 / TSSOP-8, Figure 3 of datasheet):

Pin	Signal	Function
1	V_EH	Energy-harvesting output
2	AC0	Antenna connection
3	AC1	Antenna connection
4	VSS	Ground
5	SDA	I²C data
6	SCL	I²C clock
7	GPO (open drain)	General-purpose output
8	VCC	External supply

    Internal tuning capacitance: 28.5 pF (typical).

    Key property: GPO is open-drain on 8-pin packages → requires external pull-up.

5. Library Creation & Verification (KiCad)
5.1 Symbol

    Custom project library NFC_Components created.

    Symbol ST25DV04KC-IE6S3 placed in schematic.

    Pin electrical types corrected for ERC: V_EH = Power Output, VCC/VSS = Power Input, AC0/AC1 = Passive, SDA/SCL = Bidirectional, GPO = Open Collector.

5.2 Footprint

    Custom footprint SO-8_L4.9-W3.9-P1.27-LS5.9-BL (SO-8, 1.27 mm pitch, 4.9×3.9 mm body, 5.9 mm lead span).

    Registered in project-specific footprint libraries.

    Pad numbering 1–8 matches symbol pin numbers; Pin 1 orientation verified.

5.3 Common KiCad Issues Encountered

    "Library not writable" → create project-specific library inside project folder.

    "Already exists / no library selected" → ensure library tree visible and library clicked/selected before creating symbol.

    "Unknown library type" → footprint library path must end in .pretty.

    EasyEDA import pitfalls: wrong package (SO-8 vs TSSOP-8), "Unspecified" pin types, mismatched symbol/library names.

    Resolution: rename symbol to IE6S3, relink footprint, fix pin types, clean schematic.

6. Electrical Design & Calculations
6.1 Resonance
f=12πLC
f=2πLC
​1​
(atp my brain gurts wrtng all these..i had to learn writing read for like two days i am gonna cry ughhhh)
With f=13.56 MHzf=13.56 MHz and Cint=28.5 pFCint​=28.5 pF:
L=1(2π⋅13.56×106)2⋅28.5×10−12≈4.8 μH
L=(2π⋅13.56×106)2⋅28.5×10−121​≈4.8 μH
6.2 Antenna Parameter Set (chosen)

    Circular spiral, 1 copper layer (F.Cu)

    9 turns

    Outer diameter 44 mm

    Trace width 0.50 mm

    Trace spacing 0.36 mm

    Clockwise

    Vias 0.6 mm outer / 0.3 mm drill where needed

6.3 Decoupling & Pull-ups

    100 nF + 10 µF between VCC and GND, placed close to IC power pins.

    I²C SDA/SCL: 4.7 kΩ pull-ups to +3V3 (open-drain).

    GPO: 10 kΩ pull-up to +3V3 (open-drain).

    4-pin 2.54 mm header (J1): +3V3, GND, SDA, SCL for external MCU/debug.

6.4 Tuning Capacitor (DNP)

    Parallel cap footprint across AC0/AC1, marked DNP / Exclude from BOM.

    Purpose: post-manufacture resonance fine-tuning (parasitics + environment shift).

    Pads retained on PCB.

6.5 V_EH Handling

    V_EH routed to test point TP2 only; left otherwise unloaded.

    Factory default EH_EN = 0 → V_EH high-impedance; no damage.

    Enabling requires I²C register write (EH_MODE/EH_CTRL_Dyn).

    No direct connection to VCC/MCU yet; power budget must be measured first.

7. Schematic Build Sequence

    Power symbols: +3V3, GND.

    Place ST25DV04KC; wire VCC (pin 8) to +3V3, VSS (pin 4) to GND.

    Place C1=100 nF, C2=10 µF across +3V3/GND.

    Place R1, R2 = 4.7 kΩ; bottoms to SDA/SCL, tops to +3V3.

    Place J1 Conn_01x04; wire to +3V3, GND, SDA, SCL; label nets SDA/SCL.

    Place R3 = 10 kΩ; bottom to GPO, top to +3V3.

    Test points for AC0/AC1 (ANT_AC0, ANT_AC1) and V_EH (TP2).

    Place DNP tuning cap C3 across AC0/AC1.

    Run ERC; resolve pin-type/net-label issues (notably GPO accidentally inheriting SDA net → fixed in schematic and re-imported via Update PCB from Schematic).

8. PCB Design
8.1 Layer Model

    F.Cu (red): coil, most traces, SMD pads.

    B.Cu (blue): underpass for inner coil terminal and any crossings.

    Edge.Cuts: closed card outline.

    F.Silkscreen: labels only (no copper).

8.2 Board Outline

    Standard business-card rectangle (~85×54 mm) drawn on Edge.Cuts; closed.

8.3 Antenna Generation

    Plugin: PCB Coil Creator / Coil Generator (installed via Plugin and Content Manager).

    Generated circular spiral with the parameter set in §6.2.

    Outer stub routed on F.Cu to one AC pin.

    Inner pad escaped via via to B.Cu, routed under coil turns through the center/outside to the other AC pin, then back via near IC.

    No copper pour under/near coil (prevents eddy-current detuning).

8.4 Routing Summary

    Power/GND: short, thicker traces from IC to decoupling caps and J1.

    SDA/SCL: routed to pull-ups and J1; net labels unified.

    GPO: routed to R3 10 kΩ pull-up.

    V_EH: routed to TP2.

    Final stats: Pads 24, Vias 15, Track Segments 112, Nets 8, Unrouted 0.

9. Verification (ERC / DRC)

    Schematic ERC: 0 errors (after correcting pin types and GPO net).

    PCB DRC: final run 0 violations, 0 errors, 0 warnings, 0 unconnected items.

    Issues resolved along the way:

        +3V3 vs VCC short (net unification / rerouting).

        SCL vs SDA short (trace/pad clearance corrected).

        Solder-mask aperture bridging → pad/mask expansion cleanup.

        Duplicate/co-located vias → removed.

        Floating track ends → connected/deleted.

        Silkscreen text height/thickness warnings → increased to meet constraints.

        Footprint library mismatch warning → relinked to correct SO-8 footprint.

10. Design Decisions & Rationale (Short)

    SO-8 over TSSOP-8: hand-solderable prototype; identical pinout and electrical behavior.

    No ground pour under antenna: RF field integrity.

    DNP tuning cap: parasitic compensation without respin.

    V_EH unloaded initially: datasheet safety + measurement-first methodology.

    Open-drain GPO/pull-ups: required for correct logic levels.

    B.Cu underpass via: only physical way out of a spiral coil without shorting turns.
(just a bit now)
11. What's Next (Post-Fabrication & Firmware)

    Order PCB + parts (SO-8 ST25DV04KC-IE6S3, 0603 passives, 2.54 mm header).

    Solder, leave C3 unpopulated.

    Test NFC read with smartphone (NFC Tools), verify NDEF.

    Measure coil resonance / read range; tune via C3 if needed.

    Measure V_EH at TP2 under NFC field; compute energy budget.

    Select low-power MCU based on measured budget; write Rust no_std firmware (I²C to tag, mailbox/GPO interrupt, optional harvesting power path).
the pcb:
<img width="919" height="600" alt="image" src="https://github.com/user-attachments/assets/3b755ede-0c7f-4583-beef-6423a454d408" />
the schematic:
<img width="1168" height="789" alt="image" src="https://github.com/user-attachments/assets/3365a261-578f-4699-b0fb-eb8c2bf2bab0" />
the design:
<img width="912" height="607" alt="image" src="https://github.com/user-attachments/assets/c897b13f-1cc6-45f0-aebd-585d3995b55a" />

