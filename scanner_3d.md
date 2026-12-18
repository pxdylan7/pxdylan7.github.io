# Unit 5: Building a 3D Scanner

## Overview
For Unit 2, my group built a simple 3D scanner. It uses two stepper motors and an IR distance sensor. The bottom motor turns the sensor left and right, and the top motor tilts it up and down. The sensor measures how far away things are at each spot, and our Python program turns those measurements into a 3D dot plot. My main job was the Python code.

## How the scanner works

### Distance sensor
We used a Sharp IR distance sensor (GP2Y0A21). It sends out infrared light and measures how far away something is. It only works well from about 10 to 80 cm. It has three wires: red to 5V, black to ground, and the signal wire to pin A0 on the Arduino.

### Stepper motors
Each motor needs its own A4988 driver board, because the Arduino can't power a motor by itself. The Arduino uses two pins to control each driver. STEP moves the motor one step (200 steps is a full turn), and DIR picks the direction.

### Arduino code
The Arduino code moves the motors, reads the sensor at each spot, and sends three numbers to the laptop over USB: the left/right angle, the up/down angle, and the distance.

### Python code
I was in charge of the Python code. Our teacher gave us a template that reads the data from the Arduino, but it had a "FIX ME" part where we had to turn the angles and distance into points. We used trig to do that:
- X = distance × cos(tilt) × cos(pan)
- Y = distance × cos(tilt) × sin(pan)
- Z = distance × sin(tilt)

Then the program plots all the points in 3D using matplotlib while the scanner is moving, so you can watch the shape show up.

## What was difficult
Getting the Python program to connect to the Arduino was harder than I expected. First we had to install the libraries (pyserial and matplotlib) and find the Arduino's port name. Then we kept getting a "Resource busy" error, and it turned out the Arduino IDE was still open and using the connection. Once we quit the IDE, Python could connect.

Another problem was that our first 3D plot came out as perfect half circles. It looked cool, but it was wrong. The bottom motor wasn't actually moving, so the sensor kept measuring the same spot. That happened because one of our driver boards was broken, and our group spent a lot of time rewiring and changing code before we figured that out.

A moment where I felt stuck was when our second motor would not move. It took a while to make it move but I ended up learing a lot during this situation. Specfically, problem solving skills, seeking out to others for help, and identifying specfic issues.

## Where we ended up
The scanner works from start to finish. Both motors move, the sensor takes readings, and the Python program makes a 3D plot. It's not perfect: it's slow, the scans aren't very detailed, and the sensor can only see up to about 80 cm.

## Final build
<img width="4284" height="5712" alt="IMG_4612" src="https://github.com/user-attachments/assets/00afe28b-af4d-4ce4-bf99-04d26aa6d3e4" />

<details>
<summary>Arduino code (written by AI)</summary>

```cpp
// ===== 3D IR SCANNER (starts UP, tilts DOWN) =====
// Bottom motor sweeps left/right (pan), top motor tilts DOWN each row.
// Sends "start", then one line per reading: pan,tilt,distance, then "done".

// ===== PINS =====
const int ENABLE_PIN = 8;
const int PAN_STEP_PIN = 5;    // bottom motor
const int PAN_DIR_PIN  = 4;
const int TILT_STEP_PIN = 3;   // top motor
const int TILT_DIR_PIN  = 2;
const int SENSOR_PIN = A0;     // white sensor wire

// ===== TILT DIRECTION =====
const int TILT_DOWN = LOW;     // if it tilts UP instead, change to HIGH

// ===== SCAN SETTINGS =====
const int PAN_STEPS    = 100;  // 100 steps = half a turn (180 degrees)
const int READ_EVERY   = 4;    // reading every 4 steps (7.2 degrees)
const int TILT_PER_ROW = 5;    // 9 degrees between rows
const int ROWS         = 6;    // keep it even
const int STEP_DELAY   = 10;   // bigger = slower
const int SETTLE_TIME  = 100;  // wait before each reading (ms)
const float DEG_PER_STEP = 1.8;

void stepMotor(int stepPin, int dirPin, int dir, int steps) {
  digitalWrite(dirPin, dir);
  for (int i = 0; i < steps; i++) {
    digitalWrite(stepPin, HIGH);
    delay(STEP_DELAY);
    digitalWrite(stepPin, LOW);
    delay(STEP_DELAY);
  }
}

float readDistanceCm() {
  int sensorValue = analogRead(SENSOR_PIN);
  float voltage = sensorValue * 5.0 / 1023.0;
  if (voltage < 0.4) return -1;          // nothing in range
  return 27.86 * pow(voltage, -1.15);
}

void sendReading(float pan, float tilt) {
  delay(SETTLE_TIME);
  float dist = readDistanceCm();
  Serial.print(pan, 1);
  Serial.print(",");
  Serial.print(tilt, 1);
  Serial.print(",");
  Serial.println(dist, 2);
}

void setup() {
  Serial.begin(9600);
  pinMode(PAN_STEP_PIN, OUTPUT);
  pinMode(PAN_DIR_PIN, OUTPUT);
  pinMode(TILT_STEP_PIN, OUTPUT);
  pinMode(TILT_DIR_PIN, OUTPUT);
  pinMode(ENABLE_PIN, OUTPUT);
  pinMode(SENSOR_PIN, INPUT);
  digitalWrite(ENABLE_PIN, LOW);

  delay(1000);
  Serial.println("start");

  for (int row = 0; row < ROWS; row++) {
    // Top row first (45 degrees up), going down to level (0 degrees)
    float tilt = (ROWS - 1 - row) * TILT_PER_ROW * DEG_PER_STEP;
    bool forward = (row % 2 == 0);

    for (int s = 0; s <= PAN_STEPS; s += READ_EVERY) {
      int panPos = forward ? s : PAN_STEPS - s;
      sendReading(panPos * DEG_PER_STEP, tilt);
      if (s < PAN_STEPS) {
        stepMotor(PAN_STEP_PIN, PAN_DIR_PIN, forward ? HIGH : LOW, READ_EVERY);
      }
    }

    if (row < ROWS - 1) {
      stepMotor(TILT_STEP_PIN, TILT_DIR_PIN, TILT_DOWN, TILT_PER_ROW);   // tilt DOWN a row
    }
  }

  // Tilt back UP to where it started
  stepMotor(TILT_STEP_PIN, TILT_DIR_PIN, !TILT_DOWN, TILT_PER_ROW * (ROWS - 1));
  Serial.println("done");
}

void loop() {
}
```
</details>

