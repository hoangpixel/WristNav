# Third-party notices

The [MIT license](LICENSE) covers original WristNav code and documentation that hoangpixel can license. The app is free and open source. Service access, map data, imagery, trademarks and third-party software retain their own terms. A fork needs its own credentials, service capacity and attribution.

## Maps, routing and search

| Provider | Use in WristNav | Attribution and distribution |
| --- | --- | --- |
| [Apple Maps](https://www.apple.com/legal/internet-services/maps/terms-en.html) | iOS base map through react-native-maps. iOS geocoding is available for address search. | Preserve visible Apple and supplier credits, including legal links. Map imagery in screenshots remains subject to the provider's terms. |
| [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) | Routing data on the default Valhalla service and data used by search providers | OpenStreetMap data is available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Keep credit with the relevant data and review the [attribution guidelines](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines). |
| [Valhalla](https://github.com/valhalla/valhalla) | Motorcycle routing over HTTPS | The routing engine uses the [MIT license](https://github.com/valhalla/valhalla/blob/master/LICENSE.md). FOSSGIS e.V. operates the [public demo service](https://valhalla.github.io/valhalla/#demo-server). Review fair use, rate limits and client identification before distribution. Use a suitable endpoint for production. |
| Powered by [Geoapify](https://www.geoapify.com/) | Optional place autocomplete in Vietnam | Keep Geoapify and source attribution with results. Review [plan quotas and credit requirements](https://www.geoapify.com/pricing/) and [terms](https://www.geoapify.com/terms-and-conditions/). |

The screenshots and watch photo illustrate WristNav. Permission to show them here does not transfer rights to the map content or third-party branding. Mi Fitness and Redmi Watch are Xiaomi products. The project is independent.

## Software dependencies

The table groups direct dependencies from [package.json](package.json). [package-lock.json](package-lock.json) pins the dependency tree. Check each installed package's license and retain all required notices for the exact JavaScript and native components in a distributed build.

| Software | License and copyright |
| --- | --- |
| [React](https://github.com/facebook/react) and [React Native](https://github.com/facebook/react-native) | MIT · Copyright (c) Meta Platforms, Inc. and affiliates. |
| [Expo](https://github.com/expo/expo), expo-constants, expo-keep-awake, expo-location, expo-notifications, expo-secure-store, expo-splash-screen and expo-task-manager | MIT · Copyright (c) 2015-present 650 Industries, Inc. (aka Expo) |
| [React Native Maps](https://github.com/react-native-maps/react-native-maps) | MIT · Copyright (c) 2015 Airbnb |
| [Async Storage](https://github.com/react-native-async-storage/async-storage) | MIT · Copyright (c) 2015-present, Facebook, Inc. |
| [Safe Area Context](https://github.com/AppAndFlow/react-native-safe-area-context) | MIT · Copyright (c) 2019 Th3rd Wave |
| [React Native SVG](https://github.com/software-mansion/react-native-svg) | MIT · Copyright (c) 2015–2016 Horcrux |
| [Lucide React Native](https://lucide.dev/license) | ISC and MIT for Feather-derived icons. Full package notice below. |
| Development tools | TypeScript (Apache-2.0), ESLint, eslint-config-expo, tsx, @types/node and @types/react (MIT) |

Apple SDKs, CoreBluetooth and Xcode are governed by [Apple developer agreements](https://developer.apple.com/support/terms/). Expo Go, Mi Fitness and AltStore are installed separately. Research references in [the device report](docs/REDMI_WATCH_RESEARCH.md) retain their original licenses.

### MIT terms for the listed MIT dependencies

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

### Lucide and Feather

From the LICENSE distributed with lucide-react-native 1.94.0.

```text
ISC License

Copyright (c) 2026 Lucide Icons and Contributors

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

---

The following Lucide icons are derived from the Feather project:

airplay, alert-circle, alert-octagon, alert-triangle, aperture, arrow-down-circle, arrow-down-left, arrow-down-right, arrow-down, arrow-left-circle, arrow-left, arrow-right-circle, arrow-right, arrow-up-circle, arrow-up-left, arrow-up-right, arrow-up, at-sign, calendar, cast, check, chevron-down, chevron-left, chevron-right, chevron-up, chevrons-down, chevrons-left, chevrons-right, chevrons-up, circle, clipboard, clock, code, columns, command, compass, corner-down-left, corner-down-right, corner-left-down, corner-left-up, corner-right-down, corner-right-up, corner-up-left, corner-up-right, crosshair, database, divide-circle, divide-square, dollar-sign, download, external-link, feather, frown, hash, headphones, help-circle, info, italic, key, layout, life-buoy, link-2, link, loader, lock, log-in, log-out, maximize, meh, minimize, minimize-2, minus-circle, minus-square, minus, monitor, moon, more-horizontal, more-vertical, move, music, navigation-2, navigation, octagon, pause-circle, percent, plus-circle, plus-square, plus, power, radio, rss, search, server, share, shopping-bag, sidebar, smartphone, smile, square, table-2, tablet, target, terminal, trash-2, trash, triangle, tv, type, upload, x-circle, x-octagon, x-square, x, zoom-in, zoom-out

The MIT License (MIT) (for the icons listed above)

Copyright (c) 2013-present Cole Bemis

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
