# What does a parking sensor actually tell us?

**An echo can tell us something is in a space. It cannot tell us who parked there or who paid.** Raedam treated those as separate observations and put them side by side for the people running a garage.

[Open the sensor lab](https://raedam-front-facing-website.web.app/lab/) · [Explore the Arduino sketches](https://github.com/raedamco/Firmware/blob/master/docs/arduino.md) · [Read the derivation](https://github.com/raedamco/Firmware/blob/master/docs/sensor-model.md)

## From one vote to a confirmed state

The [portable classifier](https://github.com/raedamco/Firmware/blob/master/src/RaedamParking.h) turns a sensor reading into one of four votes. An open or occupied vote can confirm a change. A hold vote keeps the previous state. Invalid evidence means the reading cannot be used. Both hold and invalid interrupt a pending streak.

| Input | How a vote is formed |
| --- | --- |
| Ultrasonic | Convert echo time to distance. The example votes occupied at 2–100 cm and open at 110–400 cm. |
| Light | Compare the reading with two calibrated references. With empty at 800 and covered at 300, 500 or less votes occupied and 600 or more votes open within the 10-bit range. |
| Digital | A switch or beam reports the configured active level. The signal must remain active during occupancy. |
| Ultrasonic and light | Matching valid votes pass through. A conflict or a failed reading counts as invalid. |
| Optical time of flight | The short-range bench example votes occupied at 3–35 cm and open at 45–100 cm. |

By default, three matching readings confirm a change. Three invalid readings in succession or at least five seconds since the last valid reading lead to **unknown**. Unknown does not release the space.

At 250 ms between scans, a driver can arrive just before a scan or just after one. Even perfect evidence takes 500–750 ms to confirm. The [accuracy experiment](https://raedam-front-facing-website.web.app/lab/#technical) includes that arrival phase, plus adjustable noise, bias, losses and persistence. It treats an hour of false indications separately from the chance of missing an arrival by a deadline.

## How much of a visit goes unseen?

The [visit calculator](https://raedam-front-facing-website.web.app/lab/) starts with an open space and ideal readings. The arrival can fall anywhere between two scans. With three matching votes, the first reading takes up to one scan interval and the next two take two more intervals.

| Time between scans | Confirmation time | Effect on a ten-minute visit |
| --- | --- | --- |
| 1 minute | 2–3 minutes | Every modeled visit registers. On average, 2½ minutes pass before confirmation. |
| 4 minutes | 8–12 minutes | Half of arrivals get a third scan in time. |
| 5 minutes | 10–15 minutes | Even the earliest third scan coincides with departure. A typical visit ends before confirmation. |

In the [calculation](https://github.com/raedamco/Front-Facing-Website/blob/main/public/lab/economics.js), the value of unseen time equals the hourly rate multiplied by unseen hours across all visits. Only the assumed unpaid share counts as missed revenue. A separate estimate values the delay in showing a newly vacant space, assuming another driver would immediately take it. Keep those amounts separate.

These minute-scale examples model a different polling design. The portable firmware’s five-second freshness limit would need to change before it could support those intervals. The short-deadline accuracy experiment has its own settings.

## Two paths into the receiver

The newer [serial bridge](https://github.com/raedamco/Firmware/blob/master/Server/serial.js) accepts a filtered state line such as `R1,260,LIGHT,OCCUPIED`. A lost stream can report `UNKNOWN` without inventing a distance.

The older ESP32 path sends unfiltered echo data. The [local UDP replay](https://github.com/raedamco/Firmware/blob/master/Server/demo.js) demonstrates that format using stall 260. Its receiver applies a single 100 cm threshold. This path has different timing and confirmation rules from the portable sketches.

| Echo | Distance | Receiver action |
| ---: | ---: | --- |
| 12,000 µs | 205.8 cm | Start an open interval. |
| 4,000 µs | 68.6 cm | Start an occupied interval. |
| 4,100 µs | 70.3 cm | Extend the occupied interval. |
| 12,000 µs | 205.8 cm | Start the next open interval. |

Successive observations with the same state and source can extend an interval. The receiver timestamps arrivals because the binary packet lacks a clock. The [engineering guide](https://github.com/raedamco/Firmware/blob/master/docs/engineering.md) shows the bytes and explains why counting intervals differs from measuring elapsed time.

## Choose a garage and start a visit

[![A driver compares garages, selects Level 2 and B12, starts parking and gets a receipt](https://raw.githubusercontent.com/raedamco/Apps/master/docs/driver.gif)](https://raedam-front-facing-website.web.app/media/driver.mp4)

The SwiftUI finder shows walking times and available spaces at three sample garages near Portland State University. Riverplace has the shortest walk at four minutes. Its 36 openings are split across three levels with 6, 11 and 19 spaces available. The driver selects B12 by the stairs on [the 40-space floor plan](https://github.com/raedamco/Apps/blob/master/Raedam/Raedam/Driver/GaragePlan.swift). Starting the meter leaves 10 spaces open on Level 2 and 35 in the garage. Ending the visit restores availability in the app.

The [native meter](https://github.com/raedamco/Apps/blob/master/Raedam/Raedam/Driver/Visit.swift) derives elapsed time from a start time. At checkout, the sample receipt shows $1.50 for 2,700 seconds of parking. A separate [local service](https://github.com/raedamco/Apps/tree/master/Server) tests identity, pricing and concurrent checkout with Firebase emulators.

## Reconcile the two signals

| Sensor | Session | Staff view |
| --- | --- | --- |
| Open | None | The space is available. |
| Occupied | Valid | [B12](https://theory-parking.web.app/?space=B12) appears as paid. |
| Occupied | Expired | [B14](https://theory-parking.web.app/?space=B14) needs a review. |
| Occupied | Missing | [B07](https://theory-parking.web.app/?space=B07) has no matching session. |

The Level 2 snapshot shows 30 occupied spaces, four of which need review. B12 has a 2:14 PM detection and a 2:15 PM session start. Marking a space reviewed changes the queue and preserves its sensor and payment history. The [garage model](https://github.com/raedamco/Software/blob/master/src/garage.ts) and [operations snapshot](https://github.com/raedamco/Admin-Website/blob/master/docs/operations.md) agree on 85 occupied spaces across three levels.

## Where the demos connect

The public sites use matching fictional examples and run independently. The accelerated driver timer does not change the fixed 2:18 PM console clock. Adjusting a threshold assumption in the lab does not reconfigure a board or alter the parking dashboard. Payment settlement, live enforcement and deployment to a garage are outside this reconstruction.
