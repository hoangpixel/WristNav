# Contributing to WristNav

We welcome small fixes, Vietnamese navigation wording, documentation improvements and reproducible compatibility reports. Check the [roadmap](docs/ROADMAP.md) and [existing issues](https://github.com/hoangpixel/WristNav/issues) before starting a larger change.

## Run the project

Fork the repository, clone your fork and create a branch from the latest upstream main. Replace YOUR-USERNAME with your GitHub name.

```sh
git clone https://github.com/YOUR-USERNAME/WristNav.git
cd WristNav
git remote add upstream https://github.com/hoangpixel/WristNav.git
git fetch upstream
git switch -c docs/my-change upstream/main
npm ci
```

Use Node.js 24.3+ in the 24.x line. See the [iPhone quick start](README.md#run-on-iphone) for Expo Go. On Windows, use `npm.cmd` and `npx.cmd` if PowerShell blocks scripts.

## Check a change

```sh
npm run typecheck
npm run lint
npm test
npx expo-doctor
git diff --check
```

Expo Doctor may need network access. Report any checks that could not run. A docs change needs no IPA, signing certificate or macOS workflow. Verify images and relative links on your branch. Keep dependency changes separate and include the lockfile when needed.

## Share a useful device report

- Include the commit or release, iOS version, Expo Go or standalone build, watch model, firmware and companion app version.
- Give steps using a simulated route or a public test location. Say whether the phone was locked and whether notifications were enabled.
- Record iOS scheduling, phone display, watch display and vibration separately. Include the expected and observed text, with private details removed.
- A Watch Lab preview is a phone simulation. Identify any result that came from a physical device.

Remove GPS markers, addresses, route history, unrelated notifications, image metadata, device identifiers and credentials before sharing. Do not post raw diagnostic captures or health data. Keep local settings in ignored files. Values prefixed with `EXPO_PUBLIC_` are readable in the app bundle.

## Submit a pull request

Target `main` with one focused change. Explain the problem, what changed, the checks you ran and what is still unverified. Use a draft for work in progress. For UI changes, include screenshots you have permission to publish and retain provider credits.

Submit only work you can license under the [MIT License](LICENSE). Document third-party sources and applicable terms in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Keep device firmware, signing material and generated application packages out of Git.
