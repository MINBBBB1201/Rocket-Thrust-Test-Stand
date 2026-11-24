# ESP32-S3 Rocket Thrust Test Stand

A rocket engine thrust measurement and launch sequencing system built on the ESP32-S3.
Collects real-time thrust data via an HX711 load cell amplifier and exports results as CSV.

![](./src/testStand_2.png)
![](./src/cosm.o.s2_25_1765564246_3786149774820070680_78591862730_7%20(1).jpg)

---

## Sample Test Results

![](./src/cosm.o.s2_25_1765381584_3784617498713962645_78591862730_4.jpg)

Output of `Plot_Thrust.py`. The script adds a 0.2545 kg (about 2.5 N) auto-calibration offset to every force sample before it finds the peak and integrates the impulse.

| Metric          | Value                    |
| --------------- | ------------------------ |
| Peak Thrust     | ~190 N                   |
| Burn Time       | 3.685 s                  |
| Average Thrust  | 73.4 N                   |
| Total Impulse   | 270.6 N·s                |

Values are from the second static fire after calibration. The plot above is a raw sample that still includes the calibration offset (about 3.5% high).

An earlier version of this table listed ~11.9 sec as the burn time. The test report gives a burn time of 3.685 sec.

### Test report values (without the offset)

| Metric            | Value        |
| ----------------- | ------------ |
| Peak Thrust       | about 190 N  |
| Burn Time         | 3.685 sec    |
| Average Thrust    | 73.4 N       |
| Total Impulse     | 270.6 N·s    |

The two sets describe the same test. Removing the 2.5 N offset from the script output gives about 191 N peak and about 271 N·s, which matches the report. Whether the offset belongs in the calculation has not been settled, so treat the total impulse as roughly 270 to 280 N·s (about 3.5% apart) rather than as a precise value.

---

## Hardware
![](./src/schematic.png)

| Component         | Role                   |
| ----------------- | ---------------------- |
| ESP32-S3 DevKit C | Main controller        |
| HX711 + Load Cell | Thrust measurement     |
| Relay Module      | Ignitor control        |
| Buzzer            | Countdown audio signal |
| RGB LED x4        | State indicator        |
| Push Button       | Start / stop sequence  |

### Pin Map

| Module          | Signal    | GPIO         |
| --------------- | --------- | ------------ |
| HX711           | DT (Data) | 47           |
| HX711           | SCK       | 48           |
| Button          | I/O       | 5            |
| Relay (Ignitor) | IN        | 4            |
| Buzzer          | I/O       | 19           |
| RGB LED         | R / G / B | 13 / 12 / 14 |

---

## Launch Sequence (State Machine)

```
IDLE → (button press) → COUNTDOWN → (T-0) → FIRING → (button press) → COMPLETE → IDLE
```

| State     | LED               | Buzzer             | Ignitor |
| --------- | ----------------- | ------------------ | ------- |
| IDLE      | OFF               | OFF                | OFF     |
| COUNTDOWN | Green blink (1 s) | Short beep (1 s)   | OFF     |
| FIRING    | Red solid         | High-pitch tone x1 | ON      |
| COMPLETE  | OFF               | Beep x2            | OFF     |

---

## Development Environment

- **Arduino IDE** 2.3.6
- **ESP32 Board Package** 2.0.18
- **Required Library**: [HX711 by Bogdan Necula](https://github.com/bogde/HX711)

### Arduino IDE Board Settings

```
Board           : ESP32S3 Dev Module
USB CDC On Boot : Enabled
CPU Frequency   : 240 MHz
Flash Size      : 8 MB
Upload Speed    : 921600
```

---

## Data Analysis (Python)

![](./src/cosm.o.s2_25_1765564246_3786149774736166476_78591862730_6%20(1).jpg)

```bash
pip install pandas matplotlib
python analysis/plot_thrust.py data/example_thrust_data.csv
```

CSV format:

```
timestamp_ms,force_kg
0,-0.0006
98,0.0011
...
```

To save the graph as an image:

```bash
python analysis/plot_thrust.py data/example_thrust_data.csv docs/thrust_result.png
```

---

## _**Notes_
- LED x4 in parallel may exceed GPIO current limits — brightness is software-capped at 20%
- A flyback diode across the relay coil is strongly recommended
- Total current draw approaches USB 2.0 limits (500 mA) — use an external 5 V / 2 A adapter
- Always ensure a clear safety perimeter before arming the ignitor

---
