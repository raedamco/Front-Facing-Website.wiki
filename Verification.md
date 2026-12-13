# What the reconstruction verifies

The first check is simple. Open [level two](https://theory-parking.web.app/?level=2). There should be 40 spaces, 30 occupied and four for review. Review B14. The number for review drops to three and the garage stays 75% full on that level.

[![Review a space and compare occupancy](https://raw.githubusercontent.com/raedamco/Software/master/docs/enforcement.gif)](https://raedam-front-facing-website.web.app/media/enforcement.mp4)

## Repeatable checks

| Component | What the tests exercise | Workflow |
| --- | --- | --- |
| Product tour | Film playback, screenshots, keyboard navigation, deep links, team credits, phone and desktop layouts | [Browser tests](https://github.com/raedamco/Front-Facing-Website/actions/workflows/check.yml) |
| Sensor lab | Exhaustive short sequences, measurement boundaries, probability bounds, deadline timing, keyboard operation and reset | [Calculator checks](https://github.com/raedamco/Front-Facing-Website/blob/main/tests/lab.spec.js) |
| Enforcement | Status, time labels, queue, focus recovery, filters, layout and access to the selected space | [Console checks](https://github.com/raedamco/Software/actions/workflows/check.yml) |
| Operations | Garage and level changes, occupancy totals, sensor replacement, CSV contents and reset | [Dashboard checks](https://github.com/raedamco/Admin-Website/actions/workflows/check.yml) |
| Driver and API | Native builds, visit persistence, time and money, emulated authentication, session isolation and simultaneous checkout | [Driver and services](https://github.com/raedamco/Apps/actions/workflows/checks.yml) |
| Arduino | Portable classifier, sketch builds, simulated GPIO, analog input and serial output | [Board matrix and results](https://github.com/raedamco/Firmware/blob/master/docs/boards.md) |
| Receiver and ESP32 | Packet encoding, serial bridge, UDP reception, Firestore emulator replay, event handlers and radio builds | [Sensor checks](https://github.com/raedamco/Firmware/actions/workflows/verify.yml) |

## Check the timing calculation

1. Reset the [sensor lab](https://raedam-front-facing-website.web.app/lab/). The ultrasonic example requires three consecutive votes. At 250 ms per scan the ideal delay spans 500–750 ms. The first scan waits anywhere from zero to one interval.
2. Keep the 1.5 s deadline and change only the interval to 750 ms. The earliest possible third vote lands at 1.5 s. With a uniformly distributed arrival time, the chance of arriving exactly on the first scan is zero. The calculator reports a 100% miss by the deadline.
3. Reset and compare the light sensor with the paired input. Matching readings can reduce false confirmations. Disagreement also creates invalid readings, which can leave the space unknown.

The [model notes](https://github.com/raedamco/Firmware/blob/master/docs/sensor-model.md) give the assumed noise and loss rates, explain why repeated errors can persist and distinguish a missed arrival from a false indication during an entire hour. These numbers describe the selected scenario. Field calibration would require timed observations with independent labels.

## Follow a failure through the firmware

Run the [Replay sketch](https://github.com/raedamco/Firmware/blob/master/docs/arduino.md) and watch the serial monitor. Three consecutive missing echoes after a confirmed occupied state should produce occupied, occupied, then unknown. Three clear echoes should restore open. [Provisioning](Provisioning) also shows how to send a state through the receiver without a board.

## Check operations

[![Comparing levels and servicing a sensor](https://raw.githubusercontent.com/raedamco/Admin-Website/master/docs/admin.gif)](https://raedam-front-facing-website.web.app/media/admin.mp4)

In [operations](https://raedam-internal.web.app/), start at Riverplace. Filter for low batteries, open A07 and simulate a replacement. The list shrinks to one. Export the snapshot. It still contains 120 sensors and 85 occupied spaces. Reload the page to undo the change.

## Limits

The [film](https://raedam-front-facing-website.web.app/media/raedam.mp4) combines [licensed footage and a Phantom VIII photograph](https://raedam-front-facing-website.web.app/credits.txt) with captures of the calculator and applications. The screens use sample data. A successful build cannot establish real-world sensor accuracy, garage radio coverage, device battery life, payment settlement or notification delivery. Testing on actual boards and in a garage remains separate work.
