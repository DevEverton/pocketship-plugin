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

- **On-demand local Ad Hoc iOS builds:** When you ask Claude to ship a build, it runs `POCKETSHIP_AUTO_WATCH=0 pocketship push --json` in the foreground on your Mac to compile, sign with your Apple Developer certificate, upload the `.ipa` to `api.pocketship.build`, and notify your registered iPhone — without starting background daemons or waiting on TestFlight.
- **Structured Swift/Xcode error recovery:** Parses structured compiler diagnostics returned by `pocketship push --json` so Claude can fix compiler errors within your requested build.
- **On-demand iPhone bug feedback:** When you ask Claude to check feedback, it reads bug notes and screenshots via `pocketship feedback --json`, applies your requested fix, and replies via `pocketship feedback reply`.

## Links

- Website: [https://pocketship.build](https://pocketship.build)
- Documentation: [https://pocketship.build/docs](https://pocketship.build/docs)
- CLI Package: [pocketship on npm](https://www.npmjs.com/package/pocketship)
- Privacy Policy: [https://pocketship.build/privacy](https://pocketship.build/privacy)
- Terms of Service: [https://pocketship.build/terms](https://pocketship.build/terms)
- Support: [GitHub Issues](https://github.com/DevEverton/pocketship-plugin/issues) · `support@pocketship.build`

## License

MIT
