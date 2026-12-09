# SpeakJot Apple Shortcuts & Action Button Workflows

Lightweight Apple Shortcuts and Action Button setups for [SpeakJot](https://speakjot.app) on iPhone (iOS 18+) and Apple Watch (watchOS 11+).

## Built-in App Intents (Zero Setup Required)

Once SpeakJot is installed from the [App Store](https://apps.apple.com/app/id6825238809), two native App Shortcuts appear automatically in Apple Shortcuts, Siri, and iPhone Action Button settings:

### 1. Record Voice Note (Action Button / Lock Screen)
- **Intent:** `Record a voice note`
- **Behavior:** Starts or stops a short voice recording without forcing you to unlock your iPhone first.
- **How to bind to iPhone Action Button:**
  1. Open iPhone **Settings -> Action Button**.
  2. Swipe to **Shortcut** (or **Controls -> SpeakJot**).
  3. Select **Record Voice Note** under SpeakJot.
- **Siri phrases:** `"Record a note in SpeakJot"`, `"Start a voice note in SpeakJot"`, `"Take a voice note in SpeakJot"`.

### 2. Save Note (Returns Clean Markdown)
- **Intent:** `Save a note`
- **Parameters:** `Note` (text) and optional `Space` (defaults to `Only me`).
- **Output:** Returns the saved note as clean Markdown with YAML frontmatter, ready to chain directly into **Obsidian**, **Apple Files**, or your clipboard without extra plugins.

## Links
- Website: https://speakjot.app
- Tutorials: https://speakjot.app/tutorials
- App Store: https://apps.apple.com/app/id6825238809
- Pricing: First 50 notes free; Pro is $9.99/mo or $83.99/yr (7-day trial, Apple Family Sharing for up to 6 people). Unsubscribed accounts keep full read and Markdown/ZIP export access forever.
