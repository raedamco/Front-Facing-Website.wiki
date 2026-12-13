# Raedam · Parking, space by space

**The closest garage costs $3.50 an hour. Would you walk four more minutes to pay $2?** Raedam was a Portland startup that wanted drivers to make that choice before heading out and know where to park when they arrived.

[**Explore the project**](https://raedam-front-facing-website.web.app/) · [Try the sensor lab](https://raedam-front-facing-website.web.app/lab/) · [Open enforcement](https://theory-parking.web.app/) · [Open operations](https://raedam-internal.web.app/)

[![Finding B12, an iPhone parking visit and the view from the garage office](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/raedam.gif)](https://raedam-front-facing-website.web.app/media/raedam.mp4)

**[Watch Finding B12 (1:13)](https://raedam-front-facing-website.web.app/media/raedam.mp4)** · [Read the walkthrough](https://github.com/raedamco/Front-Facing-Website/blob/main/docs/tour.md) · [Captions](https://raedam-front-facing-website.web.app/media/raedam.srt)

On the way to a meeting at Portland State, a driver chooses Riverplace Garage and finds B12 by the stairs. Level 2 has 11 open spaces. Starting the meter leaves 10. The office sees a paid session for B12 and four other spaces to review. After 45 minutes, the driver gets a $1.50 receipt.

The film pairs [licensed footage](https://raedam-front-facing-website.web.app/credits.txt) with recordings of the SwiftUI app in iOS Simulator and the staff dashboards. The demos run independently with fictional records. The sensor lab is a separate interactive experiment.

| | | | |
|:---:|:---:|:---:|:---:|
| [![B12 in the driver app](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/driver.webp)](https://raedam-front-facing-website.web.app/media/driver.mp4) | [![Occupancy across three floors](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/admin.webp)](https://raedam-front-facing-website.web.app/media/admin.mp4) | [![A console review](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/enforcement.webp)](https://raedam-front-facing-website.web.app/media/enforcement.mp4) | [![Sensor walkthrough](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/sensor.webp)](https://raedam-front-facing-website.web.app/media/sensor.mp4) |
| **[Park](https://github.com/raedamco/Apps)** · Compare prices, choose a level and start the meter. | **[Maintain](https://github.com/raedamco/Admin-Website)** · Compare levels and check battery health. | **[Review](https://github.com/raedamco/Software)** · A nearby session expires while a space remains occupied. | **[Sense](https://raedam-front-facing-website.web.app/lab/)** · Change the scan interval and see how quickly a reading can be confirmed. |

## Try two experiments

**Try a ten-minute visit.** Choose **Quick stop** in the [sensor lab](https://raedam-front-facing-website.web.app/lab/) with three matching scans. A one-minute interval confirms occupancy in two to three minutes with ideal readings. With five minutes between scans, the third reading can arrive too late. Change the rate and unpaid share to see the potential revenue effect.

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
