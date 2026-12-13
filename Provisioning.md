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
| `npm --prefix Front-Facing-Website start` | Tour at [127.0.0.1:4180](http://127.0.0.1:4180/) |
| `npm --prefix Software run dev` | Console at the local URL printed by Vite |
| `npm --prefix Admin-Website start` | Operations at [127.0.0.1:4181](http://127.0.0.1:4181/) |

Navigation between projects uses the public demo URLs. Each local project also works directly. Use the printed address to stay on a local instance.

## The driver

On macOS with Xcode, use Swift 6 to build and run the desktop host. For iOS, open the [Xcode project](https://github.com/raedamco/Apps/tree/master/Raedam) in the checkout and select an iOS 17 or newer simulator.

```sh
git clone https://github.com/raedamco/Apps.git
cd Apps
swift test
swift run DriverDemo
```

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

## Public release boundaries

| Repository | Static directory | Audience |
| --- | --- | --- |
| Front-Facing-Website | `public/` | Product tour |
| Software | `dist/` after `npm run build` | Enforcement demo |
| Admin-Website | `public/` | Operations demo |

Each project has its own Hosting site. For a fork, replace both the project and site identifiers with your own before publishing. Deploy only the intended static directory. Local emulator projects, database rules and Functions have separate lifecycles. No service credentials belong in any browser bundle.
