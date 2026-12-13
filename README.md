# Key Chain game display
<p float="center">
  <img src="https://github.com/user-attachments/assets/4c9b1ee1-9c9e-4e87-9bfd-4e063a46d362"  width="39%" />
  <img src="https://github.com/user-attachments/assets/ee832937-fffd-4509-9812-c55de9f144ad" width="39%" />
</p>

<img width="500" height="350" alt="Gemini_Generated_Image_mrjhjtmrjhjtmrjh" src="https://github.com/user-attachments/assets/b4940cfb-25ea-4e1d-9e5c-beb55aa04369" />
<img width="500" height="350" alt="Gemini_Generated_Image_sldn9psldn9psldn (1)" src="https://github.com/user-attachments/assets/9f609bf9-a971-4b01-a23d-be6505ae47a3" />

Through this key-chain we can display cool animations and play simple games on it. Electronic components(oled display, ESP32-C6 & battery) are enclosed inside a 3D printed case.


# Key-chain case (3D printed)
<img width="603" height="362" alt="Screenshot 2026-11-01 120505" src="https://github.com/user-attachments/assets/5c6ac66f-8c66-457c-ad1d-71d4febad473" />

Outer dimensions of the case=> 5.1cm (length), 3.4cm (width), 2.6cm (height) \
Inner dimensions of the case=> 4.5cm (length), 2.8cm (width), 2.3cm (height) \
Case for the keychain will be 3D printed. \
The holes to hang the keychain from & USB-C hole is not in the 3D printable file because I will make those myself. \
The case very small that fits ESP32-C6, battery and oled screen, that's why side holes can be problematic to print.

# Components used in the key-chain
1. OLED Display with buttons=> to play games & onboard buttons remove the hassle of designing a PCB.
2. ESP32-C6 dev board=> it controls the functioning of the OLED display & can connect battery as it contains charging circuit.
3. Battery (rechargable)=> to make keychain a low-power device.
4. Switch=> connected at battery Vcc so to keep keychain powered off when not in use.
<img width="657" height="397" alt="connection diagram" src="https://github.com/user-attachments/assets/c1e72c09-4a7b-4ba2-8977-fff96a88232d" /> \
(didn't connect wires now as I have to label pins too, I forgot that its too much work, I will update in build week please)

# Firmware
For firmware I added the game part to the repo. (**stickman_jump_game.ino**) \
It uses one button to make the stickman jump & avoid the obstacles. \
Its the bare bones of the project. \
In **keychain_3D_case.mp4** is the case to place components. \
In **keychain_game.mp4** is the game playing on the oled with the code **stickman_jump_game.ino**



# Features of the keychain
1. Displays starting animation
2. Can play stickman jump game
3. Can be attached with keys
4. User can paas time & avoid scrolling
5. More features can be added if microcontroller has space...

# BOM

| Part | Qty | Unit | Total | 
| --- | --- | --- | --- | 
| [ESP32-C6 Super Mini](https://makerbazar.in/products/esp32-c3-supermini-iot-development-board?variant=48753170448624)  | 1 | $4.41 | $4.41 |
| [3.7V 500mAh Lipo Battery](https://makerbazar.in/products/kp-3-7v-500mah-lipo-battery-single-cell-lithium-polymer-battery) | 1 | $1.26 | $1.26 | 
| [0.96In OLED I2C Display Module with 4 Buttons](https://makerbazar.in/products/0-96-inch-oled-i2c-display-with-buttons) | 1 | $2.62 | $2.62 | 
| [Mini switch](https://makerbazar.in/products/mini-self-locking-torch-switch) | 1 | $0.38 | $0.38 | 
| [Screws (M2-20mm)](https://makerbazar.in/products/m3-x-8mm-nuts-bolts-pack-of-10?variant=20274329878624) | 1 | $0.27 | $0.27 | 
| [Jumper Wires](https://makerbazar.in/products/50pcs-tin-plated-breadboard-pcb-solder-cable-jumper-wire) | 1 | $0.85 | $0.85 | 
| [3D print](https://robu.in/product/3d-printing-service1/) | 1 | $0.74 | $0.74 | 
| **Parts subtotal** | — | — | **$10.53** | 
| **Tax & shipping** | — | — | **$6.00** | 
| **Total** | — | — | **$16.53** | 


