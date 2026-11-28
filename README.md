# OnlyFieldAssetManager

Field survey editor for networks, devices, cabling and sites, for Android and Windows.

## Purpose

Record sites, floors, racks, devices, ports, cables and photos on site, then export PDF, XLSX or Markdown reports. Projects stay on the device; Android and Windows exchange copies manually through `.ofam` packages. Only the explicit download of map tiles uses the network.

## Requirements

| Platform | Module | Notes |
| --- | --- | --- |
| Android 14+ | `mobile/app` | `minSdk` 34, `targetSdk` 35 |
| Windows 11 x64 | `pc/app` | Compose Desktop, portable ZIP |

To build: JDK 17 for the Kotlin code, a JDK 21 toolchain with `jpackage` for the Windows package, and the Android SDK. Versions are in [`gradle/libs.versions.toml`](gradle/libs.versions.toml).

## First setup

```powershell
.\gradlew.bat :mobile:app:assembleDebug     # Android debug APK
.\gradlew.bat :pc:app:packagePortable       # Windows portable folder and ZIP
```

`gradle.properties` sets `org.gradle.java.home` to the Android Studio JBR path: adjust it for your machine. GitHub Actions are disabled for this repository, so build locally.

## Usage

- Create a project, then add sites, floors, devices, ports and cables; attach photos to the right target.
- Use the map and floor-plan views or the inventory, and configure objects from either.
- Move work between devices with `.ofam` packages (compare, replace or three-way merge; optional password).

## Build and test

Test and benchmark commands are in [Verification](docs/05-testing-and-benchmarks.md); release steps in [Build and release](docs/06-release-and-delivery.md).

## Documentation and security

User guides: [Android](docs/guide/android.md) · [Windows](docs/guide/windows.md) · [Exchange and documents](docs/guide/exchange-and-documents.md). Reference: [Architecture](docs/01-architecture.md) · [Data contract](docs/02-domain-data-contract.md) · [Security policy](SECURITY.md) · [License](LICENSE) (proprietary, all rights reserved).
