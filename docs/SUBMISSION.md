# SynapSense: Embedded Challenge, Fall 2026

SynapSense is our wrist-worn prototype on the Seeed XIAO nRF52840 Sense. It detects the rhythmic jerking of a
tonic–clonic seizure and alerts a paired phone over Bluetooth.

**Team:** Enes Sissenbi, Ivan Ni, Danish Puri. **Educational prototype.**

This folder has `SynapSense_OnePager.pdf`, the one-page description (deliverable 2), and
`SynapSense_PlatformIO/`, the PlatformIO project (deliverables 3–7). The wearable itself (deliverable 1) is the
physical device: the XIAO and a 90 mAh LiPo in a 3D-printed case, on a 19 mm strap with 20 mm spring bars.

## Where each deliverable is in the code

All paths are inside `SynapSense_PlatformIO/`.

**3. PlatformIO project.** `platformio.ini` uses the board `seeed-xiao-afruitnrf52-nrf52840-sense` with the
Arduino framework.

**4. IMU data and stored window.** `src/imu.cpp` reads the LSM6DS3TR-C through its FIFO at 52 Hz with one
interrupt per second. `drainImu()` in `src/main.cpp` keeps the last 30 s in a ring buffer
(`lib/detector/sample_ring.h`) and saves it as a snapshot at every alert.

**5. Classifier.** `lib/detector/features.cpp` does the filter, RMS, FFT, dominant frequency and rhythm.
`lib/detector/detector.cpp` has the rules, the 8-of-10 confirmation, and the pre-alert, alert, ended and
cooldown states.

**6. Bluetooth to the phone.** `src/ble_link.cpp` has the Alert, Status, Live and Command characteristics plus
the Battery Service, which we use with nRF Connect.

**7. Efficient use of the hardware.** We use the IMU FIFO and interrupt with the CPU asleep in between, the
IMU's own double-tap detection, the gyro in normal mode, the microphone off, the FFT once per second, LEDs driven
by a FreeRTOS timer, and slower BLE advertising after 30 s.

## Build and use

```bash
cd SynapSense_PlatformIO
pio run -t upload   # build and flash the watch
```

On the phone, open nRF Connect, connect to **SynapSense** and open the service `7A3E0001-…`. Subscribe to
**Alert** and **Status** and show them as text. Write `test` to **Command** to get a test alert. The one-pager
explains the LED signals and how to cancel an alert.
