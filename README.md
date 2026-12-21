<p align="center">
  <img src="assets/icon.png" width="88" alt="WristNav app icon">
</p>

<h1 align="center">WristNav</h1>

<p align="center">
  <strong>Plan a motorcycle route on iPhone. Get the next turn on your wrist.</strong>
</p>

<p align="center">
  <a href="https://github.com/hoangpixel/WristNav/tree/v0.3.4.2"><img src="https://img.shields.io/github/v/tag/hoangpixel/WristNav?label=version&amp;color=08745a" alt="Latest Git tag"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License"></a>
</p>

[Run on iPhone](#run-on-iphone) · [Compatibility](#device-compatibility) · [Architecture](#architecture) · [Roadmap](docs/ROADMAP.md) · [Contribute](CONTRIBUTING.md) · [WristNav OS](https://github.com/hoangpixel/WristNav-OS)

WristNav is a free, open-source iOS app for motorcycle navigation in Vietnam. Choose a route on Apple Maps, follow progress on your iPhone and receive short turn instructions in Vietnamese through the watch's existing notification system.

> **Development paused after OSS1.** The source and setup guides remain available for anyone who wants to try WristNav, fork it or explore support for other devices. Future ideas are collected in the [roadmap](docs/ROADMAP.md).

<table>
  <tr>
    <th>iPhone · Route selection</th>
    <th>Redmi Watch 5 Active · Notification</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/giaodientreniphone.png" width="250" alt="Illustration of the WristNav route picker with a simulated destination and three route choices"></td>
    <td align="center"><img src="docs/assets/redmiwatch5nhanthongbao.png" width="408" alt="Physical Redmi Watch 5 Active displaying the WristNav notification Rẽ trái sau 100 m."></td>
  </tr>
  <tr>
    <td>The iPhone map image was edited with AI to illustrate the interface with a simulated route and protect personal location information.</td>
    <td>The watch photo shows a test instruction in Vietnamese meaning “Turn left in 100 m.”</td>
  </tr>
</table>

**Verified on a physical watch.** A Redmi Watch 5 Active (M2351W1, HyperOS 2.2.111) paired with an iPhone through Mi Fitness displayed WristNav notifications. The map and navigation engine run on the iPhone. There is currently no verified way to run a native WristNav map on this watch.

## What you can do

- **Plan a ride.** Search for a Vietnamese address, long-press to drop a pin or add a stop. Compare distance and estimated time for up to three routes when Valhalla returns alternatives.
- **Follow the route.** See the next maneuver, remaining distance, speed and ETA. The route turns gray behind you. The engine can recalculate when you leave the route.
- **Adjust turn alerts.** Select minimal, standard or detailed notifications. WristNav adapts the timing to speed and distance and can combine closely spaced turns.
- **Try a trip at your desk.** Simulate GPS movement, noisy fixes or a detour. Switch tabs and change between light, dark and system appearance during a session.

The latest tagged version is [v0.3.4.2](https://github.com/hoangpixel/WristNav/tree/v0.3.4.2) (iOS 0.3.4, build 7). The main branch also includes [0.4.0 research](docs/REDMI_WATCH_RESEARCH.md) and route progress improvements. See the [changelog](CHANGELOG.md) for the distinction.

## Run on iPhone

Use Node.js 24.x (24.3 or later), Git and [Expo Go for iPhone](https://apps.apple.com/app/expo-go/id982107779) with Expo SDK 58 support. The app interface is in Vietnamese. You can explore the map and simulation without a watch.

```sh
git clone https://github.com/hoangpixel/WristNav.git
cd WristNav
npm ci
npx expo login
npm start
```

On Windows, use `npm.cmd` and `npx.cmd` if PowerShell blocks scripts. Connect the computer and iPhone to the same Wi-Fi network, sign in to [the same Expo account](https://docs.expo.dev/get-started/start-developing/) in Expo Go and the CLI, then scan the terminal QR code with the iPhone camera.

### First route

1. Open **Bản đồ** (Map), allow location while using the app and wait for a GPS fix. Long-press a destination on the map or use **Tìm** (Search).
2. Tap **Tính lộ trình** (Calculate route). Select an alternative on the map or in the list.
3. For a stationary test, turn on **Cài đặt → Mô phỏng GPS** (Settings → Simulate GPS). Return to the map and tap **Bắt đầu dẫn đường** (Start navigation).
4. To check alerts, open **Đồng hồ** (Watch) and grant notification permission. With an already paired watch, enable forwarding for **Expo Go** or **WristNav** in Mi Fitness as appropriate. Try the delayed test and lock the iPhone. Check the watch itself to confirm delivery.

Use the [standalone installation guide](docs/SETUP.md#cài-bằng-altstore-classic-trên-windows) for the documented Windows and AltStore Classic workflow. A standalone build needs iOS signing. The Expo Go path above requires no IPA. The [setup notes](docs/SETUP.md) and [detailed test procedures](docs/TESTING.md) are in Vietnamese.

### Services and privacy

No Geoapify key is required for manual pin placement or iOS address search. Routing and online search need a network connection. Simulation can still use your real starting position when planning a route.

| Setting | Purpose |
| --- | --- |
| `EXPO_PUBLIC_VALHALLA_ROUTE_URL` | Optional HTTPS endpoint ending in `/route`. Route requests send coordinates, including any stop, to the configured server. The default FOSSGIS demo is for light testing. |
| `EXPO_PUBLIC_GEOAPIFY_API_KEY` | Optional client key for autocomplete. Geoapify receives search text and, if you enable nearby ranking, your location. A standalone build also supports key entry in Settings. |
| `EXPO_PUBLIC_REROUTE_COOLDOWN_MS` | Minimum interval between automatic reroutes. The lower limit is 15,000 ms. |

Copy only the settings you need from [.env.example](.env.example) to a local `.env.local` and restart Metro. [Expo public variables](https://docs.expo.dev/guides/environment-variables/) are visible in the app bundle. Keep secrets out of them. Active background sessions save route state on the phone. Review your lock-screen preview settings before enabling turn alerts.

## Device compatibility

| Environment | Evidence | Limits |
| --- | --- | --- |
| iPhone with Expo Go | Manual tests verified route progress, themes and simulation resume after locking and unlocking. | Foreground use. Watch Lab uses mock data. |
| Standalone WristNav for iPhone | The signed v0.3.4.2 build forwarded simulated guidance to the watch. | Background GPS requires opt-in and Always location permission. Extended field reliability remains unverified. |
| Redmi Watch 5 Active · M2351W1 · HyperOS 2.2.111 | Notification delivery, vibration and Vietnamese text were observed, including a locked-phone test. | Some arrow glyphs may render incorrectly. Native maps and direct route drawing remain unsupported in WristNav. |
| Other watches or firmware versions | Community test reports welcome. | Compatibility unknown. |
| Android phones | No Android target in this project. | iOS only. |

See the [physical device findings](docs/REDMI_WATCH_RESEARCH.md) and [original notification test](docs/DEVELOPMENT_HISTORY.md#thông-báo-trên-đồng-hồ-thật). A successful iOS scheduling request alone cannot confirm watch delivery.

## Architecture

WristNav uses **TypeScript**, **React Native**, **Expo SDK 58** and **Apple Maps**. The navigation engine consumes the same route geometry for live GPS and simulation.

```text
iOS search / Geoapify / map pin → Valhalla → route geometry and maneuvers
                                                       │
GPS fixes or simulated movement → navigation engine ←───┘
                                      ├─ iPhone map, progress and ETA
                                      └─ notification policy → iOS → paired watch
```

| Layer | Implementation |
| --- | --- |
| Planning | [Place search](src/services/placeSearch.ts), [route planner](src/services/routePlanning.ts) and [Valhalla client](src/services/routing/valhalla.ts) |
| Guidance | [Map matching](src/services/navigationGeometry.ts), [navigation state](src/services/navigation.ts) and [GPS simulator](src/services/gpsSimulator.ts) |
| Display | [Map canvas](src/ui/map/MapCanvas.tsx), [route overlays](src/ui/map/routeOverlays.ts) and [live guidance](src/ui/map/LiveGuidance.tsx) |
| Delivery | [Notification timing](src/services/navigationNotifications.ts), [local notifications](src/services/notifications.ts) and [background session](src/services/backgroundSession.ts) |
| Research | [Watch Lab](src/ui/watch/WatchLab.tsx) and an optional [Swift CoreBluetooth module](modules/wristnav-bluetooth/ios/WristNavBluetoothModule.swift) for diagnostics. Normal alerts use iOS forwarding. |

## Roadmap and contributions

The roadmap records ideas from N1.0 to N2.0, including customizable turn reminders, reliability measurements, broader device testing, community beta testing and App Store preparation. These ideas have no implementation schedule. [Roadmap](docs/ROADMAP.md)

Community forks and contributions are welcome. If you explore another watch, share its model and firmware, the WristNav version and what appeared on the device. Remove private locations and identifiers before sharing. [Contributing guide](CONTRIBUTING.md) · [Development history](docs/DEVELOPMENT_HISTORY.md) · [WristNav OS](https://github.com/hoangpixel/WristNav-OS)

## Credits and license

| Data sources and licenses | Project credits |
| --- | --- |
| <img src="docs/assets/nguondulieuvagiayphep.png" width="190" alt="WristNav settings showing the data sources and licenses panel"> | Apple Maps supplies the iPhone base map. Motorcycle routes use [Valhalla](https://valhalla.github.io/valhalla/) and data from [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Optional autocomplete is powered by [Geoapify](https://www.geoapify.com/). Icons come from [Lucide](https://lucide.dev/license). Thanks to the community for feedback and device testing. |

Original WristNav code is available under the [MIT License](LICENSE) © 2026 hoangpixel. Third-party services have their own terms, quotas and potential charges. Review [third-party notices](THIRD_PARTY_NOTICES.md) before distributing a fork.
