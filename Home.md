# Raedam · Parking, space by space

**A garage has ten open spaces. Which ten?** Raedam was a Portland startup building a way to answer that question. A sensor could report whether a car was present, a driver could start a parking session, and garage staff could see where those two records disagreed.

[**Explore the project**](https://raedam-front-facing-website.web.app/) · [Try the sensor lab](https://raedam-front-facing-website.web.app/lab/) · [Open enforcement](https://theory-parking.web.app/) · [Open operations](https://raedam-internal.web.app/)

[![A tour of the sensor lab, driver app, parking review and facility operations](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/raedam.gif)](https://raedam-front-facing-website.web.app/media/raedam.mp4)

**[Watch the two-minute film](https://raedam-front-facing-website.web.app/media/raedam.mp4)** · [Read the walkthrough](https://github.com/raedamco/Front-Facing-Website/blob/main/docs/tour.md) · [Captions](https://raedam-front-facing-website.web.app/media/raedam.srt)

At 2:18 on Friday, four spaces need a check. B14’s paid hour ended at two. Is the car still there? Follow an attendant from the review queue to the garage floor, then see why marking the space reviewed leaves the occupancy count at 30.

The film combines live-action footage, a [Phantom VIII photograph by Damian B Oh](https://raedam-front-facing-website.web.app/credits.txt) and captures of the rebuilt applications. The demos run independently with fictional parking sessions and sensor readings.

| | | | |
|:---:|:---:|:---:|:---:|
| [![Sensor walkthrough](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/sensor.webp)](https://raedam-front-facing-website.web.app/media/sensor.mp4) | [![B12 in the driver app](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/driver.webp)](https://raedam-front-facing-website.web.app/media/driver.mp4) | [![A console review](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/enforcement.webp)](https://raedam-front-facing-website.web.app/media/enforcement.mp4) | [![Occupancy across three floors](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/admin.webp)](https://raedam-front-facing-website.web.app/media/admin.mp4) |
| **[Sense](https://raedam-front-facing-website.web.app/lab/)** · Change the scan interval and see how quickly a reading can be confirmed. | **[Park](https://github.com/raedamco/Apps)** · The driver checks B12 and starts the meter at $2 an hour. | **[Review](https://github.com/raedamco/Software)** · A nearby session expires while a space remains occupied. | **[Maintain](https://github.com/raedamco/Admin-Website)** · A manager finds sensors with low batteries. |

## Try two experiments

**Change the scan interval.** Open the [sensor lab](https://raedam-front-facing-website.web.app/lab/) and leave the deadline at 1.5 seconds. Change the interval from 250 ms to 750 ms. The third scan can no longer reliably fit in the window. Try the light sensor and paired inputs to see how changing the signal changes the estimated risk.

**Check the floor.** Compare [B12](https://theory-parking.web.app/?space=B12), where the driver has time left, with [B14](https://theory-parking.web.app/?space=B14), where the session expired 18 minutes ago. Mark B14 reviewed. The queue gets shorter and the occupancy stays the same. No action charges a card or issues a citation.

## Go deeper

| Guide | What you can learn |
| --- | --- |
| [Architecture](Architecture) | Trace a reading, a parking session and a staff review. |
| [Sensor mathematics](https://github.com/raedamco/Firmware/blob/master/docs/sensor-model.md) | Work through thresholds, noise, repeated errors and missed arrivals. |
| [Arduino guide](https://github.com/raedamco/Firmware/blob/master/docs/arduino.md) · [Board matrix](https://github.com/raedamco/Firmware/blob/master/docs/boards.md) | Choose an example, check board coverage and try a replay. |
| [Provisioning](Provisioning) | Run the five repositories locally and understand what belongs on Hosting. |
| [Verification](Verification) | Reproduce the checks and see which parts still need a physical test. |
| [Origins](Origins) | Meet the original team and read Portland State’s contemporary coverage. |
