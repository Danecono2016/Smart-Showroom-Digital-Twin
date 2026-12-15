# AI-Powered Smart Showroom Digital Twin

A camera-free showroom monitor on a Raspberry Pi. Two ultrasonic sensors measure how long someone stays near each product, LEDs and buzzers respond on the spot, and a live web dashboard mirrors what is happening and suggests a related product.

SEP 769 Cyber-Physical Systems, Group 12, McMaster University, June 2026.
Team: Roshni S Rana, Chironjib Datta Chinmoy, Daniel Ebere, Iliyan Moosani, and [Amir Pourhaji](https://github.com/JetRoboticAI) (supervisor).

**Project page with the demo videos:** https://danecono2016.github.io/smart-showroom/
**Final report:** [docs/final_report.pdf](docs/final_report.pdf) · **Slides:** [docs/presentation.pptx](docs/presentation.pptx)
**Source code:** [the group's submission in the class repository](https://github.com/JetRoboticAI/cps-SS-2026/tree/main/SmartShowroomDigitalTwin_Group12)

![Live dashboard during an engagement alert](docs/media/dashboard.webp)

## How it works

1. **Detect.** Each HC-SR04 sensor is read about 6 to 7 times per second. Anything closer than 30 cm counts as a customer, and that zone's LED turns on.
2. **Score.** The engagement score rises in a straight line with dwell time and reaches 100 at 15 seconds.
3. **Alert.** At 15 seconds the zone's buzzer sounds.
4. **Recommend.** At 17 seconds the dashboard shows an accessory bundle for that product. The 2-second gap avoids a suggestion for someone who walks away as the buzzer starts.
5. **Log.** Every sensor cycle is written to a SQLite database.

The recommendation engine is rule-based. It does not use a trained model.

## Hardware

Raspberry Pi 4 Model B, two HC-SR04 sensors, two LEDs with 330 Ω resistors and two active buzzers. Each 5 V ECHO line goes through a 1 kΩ / 2 kΩ divider to protect the Pi's 3.3 V inputs.

| Device | Zone 1 (BCM) | Zone 2 (BCM) |
|---|---|---|
| Sensor TRIG | GPIO 23 | GPIO 5 |
| Sensor ECHO | GPIO 24 | GPIO 6 |
| LED | GPIO 17 | GPIO 27 |
| Buzzer | GPIO 18 | GPIO 22 |

![The prototype](docs/media/hardware.webp)

## Results

From the final report:

| Measure | Result |
|---|---|
| Sensor 1 valid readings (10-minute stress test) | 99.8% |
| Sensor 2 missed readings before the glitch filter | about 15.3% |
| Sensor 2 cycles timed without a false reset, with the filter | 96.7% |
| LED response | about 33 to 50 ms |
| Average dashboard latency over campus Wi-Fi | 124 ms |

**The glitch filter:** Sensor 2 often returned no reading, which reset the dwell timer. The fix was in software: the timer resets only after five misses in a row, about 0.75 s.

**Thresholds changed during the project.** The report's buzzer tests used a 10-second threshold, and the hardware video shows a short debug threshold of about 3 seconds. The final dashboard version uses 15 and 17 seconds.

## Videos

| File | Shows |
|---|---|
| [hardware_demo.mp4](docs/media/hardware_demo.mp4) | Sensors, LEDs, buzzers and terminal output (1:21) |
| [dashboard_demo.mp4](docs/media/dashboard_demo.mp4) | Screen recording of the live dashboard (0:41) |
| [dashboard_on_laptop.mp4](docs/media/dashboard_on_laptop.mp4) | The dashboard filmed on a laptop (2:01) |

The videos are compressed and have no sound. Student numbers were removed from the report and slides.

## Limits and next steps

The prototype covers two zones and cannot tell a customer from a staff member. The report proposes MQTT for more zones, InfluxDB for storage, and machine learning models trained on the logged data.
