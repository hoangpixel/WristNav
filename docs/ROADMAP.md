# WristNav roadmap

The current watch integration uses iOS notification forwarding. The tagged release is [v0.3.4.2](https://github.com/hoangpixel/WristNav/tree/v0.3.4.2). The 0.4.0 work documented in the [device research](REDMI_WATCH_RESEARCH.md) is experimental.

| Phase | Status | Scope and evidence needed |
| --- | --- | --- |
| OSS1 — Open Source & Portfolio Polish | In review | Publish installation guidance, verified device results, attribution, the MIT license and contribution guidelines. Preserve the existing application behavior. |
| N1.0 — Customizable Turn Notifications | Proposed | Respond to community requests for configurable reminder distances. Keep automatic timing available and test close turns, unit labels and invalid settings. |
| N1.1 — Notification Timing & Reliability | Proposed | Measure the time from a navigation event to iOS scheduling and watch display separately. Test late fixes, reroutes, duplicate alerts and stale directions after disconnects. |
| N1.2 — Multi-device Compatibility | Proposed | Record notification delivery, vibration, text truncation, Vietnamese glyphs and lock-screen behavior by model, firmware and companion app. |
| N1.3 — Community Beta Testing | Proposed | Prepare an opt-in test plan, privacy-safe reports, known limitations and a reproducible set of simulated routes. |
| N2.0 — App Store Readiness | Proposed | Review signing, background permissions, privacy disclosures, map service terms, accessibility and distribution costs before considering submission. |

## Notification Navigation

Today the [navigation engine](../src/services/navigation.ts) calculates alert distances from speed and maneuver type. The [notification policy](../src/services/navigationNotifications.ts) offers three levels of detail. A user-selected distance is a proposal for N1.0. Delivery timing also depends on iOS, the companion app and watch settings.

No phase after OSS1 has started. There is no promised release date or confirmed native map integration. [WristNav OS](https://github.com/hoangpixel/WristNav-OS) maintains the separate embedded research track.

[Contribute a reproducible observation](../CONTRIBUTING.md) · [Change history](../CHANGELOG.md)
