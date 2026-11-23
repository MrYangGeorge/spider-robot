# Autonomous Spider Robot

A four-legged walking robot with 12 servos and an HC-SR04 ultrasonic sensor. It walks forward, and when something is closer than 20 cm it steps back and turns left or right at random.

Team project, UC Irvine, March 2026.

![Spider robot](images/spider-robot.jpg)

## Hardware

- Arduino-compatible board
- 12 × SG90 micro servos (3 per leg: coxa, femur, tibia)
- HC-SR04 ultrasonic sensor (Trig on A0, Echo on A1)
- 3D-printed body and legs (PLA, printed on a Bambu Lab A1)

Servo pins by leg: `{3, 4, 2}`, `{6, 7, 5}`, `{9, 8, 10}`, `{12, 11, 13}`.

## Repository layout

```
firmware/
├── Obstacle_Avoiding_Spider/   # main sketch: gait + obstacle avoidance
└── Position_Reset/             # sets every servo to 90° for assembly and calibration
3d-prints/                      # Bambu Studio projects for the printed parts
images/
```

## Build & upload

1. Install the **FlexiTimer2** and **NewPing** libraries (Arduino IDE → Library Manager).
2. Upload `Position_Reset` first and attach the servo horns with every servo at 90°.
3. Upload `Obstacle_Avoiding_Spider`. Open the Serial Monitor at 115200 baud to see start-up messages.

## What we changed

- Added obstacle avoidance: ultrasonic ping each step, then step back and turn a random direction when an obstacle is within 20 cm.
- Moved the ultrasonic sensor from pins 0/1 (the serial TX/RX pins) to A0/A1 so it no longer conflicts with Serial output.
- Seeded the random turn from an unused analog pin (A5).

## Credits

The leg kinematics, gait functions and printed part design are based on Regis Hsu's open-source quadruped spider robot. Obstacle avoidance and the pin changes above are our additions.
