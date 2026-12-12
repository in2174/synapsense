# How SynapSense works: a code walkthrough

This is for our team (Enes, Ivan, Danish). It takes about 15 minutes to read top to bottom. File paths are
inside the PlatformIO project.

## One second in the life of the watch

```
 IMU collects 52 samples (1 s)  ──INT1──►  main loop wakes up
                                                │
                     drainImu() reads them ◄────┘
                       │            │
          30 s ring buffer     FeatureExtractor  (looks at the last 4 s)
          (kept for "dump")          │
                                Detector  (is this a seizure?)
                                     │
                         LED  +  Bluetooth  +  USB serial
                                     │
                              loop goes back to sleep
```

The CPU works for a short moment each second and sleeps the rest of the time.

## The files, in reading order

| File | What it does |
|---|---|
| `src/main.cpp` | Ties everything together: `setup()`, `loop()`, events to the LED and phone |
| `src/imu.h`, `src/imu.cpp` | Sets up and reads the IMU (LSM6DS3TR-C) |
| `lib/detector/sample_ring.h` | Ring buffer that keeps the newest N items |
| `lib/detector/features.h/.cpp` | Turns samples into numbers (strength, frequency, rhythm) |
| `lib/detector/fft.h/.cpp` | The FFT (standard radix-2 algorithm) |
| `lib/detector/detector.h/.cpp` | The rules and the alert state machine |
| `src/leds.h/.cpp` | LED blink patterns |
| `src/ble_link.h/.cpp` | Bluetooth service for the phone |
| `src/commands.h` | Turns text like `cancel` into a command |
| `test/test_detector/` | Tests that run on the computer |

The `.h` files list what exists and the `.cpp` files have the code.

## 1. Reading the IMU: `imu.cpp`

The IMU sits on the internal I2C bus `Wire1` at address `0x6A`. We set it up by writing its registers once in
`begin()`, and each register write is in binary with a comment under each bit field, the same way we write
timer registers in class:

```cpp
  write(CTRL1_XL, 0b01101100);
  //                xxxx - Accel 416 Hz (fast enough for the tap engine)
  //                    xx - +/-8 g
  //                      xx - Default filter
```

The IMU is powered from a GPIO pin, so we turn that pin on first and check the chip ID (`WHO_AM_I` must read
`0x6A`). The accelerometer is set to ±8 g and runs at 416 Hz inside the IMU, only so the double-tap engine can
see sharp taps. The gyroscope is set to ±2000 °/s at 52 Hz in normal (power-saving) mode. The IMU's FIFO
stores accel and gyro samples at 52 Hz, and when 52 samples (1 s) are waiting it raises INT1, which is our
interrupt. The IMU also detects double-taps itself and raises INT1 for those too.

`readFifo()` empties the FIFO. It asks how many 16-bit words are waiting, skips ahead to the start of a sample
(each sample is 6 words: gyro x, y, z, then accel x, y, z), and reads 5 samples per I2C transfer because the
Wire buffer holds 64 bytes. Each low/high byte pair becomes one 16-bit count, and `kAccelG` and `kGyroDps`
convert counts to g and °/s.

## 2. Storing the data window: `main.cpp` and `sample_ring.h`

Every sample goes into `recent`, a ring buffer of 30 s (1560 samples). A ring buffer is a fixed array where the
newest sample overwrites the oldest once it is full, so it always holds the last 30 s and memory use never
grows. When an alert fires, we copy the 30 s into `snapshot`, and the serial command `dump` prints it. This is
the data window stored on the controller that the brief asks for.

## 3. Turning samples into numbers: `features.cpp`

`push()` takes one sample at a time. Every 52 samples (1 s) it looks at the last 4 s (208 samples) and computes
the features. The windows overlap, so we get a new answer every second.

