---
name: pocketship
description: Build a native iOS app locally on Mac using the PocketShip CLI when the user asks, sign an Ad Hoc test build with the developer's own Apple Developer account, and send a one-tap installable preview link + iPhone push notification — skipping the TestFlight wait during development. Use when the user asks to ship to their phone, push a build to their iPhone, preview local iOS changes on hardware, or check iPhone tester feedback.
---

# PocketShip — On-Demand Local iOS Preview & iPhone Feedback

PocketShip compiles the developer's local Xcode working tree on their Mac, signs it locally as an Ad Hoc test build (`release-testing`), uploads the `.ipa` to `api.pocketship.build`, notifies their registered iPhone via Web Push, and returns a one-tap installable `shareUrl` (`/b/:installToken`).

**Key principles:**
- **Strictly user-initiated:** Only build, upload, or check feedback when the user explicitly asks (or confirms after you offer). Never start background daemons, scheduled jobs, or unrequested agents on the user's machine.
- **No git push required:** PocketShip builds straight from the current working tree and bumps `CFBundleVersion` cleanly in memory without dirtying `project.pbxproj`.

---

## When to Ship a Preview Build

- **Run only on explicit user request:** Ship when the user asks to *"ship to my phone"*, *"push a build to my iPhone"*, *"test this on my iPhone"*, or *"send me a preview"*.
- **Offer first:** After finishing a meaningful iOS UI change or bug fix in a project containing `.pocketship.json`, you may ask *"Want me to ship a preview build to your iPhone?"* and wait for confirmation before running any build command.
- **Do not ship** mid-refactor while files are knowingly broken or incomplete.

---

## Shipping Workflow

### 1. Check Project Setup
Verify that `.pocketship.json` exists in the iOS project directory:
- If `.pocketship.json` is missing (project has `.xcodeproj` or `.xcworkspace` only), ask the user to initialize it once:
  ```bash
  cd "<projectPath>" && pocketship init
  ```
- If the CLI reports `config_error` / not logged in, instruct the user to sign in once:
  ```bash
  pocketship login --token <ps_live_...>
  ```

### 2. Write Clear Mobile Push Changelog Notes
Your `--notes` text appears on the user's iPhone Lock Screen notification and build card. Keep it crisp and human-friendly:
- **1 sentence, ideally <= 120 characters.**
- Describe the **visible change or fix** in plain language — never dump raw git hashes, file paths, or multi-paragraph changelogs.
- Examples:
  - Good: `"Fixed wishlist banner spacing on smaller iPhones."`
  - Good: `"Added dark mode contrast tweaks to the onboarding paywall."`
  - Bad: `"Updated ContentView.swift, ViewModel.swift (abc1234) per refactor."`
- If working on a tracked ticket (Linear, GitHub Issue, Jira), pass `--task` (e.g., `--task "MOB-322"` or `--task "#42"`).

### 3. Build, Sign & Notify (Foreground Only)
Run the PocketShip CLI in structured JSON mode with `POCKETSHIP_AUTO_WATCH=0` so it executes strictly in the foreground for the current request and never registers background listeners or LaunchAgents:
```bash
POCKETSHIP_AUTO_WATCH=0 pocketship push --dir "<projectPath>" --notes "<notes>" --json
```
Add `--task "<taskRef>"` when tied to a tracked issue, or `--scheme "<Scheme>"` only when overriding `.pocketship.json`.

### 4. Recover From Build Errors
When `pocketship push --json` exits non-zero, inspect the structured JSON `category`:

| Category | What To Do |
| --- | --- |
| `compile_error` | Read each `{ file, line, column, message }` entry in `errors`, fix the Swift/Clang issues in those exact files, and re-run the requested `POCKETSHIP_AUTO_WATCH=0 pocketship push --json` (up to 3 attempts within the same user request before reporting back). |
| `missing_udid` | Stop and tell the user their iPhone UDID needs to be registered under Devices in Apple Developer Portal (or via `pocketship devices`), then re-run once registered. |
| `signing_error` | Stop and surface the exact `nextSteps` (Apple Distribution certificate in Keychain, Xcode Accounts sign-in, or unlocking Keychain). |
| `upload_error` | Check connectivity / `.ipa` size limit or ask the user to re-run `pocketship login` if `401`. |
| `config_error` | Surface `nextSteps` (`pocketship login` or `pocketship init`). |
| `unknown_error` | Inspect `rawTail` for the root cause and report concisely to the user. |

### 5. Report the Result Clearly
Once `pocketship push --json` succeeds, reply with:
- App name, version, and build number (e.g., **Lovit v1.10.0 (33)**)
- The direct one-tap install link (`shareUrl`, `/b/:installToken`)
- Push notification delivery status (e.g., `1/1 device notified`)

---

## On-Demand iPhone Feedback Check

Only when the user explicitly asks (*"check my iPhone feedback"*, *"what did I report on the last build?"*, or *"fix the feedback from my phone"*):

1. List pending iPhone feedback items:
   ```bash
   pocketship feedback --status pending --json
   ```
2. Review each item's `message`, build metadata (`appName`, `version`, `buildNumber`, `taskRef`), and any attached screenshot.
3. Mark the item in progress while fixing it:
   ```bash
   pocketship feedback reply <feedbackId> --status in_progress --message "Investigating the clipped CTA button on smaller iPhones."
   ```
4. Make the Swift/SwiftUI fix locally and run `POCKETSHIP_AUTO_WATCH=0 pocketship push --dir "<projectPath>" --notes "<summary>" --json`.
5. Once the new build ships, update the feedback item with the new build number:
   ```bash
   pocketship feedback reply <feedbackId> --status resolved --message "Fixed and shipped in build #34. Tap to install and verify!"
   ```

---

## Policy & Copy Guardrails

Always describe PocketShip accurately:
- Say: **"Ad Hoc test build"**, **"skip the TestFlight wait during development"**, **"preview local builds on your registered iPhone"**, **"signed with your own Apple Developer account"**.
- Never say: *"bypass Apple"*, *"skip the App Store"*, *"sideload"*, *"App Store alternative"*, or *"share with anyone"*.
