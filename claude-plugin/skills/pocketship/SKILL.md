---
name: pocketship
description: Build a native iOS app locally on Mac using the PocketShip CLI, sign an Ad Hoc test build with the developer's own Apple Developer account, and send a one-tap installable preview link + iPhone push notification — zero git push, zero PR, skipping the TestFlight wait during development. Use whenever the user asks to ship to their phone, push a build to their iPhone, preview local iOS changes on hardware, or read and act on iPhone tester feedback.
---

# PocketShip — Local iOS Preview & iPhone Feedback Loop

PocketShip compiles the developer's local Xcode working tree on their Mac, signs it locally as an Ad Hoc test build (`release-testing`), uploads the `.ipa` to `api.pocketship.build`, notifies their registered iPhone via Web Push, and returns a one-tap installable `shareUrl` (`/b/:installToken`).

**Key principle:** You do **not** need to commit, `git push`, open a GitHub PR, or trigger CI before shipping. PocketShip builds straight from the current working tree and bumps `CFBundleVersion` cleanly in memory without dirtying `project.pbxproj`.

---

## When to Ship a Preview Build

- **Ship automatically** when the user asks to *"ship to my phone"*, *"push a build to my iPhone"*, *"test this on my iPhone"*, or *"send me a preview"*.
- **Offer to ship** right after finishing a meaningful iOS UI change, bug fix, or feature in a project containing `.pocketship.json`.
- **Do not ship** mid-refactor while files are knowingly broken or incomplete unless the user explicitly asks.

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

### 2. Write Great Mobile Push Changelog Notes
Your `--notes` text appears directly on the user's iPhone Lock Screen notification and build card. Keep it crisp and human-friendly:
- **1 sentence, ideally <= 120 characters.**
- Describe the **visible change or fix** in plain language — never dump raw git hashes, file paths, or multi-paragraph changelogs.
- Examples:
  - Good: `"Fixed wishlist banner spacing on smaller iPhones."`
  - Good: `"Added dark mode contrast tweaks to the onboarding paywall."`
  - Bad: `"Updated ContentView.swift, ViewModel.swift (abc1234) per refactor."`
- If working on a tracked ticket (Linear, GitHub Issue, Jira), pass `--task` (e.g., `--task "MOB-322"` or `--task "#42"`).

### 3. Build, Sign & Notify
Run the PocketShip CLI in structured JSON mode:
```bash
pocketship push --dir "<projectPath>" --notes "<notes>" --json
```
Add `--task "<taskRef>"` when tied to a tracked issue, or `--scheme "<Scheme>"` only when overriding `.pocketship.json`.

### 4. Self-Heal Build Errors Automatically
When `pocketship push --json` exits non-zero, inspect the structured JSON `category`:

| Category | What To Do |
| --- | --- |
| `compile_error` | Read each `{ file, line, column, message }` entry in `errors`, fix the Swift/Clang issues in those exact files, and immediately re-run `pocketship push --json`. Retry up to **3 times** before escalating to the user. |
| `missing_udid` | Stop and tell the user their iPhone UDID needs to be registered under Devices in Apple Developer Portal (or via `pocketship devices`), then re-run so Xcode regenerates the Ad Hoc profile. |
| `signing_error` | Stop and surface the exact `nextSteps` (Apple Distribution certificate in Keychain, Xcode Accounts sign-in, or unlocking Keychain for headless/SSH sessions). |
| `upload_error` | Check connectivity / `.ipa` size limit or re-run `pocketship login` if `401`, then retry once. |
| `config_error` | Surface `nextSteps` (`pocketship login` or `pocketship init`). |
| `unknown_error` | Inspect `rawTail` for the root cause, fix if actionable, otherwise report concisely to the user. |

### 5. Report the Result Clearly
Once `pocketship push --json` succeeds, reply with:
- App name, version, and build number (e.g., **Lovit v1.10.0 (33)**)
- The direct one-tap install link (`shareUrl`, `/b/:installToken`)
- Push notification delivery status (e.g., `1/1 device notified`)

---

## Closing the iPhone Feedback Loop

Whenever the user asks *"check my iPhone feedback"*, *"what did I report on the last build?"*, or *"fix the feedback from my phone"*:

1. List pending iPhone feedback items:
   ```bash
   pocketship feedback --status pending --json
   ```
2. Review each item's `message`, build metadata (`appName`, `version`, `buildNumber`, `taskRef`), and any attached screenshot URL/path.
3. Before starting edits on an item, mark it in progress:
   ```bash
   pocketship feedback reply <feedbackId> --status in_progress --message "Investigating the clipped CTA button on smaller iPhones."
   ```
4. Make the Swift/SwiftUI fix locally and run `pocketship push --dir "<projectPath>" --notes "<summary>" --json`.
5. Once the new build ships, resolve the feedback item with the new build number:
   ```bash
   pocketship feedback reply <feedbackId> --status resolved --message "Fixed and shipped in build #34. Tap to install and verify!"
   ```
   *(Always include `build #N` so the iPhone card displays a one-tap Install button.)*

*(On macOS, `pocketship push` also activates the optional local background listener `pocketship watch` so iPhone bug reports can wake the agent automatically. Users can pause or remove it anytime with `pocketship watch --uninstall`.)*

---

## Policy & Copy Guardrails

Always describe PocketShip accurately:
- Say: **"Ad Hoc test build"**, **"skip the TestFlight wait during development"**, **"preview local builds on your registered iPhone"**, **"signed with your own Apple Developer account"**.
- Never say: *"bypass Apple"*, *"skip the App Store"*, *"sideload"*, *"App Store alternative"*, or *"share with anyone"*.
