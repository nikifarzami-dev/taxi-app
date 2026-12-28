<div align="center">

<img width="100%" alt="TaxiApp banner" src="https://capsule-render.vercel.app/api?type=venom&color=0:0F766E,50:0D9488,100:164E63&height=240&section=header&text=TaxiApp&fontSize=68&fontColor=ffffff&animation=fadeIn&desc=Flutter%20Starter%20Application&descAlignY=72"/>

### *A minimal Flutter application scaffold with a simple home screen.*

![Flutter](https://img.shields.io/badge/Flutter-SDK-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.13.4%2B-0175C2?style=flat-square&logo=dart&logoColor=white)
![Material](https://img.shields.io/badge/Material-UI-757575?style=flat-square&logo=materialdesign&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-0F766E?style=flat-square)

[✨ Overview](#-overview) · [🧩 Current UI](#-current-ui) · [🏗️ Structure](#️-project-structure) · [🚀 Quick Start](#-quick-start) · [🛠️ Development](#️-development)

</div>

---

## ✨ Overview

TaxiApp is a Flutter project scaffold currently containing a basic Material application and a minimal home screen. It provides a starting point for developing a taxi-related application; ride booking, driver management, maps, authentication, and backend services are not implemented in the current source.

## 🧩 Current UI

The current home screen contains:

- A centered layout built with Flutter Material widgets.
- An account-tree icon.
- A styled container displaying the Persian greeting **«سلام دنیا»**.

The application entry point is `lib/main.dart`, which loads the `Home` screen from `lib/home.dart`.

---

## 🏗️ Project Structure

```text
taxiapp/
├── android/       Android platform configuration
├── ios/           iOS platform configuration
├── lib/
│   ├── main.dart  Application entry point
│   └── home.dart  Home screen
├── linux/         Linux platform configuration
├── macos/         macOS platform configuration
├── test/          Widget test scaffold
├── web/           Web platform configuration
├── windows/       Windows platform configuration
├── analysis_options.yaml
├── pubspec.lock
└── pubspec.yaml
```

## 🚀 Quick Start

### Prerequisites

- Flutter SDK installed and configured.
- Dart SDK compatible with the constraint in `pubspec.yaml` (`^3.13.4`).

### Run locally

```bash
# Clone the repository
git clone https://github.com/<your-username>/<your-repository>.git

# Enter the project directory
cd taxiapp

# Install dependencies
flutter pub get

# Run the application
flutter run
```

To list available devices:

```bash
flutter devices
```

## 🛠️ Development

Analyze the project:

```bash
flutter analyze
```

Run the test suite:

```bash
flutter test
```

---

<div align="center">

<img width="100%" alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&color=0:164E63,50:0D9488,100:0F766E&height=120&section=footer"/>

**A simple starting point for a Flutter application.**

</div>
