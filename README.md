# Ultra-Low-Cost Vehicle Integrated Navigation Project

An integrated navigation project for **ultra-low-cost vehicle positioning**. It uses a MEMS-grade IMU as the core for continuous dead reckoning, fused with GNSS and vehicle wheel speed for error correction, delivering continuous and stable position, velocity, and attitude in complex scenarios such as GNSS signal blockage and multipath interference.

## Application Scenarios

- GNSS-blocked environments: under viaducts, in tunnels
- Urban canyons with severe multipath interference
- Other vehicle applications requiring low-cost, continuous positioning

## Hardware Platform

| Component | Specification |
|-----------|---------------|
| IMU | MEMS-grade inertial measurement unit, 3-axis accelerometer + 3-axis gyroscope, 100 Hz sampling, supports raw data / delta-increment output |
| GNSS Receiver | Outputs lat/lon/height, velocity, satellite count and fix type (RTK Fixed / RTK Float / DGPS / SPP), with adaptive observation noise by fix type in fusion |
| Wheel Speed Sensor | Reads vehicle wheel-speed signal, 2 Hz sampling, used together with the non-holonomic constraint (NHC) |
| Processing Platform | Algorithm validated on PC; MCU-portable (pure C, zero dynamic memory, bounded stack usage) |

## Cost Advantage

The design targets **ultra-low cost** as a core goal, choosing cost-effective domestic (Chinese) parts, with mass-production cost significantly below traditional integrated navigation modules:

| Component | Part | Reference Cost (volume) |
|-----------|------|-------------------------|
| MCU | Cortex-M4 domestic series (e.g. GD32F303) | ≈ ¥5 |
| GNSS |  AT9850, full-constellation dual-band | ¥5–9 |
| IMU | QST QMI8658B 6-axis | ¥4–6 |

- Core 3 chips total **under ¥15**
- Full board BOM (incl. GNSS antenna, power, PCB, etc.) approx. **¥25–40**
- Above 10k units, cost can drop another 20–30%

> Note: reference prices, subject to market fluctuation.

## Performance

Statistics from real-vehicle tests (errors relative to the reference trajectory; RMSE / mean / max).

### GNSS-Friendly Scenario (10+ min driving)

**Position accuracy:**

| Metric | RMSE (m) | MEAN (m) | MAX (m) |
|--------|----------|----------|---------|
| East (E) | 1.9991 | 0.3654 | 5.3344 |
| North (N) | 3.1027 | -0.1961 | 7.1856 |
| Up (U) | 5.1451 | -5.0857 | 6.8492 |
| Horizontal | 3.6910 | 3.2018 | 8.8117 |

**Attitude accuracy:**

| Metric | RMSE (deg) | MEAN (deg) | MAX (deg) |
|--------|-----------|-----------|-----------|
| Roll | 0.5767 | -0.0786 | 1.9976 |
| Pitch | 0.7533 | 0.1097 | 2.5593 |
| Heading | 0.9920 | 0.0891 | 3.0091 |

### Underground Parking Scenario (10+ min driving)

**Attitude accuracy:**

| Metric | RMSE (deg) | MEAN (deg) | MAX (deg) |
|--------|-----------|-----------|-----------|
| Roll | 0.5380 | 0.4607 | 2.6884 |
| Pitch | 0.4117 | 0.0233 | 2.0731 |

### Urban Comprehensive Scenario (incl. underground parking; 10+ min driving)

**Position accuracy:**

| Metric | RMSE (m) | MEAN (m) | MAX (m) |
|--------|----------|----------|---------|
| East (E) | 7.0807 | 4.8098 | 18.6923 |
| North (N) | 2.5322 | 0.9949 | 7.1240 |
| Up (U) | 6.7758 | -6.6987 | 9.2311 |
| Horizontal | 7.5199 | 6.1896 | 18.6998 |

**Attitude accuracy:**

| Metric | RMSE (deg) | MEAN (deg) | MAX (deg) |
|--------|-----------|-----------|-----------|
| Roll | 0.4637 | 0.0036 | 2.0181 |
| Pitch | 0.4340 | 0.0041 | 1.6473 |
| Heading | 2.0492 | -0.5296 | 7.0060 |

> Note: results depend on reference-trajectory accuracy, road conditions and test conditions; verify performance in your own environment.

## Scope of Work

- IMU mechanization: velocity / position / attitude propagation
- Multi-source observation fusion and error-state filtering
- Online calibration: IMU biases, wheel-speed factor, installation angles
- Embedded-oriented engineering: pure C99, zero dynamic memory, no platform dependency

## Demo

A PC-side demo is provided: it replays raw GNSS / IMU / wheel-speed data, runs the fusion step by step, and outputs a result file for visualization and comparison.

## Disclaimer

This project is for personal technical demonstration. The source code is not open-sourced, and internal technical details are not disclosed. Feedback and discussion are welcome.
