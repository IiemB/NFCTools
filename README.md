
> [!NOTE]
> The next release will be the first stable release. 
> It will be released on December 29, 2026. I'm still fixing and improving some of the code while I'm on vacation. 
> I apologize for the delay.

---

<p align="center">
  <img src="content/banner.png" alt="NFCTools: read, emulate and organize NFC tags on your iPhone">
</p>

# NFCTools for iOS 📱⚡

<p align="center">
  <b>Comprehensive contactless NFC diagnostic suite, virtual tag emulation, and Control Center companion for iOS.</b>
</p>

<p align="center">
  <b>English</b> | <a href="README.id.md">Bahasa Indonesia</a>
</p>



---

> [!NOTE]
> Some releases are **beta builds**, used to try out new features and gather feedback. They are marked *beta* on the
> Releases page, in the file name, and in the app. A beta build of the app and the tweak **works for 14 days after it
> was built**. After that, the app shows an update screen and the tweak and CLI stop emulating. Download the newest
> build from **[Releases](https://github.com/IiemB/NFCTools/releases/latest)** to keep going. Regular builds don't expire.

---

## 🌟 Overview

**NFCTools** is a versatile NFC diagnostic, virtual tag emulation, and card management toolkit designed specifically for iOS. It combines a feature-rich, standalone SwiftUI application with an optional jailbreak companion tweak to deliver low-level tag reading, advanced card diagnostics, flexible tag organization, virtual tag emulation, and instant system integrations.

---

## 📥 Download

Get the latest build from the **[Releases page](https://github.com/IiemB/NFCTools/releases/latest)**. Beta builds have `beta` in the file name (`NFCTools_<version>-beta+<build>.ipa`, `NFCTools_Plus_<version>~beta+<build>_…deb`).


---

## 📱 NFCTools App (Main Application)

The core app is packaged as a standalone `.ipa` (installed via TrollStore) providing low-level hardware access, deep tag analysis, and in-app virtual tag emulation.

### 📡 Tag Diagnostics & Scanning
- **Universal Technology Detection**: Inspect ISO 14443 Type A, ISO 14443 Type B, ISO 15693 (Vicinity), FeliCa, and MIFARE cards.
- **Deep Hardware Inspection**: View UID / PUPI (4, 7, 8, 10, and 12-byte lengths), ATQA, SAK, memory layout, manufacturer information, and protocol parameters. Long-press any property to copy its value.
- **NDEF Reading & Payload Decoding**: Automatically parse NDEF text, URIs/URLs, and raw payload records.
- **NDEF Writability Check**: Detects physical tag lock states and write-readiness directly upon scanning.

### ⚡ Virtual Tag Emulation
- **Broadcast Saved Virtual Tags**: Emulate saved NFC tags directly from your iPhone as contactless virtual cards.
- **Custom Identifier Transmission**: Broadcast custom UIDs to external readers and smartphones.
- **Interactive Reader Feedback**: Real-time tactile haptic feedback triggers the instant an external NFC reader makes RF contact with your virtual tag.
- **Type 4 NDEF Virtual Applet**: Responds to standard SELECT and READ BINARY APDUs for seamless NDEF payload reading by third-party devices.
- **Emulate with NFCTools Plus**: With the tweak installed, the app can hand emulation to it, so you get the tweak's small floating pill with a Stop button instead of the full-screen emulation screen.

> **ℹ️ Why an emulated tag's card type (ATQA/SAK) can't be changed**
>
> Emulation can broadcast a custom **UID**, but it **cannot** set a custom **ATQA** or **SAK** — the two
> "card type" bytes a reader checks before anything else. On iPhone these are decided by Apple's NFC
> controller, not by the app: the controller derives them from the services the emulated card offers.
> Because the app emulates an **ISO-DEP / Type 4** card so that NDEF data can be read, the controller
> always advertises **SAK `0x20`** and an ATQA to match — regardless of the original tag's values.
>
> What this means in practice:
> - Readers that only check the **UID** work normally.
> - Readers that insist on an **exact ATQA/SAK**, or on a specific card type such as **MIFARE Classic**
>   (SAK `0x08`), will reject an emulated tag. MIFARE Classic additionally relies on the proprietary
>   **Crypto1** cipher, which no iPhone can emulate.
>
> This is a hardware/OS limitation, not a missing feature — it was confirmed by direct testing and
> reverse engineering of the iOS NFC driver. **For an exact, reader-agnostic copy, clone the tag onto a
> Gen4 UMC "magic" card** using *Magic Tag Cloning & UID Writing* below.

### 🗃️ Tag Library & Organization
- **Local Tag Vault**: Store your scanned tags with custom nicknames, over 50+ custom SF Symbol glyphs, and selectable color accents.
- **Private Notes**: Add a free-text note to any tag in the Edit screen. It appears at the top of the tag's details, above its properties, and only when it isn't empty.
- **Record Editor**: Create and edit NDEF Text (multi-line) and URL records.
- **Card Deck Home**: Your saved tags are a stack of cards in each tag's color and icon. Swipe left or right to move through them (it loops), tap **▶** to emulate, or tap a card to open its details.
- **Reordering**: Change the order of your cards in **Settings › Tags › Reorder Tags**; export the whole library from the same section.
- **Portable Backup (`.nftag`)**: Export and import individual tag files with safety verification sheets to share or restore your tag library.

### 🏷️ Magic Tag Cloning & UID Writing
- **Magic Tag Support**: Direct transceive support to write and clone custom UIDs to physical writable cards.
- **Supported Protocols**: Gen3 APDU, Magic Type 2 (NTAG21x / MIFARE Ultralight with automatic BCC checksum calculation and manufacturer byte preservation), and Gen4 UMC tags.

### 🩺 Diagnostics & Reports
- **Diagnostics Page**: Plain-language checks for iOS version, iPhone model, installation, tag reading, emulation, NFC chip, NFC service, storage, saved tags, and NFCTools Plus. Shown on first launch and any time from **Settings › Diagnostics**.
- **Send Report to Developer**: From Settings › Diagnostics, send the results, your iPhone model and iOS version, an optional note, and the app log straight to the developer. The log is encrypted on your iPhone so only the developer can read it. You get a report ID to quote if you follow up on GitHub.

### 🎨 Native User Experience
- **100% Native SwiftUI**: Modern layout with fluid card transitions, dark and light theme support, custom radar animations, and VoiceOver and Reduce Motion support.
- **Home Screen & Lock Screen Widgets**: An 8-slot Home Screen widget and four circular Lock Screen widgets (iOS 16+) for one-tap emulation. Settings shows live previews that match the real widgets.

---

## ⚙️ NFCTools Plus (Jailbreak Companion)

The tweak ships as a standalone `.deb` package designed for rootless and RootHide jailbreaks (Dopamine, RootHide), bringing quick-access virtual tag emulation directly into iOS system surfaces.

### 🎛️ Control Center Quick Emulation
- **Dedicated Quick Tiles**: Four Control Center tiles ("NFC Tag 1–4") start emulating their assigned tag from anywhere on your device, even with the screen locked (with auto-stop on).
- **Tile Setup in the App**: Assign a saved tag to each tile in **NFCTools › Settings**, where a preview shows the tiles as they appear in Control Center. Then add the tiles in **iOS Settings › Control Center**.
- **Visual Floating HUD**: An on-screen status overlay showing the active virtual tag name, UID, radiating transmission wave, and a quick-stop action.
- **Auto-Stop**: Emulation always stops on its own after 5–30 seconds (default 10).

### 💻 Command-Line Interface (`nfctools`)
A privileged command-line tool accessible via Terminal or SSH:
```sh
nfctools emulate <tile 1-4 | uuid | uid | name>   # Start emulating a tag (no tile needed)
nfctools stop                                     # Stop the active emulation
nfctools list [-v]                                # List saved tags and tile assignments
nfctools show <tile 1-4 | uuid | uid | name>      # Show a tag's properties and records
nfctools assign <tile 1-4> <name|uid|uuid|none>   # Assign a tag to a Control Center tile
nfctools autostop [5-30]                          # Get or set the auto-stop countdown (default 10)
nfctools config                                   # Show tile and auto-stop settings
nfctools status                                   # Show the current emulation state
nfctools help                                     # Show help (and, on beta builds, the end date)
```

---

## 📲 Compatibility & Installation

### Requirements
- An iPhone whose NFC controller supports direct access (e.g. iPhone 12 / 13). Main test device: **iPhone 12 mini, iOS 16.1.2**.
- The Diagnostics page tells you whether your iPhone and install can use each feature.

### Confirmed Working Devices
Users have confirmed that everything works on these devices (via the check-in card on Home):

<!-- devices:start -->
| Device | Model | iOS |
| --- | --- | --- |
| iPhone 6s | iPhone8,1 | 15.8.8 |
| iPhone 7 | iPhone9,3 | 15.8.4 |
| iPhone 7 | iPhone9,3 | 15.8.8 |
| iPhone 8 | iPhone10,4 | 16.7.16 |
| iPhone XR | iPhone11,8 | 17.2.1 |
| iPhone 11 | iPhone12,1 | 16.3 |
| iPhone 11 Pro Max | iPhone12,5 | 18.3.2 |
| iPhone SE Gen2 | iPhone12,8 | 15.4.1 |
| iPhone SE Gen2 | iPhone12,8 | 16.4.1 |
| iPhone 12 mini | iPhone13,1 | 16.1.2 |
| iPhone 13 Pro | iPhone14,2 | 17.0 |
| iPhone 14 | iPhone14,7 | 16.6 |
| iPhone 14 Pro Max | iPhone15,3 | 16.6 |
| iPhone 14 Pro Max | iPhone15,3 | 16.6.1 |
| iPhone 14 Pro Max | iPhone15,3 | 17.0 |
| iPhone 15 Pro | iPhone16,1 | 17.0 |
| iPhone 15 Pro Max | iPhone16,2 | 17.3.1 |
<!-- devices:end -->

### Main App (`.ipa`)
- **Compatibility**: iOS 15.0 and later (iOS 18 and later is untested)
- **Installation**: Install `NFCTools_<version>+<build>.ipa` via **TrollStore**.

> [!IMPORTANT]
> **TrollStore is the only supported way to install the app.** NFCTools needs private NFC entitlements and runs outside the app sandbox, which only TrollStore can grant. Sideloading (AltStore, SideStore, Sideloadly, Xcode), LiveContainer, signing services and other installers leave the app sandboxed: it opens, but cannot reach the NFC service, so tag reading and emulation do nothing. If Diagnostics shows **Installation** as failed, reinstall the `.ipa` with TrollStore.

### Tweak (`.deb`)
- **Compatibility**: iOS 15.0 – 16.5.1+ (Rootless / RootHide)
- **Installation**: Install the matching `.deb` via Sileo, Zebra, or `dpkg -i`, then respring:
  - **Dopamine (Rootless)**: `NFCTools_Plus_<version>+<build>_iphoneos-arm64.deb`
  - **RootHide**: `NFCTools_Plus_<version>+<build>_iphoneos-arm64e.deb`
- The tweak emulates the tags you save in the app, so install the app too.

---

## 💬 Feedback & Reports

Feedback and reports help a lot, so thank you.

1. **Something broken?** Open **Settings › Diagnostics** in the app, tap **Send Report to Developer**, describe what happened in the note, and send it. Keep the report ID it shows you.
2. **Want to discuss it, or suggest a feature?** [Open an issue](https://github.com/IiemB/NFCTools/issues) and include the report ID if you sent one.
3. **Beta build ended?** Download the newest build from [Releases](https://github.com/IiemB/NFCTools/releases/latest).

---

## 🌍 Translations

The app is available in English and Bahasa Indonesia. Want it in your language, or spotted a wording that
could be better? The app's text lives in [`localization/`](localization/), and
[the guide there](localization/README.md) explains how to contribute, with or without an AI assistant.

---

## ☕ Support

NFCTools is free — no ads, accounts, or analytics. If it's useful to you and you'd like to support
its development, you can buy me a coffee on Ko-fi — every bit helps and is appreciated. You can also
support the project by starring the repo and sending reports. Thank you!

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/iiemb)

> **[ko-fi.com/iiemb](https://ko-fi.com/iiemb)**

---

## 📄 Terms & Privacy

The Terms of Use and Privacy Policy are in the app under **Settings › Terms & Privacy**, and the source text is in [`content/legal/`](content/legal/). In short, the app has no accounts, ads, or analytics, and sends nothing to the developer unless you choose to send a report.

---

## ⚖️ Disclaimer

- **Authorized Use**: NFCTools is developed for personal, educational, and diagnostic use on tags and hardware you own. Always ensure you have proper authorization before inspecting, writing, or emulating any contactless card.
- **AI-Assisted Project**: This project originally started as a personal, private utility built to fit my own needs and workflow where existing tools fell short. It is shared as-is for anyone who finds it useful—feedback and bug reports are always welcome!
