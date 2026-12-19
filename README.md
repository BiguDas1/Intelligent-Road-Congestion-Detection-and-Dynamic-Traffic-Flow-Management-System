The Intelligent Road Congestion Detection and Dynamic Traffic Flow Management System is an embedded IoT solution designed to eliminate the inefficiencies of conventional fixed-timer traffic signals. By continuously monitoring real-time lane occupancy and dynamically adjusting signal durations, the system prioritizes heavily congested roads while minimizing unnecessary wait times on lightly loaded lanes.  
​1. Problem Statement
​Traditional traffic light systems operate on predetermined, equal-duration timers regardless of actual road demand. When one lane experiences heavy congestion (long vehicle queues) while an adjacent lane has minimal traffic, both receive identical green signal intervals. This leads to: 
Here is the complete step-by-step hardware assembly guide matched directly to the exact pin assignments in your Arduino code (trigPins = {13, 14}, echoPins = {34, 35}, redPins = {4, 18}, yellowPins = {16, 19}, greenPins = {17, 23}, and SSD1306 OLED on SDA = 21, SCL = 22).
Components Required
 * 1 × ESP32 Dev Board (ESP-WROOM-32)
 * 2 × HC-SR04 Ultrasonic Sensors (Lane 1 & Lane 2)
 * 1 × 0.96" I2C OLED Display (SSD1306, 128×64, GND - VDD - SCK - SDA)
 * 6 × LEDs (2 Red, 2 Yellow, 2 Green — 3 per lane)
 * 6 × 220Ω Resistors (for the LEDs)
 * 2 × Voltage Dividers (each made of one 1kΩ + one 2kΩ resistor, recommended to protect ESP32 3.3V Echo pins from 5V)
 * 1 or 2 Breadboards & Male-to-Male / Male-to-Female Jumper Wires
 * Micro-USB Data Cable
Step 1: Prepare the Breadboard & Power Rails
 * Place the ESP32 Dev Board across the center gap of the breadboard so both rows of pins are accessible.
 * If you are using two breadboards, connect a jumper wire from the - (GND) rail of Board 1 to the - (GND) rail of Board 2 so everything shares one common ground.
 * Power distribution:
   * Connect ESP32 GND → Breadboard - (Blue/Black) GND rail
   * Connect ESP32 V5 / VIN → Breadboard + (Red) 5V rail (used for the two HC-SR04 sensors)
   * Connect ESP32 3V3 → A separate 3.3V row (or directly to the OLED VDD pin)
> Safety Check: Do not plug the USB cable into your laptop while wiring. Always verify GND and power (5V/3.3V) before powering on.
> 
Step 2: Connect the 0.96" I2C OLED Display
Check the pin labels printed on your OLED module (GND, VDD, SCK, SDA — note that GND is first on your board):
 * GND → ESP32 GND (or GND rail)
 * VDD → ESP32 3V3 (do not connect to 5V)
 * SCK → ESP32 G22 (I2C Clock / SCL)
 * SDA → ESP32 G21 (I2C Data / SDA)
Step 3: Connect the Two HC-SR04 Ultrasonic Sensors
Mount Sensor 1 facing Lane 1 and Sensor 2 facing Lane 2 along the edge of the breadboard:
 * Sensor 1 (Lane 1):
   * VCC → 5V rail (V5 / VIN)
   * GND → GND rail
   * Trig → ESP32 G13
   * Echo → ESP32 G34 (input-only pin — use voltage divider below)
 * Sensor 2 (Lane 2):
   * VCC → 5V rail (V5 / VIN)
   * GND → GND rail
   * Trig → ESP32 G14
   * Echo → ESP32 G35 (input-only pin — use voltage divider below)
Optional Voltage Divider (Protects ESP32 from 5V Echo):
For each sensor's Echo pin:
HC-SR04 Echo (5V) ──[ 1kΩ ]──┬──→ ESP32 Echo Pin (G34 or G35, ~3.3V)
                             │
                           [ 2kΩ ]
                             │
                            GND

Step 4: Connect the 6 Traffic Signal LEDs (2 Lanes)
For every LED, the longer leg is + (Anode) and the shorter leg is - (Cathode). Put a 220Ω resistor in series with each LED:
 * Lane 1 Traffic Light:
   * Red LED + → 220Ω resistor → ESP32 G4 (short leg - to GND)
   * Yellow LED + → 220Ω resistor → ESP32 G16 (short leg - to GND)
   * Green LED + → 220Ω resistor → ESP32 G17 (short leg - to GND)
 * Lane 2 Traffic Light:
   * Red LED + → 220Ω resistor → ESP32 G18 (short leg - to GND)
   * Yellow LED + → 220Ω resistor → ESP32 G19 (short leg - to GND)
   * Green LED + → 220Ω resistor → ESP32 G23 (short leg - to GND)
Step 5: Power Up, Upload & Test
 * Double-check all wires — especially making sure 5V and GND are never shorted together and OLED VDD goes to 3V3.
 * Connect the ESP32 to your PC using the Micro-USB cable.
 * Upload the code from Arduino IDE (with Adafruit GFX Library and Adafruit SSD1306 installed, board set to ESP32 Dev Module).
 * Verify operation:
   * The OLED should show "INTELLIGENT TRAFFIC SYSTEM" briefly, then display live distances for Lane 1 and Lane 2.
   * Lane 1 should start GREEN while Lane 2 is RED.
   * Place your hand or a toy car within 35 cm of the Lane 2 sensor—after the 5-second minimum green time, Lane 1 will transition through YELLOW → ALL RED → and switch Lane 2 to GREEN.
     
 
​Unnecessary bottlenecks and slow queue clearance on high-density roads.
​Wasted green time on empty or low-traffic lanes.
​Increased fuel consumption, emissions, and commuter delay.
​2. Proposed Solution & System Architecture
​The prototype replaces static timing with a closed-loop, sensor-driven embedded controller built on the ESP32 microcontroller:
​Real-Time Sensing (Input Layer): Two HC-SR04 ultrasonic sensors continuously monitor vehicle presence and distance across two separate lanes (Lane 1 and Lane 2). Objects detected within the defined threshold (35 cm) register the lane as occupied.
​Dynamic Control Logic (Processing Layer): Running a non-blocking state machine in Arduino C++ (using millis() instead of blocking delays), the ESP32 manages GREEN, YELLOW, and ALL RED safety transitions. Each active lane receives a guaranteed minimum green window (5 s). If the opposing lane has waiting traffic while the current lane clears out, the controller ends the green phase early; otherwise, it extends up to a maximum cap (10 s) to prevent starvation.
​Visual Feedback & Monitoring (Output Layer):
​Dual-Lane Traffic LEDs: Red, Yellow, and Green LEDs reflect real-time signal states for both lanes.
​0.96" I2C OLED Display (SSD1306): Displays a scrolling header, live distance readings, lane occupancy status (VEHICLE / EMPTY), active signal phase, and periodic public safety alerts.
​Serial Telemetry: Outputs continuous distance metrics over USB (115200 baud) for debugging and calibration.
​3. Key Benefits & Scalability
​Improved Traffic Throughput: Allocates road capacity proportionally to real-time demand rather than fixed schedules.  
​Deterministic Safety Transitions: Includes dedicated YELLOW warning phases and an ALL RED clearance buffer before switching directions.
​Scalable Foundation: The modular firmware architecture can be extended from two lanes to four-way intersections, paired with multi-sensor density mapping or computer vision, and connected via the ESP32's built-in Wi-Fi/Bluetooth for centralized smart-city traffic monitoring.