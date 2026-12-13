# What the reconstruction verifies

The first check is simple. Open [level two](https://theory-parking.web.app/?level=2). There should be 40 spaces, 30 occupied and four for review. Review B14. The number for review drops to three and the garage stays 75% full on that level.

[![Review a space and compare occupancy](https://raw.githubusercontent.com/raedamco/Software/master/docs/enforcement.gif)](https://raedam-front-facing-website.web.app/media/enforcement.mp4)

## Repeatable checks

| Component | What the tests exercise | Workflow |
| --- | --- | --- |
| Product tour | Five playable films, screenshots, keyboard navigation, deep links, phone and desktop layouts | [Browser tests](https://github.com/raedamco/Front-Facing-Website/actions/workflows/check.yml) |
| Enforcement | Status, time labels, queue, focus recovery, filters, layout and access to the selected space | [Console checks](https://github.com/raedamco/Software/actions/workflows/check.yml) |
| Operations | Garage and level changes, occupancy totals, sensor replacement, CSV contents and reset | [Dashboard checks](https://github.com/raedamco/Admin-Website/actions/workflows/check.yml) |
| Driver and API | Native builds, visit persistence, time and money, emulated authentication, session isolation and simultaneous checkout | [Driver and services](https://github.com/raedamco/Apps/actions/workflows/checks.yml) |
| Sensor and receiver | C++ packet encoding, UDP reception, Firestore emulator replay, event handlers and three ESP32 build profiles | [Sensor checks](https://github.com/raedamco/Firmware/actions/workflows/verify.yml) |

## A second check in operations

[![Comparing levels and servicing a sensor](https://raw.githubusercontent.com/raedamco/Admin-Website/master/docs/admin.gif)](https://raedam-front-facing-website.web.app/media/admin.mp4)

In [operations](https://raedam-internal.web.app/), start at Riverplace. Filter for low batteries, open A07 and simulate a replacement. The list shrinks to one. Export the snapshot. It still contains 120 sensors and 85 occupied spaces. Reload the page to undo the change.

## Limits

The visitor experience uses sample data. A successful build cannot establish real-world sensor accuracy, garage radio coverage, device battery life, payment settlement or notification delivery. Testing on actual boards and in a garage remains separate work.
