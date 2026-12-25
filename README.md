# Automatic PCB Tester

**Development of a Device for Testing Printed Circuit Boards with Mounted Electronic Components**
BEng thesis project, Kazan State Power Engineering University (Russia), 2019.

![The PCB testing device: a gantry with a probe above the board bed, keypad, LCD and start button on the front panel](images/device-render.jpg)

A bench device for quality control of assembled printed circuit boards in medium-volume production. A stepper-driven gantry moves a spring-loaded probe to each test point on the board, lowers it onto the point, injects a test signal and measures the voltage there. The firmware works out the signal's parameters and compares them with the limits allowed for that point, so every board is checked the same way and the results are available straight after the test.

## Team

| | |
|---|---|
| **Ebenezer Asabre** | Firmware |
| **Daniel. Henneh** | Hardware design |
| **S. S. Kaminsky** | Supervisor |

## What the firmware does

Running on an **Arduino Mega 2560 (ATmega2560)**, the firmware handles:

- **Operator interface:** an interactive mode driven from the keypad, with prompts and results on the LCD and a speaker for feedback.
- **Motion:** three stepper motors through their driver circuits, with four limit (end) switches; moving the probe across the board and raising and lowering it to a set height.
- **Test signal:** generating the stimulus through a DAC and power amplifier into the board under test.
- **Measurement:** setting the division ratio of the built-in voltage divider, then sampling instantaneous values through the amplifier and ADC.
- **Analysis:** calculating the signal parameters (for example mean and RMS voltage) and comparing them with the permitted limits for each test point.

## Block diagram

![Block diagram: probe → voltage divider → amplifier → ADC → control unit; the control unit drives three stepper drivers and motors, reads four limit switches, a keypad and the LCD, outputs through a DAC and power amplifier to the board connector, and drives a speaker](images/block-diagram.png)

CU – control unit · VD – voltage divider · AMP – amplifier · ADC/DAC – converters · SD/SM – stepper driver/motor · LS – limit switch · KB – keypad · LCD – display · PA – power amplifier · SPK – speaker · REG – register · RAM/ROM – memory

## Circuit prototype

The measurement chain running on the Arduino Mega 2560, showing the computed mean and RMS voltage on the LCD:

![Breadboard prototype: an Arduino Mega 2560 wired to a breadboard and a 16×2 LCD reading "mean Vol = 3.23, RMS = 3.23"](images/prototype.jpg)

## Mechanical design

| | |
|---|---|
| ![Top view of the device: the board bed, gantry rails and stepper motors](images/device-top.jpg) | ![The gantry with the probe carriage between two stepper motors](images/gantry-probe.jpg) |
| ![The X-axis: probe carriage on rails, driven by a stepper motor](images/x-axis.jpg) | ![The spring-loaded probe in its carriage](images/probe-head.jpg) |
| ![The gantry mechanism with the enclosure removed](images/mechanism.jpg) | ![Another render of the complete device](images/device-render-2.jpg) |

## Files

- [`presentation/PCB_Testing_Device_Presentation_EN.pptx`](presentation/PCB_Testing_Device_Presentation_EN.pptx): the thesis defence presentation (English).
- `images/`: the figures above, taken from the presentation.

The firmware source code from 2019 was not preserved, so this repository documents the project rather than its code.

---

© 2019 Ebenezer Asabre and D. Henneh. All rights reserved.
