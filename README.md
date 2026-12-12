# SynapSense

SynapSense is our wrist-worn tonic–clonic seizure alert, built on the Seeed XIAO nRF52840 Sense for the
Embedded Challenge, Fall 2026. Team: Enes Sissenbi, Ivan Ni, Danish Puri. **Educational prototype, not a
medical device.**

## What it does

The watch reads wrist motion from the built-in accelerometer and gyroscope. When it sees **strong, regular
2–8 Hz shaking with wrist rotation for about 8–10 s** (the clonic jerking of a convulsive seizure), it goes
through three steps.

1. **Pre-alert.** The LED blinks amber and the phone gets a warning. The wearer has 10 s to cancel by holding
   the wrist still and **double-tapping** the watch.
2. **Alert.** If nobody cancels, the LED blinks red and the phone gets
   `ALERT #n: possible tonic-clonic seizure` with the confidence, duration and frequency. An update follows
   every 30 s.
3. **Ended.** After 15 s without rhythmic shaking, the phone gets `ENDED #n: shaking lasted Ns`. A 60 s
   cooldown follows, so one seizure gives one alert.

It does **not** detect absence, focal-aware or other low-motion seizures, and vigorous rhythmic activity can
fool it. That is why the pre-alert can be cancelled.

## How it works

The IMU samples at 52 Hz into its own FIFO and wakes the CPU once a second over INT1, so the CPU sleeps in
between (`src/imu.cpp`). We keep the last 30 s of raw samples in a RAM ring buffer and copy it into a snapshot
at every alert (`src/main.cpp`).

Every second, over the last 4 s, we compute the RMS, dominant frequency and rhythm (from an FFT) for the
accelerometer and the gyroscope (`lib/detector/features.cpp`). A window is a candidate when both sensors show
strong, rhythmic 2–8 Hz motion and the wrist is still moving in the newest second. Eight candidates in the
last ten windows start the pre-alert, followed by the alert, ended and cooldown states
(`lib/detector/detector.cpp`). All thresholds are in `DetectorConfig` in `lib/detector/detector.h`.

The phone link is a BLE service with text notifications plus the standard Battery Service
(`src/ble_link.cpp`). The LED patterns run on a FreeRTOS software timer (`src/leds.cpp`).

We built in three safety rules. A double-tap only cancels during the **pre-alert** and only when the wrist is
**steady**, because clonic jerks can look like taps and a seizure must never cancel its own alert. If nobody
cancels, the alert goes out anyway, since the wearer may be unable to respond. Device faults (IMU missing or
stalled, FIFO overrun, clipping, low battery) go on the Status channel and are never sent as seizure alerts.

## LED

| LED | Meaning |
|---|---|
| 3 green blinks | Booted OK |
| Blue blip every 5 s | On, waiting for a phone |
| Green blip every 5 s | On, phone connected |
| Amber blinking | Pre-alert: hold the wrist still and double-tap to cancel |
| Fast red blinking | Alert |
| Red blip every 3 s | An alert happened and was not acknowledged (double-tap or `ack`) |
| Long green | Cancelled or acknowledged |
| 3 quick red | Cancel ignored (wrist still moving) |
| Purple double blink | Sensor fault |

## Phone (nRF Connect)

Open nRF Connect, go to Scanner and connect to **SynapSense**. Open the service `7A3E0001-…` and tap the
triple arrow (subscribe) on **Alert**, **Status** and, for tuning, **Live features**. Set the value display to
text (UTF-8). To send a command, write `test` (sends a test alert), `cancel`, `ack` or `status` to **Command**.

## Build, flash, test

```bash
pio run -e xiao -t upload        # build + flash (export LANG=en_US.UTF-8 if nrfutil complains)
pio test -e native               # detector unit tests on the computer (synthetic seizure, walking, ...)
python tools/monitor.py          # live features + events over USB
python tools/monitor.py --raw --seconds 60 --out recordings/brushing.csv   # record for tuning
make -C tools replay && tools/replay recordings/brushing.csv      # same detector, on the computer
make -C tools check              # real recording: wearing it gives no alert, the 48 s shake gives 1
```

We tested it on a real wrist on 2026-11-23 (`recordings/2026-11-23_wear_then_30s_shake.csv`). In 3.5 min of
strapping it on and moving around, we got zero candidate windows. A 48 s forearm shake (4–6 Hz, 1–2.5 g,
400–850 °/s) gave a pre-alert after 8 s, the alert 10 s later, one alert in total, and "ended, lasted 48 s".
The board and the computer replay gave the same events.

We also tested it live with the phone on 2026-12-11. In nRF Connect we got the pre-alert after 7 s (88%), the
alert after 17 s (100%, 4.5 Hz), ongoing updates, and "ENDED: shaking lasted 42s". The screenshots and a screen
recording of the Live features channel are in `docs/live_test/`.

USB serial commands (115200 baud): `status stream feat test cancel ack dump log`. `dump` prints the 30 s
snapshot saved at the last alert.
