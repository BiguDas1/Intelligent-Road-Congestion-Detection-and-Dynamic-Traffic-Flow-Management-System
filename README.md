The Intelligent Road Congestion Detection and Dynamic Traffic Flow Management System is an embedded IoT solution designed to eliminate the inefficiencies of conventional fixed-timer traffic signals. By continuously monitoring real-time lane occupancy and dynamically adjusting signal durations, the system prioritizes heavily congested roads while minimizing unnecessary wait times on lightly loaded lanes.  
​1. Problem Statement
​Traditional traffic light systems operate on predetermined, equal-duration timers regardless of actual road demand. When one lane experiences heavy congestion (long vehicle queues) while an adjacent lane has minimal traffic, both receive identical green signal intervals. This leads to:  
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