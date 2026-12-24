# identity_card
It is an identity card with NFC(Near Field Communication) technoogy.The IC used in the project is ST25DV04KC-IE6S3.You can see the documentation of the IC here :https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.st.com/resource/en/datasheet/st25dv04kc.pdf&ved=2ahUKEwjkxrjSuNaYAxUykOEIHVOrD0EQFnoECBAQAQ&usg=AOvVaw37lkgA5_R_kLjVRcWv1LYp


Toolchain: KiCad 10
Part: STMicroelectronics ST25DV04KC-IE6S3 (SO-8)
Status: Schematic complete, PCB routed, ERC 0 errors, DRC 0 errors / 0 warnings / 0 unrouted net


Project Overview:----->

A battery-free NFC digital business card built from scratch: custom PCB, ST25DV04KC dynamic NFC/RFID tag IC, and investigation into RF energy harvesting to potentially power a separate Rust-programmed MCU. The passive NFC business-card function must work without any MCU: a smartphone generates a 13.56 MHz field, the card's antenna receives energy via inductive coupling, and the ST25DV04KC exposes NDEF data from EEPROM (ISO/IEC 15693, NFC Forum Type 5).
Architecture------->

Four functional sections:

A. Custom NFC Antenna — PCB spiral coil tuned to 13.56 MHz, matched to the IC's internal tuning capacitance.

B. ST25DV04KC — dynamic NFC/RFID tag IC (not an MCU), with EEPROM, RF interface, I²C interface, energy-harvesting output V_EH, GPO open-drain interrupt, and mailbox.

C. Energy Harvesting / Power Management — V_EH investigation; not a regulated supply; requires conditioning, storage, regulation, supervision; power budget must precede MCU selection.

D. Optional Separate MCU — Rust no_std, selected only after energy budget is validated (startup current, active current, sleep modes, I²C, GPIO, package size, Rust support).


the pcb:


<img width="919" height="600" alt="image" src="https://github.com/user-attachments/assets/3b755ede-0c7f-4583-beef-6423a454d408" />
the schematic:


<img width="1168" height="789" alt="image" src="https://github.com/user-attachments/assets/3365a261-578f-4699-b0fb-eb8c2bf2bab0" />
the design:

<img width="912" height="607" alt="image" src="https://github.com/user-attachments/assets/c897b13f-1cc6-45f0-aebd-585d3995b55a" />
want to make your own card here is the link of my timelapse:https://lapse.hackclub.com/user/@swapnilair1
