# WristNav roadmap

**Development paused after OSS1.** OSS1 shipped the public-facing documentation, device compatibility notes, contribution guide and MIT license. WristNav remains an iOS app. Community forks, contributions and compatibility reports for other devices are welcome. [OSS1 pull request](https://github.com/hoangpixel/WristNav/pull/9) · [Contributing guide](../CONTRIBUTING.md)

The current watch integration uses iOS notification forwarding. The tagged release is [v0.3.4.2](https://github.com/hoangpixel/WristNav/tree/v0.3.4.2). The 0.4.0 work documented in the [device research](REDMI_WATCH_RESEARCH.md) is experimental.

## Future ideas

N1.0 through N2.0 are unscheduled ideas. Active development is paused, including work on an Android port.

| Phase | Status | Idea |
| --- | --- | --- |
| N1.0 — Customizable Turn Notifications | Unscheduled | Offer configurable reminder distances alongside automatic timing. Test close turns, unit labels and invalid settings. |
| N1.1 — Notification Timing & Reliability | Unscheduled | Measure iOS scheduling and watch display separately. Test late fixes, reroutes, duplicate alerts and stale directions after disconnects. |
| N1.2 — Multi-device Compatibility | Unscheduled | Record delivery, vibration, text truncation, Vietnamese glyphs and lock-screen behavior by watch model, firmware and companion app. |
| N1.3 — Community Beta Testing | Unscheduled | Define opt-in testing, privacy-safe reports, known limitations and reproducible simulated routes. |
| N2.0 — App Store Readiness | Unscheduled | Review signing, background permissions, privacy disclosures, map service terms, accessibility and distribution costs before considering submission. |

## Notification Navigation

Today the [navigation engine](../src/services/navigation.ts) calculates alert distances from speed and maneuver type. The [notification policy](../src/services/navigationNotifications.ts) offers three levels of detail. A user-selected distance is a proposal for N1.0. Delivery timing also depends on iOS, the companion app and watch settings.

The device research and compatibility notes remain available for future contributors. [Device research](REDMI_WATCH_RESEARCH.md) · [WristNav OS](https://github.com/hoangpixel/WristNav-OS)

[Contribute a reproducible observation](../CONTRIBUTING.md) · [Change history](../CHANGELOG.md)
