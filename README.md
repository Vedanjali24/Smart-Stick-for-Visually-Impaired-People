# Smart-Stick-for-Visually-Impaired-People
This project focuses on the design and development of a smart assistive walking stick for visually impaired individuals, aimed at improving mobility, safety, and independence. The system uses ultrasonic sensing and multi-modal feedback mechanisms to help users detect obstacles and uneven ground surfaces while navigating.

The device is built around an Arduino Uno, which acts as the central controller for processing sensor data and triggering alerts. An HC-SR04 ultrasonic sensor is used to detect obstacles by emitting ultrasonic waves and measuring the time taken for the reflected signal to return. Based on this time-of-flight measurement, the distance to nearby objects is calculated.

When an obstacle is detected within a predefined threshold distance (around 30 cm), the system activates a buzzer, LED indicator, and vibration motor, providing auditory, visual, and haptic feedback to alert the user.

In addition to obstacle detection, the system also performs ground surface monitoring using another sensing mechanism to identify holes, bumps, or uneven terrain. A second vibration motor is used to notify the user about these ground-level hazards.

The hardware setup includes Arduino Uno, ultrasonic sensors, vibration motors, buzzer, LED indicators, jumper wiring, and a battery-powered supply integrated into a lightweight PVC stick structure.

The system provides a low-cost, user-friendly, and practical assistive solution that enhances navigation in environments such as urban streets, public spaces, and indoor areas. By combining sound, light, and vibration feedback, the smart stick helps visually impaired users move more safely and confidently.


<img width="1324" height="739" alt="image" src="https://github.com/user-attachments/assets/faeb77d0-74f6-40ec-86e8-9b8b5a8e4953" />

<img width="916" height="1209" alt="image" src="https://github.com/user-attachments/assets/c5311bb1-afdb-42a5-9f7f-c56e4efa2998" />

