# rambotics2025

FRC 2025 robot code for the Rambotics team. Java, WPILib (GradleRIO 2025), swerve drive.

## Build

Requires JDK 17.

```
./gradlew build
```

## Deploy

With the robot connected:

```
./gradlew deploy
```

## Notes

- Swerve calibration data for AdvantageScope is in `AdvantageScope Swerve Calibration.json`.
- Vendor libraries live in `vendordeps/`.
- WPILib is licensed under its own terms, see `WPILib-License.md`.
