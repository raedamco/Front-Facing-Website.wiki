# Run Raedam locally

**For a first look, [open the product tour](https://raedam-front-facing-website.web.app/).** The demos, films and screenshots are available without registration. Running the code locally requires no customer data, service account or payment key.

## The three browser projects

Install an up-to-date Node.js 24 release and Git. Start from a new parent directory.

```sh
git clone https://github.com/raedamco/Front-Facing-Website.git
git clone https://github.com/raedamco/Software.git
git clone https://github.com/raedamco/Admin-Website.git
for repo in Front-Facing-Website Software Admin-Website; do
  (cd "$repo" && npm ci && npx playwright install chromium && npm run check) || exit 1
done
```

Run the desired project from the parent directory. Use separate terminals to run several at once.

| Command | Result |
| --- | --- |
| `npm --prefix Front-Facing-Website start` | [Tour](http://127.0.0.1:4180/) and [sensor lab](http://127.0.0.1:4180/lab/) on port 4180 |
| `npm --prefix Software run dev` | Console at the local URL printed by Vite |
| `npm --prefix Admin-Website start` | Operations at [127.0.0.1:4181](http://127.0.0.1:4181/) |

Navigation between projects uses the public demo URLs. Each local project also works directly. Use the printed address to stay on a local instance.

### Try the two lab experiments

Open the [local lab](http://127.0.0.1:4180/lab/) and choose **Quick stop**. Leave **Matching scans** at three. Compare one-minute and five-minute intervals for the ten-minute visit. Change the rate and the unpaid share to see how a delay affects the estimate.

Jump to [sensor accuracy](http://127.0.0.1:4180/lab/#technical) to change the input, deadline or noise assumptions. The [model notes](https://github.com/raedamco/Firmware/blob/master/docs/sensor-model.md) cover the reasoning. The browser performs both calculations locally with separate controls.

To run just the calculator checks after installing the dependencies above, use the following command from the parent directory.

```sh
npm --prefix Front-Facing-Website test -- tests/lab.spec.js tests/economics.spec.js
```

## The driver

On macOS with Xcode, use Swift 6 to build and run the desktop host. For iOS, open the [Xcode project](https://github.com/raedamco/Apps/tree/master/Raedam) in the checkout and select an iOS 17 or newer simulator.

```sh
git clone https://github.com/raedamco/Apps.git
cd Apps
swift test
swift run DriverDemo
```

In the garage finder, look for the four-minute walk to Portland State University and 36 open spaces. Select Riverplace Garage and then Level 2. B12 is already highlighted by the stairs. Start parking, tap **Skip 15 min** three times and end the session. The local clock continues to run between taps. Check **History** to see the selected garage, level and space.

From the Apps directory, [the service guide](https://github.com/raedamco/Apps/blob/master/Server/README.md) explains how to run the optional authentication, database and Functions tests with Node.js 24.12 or later in the 24.x series and Java 21. Use the isolated emulator project defined in the repository.

## The sensor bench

In a fresh terminal, replay the four readings without a board.

```sh
git clone https://github.com/raedamco/Firmware.git
cd Firmware
npm --prefix Server ci --ignore-scripts
npm --prefix Server test
node Server/demo.js
```

The receiver starts on loopback. You should see open, occupied, occupied and open. The [bench guide](https://github.com/raedamco/Firmware/blob/master/docs/bench.md) covers PlatformIO profiles, an isolated database emulator, radio settings and troubleshooting.

### Compile a sketch without a sensor

From the Firmware checkout with Arduino CLI installed, compile the replay for an Uno.

```sh
arduino-cli core update-index
arduino-cli core install arduino:avr@1.8.8
arduino-cli compile --fqbn arduino:avr:uno --library . examples/Replay
```

This command compiles the sketch and leaves the board untouched. The [Arduino guide](https://github.com/raedamco/Firmware/blob/master/docs/arduino.md) includes IDE setup, serial output, light calibration and examples for each sensor. Use the [board matrix](https://github.com/raedamco/Firmware/blob/master/docs/boards.md) to choose a target or try the Uno simulator.

### Replay a filtered state over serial

Start the local receiver with `npm --prefix Server start`. In a second terminal in the Firmware checkout, send two sample lines through the bridge.

```sh
printf 'R1,260,LIGHT,OPEN\nR1,260,LIGHT,OCCUPIED\n' | node Server/serial.js
```

Look for open, occupied and finally unknown. Closing the input signals a disconnect. The bridge also reports unknown after five seconds of silence on an established stream. This path carries the sketch’s filtered state, so there is no echo time to convert. Stop the local receiver with Ctrl+C.

## Public release boundaries

| Repository | Static directory | Audience |
| --- | --- | --- |
| Front-Facing-Website | `public/` | Product tour and sensor lab |
| Software | `dist/` after `npm run build` | Enforcement demo |
| Admin-Website | `public/` | Operations demo |

Each project has its own Hosting site. For a fork, replace both the project and site identifiers with your own before publishing. Deploy only the intended static directory. Local emulator projects, database rules and Functions have separate lifecycles. No service credentials belong in any browser bundle.
