# Components
 
Parts list for **one** self-balancing robot, with cheap and easy-to-find alternatives.
See [wiring.md](wiring.md) for how to connect everything.
 
## 1. What we used
 
### Electronics
 
| Qty | Component | Purpose |
|---|---|---|
| 1 | ESP32-S3 SuperMini | PID control, motor control, sends data over ESP-NOW |
| 1 | CYD, 2.8 inch | Shows the face and score, receives data over ESP-NOW |
| 1 | MPU6050 | Measures tilt (accelerometer and gyroscope) |
| 1 | ZK-5AD dual H-bridge (MOSFET) | Drives both motors |
| 2 | TT130 DC gear motor | Drives the wheels |
 
### Power
 
| Qty | Component | Purpose |
|---|---|---|
| 4 | 18650 Li-ion cell, 3.7 V 2500 mAh, built-in USB-C | Two packs of 2 cells in series (7.4 V each) |
| 4 | Single-cell 18650 holder (or equivalent) | Holds the cells and leaves room for the switch between them |
| 1 | Step-down converter, set to 5 V | Powers the ESP32-S3 and CYD |
| 1 | Step-down converter, set to 6 V | Powers the ZK-5AD and motors |
| 2 | On/off switch | One per pack, placed between the two series cells |
| 1 | Electrolytic capacitor, 1000 µF, 16 V or higher | Absorbs current peaks at the H-bridge input |
 
### Mechanical and assembly
 
| Qty | Component |
|---|---|
| 2 | Wheels for TT motors |
| 1 set | 3D-printed body (top and bottom) and legs |
| 1 | Perfboard |
| - | Wire, solder, heat shrink, mounting hardware |
 
## 2. Alternatives
 
These parts are sold by most hobby electronics shops and online marketplaces. We did not test them in this robot unless stated. **Works directly** means that no code change is expected.
 
### Electronics
 
| Instead of | You can use | What changes |
|---|---|---|
| ESP32-S3 SuperMini | ESP32-S3 DevKitC or similar ESP32-S3 board | **Works directly** if GPIO 4 to 9 are available. The board is larger. |
| ESP32-S3 SuperMini | Standard ESP32 DevKit | Change the build target and the pins. GPIO 6 to 9 are used by the flash memory on this board. |
| CYD, 2.8 inch | CYD, 2.4 inch | Change `DISPLAY28` to `DISPLAY24` in `Ili9341Display.hpp`. The opening in the printed body may need resizing. |
| CYD | ESP32 DevKit with a separate ILI9341 touch display | More wiring, and the pins may need changing. |
| MPU6050 | MPU6500 module | Very similar sensor, but test the readings before turning on the motors. |
| ZK-5AD | DRV8833 module | Also uses two inputs per motor. Its sleep pin must be high, and it handles less current. |
| ZK-5AD | TB6612FNG module | Efficient, but uses separate PWM and direction pins, so the motor code must change. |
| ZK-5AD | L298N module | Easy to find, but **not recommended**. We tried it and lost too much voltage, up to about 3 V. |
| TT130 motors | Metal gear motors, such as N20 or 25 mm types | Less play in the gears and often available with encoders. Needs other mounts, PID tuning and possibly another motor voltage. |
 
Both controllers must be ESP32-family boards, because they communicate over ESP-NOW.
 
### Power
 
| Instead of | You can use | What changes |
|---|---|---|
| 18650 cells with USB-C | Normal protected 18650 cells with a separate charger | Same wiring. Often the easiest option to find. |
| Two 18650 packs | Two 2S LiPo packs | Lighter, but needs a balance charger and careful handling. |
| Pack 1 and the 5 V converter | Small USB power bank | No converter needed. Some power banks switch off when little current is used. |
| Step-down converters | Any adjustable buck converter module, such as MP1584EN or LM2596 | Choose one that can handle the motor peaks. An LM2596 needs a larger voltage difference, so the 6 V output can drop when the battery gets low. |
| 1000 µF capacitor | 470 µF, or two 470 µF in parallel | One 470 µF capacitor absorbs less. Use 16 V or higher. |
 
**Avoid:** 9 V block batteries. They cannot deliver enough current for the motors.
 
### Mechanical and assembly
 
| Instead of | You can use | What changes |
|---|---|---|
| Perfboard | Breadboard, stripboard or custom PCB | See [wiring.md](wiring.md) for the differences. |
| 3D-printed body | Wood, acrylic sheet or a ready-made robot chassis | Keep it stiff and symmetrical. |
 
## 3. Cheapest way to start
 
1. Build on a **breadboard** first, so you can reuse all parts.
2. Use **TT motors with wheels**, which are often sold as a set.
3. Use **normal 18650 cells** with a separate charger.
4. Do not save money on the motor driver by using an L298N. Choose a **MOSFET driver**.
 
## 4. After swapping a part
 
- Check the pin labels and maximum voltage of the new part.
- Set the converter voltages again before connecting anything.
- With a different CYD, change `CYD_MAC` in `Bericht.hpp`.
- With a different MPU6050, measure `GY_OFFSET` again, because it differs per sensor.
- With other motors, another driver or another motor voltage, measure `MOTOR_STARTWAARDE` again.
- Tune the PID values again if the motors, wheels, weight or height change.
 