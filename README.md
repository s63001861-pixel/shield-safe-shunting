# SHIELD: Smart Hazard Identification for Enhanced Locomotive Defense

A low-cost, semi-autonomous safety system for railway shunting, built and tested as a model-scale prototype. IIT Mandi team project.

**[Full project report (PDF)](SHIELD_Report.pdf)**

![Sensor layout](images/sensor_layout.jpg)

## Problem
Shunting (sorting, coupling and moving cars in a rail yard) still depends on manual signalling. Poor visibility, blind spots and human error lead to collisions. SHIELD watches the track ahead and acts on its own if the operator does not.

## Architecture
| Layer | Hardware |
|---|---|
| Sensing | 2D LiDAR, AI camera, infrared, ultrasonic and Hall sensors |
| Processing | Raspberry Pi (LiDAR, camera inference, decisions), Arduino Uno (sensors, motor control), UART link |
| Actuation and alerts | L298N motor driver, alarm, operator dashboard with video and safety checklist |

![Exploded view](images/exploded_view.jpg)

## Control logic
1. The operator completes a safety checklist before the locomotive can move.
2. LiDAR scans the track and reduces speed when an obstacle enters the safety range.
3. The camera classifies the object to filter false positives.
4. If the critical distance is crossed, IR and ultrasonic sensors command a full stop.
5. Stopping uses reverse drive instead of wheel brakes, to protect the wheels.

![Electronics on the chassis](images/electronics_chassis.jpg)

## Measured results (prototype)
| Parameter | Target | Result |
|---|---|---|
| Detection range | 1-2 m | up to 2 m |
| Distance accuracy | +/-5 cm | +/-3.5 cm average |
| Detection accuracy | 90% | 98% with all sensors |
| Response time | 0.2-0.3 s | 0.255 s average |
| Run time per charge | 20 min | 24.3 min |

### Sensor redundancy
| Active sensors | Detection rate | Response time |
|---|---|---|
| All | 98.0% | 255 ms |
| LiDAR only | 96.5% | 248 ms |
| Camera only | 94.2% | 289 ms |
| IR + ultrasonic only | 91.8% | 312 ms |

Prototype hardware cost: about Rs 46,000.

## Limitations and next steps
- Range of 1-2 m suits only slow shunting; a longer-range LiDAR or radar is the next step.
- Not tested in rain, fog or snow.
- Model-scale motors, battery and mounting.
- The detection model was trained on a limited set of obstacle types.
