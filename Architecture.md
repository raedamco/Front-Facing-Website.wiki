# What does a parking sensor actually tell us?

**A shorter echo can tell us that something occupies a space. It cannot tell us who parked there or who paid.** Raedam treated those as separate observations and put them side by side for the people running a garage.

[![From an empty stall to a car and back](https://raw.githubusercontent.com/raedamco/Firmware/master/docs/sensor.gif)](https://raedam-front-facing-website.web.app/media/sensor.mp4)

## Follow four readings

In the [sensor replay](https://github.com/raedamco/Firmware/blob/master/Server/demo.js), an eight-byte packet carries a sensor identifier and an echo time. The receiver divides the sound’s round-trip distance by two. For this bench scenario, a surface within 100 cm counts as occupied.

| Echo | Distance | What the receiver records |
|---:|---:|---|
| 12,000 µs | 205.8 cm | The floor is visible. Start an open interval. |
| 4,000 µs | 68.6 cm | A roof is closer. Start an occupied interval. |
| 4,100 µs | 70.3 cm | The car is still there. Extend the existing interval. |
| 12,000 µs | 205.8 cm | The car has left. Start the next open interval. |

Four observations become three intervals. The receiver ignores stale arrivals. The [engineering guide](https://github.com/raedamco/Firmware/blob/master/docs/engineering.md) shows the packet bytes, the sampling rules and the distinction between an interval count and elapsed time.

## Start a visit

[![A driver starts parking, advances the clock and gets a receipt](https://raw.githubusercontent.com/raedamco/Apps/master/docs/driver.gif)](https://raedam-front-facing-website.web.app/media/driver.mp4)

The [native meter](https://github.com/raedamco/Apps/blob/master/Raedam/Raedam/Driver/Visit.swift) derives elapsed time from a start time. At 200 cents per hour, 2,700 seconds costs 150 cents. A separate [local service](https://github.com/raedamco/Apps/tree/master/Server) tests client identity, server pricing and concurrent checkout with Firebase emulators.

## Reconcile the two signals

| Sensor | Session | Staff view |
| --- | --- | --- |
| Open | None | The space is available. |
| Occupied | Valid | [B12](https://theory-parking.web.app/?space=B12) appears as paid. |
| Occupied | Expired | [B14](https://theory-parking.web.app/?space=B14) needs a review. |
| Occupied | Missing | [B07](https://theory-parking.web.app/?space=B07) has no matching session. |

Marking a space reviewed changes the staff queue while leaving the sensor reading alone. An attendant can undo that action. The [garage model](https://github.com/raedamco/Software/blob/master/src/garage.ts) and [operations snapshot](https://github.com/raedamco/Admin-Website/blob/master/docs/operations.md) agree on 85 occupied spaces across three levels.

## Where the demos connect

The public sites start from matching fictional examples. They run independently. The accelerated native timer does not drive the fixed 2:18 PM console clock. The sensor film uses a separate bench fixture, stall 260. Live integrations, operator identity, payment settlement and deployment to a garage are outside this reconstruction.