First, a 0.5 Hz high-pass filter removes anything constant, which is gravity (about 1 g) and gyro drift, so only
the motion is left. Next we compute the RMS over all 3 axes, which tells us how strong the motion is. A still
wrist is about 0.01 g, and a seizure-like shake is about 1–2.5 g and 400–850 °/s. We also compute the RMS of
only the newest second, to check that the wrist is moving right now and not just somewhere in the last 4 s.

Then we take the FFT, which splits the motion into frequencies from 0 to 26 Hz in bins of 52 / 256 = 0.2 Hz.
Before the FFT we fade the edges of the window with a Hann window, which keeps the bins clean. We do this for
x, y and z and add the three results, so it does not matter how the watch sits on the wrist. The dominant
frequency is the tallest bin between 0.6 and 15 Hz. The rhythm is the share of all the motion that sits in that
bin (±0.4 Hz) or at twice its frequency, since jerky shaking is not a pure sine wave and part of it shows up at
the second harmonic. Regular shaking scores about 0.5–0.9, and mixed, random movement scores lower. Slow
everyday movements can also look regular, but they fail the 2–8 Hz test.

All of this is done separately for the accelerometer and the gyroscope.

## 4. Deciding: `detector.cpp`

A window is a candidate when four things are true at once. The acceleration RMS is at least 0.3 g and the
rotation RMS is at least 100 °/s. The newest second alone reaches 70% of those, so the wrist is still moving.
The dominant frequency of both sensors is 2–8 Hz (walking arm swing is about 1 Hz). The rhythm of both sensors
is at least 0.3, so the motion is regular and not random. The detector keeps the last 10 answers in a plain
array (`was_candidate_`, newest first).

```
IDLE ──8 of last 10 are candidates──► PRE_ALERT ──10 s, no cancel──► ALERT ──15 s without shaking──► COOLDOWN
                                          │                            │                                  │
                                   cancel (tap or phone)         cancel (phone only)            60 s later
                                          └──────────────► COOLDOWN ◄──┘                                  ▼
                                                                                                        IDLE
```

In PRE_ALERT the LED blinks amber, the phone gets a warning, and the wearer has 10 s to cancel. No cancel
means an alert, because the person may be unconscious. In ALERT the LED blinks red, the phone gets the alert,
and an update goes out every 30 s while the shaking continues. The event ends after 15 s without shaking, and
this check uses looser thresholds (hysteresis) so a short pause does not end it too early. COOLDOWN then
blocks new alerts for 60 s, so one seizure gives one alert.

A double-tap only counts during the pre-alert and only when the wrist is steady, because violent jerks can look
like taps and a seizure must never cancel its own alert. A cancel from the phone always counts.

The confidence in the alert is 60% times the share of the last 10 windows that were candidates, plus 40% times
how clean the rhythm was.

## 5. Telling people: `leds.cpp`, `ble_link.cpp`, `commands.h`

Each LED pattern is a list of steps (color, milliseconds). A FreeRTOS software timer shows a step and sets
itself to fire when the step ends, so the CPU only wakes when the LED changes. There is a looping background
pattern (for example, a blue blip every 5 s) and one-shot patterns (for example, the long green "cancelled")
that go back to the background when they finish.

The watch shows up over BLE as `SynapSense`. It has one custom service with four characteristics. **Alert**
carries pre-alerts, alerts, updates, "ended" and "cancelled". **Status** carries the state, battery, activity
and faults. **Live** carries the features every second, for tuning. **Command** is where the phone writes
`cancel`, `ack`, `test` or `status`. Notify means the watch pushes new text to the phone as soon as it changes.
If an alert happens while no phone is listening, we send it again when a phone subscribes.

`parseCommand()` turns text into a command, and the phone and USB serial use the same words.

## 6. The main loop: `main.cpp`

`setup()` runs once and starts serial, turns the microphone off, and sets up the LEDs, Bluetooth, the IMU, the
interrupt and the first battery reading.

