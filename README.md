# VOD-Reviewer
AI VOD reviewer
## 🛠️ Hardware Bill of Materials (BOM)

This project uses a CoreXY gantry design to physically move the mouse. The parts list is optimized for cost-effectiveness using standard 3D printer/CNC components.

### ⚡ Electronics

| Component | Qty | Specifications & Notes |
| :--- | :---: | :--- |
| **Microcontroller** | 1 | Arduino Uno R3 or Arduino Nano (handles serial targeting data and step generation). |
| **Stepper Motors** | 2 | NEMA 17 Bipolar Stepper Motors (Minimum 40Ncm / 56 oz-in holding torque). |
| **Motor Drivers** | 2 | A4988 Stepper Motor Drivers (Ensure you get the ones with heat sinks). |
| **Power Supply** | 1 | 12V 5A DC Power Supply (Standard wall-wart with a 5.5x2.1mm barrel connector). |
| **DC Jack Adapter** | 1 | Female DC Barrel Jack to Screw Terminal Adapter (to easily wire power to the breadboard). |
| **Breadboard & Wires** | 1 | Standard half-size breadboard and a pack of male-to-male jumper wires. |

### ⚙️ Motion & Mechanics

| Component | Qty | Specifications & Notes |
| :--- | :---: | :--- |
| **Timing Belt** | 2m | GT2 Timing Belt (6mm wide, 2mm pitch). |
| **Drive Pulleys** | 2 | GT2 20-Tooth Pulleys (5mm bore to fit the NEMA 17 shafts). |
| **Idler Pulleys** | 4 | GT2 Smooth Idler Pulleys (5mm bore, for routing the belt around the gantry). |
| **Linear Motion** | 1 | MGN12H Linear Rail & Block OR V-slot POM wheels (Wheels are cheaper, linear rails are more precise). |

### 🏗️ Frame & Fasteners

| Component | Qty | Specifications & Notes |
| :--- | :---: | :--- |
| **Extrusions** | ~4 | 2020 Aluminum Extrusions (Lengths depend on your mousepad size, typically 300mm - 400mm). |
| **Brackets** | 4 | 2020 Corner Brackets (90-degree internal or external brackets to assemble the frame). |
| **Screws** | 1 | Assortment of M3, M4, and M5 socket head screws. |
| **T-Nuts** | 1 | Pack of M4 and M5 T-Nuts (To mount components into the 2020 extrusion slots). |
| **Custom Parts** | - | 3D printed motor mounts and central mouse carriage (STL files provided in the `/hardware` folder). |
