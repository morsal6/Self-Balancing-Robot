# Wiring Guide
 
Self-balancing robot with an ESP32-S3 SuperMini (balancing) and a CYD (face and score).
Pin numbers match firmware v7. See [components.md](components.md) for the parts list and alternatives.
 
**Tools:** multimeter, wire stripper, small screwdriver, and a soldering iron for perfboard.
 
## 1. Overview
 
```mermaid
flowchart LR
    A1["Pack 1<br/>cell A"] --- SW1[Switch 1] --- C1["Pack 1<br/>cell B"] -->|7.4 V| B1["Step-down<br/>5 V"]
    B1 --> S3[ESP32-S3 SuperMini]
    B1 --> CYD[CYD]
    S3 -->|3.3 V and I2C| MPU[MPU6050]
    S3 -->|4 PWM signals| HB[ZK-5AD]
    A2["Pack 2<br/>cell A"] --- SW2[Switch 2] --- C2["Pack 2<br/>cell B"] -->|7.4 V| B2["Step-down<br/>6 V"]
    B2 --> HB
    HB --> ML[Left motor]
    HB --> MR[Right motor]
    S3 -.->|ESP-NOW, wireless| CYD
```
 
All grounds are connected together. There is no data wire between the ESP32-S3 and the CYD.
 
## 2. Choose how to build it
 
We built this robot on a **perfboard**, but other methods work too. The connections are the same for all of them.
 
| Method | Good for | Keep in mind |
|---|---|---|
| **Perfboard** (what we used) | The finished robot | Compact and sturdy, but needs soldering and is harder to change |
| **Breadboard** | Testing and first builds | No soldering, but wires can shake loose while the robot moves |
| **Stripboard** | The finished robot | Less wiring than perfboard, but you must cut the copper strips in the right places |
| **Custom PCB** | Building several robots | Neatest result, but takes design time and delivery time |
 
**Tip:** build and test everything on a breadboard first, then move it to a perfboard.
 
**If you use a breadboard:**
 
- Use it only for the 5 V, 3.3 V and signal wires.
- Do **not** run the motor current through it. Wire the 6 V converter, ZK-5AD and motors directly to each other, because breadboard contacts are not made for motor current peaks.
- Many breadboards have power rails that are split in the middle. Check them with a multimeter.
 
**If you use a perfboard:**
 
- Solder female pin headers for the ESP32-S3 and MPU6050, so you can remove or replace them.
- Use thicker wire for battery and motor power than for signals.
- Place the parts and check that everything fits inside the body before soldering.
 
## 3. Safety rules
 
- **Keep the cells out of the holders while wiring.** Insert them only when a step says so.
- **Never short a cell.** This design has no fuse, so a short circuit can cause a fire.
- **Turn both switches off before charging, and never turn them on while charging.** The open switch separates the two cells. With the switch on, charging both cells from the same USB charger can short one of them through the shared USB ground. Taking the cells out of the holders is the safest option.
- **Never heat a cell** with a soldering iron or heat gun.
- **Do not connect USB while the 5 V battery supply is on.** Turn switch 1 off before plugging USB into either board.
 
## 4. Wiring step by step
 
### Step 1: Build the two battery packs with a switch
 
The switch goes **between the two cells**, in the series connection. Do this for both packs, without cells inserted:
 
```text
Converter IN-  <--  [-  cell A  +]  --  switch  --  [-  cell B  +]  -->  Converter IN+
```
 
| From | To |
|---|---|
| Cell A **+** | Switch, terminal 1 |
| Switch, terminal 2 | Cell B **-** |
 
- The free **-** of cell A is the pack's negative wire.
- The free **+** of cell B is the pack's positive wire.
- Use single-cell holders. A ready-made 2-cell series holder already joins the cells inside, so you would have to cut that link first.
 
With the switch **on**, the cells are in series and the pack gives about 7.4 V. With the switch **off**, the series connection is open and the pack gives no power.
 
### Step 2: Connect the packs to the step-down converters
 
| From | To |
|---|---|
| Pack 1 **+** (cell B) | 5 V converter **IN+** |
| Pack 1 **-** (cell A) | 5 V converter **IN-** |
| Pack 2 **+** (cell B) | 6 V converter **IN+** |
| Pack 2 **-** (cell A) | 6 V converter **IN-** |
 
### Step 3: Set the output voltages
 
Do this **before** connecting anything to the converter outputs.
 
1. With both switches off, insert the cells.
2. Turn on switch 1. Measure pack 1 at the converter input: expect about 7.4 V, and up to 8.4 V when full. Then adjust the first converter until its output reads **5.0 V**.
3. Turn on switch 2. Measure pack 2 in the same way. Then adjust the second converter until its output reads **6.0 V**.
4. Turn both switches off and remove the cells.
 
### Step 4: Create the common ground
 
Connect these points together. On a perfboard, use one solid ground line. On a breadboard, use the **-** rail for the 5 V side, and connect the motor ground directly to the 6 V converter with one wire to that rail.
 
- 5 V converter **OUT-**
- 6 V converter **OUT-**
- ESP32-S3 **GND**
- CYD **GND**
- MPU6050 **GND**
- ZK-5AD **GND**
 
Without a common ground, the H-bridge cannot read the ESP32-S3 signals reliably. Use thick, short wires for the motor ground and keep that path separate from the sensor ground until they meet at the converters.
 
### Step 5: Power the ESP32-S3 and CYD
 
| From | To |
|---|---|
| 5 V converter **OUT+** | ESP32-S3 **5V** |
| 5 V converter **OUT+** | CYD **VIN** (4-pin connector P1) |
 
