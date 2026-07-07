
# 🌊 Burnex

**Understand your burnout before it understands you.**

Burnex reads the signals your body already gives you — heart rate variability, resting heart rate, and sleep — and turns them into a clear, honest picture of your stress and recovery, right on your iPhone and Apple Watch.


---

## Overview

Burnout rarely announces itself. It shows up first in the data: heart rate variability drops, resting heart rate creeps up, sleep gets shorter and shallower — long before you consciously notice you're running on empty.

**Burnex** connects to Apple Health, watches these three signals over time, and translates them into something you can actually act on: a simple rhythm score, trend charts you can explore, a scientifically grounded self-assessment, and a private space to reflect.

Everything happens on-device. Your health data never leaves your phone.

## Features

### 📱 iPhone App
- **Rhythm Overview** — an interactive, glanceable view of your current RHR, Sleep, and HRV, presented as flip cards around a living, breathing visual centerpiece.
- **Analysis** — Day / Week / Month / Year trend charts for HRV, RHR, and Sleep, with plain-language explanations and links to reputable sources (Harvard Health, Mayo Clinic, Sleep Foundation).
- **Balance Check** — a self-assessment grounded in the **Maslach Burnout Inventory – General Survey (MBI-GS)**, walking through emotional exhaustion, depersonalization, and personal accomplishment.
- **Reflections** — a lightweight journal to capture what's weighing on you after each check-in, stored as flippable cards.
- **Bilingual** — fully localized in **Arabic and English**.

### ⌚️ Apple Watch Companion
- At-a-glance rhythm ring synced with your iPhone data.
- Real-time **stress alerts** when multiple indicators deviate at once.
- Per-metric breakdown (Sleep / HRV / RHR) with color-coded status.

### 🔒 Privacy by Design
- All HealthKit processing happens **locally on-device**.
- No health data is ever transmitted to or stored on external servers.
- Full transparency in-app via the Privacy Policy screen.

## Tech Stack

| Layer | Technology |
|---|---|
| UI | SwiftUI |
| Architecture | MVVM |
| Health Data | HealthKit |
| Reactive State | Combine |
| Media | AVKit |
| Companion Device | watchOS (paired app) |
| Localization | String Catalogs (ar / en) |

## Project Structure

```
BurnexApp/
├── BurnexApp/                  # iOS app target
│   ├── Model/                  # Data models & HealthKit manager
│   ├── View/                   # SwiftUI screens & components
│   └── ViewModel/               # Business logic & state
└── Burnexwatchapp Watch App/   # watchOS companion target
    ├── View/
    └── ViewModel/
```

Both targets share a consistent MVVM structure, keeping health-data logic, presentation, and state cleanly separated.

## Requirements

- Xcode 26+
- iOS 26+ / watchOS 26+
- A physical device signed into Apple Health is recommended — the simulator has no real HealthKit data.

## Getting Started

```bash
git clone <repo-url>
cd BurnexApp
open BurnexApp.xcodeproj
```

Select the **BurnexApp** scheme to run the iPhone app, or **Burnexwatchapp Watch App** for the watch companion. On first launch, grant HealthKit permissions when prompted.

## Privacy

Burnex only reads: Heart Rate Variability (HRV), Resting Heart Rate (RHR), and Sleep Analysis from HealthKit. See the in-app Privacy Policy for full details.

---


Made with care for anyone trying to listen to their body before it has to shout.

