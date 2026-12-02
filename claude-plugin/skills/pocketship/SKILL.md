---
name: pocketship
description: Build a native iOS app locally on Mac, sign an Ad Hoc test build with the developer's own Apple Developer account, and send a one-tap installable preview link + iPhone push notification straight from any AI agent task — zero git push, zero PR, zero TestFlight wait. Use whenever the user asks to ship to their phone, push a build to their iPhone, preview local iOS changes on hardware, check recent builds, or read and act on iPhone tester feedback.
---

# PocketShip — Local iOS Preview & iPhone Feedback Loop

PocketShip compiles the developer's local Xcode working tree on their Mac, signs it locally as an Ad Hoc test build (`release-testing`), uploads the `.ipa`, notifies their registered iPhone via Web Push, and returns a one-tap installable `shareUrl` (`/b/:installToken`).

**Key principle:** You do **not** need to commit, `git push`, open a GitHub PR, or trigger CI before shipping. PocketShip builds straight from the current working tree and bumps `CFBundleVersion` cleanly in memory without dirtying `project.pbxproj`.

---

## When to Ship a Preview Build

- **Ship automatically** when the user asks to *"ship to my phone"*, *"push a build to my iPhone"*, *"test this on my iPhone"*, or *"send me a preview"*.
- **Offer to ship** right after finishing a meaningful iOS UI change, bug fix, or feature in a project containing `.pocketship.json`.
- **Do not ship** mid-refactor while files are knowingly broken or incomplete unless the user explicitly asks.

---

## Shipping Workflow (MCP First, CLI Fallback)

### 1. Locate the iOS Project
Call `list_ios_projects` (passing the current workspace path in `roots` if known).
- If the target project appears under `configured`, use its `path` for `ship_ios_preview`.
- If it appears under `uninitialized` (has `.xcodeproj` or `.xcworkspace` but no `.pocketship.json`), tell the user to initialize it once:
  ```bash
  cd "<projectPath>" && pocketship init
  ```
- If the user has not logged in yet (`config_error` / "Not logged in"), instruct them to run:
  ```bash
  pocketship login --token <ps_live_...>
  ```

### 2. Write Great Mobile Push Changelog Notes
Your `notes` field appears directly on the user's iPhone Lock Screen notification and the PWA build card. Make it crisp and human-friendly:
- **1 sentence, ideally <= 120 characters.**
- Describe the **visible change or fix** in plain language — never dump raw git hashes, file paths, or multi-paragraph changelogs.
- Examples:
  - Good: `"Fixed teleprompter scroll jitter and tightened bottom toolbar spacing."`
  - Good: `"Added dark mode contrast tweaks to the onboarding paywall."`
  - Bad: `"Updated ContentView.swift, ViewModel.swift (abc1234) per refactor."`
- If you are working on a tracked ticket (Linear, GitHub Issue, Jira), pass `taskRef` (e.g., `"MOB-322"` or `"#42"`).

### 3. Build, Sign & Notify
Prefer the MCP tool:
- Call **`ship_ios_preview`** with:
  - `projectPath`: absolute path to the directory containing `.pocketship.json`
  - `notes`: your concise user-facing summary
  - `taskRef` *(optional)*: ticket/task reference
  - `scheme` *(optional)*: only if overriding the default scheme in `.pocketship.json`
  - `buildNumber` *(optional)*: omit to let PocketShip auto-bump cleanly

If MCP is unavailable in the current environment, fall back to the CLI in structured JSON mode:
```bash
pocketship push --dir "<projectPath>" --notes "<notes>" --task "<taskRef>" --json
```

### 4. Self-Heal Build Errors Automatically
When `ship_ios_preview` returns `isError: true` (or `pocketship push --json` exits non-zero), inspect the structured JSON `category`:

| Category | What To Do |
| --- | --- |
| `compile_error` | Read each `{ file, line, column, message }` entry in `errors`, fix the Swift/Clang issues in those exact files, and immediately re-run `ship_ios_preview`. Retry up to **3 times** before escalating to the user. |
| `missing_udid` | Stop and tell the user their iPhone UDID needs to be registered under Devices in Apple Developer Portal, then re-run so Xcode regenerates the Ad Hoc profile. |
| `signing_error` | Stop and surface the exact `nextSteps` (Apple Distribution certificate in Keychain, Xcode Accounts sign-in, or `security unlock-keychain` for headless/SSH sessions). |
| `upload_error` | Check connectivity / `.ipa` size limit or re-run `pocketship login` if `401`, then retry once. |
| `config_error` | Surface `nextSteps` (`pocketship login` or `pocketship init`). |
| `unknown_error` | Inspect `rawTail` for the root cause, fix if actionable, otherwise report concisely to the user. |

### 5. Report the Result Clearly
Once `ship_ios_preview` succeeds, reply with:
- App name, version, and build number (e.g., **Prompter v1.8.1 (28)**)
- The direct one-tap install link (`shareUrl`, `/b/:installToken`)
- Push notification delivery status (e.g., `1/1 device notified`)

---

## Closing the iPhone Feedback Loop

PocketShip works seamlessly in **both automatic and manual feedback modes**:
- **Zero-config automatic mode (enabled automatically on macOS):** The first time you ship a build via `ship_ios_preview` or `pocketship push`, PocketShip automatically records the project folder in `~/.pocketship/projects.json` and activates a lightweight background listener (`dev.pocketship.watch`) on the Mac. Whenever the user taps **Report a bug** on their iPhone, the listener immediately flips their iPhone card to **Agent fixing** and wakes the agent that shipped the build (OpenBot with *Local scripts* on, Claude Code, or Codex) — no extra terminal commands required.
- **Manual / on-demand mode:** Whenever the user asks *"check my iPhone feedback"*, *"what did I report on the last build?"*, or *"fix the feedback from my phone"*:

1. Call **`get_iphone_feedback`** (optionally filtered by `appSlug`, `buildId`, or `status: "pending"`). Any attached iPhone screenshots are automatically returned as vision images so you can inspect the exact UI issue directly.
2. Review each item's `message`, build metadata (`appName`, `version`, `buildNumber`, `taskRef`), and attached screenshot.
3. Before starting edits on an item, call **`reply_to_feedback`**:
   - `feedbackId`: the item's `id`
   - `status`: `"in_progress"`
   - `agentReply`: brief acknowledgement (e.g., `"Investigating the clipped CTA button on iPhone SE."`)
4. Make the Swift/SwiftUI fix locally and call **`ship_ios_preview`** with notes referencing the fix.
5. Once the new build ships, call **`reply_to_feedback`** again:
   - `feedbackId`: the item's `id`
   - `status`: `"resolved"`
   - `agentReply`: `"Fixed and shipped in build #29. Tap to install and verify!"` *(Always include `build #N` so the iPhone card displays a one-tap Install button.)*

*(If the user ever asks to pause or disable the background feedback listener, run `pocketship watch --uninstall` or set `POCKETSHIP_AUTO_WATCH=0`.)*

---

## Checking Build History

Call **`get_latest_builds`** (with optional `appSlug` and `limit`) whenever the user asks which build is live, wants to re-share a recent `/b/:installToken` link, or wants to verify their last shipped version.

---

## Policy & Copy Guardrails

Always describe PocketShip accurately:
- Say: **"Ad Hoc test build"**, **"skip the TestFlight wait during development"**, **"preview local builds on your registered iPhone"**, **"signed with your own Apple Developer account"**.
- Never say: *"bypass Apple"*, *"skip the App Store"*, *"sideload"*, *"App Store alternative"*, or *"share with anyone"*.
