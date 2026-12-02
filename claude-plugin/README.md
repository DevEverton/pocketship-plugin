# PocketShip for Claude

Official Claude skill plugin for **[PocketShip](https://pocketship.build)** — Ad Hoc iOS test build distribution for AI coding agents.

Build and sign locally on your Mac with your own Apple Developer account, then install on your registered iPhone from anywhere — skipping the TestFlight wait during development.

## Prerequisites

1. macOS with Xcode and Node.js 20+
2. Your own Apple Developer account (`$99/yr`) with your iPhones registered to it
3. Install the PocketShip CLI and sign in once on your Mac:

```bash
npm install -g pocketship
pocketship login --token ps_live_...
cd /path/to/YourIOSApp
pocketship init
```

Get your personal API token at [pocketship.build](https://pocketship.build) under **Settings → API tokens**.

## What This Skill Teaches Claude

- **Local Ad Hoc iOS builds from any working tree or branch:** Runs `pocketship push --json` on your Mac to compile, sign with your Apple Developer certificate, upload the `.ipa` to `api.pocketship.build`, and push a one-tap install notification to your registered iPhone — without committing or waiting on TestFlight.
- **Automatic Swift/Xcode self-healing:** Parses structured compiler diagnostics returned by `pocketship push --json` and retries fixes automatically.
- **Closed-loop iPhone bug feedback:** Reads bug notes and screenshots sent from your iPhone via `pocketship feedback --json`, fixes the code, ships the next build, and replies directly to your iPhone build card via `pocketship feedback reply`.

## Links

- Website: [https://pocketship.build](https://pocketship.build)
- Documentation: [https://pocketship.build/docs](https://pocketship.build/docs)
- CLI Package: [pocketship on npm](https://www.npmjs.com/package/pocketship)
- Privacy Policy: [https://pocketship.build/privacy](https://pocketship.build/privacy)
- Terms of Service: [https://pocketship.build/terms](https://pocketship.build/terms)
- Support: [GitHub Issues](https://github.com/DevEverton/pocketship-plugin/issues) · `support@pocketship.build`

## License

MIT
