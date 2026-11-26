# Spider Robot

Our build of an open-source four-legged spider robot: 12 micro servos and an HC-SR04 ultrasonic sensor. It walks forward, and when something is closer than 20 cm it steps back and turns left or right.

Team project, UC Irvine, March 2026.

![Spider robot](images/spider-robot.jpg)

## Credits

This robot is not our original design.

- **Design and code:** the printed parts, leg kinematics and walking gait come from Regis Hsu's open-source quadruped spider robot: https://github.com/regishsu/SpiderRobot
- **Build guide:** we followed ROBOT Lk's spider robot build, which uses the same parts and servo layout.

## What we did

- 3D-printed the parts, then assembled and wired the robot.
- Calibrated the servos so all four legs start from the same position.
- Moved the ultrasonic sensor from pins 0/1 (the serial TX/RX pins) to A0/A1 so it no longer conflicts with Serial output.
- Seeded the random turn direction from an unused analog pin (A5).
- Worked through wiring and mechanical problems during assembly.

## Hardware

- Arduino-compatible board
- 12 micro servos (3 per leg: coxa, femur, tibia)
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
