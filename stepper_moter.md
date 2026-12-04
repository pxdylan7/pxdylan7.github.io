# Unit 2: Stepper Motor Test with an A4988

## Overview
For our 2D scanner, the sensor needs to rotate in small, exact amounts. A regular motor just spins, so I'm using a stepper motor instead. This entry is about getting the motor to move at all. The goal was to make it turn a full rotation, stop, and turn back.

## Why I chose this
The scanner can't work without controlled rotation, so this had to come first. I also wanted to try a driver board, because I've never used one before.

## New components & sources
- **A4988 stepper driver:** a small red board that takes signals from the Arduino and sends power to the motor
- **Stepper motor (4-wire)**
- **12V power adapter:** the Arduino's 5V isn't enough to run the motor
- **Arduino Uno**
- I'm still a beginner with code and circuits, so I asked Claude (an AI) to walk me through the wiring and to write the test code. I didn't write the code myself.

### Step 1: Hooking it up
The A4988 has pins on both sides. One side connects to the Arduino (STEP to pin 3, DIR to pin 2, plus 5V and GND). The other side connects to the motor and the 12V power. Two pins, RST and SLP, also have to be connected to each other, or the driver stays "asleep."

### Step 2: Turning down the power
There's a tiny adjustable screw on the A4988 that limits how much current the motor gets. Too much and the chip overheats. I adjusted it before running anything.

### Step 3: First run
I uploaded the code with only USB plugged in, then connected the 12V. [Describe what happened.]

### Problems / lessons
The 12V should only go to the VMOT pin. If it ends up anywhere else, the driver can burn out. Also, always plug in the 12V last and unplug it first.

## Final build
<img width="5712" height="4284" alt="IMG_4366" src="https://github.com/user-attachments/assets/c8f78c6d-2f89-42bb-ad2e-95d968db4847" />

```cpp
const int dirPin = 2;
const int stepPin = 3;
const int stepsPerRev = 200;

void setup() {
  pinMode(stepPin, OUTPUT);
  pinMode(dirPin, OUTPUT);
}

void loop() {
  digitalWrite(dirPin, HIGH);
  for (int i = 0; i < stepsPerRev; i++) {
    digitalWrite(stepPin, HIGH);
    delayMicroseconds(1000);
    digitalWrite(stepPin, LOW);
    delayMicroseconds(1000);
  }
  delay(1000);

  digitalWrite(dirPin, LOW);
  for (int i = 0; i < stepsPerRev; i++) {
    digitalWrite(stepPin, HIGH);
    delayMicroseconds(1000);
    digitalWrite(stepPin, LOW);
    delayMicroseconds(1000);
  }
  delay(1000);
}
```

## Technical Tidbit: Why it's called a "stepper"
Inside the motor are two coils of wire. The driver turns them on and off in a pattern, and each change pulls the motor forward one small step. Most stepper motors take 200 steps to make one full circle, so each step is 1.8 degrees. Because the Arduino counts every step, it always knows exactly where the motor is pointing.

## Peer Support
Matthew and Cecilia helped build it

## Use-Case Reflection
**Problem it solves:** It lets the scanner point the sensor in exact directions.

## Project Plan & Progress

### Overall plan
We're building a 3D scanner. A distance sensor sits on two stepper motors, one turns it left and right, the other tilts it up and down. Each reading combines two angles and a distance, which gives one point in 3D. Put all the points together and you get a 3D map.

### Where we are now
The first motor works. It turns a full rotation, stops, and turns back. We also learned how to set the current limit and power the driver safely.

### Next steps
- **Next class:** add the second motor with its own A4988 driver, mount it to tilt the sensor, and test that both motors move.
- **The class after:** attach the sensor, combine the code, and fine-tune the whole build so it scans smoothly and accurately.