Each pass of `loop()` first sleeps until the IMU interrupt or Bluetooth wakes it, for at most 1 s. The ISR only
gives a semaphore (a wake-up token) and the loop takes it, and while it waits FreeRTOS puts the chip to sleep.
The loop then reads the IMU with `drainImu()` and restarts the IMU if no data has arrived for 3 s (fault
`imu-stall`). It runs any phone or serial command, reads the battery once a minute, sends a status every 30 s
or when a fault appears, and updates the LED. If INT1 is still high because more data is waiting, it goes
around again without sleeping.

Faults (IMU missing or stalled, FIFO overrun, clipping, low battery) only go to the Status channel and are never
sent as seizure alerts.

## 7. How we know it works

`pio test -e native` runs 18 tests on the computer. They feed synthetic motion through the same code: a
seizure, walking, running, tooth brushing, clapping, waving, and the cancel rules. `tools/replay` runs a real
recording from the watch through the same code on the computer, and `make -C tools check` checks that wearing
it gives no alert and the 48 s shake gives exactly one. The board and the replay give the same events, so the
computer tests match what the watch does.

## Words you might be asked about

| Word | Meaning here |
|---|---|
| I2C | Two-wire bus the CPU uses to talk to the IMU |
| Register | A numbered setting inside the IMU (we write numbers to configure it) |
| FIFO | First-in-first-out memory inside the IMU, holds 1 s of samples for us |
| Interrupt / ISR | A pin signal that makes the CPU run a short function (the ISR) right away |
| Semaphore | A wake-up token between the ISR and the main loop |
| Tickless idle | FreeRTOS sleeps the chip when no task has work to do |
| RMS | Root mean square, the typical size of a signal |
| High-pass filter | Removes slow or constant parts (gravity, drift) |
| FFT | Fast Fourier Transform, splits a signal into its frequencies |
| Hann window | Fades the edges of the 4 s window before the FFT |
| Harmonic | A frequency at 2×, 3×… a base frequency |
| Ring buffer | Fixed-size buffer that overwrites its oldest item |
| State machine | A set of states with rules for moving between them |
| Hysteresis | Easier to stay in a state than to enter it (avoids flickering) |
| BLE service / characteristic | A group of values on a Bluetooth device / one value in it |
| Notify | The device pushes a new value to the phone without being asked |

## Questions we might get

**Why 52 Hz?** Seizure jerks are 2–8 Hz, and to see 8 Hz we need more than 16 samples per second (Nyquist).
52 Hz is an IMU rate comfortably above that, and lower rates save power.

**Why a 4 s window every 1 s?** 4 s holds 8–32 jerks, which is enough for a clear frequency, and updating every
second keeps the reaction fast.

**Why both the accelerometer and the gyroscope?** Seizure jerks shake and rotate the wrist. Tooth brushing
mostly shakes, and walking mostly swings slowly, so requiring both cuts false alarms.

**How do we avoid false alarms?** Several features must agree, it needs 8 of 10 seconds, and the wearer can
cancel a pre-alert.

**What if the person can't cancel?** Silence means alert. Cancelling needs a deliberate action.

**Why can't a tap cancel an alert that was already sent?** Jerks can look like taps, and a seizure must never
cancel its own alert. Only the phone can cancel at that point.

**How is it power-efficient?** The IMU buffers samples and interrupts once a second, and the CPU sleeps in
between. The IMU detects taps in hardware, the gyro runs in power-saving mode, the microphone is off, the LED
and battery work runs on timers, and Bluetooth advertising slows down after 30 s.

**What's stored on the board?** The last 30 s of raw samples, always, plus a copy frozen at each alert.

**What if the phone isn't connected during an alert?** The LED still shows it, and the alert is sent when the
phone reconnects and subscribes.

**What can't it detect?** Seizures without strong shaking, such as absence, focal-aware and atonic seizures. It
also gives no warning before the shaking starts.

**How did we test without real seizures?** Synthetic seizure signals in the tests, plus a real recording of a
simulated convulsion (forearm shaking) and of normal wear.
