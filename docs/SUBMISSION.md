# SynapSense: Embedded Challenge, Fall 2026

SynapSense is a watch that detects tonic–clonic seizures and alerts a phone over Bluetooth. We built it on
the Seeed XIAO nRF52840 Sense.

**Team:** Enes Sissenbi, Ivan Ni, Danish Puri. **Educational prototype.**

This folder has:
- `SynapSense_OnePager.pdf`: the one-page description (deliverable 2)
- `SynapSense_PlatformIO/`: the PlatformIO project (deliverables 3–7)

The watch itself is deliverable 1. It is the XIAO and a 90 mAh LiPo in a 3D-printed case, on a 19 mm strap.

## Where each deliverable is

All paths are in `SynapSense_PlatformIO/`.

| # | Deliverable | Where |
|---|---|---|
| 3 | PlatformIO project | `platformio.ini`, board `seeed-xiao-afruitnrf52-nrf52840-sense`, Arduino framework |
| 4 | IMU data and stored window | `src/imu.cpp` reads the IMU FIFO at 52 Hz. `drainImu()` in `src/main.cpp` keeps the last 30 s in a ring buffer and saves it at every alert |
| 5 | Classifier | `lib/detector/features.cpp` (filter, RMS, FFT, rhythm) and `lib/detector/detector.cpp` (rules and alert states) |
| 6 | Bluetooth | `src/ble_link.cpp`: Alert, Status, Live and Command, used with nRF Connect |
| 7 | Efficient hardware use | IMU FIFO + interrupt with the CPU asleep, IMU double-tap detection, gyro in low-power mode, mic off, FFT once a second, LEDs on a timer, slower BLE advertising after 30 s |

## Build and use

```bash
cd SynapSense_PlatformIO
pio run -t upload
```

In nRF Connect, connect to **SynapSense** and open service `7A3E0001-…`. Subscribe to **Alert** and
**Status** as text. Write `test` to **Command** to get a test alert. The one-pager explains the LEDs and how to
cancel.
