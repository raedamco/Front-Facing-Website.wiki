# Raedam · Parking, space by space

**A garage has ten open spaces. Which ten?** Raedam was a Portland startup building a way to answer that question. An ultrasonic sensor could tell when a car pulled in. A driver could start a session on a phone. Garage staff could see where the two didn’t line up.

[**Explore Raedam**](https://raedam-front-facing-website.web.app/) · [Try enforcement](https://theory-parking.web.app/) · [Open operations](https://raedam-internal.web.app/) · [Read the wiki](https://github.com/raedamco/Front-Facing-Website/wiki)

[![A car arrives, the driver starts a session, and garage staff review the floor plan](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/raedam.gif)](https://raedam-front-facing-website.web.app/media/raedam.mp4)

**[Watch the 45-second product tour](https://raedam-front-facing-website.web.app/media/raedam.mp4)** · [Read the walkthrough](https://github.com/raedamco/Front-Facing-Website/blob/main/docs/tour.md)

The film combines a sensor replay, the SwiftUI driver app and both browser dashboards. These rebuilt prototypes use simulated visits. You can explore the garage without an account.

| | | | |
|:---:|:---:|:---:|:---:|
| [![A car shortens the echo](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/sensor.webp)](https://raedam-front-facing-website.web.app/media/sensor.mp4) | [![B12 on an iPhone](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/driver.webp)](https://raedam-front-facing-website.web.app/media/driver.mp4) | [![A console review](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/enforcement.webp)](https://raedam-front-facing-website.web.app/media/enforcement.mp4) | [![A sensor health check](https://raw.githubusercontent.com/raedamco/Front-Facing-Website/main/docs/admin.webp)](https://raedam-front-facing-website.web.app/media/admin.mp4) |
| **[Detect](https://github.com/raedamco/Firmware)** · A car pulls in. The echo returns eight milliseconds sooner. | **[Park](https://github.com/raedamco/Apps)** · The driver checks B12 and starts the meter at $2 an hour. | **[Review](https://github.com/raedamco/Software)** · A nearby session expires, but the space is still occupied. | **[Maintain](https://github.com/raedamco/Admin-Website)** · A manager finds the two sensors with low batteries. |

## Try a review

1. Open [B12](https://theory-parking.web.app/?space=B12) to see a car with a valid session.
2. Compare [B14](https://theory-parking.web.app/?space=B14), where the session expired 18 minutes ago. Mark the space reviewed. The queue gets shorter while the occupancy stays the same.
3. Open [the occupancy chart](https://theory-parking.web.app/?view=occupancy) and find the busiest hour.

The garage and sessions are simulated. The public console never issues a citation or charges a card.

## Go deeper

| Guide | What you can learn |
| --- | --- |
| [Architecture](Architecture) | Trace an echo, a parking session and a review through the system. |
| [Provisioning](Provisioning) | Run all five repositories locally and understand what belongs on Hosting. |
| [Verification](Verification) | Reproduce the checks and see which parts still require hardware. |
| [Origins](Origins) | Meet the original team and read Portland State’s contemporary coverage. |