<details>
<summary>Python code (written by AI, based on our teacher's template)</summary>

```python
import serial
import serial.tools.list_ports
import matplotlib.pyplot as plt
from math import radians, sin, cos

# ===== HOW TO USE =====
# 1. Install the libraries once:  pip3 install pyserial matplotlib
# 2. Upload the scanner code to the Arduino, then QUIT the Arduino IDE
#    (if it's open, Python can't connect: "Resource busy").
# 3. Run:  python3 scanner3d_team.py
#
# The script tries to find the Arduino's port on its own.
# If it picks the wrong one, type your port between the quotes below.
# Find it in the Arduino IDE under Tools -> Port.
# Mac example: '/dev/cu.usbserial-130'   Windows example: 'COM3'
port = ''
baudrate = 9600   # must match Serial.begin() in the Arduino code

# Auto-find the Arduino port if none was typed in
if port == '':
    for p in serial.tools.list_ports.comports():
        name = (p.device + ' ' + str(p.description)).lower()
        if 'usb' in name or 'arduino' in name or 'ch340' in name:
            port = p.device
            break

if port == '':
    print('!!! Could not find the Arduino. Plug it in, or type the port into the script. !!!')
    exit()

print('Using port:', port)
ser = serial.Serial(port, baudrate, timeout=None)

# Lists to store the 3D points
x_coords = []
y_coords = []
z_coords = []

# Set up a live 3D plot
plt.ion()
plot_fig = plt.figure()
plot_axes = plot_fig.add_subplot(projection='3d')


def redraw():
    plot_axes.cla()
    plot_axes.scatter(x_coords, y_coords, z_coords, c=z_coords, cmap='viridis', s=8)
    plot_axes.set_xlabel('X (cm)')
    plot_axes.set_ylabel('Y (cm)')
    plot_axes.set_zlabel('Z (cm)')
    plt.pause(0.01)


# Opening the port restarts the Uno, so the scan begins on its own.
# Read lines until we receive the word 'start'
print('Waiting for the Arduino to start...')
while True:
    data_str = ser.readline().decode(errors='ignore')
    if 'start' in data_str:
        break
print('Scanning!')

count = 0
while True:
    data_str = ser.readline().decode(errors='ignore').strip()

    # If this line contains 'done', the scan is finished
    if 'done' in data_str:
        break

    # Each line looks like 'pan,tilt,distance', for example '36.0,9.0,24.50'
    try:
        pan_str, tilt_str, dist_str = data_str.split(',')
        pan = float(pan_str)
        tilt = float(tilt_str)
        dist = float(dist_str)
    except ValueError:
        print('Skipped a bad line:', data_str)
        continue

    # -1 means the sensor saw nothing in range, so skip it
    if dist < 0:
        continue

    # Convert from angles + distance to X, Y, Z
    # (trig functions need radians, not degrees)
    p = radians(pan)
    t = radians(tilt)
    x = dist * cos(t) * cos(p)
    y = dist * cos(t) * sin(p)
    z = dist * sin(t)

    print(f'Pan: {pan}  Tilt: {tilt}  Dist: {dist:.1f}  ->  X: {x:.1f}  Y: {y:.1f}  Z: {z:.1f}')

    x_coords.append(x)
    y_coords.append(y)
    z_coords.append(z)

    # Update the plot every 20 points (updating every point is slow)
    count += 1
    if count % 20 == 0:
        redraw()

ser.close()
print(f'Done! Got {len(x_coords)} points.')

# Show the final plot and keep the window open
if x_coords:
    redraw()
plt.ioff()
plt.show()
```
</details>

## Resources + AI use
- Our teacher's template Arduino and Python code
- [Pololu A4988 driver page](https://www.pololu.com/product/1182)
- [Adafruit IR distance sensor](https://www.adafruit.com/products/164)
- AI: Claude (made by Anthropic)

We used AI to write the Arduino code and to finish the Python code. It filled in the math that turns the readings into 3D points, fixed a couple of bugs in the template, and changed the plot from 2D to 3D. It also helped us with the Terminal commands for installing the libraries and finding the port. AI also helped write this journal entry.
AI was very helpful as it gave us a source of support while still learning what we are actually doing. 

## Groupwork discussion
Matthew, Cecilia and I were in a group. Matthew built the scanner and did the Arduino code. Cecilia managed the wires and got the equipment and parts. I was in charge of the Python code, and I also helped build the motor setup.

## Classroom community
We got some help from Johnny and Bruce, and also me and Matthew helped Eli's group with some ideas and answered some simple questions they had. 
