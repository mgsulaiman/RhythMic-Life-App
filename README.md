<p align="center">
  <img src="app-icon.png" width="180" height="180" alt="RhythMic Life App Icon" style="border-radius: 36px;" />
</p>

<h1 align="center">RhythMic Life</h1>

<p align="center">
  <strong>Turn your iPhone into a beat-reactive party light show</strong>
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id1620686702">
    <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Download on the App Store" height="50" />
  </a>
</p>

<p align="center">
  iOS 15+ &nbsp;&bull;&nbsp; watchOS 9+ &nbsp;&bull;&nbsp; SwiftUI &nbsp;&bull;&nbsp; AVAudioEngine &nbsp;&bull;&nbsp; MultipeerConnectivity
</p>

---

## What is RhythMic Life?

RhythMic Life listens to music through your iPhone's microphone, analyzes audio frequencies in real-time using FFT, and transforms your screen into a dynamic, color-flashing light synchronized to the beat. Use it at house parties, festivals, dorm rooms, or while creating content — alone or synced with every phone in the room.

---

## Features

### Real-Time Audio Analysis
- **FFT Frequency Decomposition** — Splits audio into bass, mid, and high frequency bands using Apple's Accelerate framework
- **Frequency-to-Color Mapping** — Bass drives red, mids drive green, highs drive blue for a true audio-visual experience
- **BPM Detection** — Autocorrelation-based tempo detection (60–200 BPM) with optional on-screen overlay
- **Adjustable Sensitivity** — Fine-tune the microphone threshold for any environment

### 30+ Visual Themes

| Category | Themes |
|----------|--------|
| **Solid Colors** | Light Green, Green, Blue, Mint, Red, Yellow, Orange, Cyan, Magenta, Pink |
| **Double Color** | Red/Green, Fire (Red/Yellow), Orange, Blue, Police (Red/Blue), MBeast, Persian Green |
| **Gradients** | Ocean (linear), Sunset (radial), Disco (angular), Rainbow (angular) |
| **Patterns** | Ripple, Radial Burst, Wave Lines, Particles |
| **Shape Visualizers** | Pulse Circles, Equalizer Bars, Waveform |
| **Mood Presets** | Chill, Rave, Campfire, Ocean, Sunset |
| **Frequency-Based** | Live RGB mapping from audio frequency bands |
| **Custom Palettes** | Create and save your own 3–5 color palettes |
| **Color Picker** | Choose any color manually |

### Two Party Modes

- **With Microphone** — Real-time sound-reactive visualization. Colors, patterns, and effects respond to live audio.
- **Without Microphone** — Timer-based color transitions for environments where mic access isn't possible. Choose random short bursts, long gradual shifts, or double-color alternation.

### Multi-Phone Sync
Connect multiple iPhones at a party using **MultipeerConnectivity** so every device flashes in perfect unison.

- One person hosts, others join
- Host picks the theme — all guest phones mirror the colors and beat
- Peer-to-peer with no internet required
- Kick or block disruptive peers
- Works with up to 8 connected devices

### Apple Watch Companion
Your Apple Watch becomes a wearable party light:

- Full-screen color display synced to your iPhone's beat data
- Compact binary protocol via WatchConnectivity for minimal latency
- Standalone waiting/active states
- watchOS 9.0+

### Flashlight Strobe
The camera flash LED pulses in sync with detected beats:

- Safety-limited to 5 Hz maximum strobe rate
- Auto-off after 5 minutes to protect hardware
- Toggle on/off from Settings

### Live Activities & Dynamic Island
See the current beat visualizer right on your Lock Screen or Dynamic Island (iOS 16.1+):

- Color bar visualization updates in real-time
- Theme name displayed
- Works alongside the full-screen party view

### Screen Recording Awareness
RhythMic Life detects when you're screen recording:

- Automatically hides UI controls for a clean capture
- Optional "Made with RhythMic" watermark for social sharing
- Perfect for creating TikTok and Instagram Reels content

### Inverted Mode
Toggle dark-on-light flashing instead of the default color-on-black for a different visual effect.

### Haptic Feedback
Subtle vibration feedback for UI interactions throughout the app.

---

## Architecture