Never connect 5 V to a **3V3** pin.
 
### Step 6: Connect the MPU6050
 
| MPU6050 | ESP32-S3 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO 8 |
| SCL | GPIO 9 |
| AD0 | GND, or leave open if the module has a pull-down |
 
- The firmware uses I2C address `0x68`, which requires AD0 to be low.
- XDA, XCL and INT are not used.
- Mount the sensor firmly and level, with its **component side facing down** and its **X axis in line with the driving direction**. The Y axis must run parallel to the wheel axle, because the firmware only uses rotation around Y.
- In this position, the firmware's "forward" is the direction **opposite** to the X arrow on the sensor. If you mount it the other way around, both wheels turn the wrong way. You can correct that in step 11.
 
### Step 7: Connect the ZK-5AD control signals
 
| ESP32-S3 | ZK-5AD | Function |
|---|---|---|
| GPIO 5 | D0 | Left motor forward |
| GPIO 4 | D1 | Left motor backward |
| GPIO 7 | D2 | Right motor forward |
| GPIO 6 | D3 | Right motor backward |
 
D0 and D1 control motor 1. D2 and D3 control motor 2. The ZK-5AD accepts the 3.3 V signals of the ESP32-S3 directly.
 
Both motors always get the same command, so swapping left and right makes no difference to the balancing.
 
### Step 8: Connect the motor power and capacitor
 
| From | To |
|---|---|
| 6 V converter **OUT+** | ZK-5AD power input **+** |
| 6 V converter **OUT-** | ZK-5AD power input **-** (GND) |
| Capacitor long leg (**+**) | ZK-5AD power input **+** |
| Capacitor striped side (**-**) | ZK-5AD power input **-** |
 
Place the capacitor as close to the H-bridge as possible. **Check its polarity twice:** a reversed electrolytic capacitor can burst.
 
### Step 9: Connect the motors
 
| ZK-5AD output | Connect to |
|---|---|
| Motor 1, both terminals | Left motor |
| Motor 2, both terminals | Right motor |
 
Polarity does not matter yet. You correct the direction in step 11. Keep the motor wires away from the ESP32-S3 antenna and the MPU6050 wires.
 
### Step 10: Check before powering on
 
With the cells removed, use the multimeter's continuity mode:
 
- [ ] No short between **+** and **-** on the 5 V output
- [ ] No short between **+** and **-** on the 6 V output (a brief beep while the capacitor charges is normal)
- [ ] No connection between the 5 V, 6 V and 3.3 V lines
- [ ] All GND points are connected
- [ ] The capacitor polarity is correct
 
### Step 11: First power-on
 
1. Set `CYD_MAC` in `Bericht.hpp` to the MAC address of your own CYD. The ESP32-S3 only sends to that address. The CYD prints its own MAC address in the serial monitor at startup. Keep both copies of `Bericht.hpp` the same.
2. With both switches off, flash both boards over USB, then unplug USB.
3. Insert the cells and lift the robot so the wheels are off the ground.
4. Hold the robot upright and turn on **switch 1**. Keep it **upright and still for at least 2 seconds**. The firmware saves this position as its balance point. The CYD should show the face.
5. Tilt the robot more than 30° so it counts as fallen and the motor commands stop. Then turn on **switch 2**.
6. Hold the robot upright and still again for about 1 second. The motors are now active, so keep your fingers away from the wheels.
7. Tilt it about 20° to one side. Both wheels should turn **towards the side it is falling to**. Repeat this for the other side.
8. If a wheel turns the wrong way, turn both switches off and swap that motor's two wires.
9. Place the robot upright on the ground, hold it still for a moment and let it balance. Tap the CYD screen to reset the score.
 
With the wheels off the ground, they can keep spinning at full speed even when the robot is almost upright. This is normal: the firmware estimates speed from the motor command and tries to correct it. Tilt the robot more than 30° to stop the wheels.
 
## 5. Pin summary
 
| ESP32-S3 pin | Connected to |
|---|---|
| 5V | 5 V converter OUT+ |
| 3V3 | MPU6050 VCC |
| GND | Common ground |
| GPIO 4 | ZK-5AD D1 (left backward) |
| GPIO 5 | ZK-5AD D0 (left forward) |
| GPIO 6 | ZK-5AD D3 (right backward) |
| GPIO 7 | ZK-5AD D2 (right forward) |
| GPIO 8 | MPU6050 SDA |
| GPIO 9 | MPU6050 SCL |
 
The CYD only needs **VIN** and **GND**. Its display and touchscreen are already wired on the board.
 
## 6. Troubleshooting
 
| Problem | Check |
|---|---|
| CYD shows the error face, motors stay off | SDA and SCL swapped, MPU6050 power, AD0 low. Turn switch 1 off and on afterwards, because the error state only ends with a restart |
| Motors do not turn | Switch 2, 6 V output, common ground |
| Works sometimes, or fails when the robot moves | Loose breadboard wires or bad solder joints |
| One wheel turns the wrong way | Swap that motor's two wires |
| Both wheels drive away from the fall | Swap the wires of both motors, or check the MPU6050 orientation |
| ESP32-S3 restarts when the motors accelerate | Capacitor, ground wiring, distance between motor and signal wires (known issue) |
| Robot leans or drives to one side | Calibrate again: restart it while holding it upright. With a different MPU6050, also measure `GY_OFFSET` again |
| CYD shows the connection-lost face | `CYD_MAC` in `Bericht.hpp`, ESP32-S3 power, motor wires close to the antenna |
 