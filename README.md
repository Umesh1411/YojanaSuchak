# Yojana Suchak — AI-Powered Government Scheme Discovery

> Accessible scheme discovery through a multilingual, voice-enabled mobile assistant.

![Flutter](https://img.shields.io/badge/Flutter-Mobile-0277BD?style=for-the-badge) ![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Data-D97706?style=for-the-badge) ![Speech AI](https://img.shields.io/badge/Speech-AI-7C3AED?style=for-the-badge)

[Architecture](#architecture) · [Getting started](#getting-started) · [Research scope](#research-scope) · [Status](#project-status)

## Overview

Government scheme information can be difficult to navigate for people who face language, literacy or access barriers. Yojana Suchak explores a guided profile and scheme recommendation experience using Flutter, speech recognition, rule-based eligibility filtering and Gemini-assisted recommendations. The tracked catalog contains Maharashtra scheme data.

| Capability | Implementation layer |
| --- | --- |
| Voice interaction | Speech-to-text and text-to-speech |
| Profile and eligibility | User profile and eligibility services |
| Scheme search | Bundled Maharashtra scheme catalog |
| AI assistance | Gemini service |
| Account and language support | Firebase authentication, Firestore and localization services |

## Architecture

```mermaid
flowchart TD
 A[User voice or text] --> B[Flutter conversation UI]
 B --> C[Speech to text if needed]
 C --> D[User profile and conversation state]
 E[(Bundled Maharashtra schemes)] --> F[Eligibility filtering]
 D --> F
 F --> G[Gemini assisted recommendation]
 G --> H[Results and scheme details]
 H --> I[Text to speech]
 B --> J[Authentication and account services]
 J --> K[(Firebase)]
```

## Repository map

| Path | Responsibility |
| --- | --- |
| `lib/main.dart` | Application entry |
| `lib/models/` | Scheme, user profile and conversation state |
| `lib/services/` | Scheme loading, eligibility, speech and AI services |
| `lib/core/` | Auth, language, configuration and theme |
| `assets/data/maharashtra_schemes.json` | Local scheme catalog |
| `android/` | Android build configuration |

## Getting started

**Security prerequisite:** review and remove any hardcoded credentials; revoke and rotate any previously committed or shared keys. Do not copy credentials from the repository or embed private service credentials in the Flutter app. A server-mediated AI integration is recommended before public distribution.

Install a compatible Flutter SDK (Dart 3.x), Android tooling and a dedicated Firebase development project.

```bash
git clone https://github.com/Umesh1411/YojanaSuchak.git
cd YojanaSuchak
flutter pub get
flutter analyze
```

Review [Firebase setup](FIREBASE_SETUP.md) and [build guide](BUILD_APK.md). Configure test authentication, appropriate Firestore rules, microphone permissions and a secure development AI integration. After those security and configuration changes are complete, run `flutter run` on a supported device. Use the local app catalog and fictional profiles during development.

## Research scope

The wider Yojana Suchak research explores mobile and IVR accessibility for government scheme discovery. The present repository contains the Flutter mobile application; a live Twilio IVR or FastAPI service is not demonstrated by this checkout. Keep research-level architecture separate from source-level implementation.

## Project status

- Flutter source, bundled scheme catalog and Android configuration are present.
- Scheme eligibility is informational; users must verify official scheme requirements and application deadlines.
- Assess recommendation correctness against curated test profiles and official scheme sources; record speech accuracy and user feedback.
- Credential management, safe backend boundary, consent and Firebase access controls require review before distribution.
- No new clean build, deployment or quantitative evaluation is claimed.

Additional guides: [Quick start](QUICK_START.md) · [APK build](QUICK_BUILD_APK.md) · [Firebase connection](FIREBASE_CONNECTION_STEPS.md).