```
RhythMic Life/
├── Model/
│   ├── ThemeType.swift          # 11 theme type variants
│   ├── ColorModel.swift         # Theme configuration model
│   ├── CustomPalette.swift      # User-created palette persistence
│   ├── SyncPayload.swift        # Real-time sync data (beat, RGB, theme)
│   ├── MoodPreset.swift         # 5 curated mood configurations
│   ├── PatternType.swift        # Ripple, burst, wave, particles
│   ├── GradientStyle.swift      # Linear, radial, angular
│   └── ShapeVisualizerType.swift # Circles, bars, waveform
├── ViewModel/
│   ├── ControlViewModel.swift   # Beat normalization, theme loading
│   ├── SettingsViewModel.swift  # User preferences & premium state
│   └── PaletteViewModel.swift   # Custom palette CRUD
├── Services/
│   ├── AudioAnalyzer.swift      # AVAudioEngine + vDSP FFT
│   ├── FrequencyColorMapper.swift # Frequency bands → RGB
│   ├── SyncManager.swift        # MultipeerConnectivity wrapper
│   ├── WatchConnector.swift     # WatchConnectivity session
│   ├── TorchManager.swift       # Camera flash control
│   ├── LiveActivityManager.swift # Dynamic Island / Lock Screen
│   ├── ScreenRecordingManager.swift # UIScreen.isCaptured observer
│   └── Analytics.swift          # Firebase event tracking
├── View/
│   ├── MainView/                # Theme grid, segment control, search
│   ├── PartyView/               # Full-screen party + trial views
│   ├── SyncView/                # Host/join setup + guest party
│   ├── PaletteEditor/           # Custom palette creation
│   ├── SettingsView/            # Preferences, social links
│   ├── InAppPurchaseView/       # Premium unlock
│   └── DeniedMicView/          # Microphone permission handling
└── watchkitapp Watch App/       # Apple Watch companion
```

## Tech Stack

| Technology | Purpose |
|---|---|
| **SwiftUI** | UI framework |
| **AVAudioEngine** | Real-time audio capture |
| **Accelerate (vDSP)** | FFT frequency analysis |
| **MultipeerConnectivity** | Device-to-device party sync |
| **WatchConnectivity** | iPhone ↔ Apple Watch communication |
| **ActivityKit** | Live Activities & Dynamic Island |
| **StoreKit** | In-app purchases |
| **Firebase Analytics** | Event tracking & user properties |
| **Lottie** | Onboarding animations |

---

## Monetization

RhythMic Life uses a **freemium** model with a **one-time** in-app purchase (no subscription).

**Free:**
- 7 solid color themes + 4 double-color themes
- Chill mood preset
- Both mic and without-mic modes
- Color picker

**Premium (one-time unlock):**
- All 30+ themes (gradients, patterns, shapes, moods, frequency-based)
- Custom palette creation
- Flashlight strobe sync
- Multi-phone hosting
- Random color themes

---

## Analytics

Comprehensive Firebase Analytics integration tracking 44 events across:

- **Engagement** — Screen views, session duration, theme selection distribution
- **Monetization** — Full trial-to-premium funnel (trial start → timer expiry → premium tap → purchase)
- **Feature Adoption** — Sync usage, torch activation, palette creation, BPM toggle
- **Retention** — Onboarding completion, session frequency, screen time by view
- **Social** — Share taps, rate-us taps, social link engagement

All events are type-safe via `Event` and `Param` enums with automatic `is_premium` tagging on every event and Firebase user property sync.

---

## Requirements

| Platform | Minimum Version |
|----------|----------------|
| iOS | 15.0 |
| watchOS | 9.0 |
| Xcode | 15.0+ |
| Swift | 5.9+ |

---

## Privacy

- **Microphone** — Used solely for real-time sound analysis. No audio is recorded, stored, or transmitted.
- **No accounts** — No user registration or personal data collection.
- **Analytics** — Anonymous event data only via Firebase Analytics.
- **Local storage** — Preferences and custom palettes stored in UserDefaults on-device.

---

## Links

- [Download on the App Store](https://apps.apple.com/app/id1620686702)
- [RhythMic on Facebook](https://www.facebook.com/RhythMicApp)
- [Follow on X](https://x.com/rhyth_mic)
- [Developer on LinkedIn](https://www.linkedin.com/in/mgsulaiman/)
- Contact: Rhythmic@mgsulaiman.com

---

<p align="center">
  Made with ❤️ by <a href="https://www.linkedin.com/in/mgsulaiman/">mgsulaiman</a>
</p>
