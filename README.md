# My_Hack (FindHackathon Flutter Reference)

A Flutter & Firebase mobile application for discovering hackathons, matching with teammates, and chatting in teams — adapted from the open-source **FindHackathon** project.

> **Attribution Note:** This codebase originated from the 2020 **FindHackathon** team ([Nalan Duman](https://github.com/nalanduman), [Samed Biçer](https://github.com/samedbcr), [Fatih Kurçenli](https://github.com/fatihkurcenli), [Muhammed Burak Çakır](https://github.com/mburakcakir), [Yusuf Şirin](https://github.com/yusufexak), and [Furkan Sevgili](https://github.com/Furknn)), mentored by [Veli Bacık](https://github.com/VB10) and [Bora Kaşmer](https://github.com/borakasmer) ([VBT Bilgi Teknolojileri](https://www.vbt.com.tr)).

## Implemented Features

- **Hackathon Feed & Details:** Browse hackathons, view details, and publish listings.
- **Teammate Discovery & Matching:** Inspect participant profiles and attributes to form hackathon teams.
- **Real-Time Team Chat:** Firebase Firestore-backed messaging between participants.
- **Authentication, Themes & Localization:** Firebase Auth (sign up, login, password reset), Provider-managed light/dark themes, Lottie animations, and English/Turkish translations (`assets/lang/`).

## Application Previews

<p float="left">
  <img src="Screenshots/93614701-25780c80-f9db-11ea-804f-0a2f0e3ee745.gif" width="280" alt="My_Hack Preview 1" />
  <img src="Screenshots/93615276-da122e00-f9db-11ea-925e-7a61041e8c34.gif" width="280" alt="My_Hack Preview 2" />
  <img src="Screenshots/93615612-49881d80-f9dc-11ea-86df-00bc1659defa.gif" width="280" alt="My_Hack Preview 3" />
</p>

- **Original Team Presentation:** [Canva Slides](https://www.canva.com/design/DAEIC7iKTMQ/Fg-cDRs_c31r9ail-bpx3g/view?utm_content=DAEIC7iKTMQ&utm_campaign=designshare&utm_medium=link&utm_source=publishsharelink)

## Technology Stack

- **Framework:** Flutter / Dart (`sdk: ">=2.7.0 <3.0.0"`, pre-null-safety)
- **State & Architecture:** Provider, `get_it`, MVVM views (`lib/Core` & `lib/Views`)
- **Backend Services:** Firebase Auth, Cloud Firestore, Firebase Storage
- **UI & i18n:** `easy_localization` (`en-US`, `tr-TR`), `lottie`, `google_fonts`, `flutter_rating_bar`

## Setup & Prerequisites

Because this project targets pre-null-safety **Dart `2.7`–`2.x`** (`pubspec.yaml`), modern Flutter 3.x toolchains require legacy SDK compatibility or dependency upgrades to compile.

1. Clone the repository:
   ```bash
   git clone https://github.com/rishav-raj-genx/My_Hack.git
   cd My_Hack
   ```
2. Configure Firebase for Android using the sanitized template:
   ```bash
   cp android/app/google-services.example.json android/app/google-services.json
   ```
   Replace `YOUR_FIREBASE_ANDROID_API_KEY` and project IDs with credentials from your own Firebase project, and add `GoogleService-Info.plist` for iOS builds.
3. Install dependencies and run on an emulator/device with a compatible legacy Flutter SDK:
   ```bash
   flutter pub get
   flutter run
   ```

## Project Structure

```text
├── assets/
│   ├── images/          # Illustrations and splash graphics
│   ├── lang/            # en-US.json and tr-TR.json localization files
│   └── lottie/          # Splash animation
├── android/app/         # Android manifest, Gradle config & google-services.example.json
├── ios/                 # iOS Runner workspace
├── lib/
│   ├── Core/            # Services, Firebase helpers, Provider setup, themes, models
│   └── Views/           # Onboarding, Auth, Home, Hackathon details, Chat, Profile
└── pubspec.yaml
```

## Notes & Limitations

- Targets legacy Dart `>=2.7.0 <3.0.0` (2020-era Flutter 1.x packages); not runnable out-of-the-box on modern Dart 3+ without dependency migration.
- `test/widget_test.dart` contains only the default Flutter template counter test; no automated builds or widget tests were executed in an environment without the Flutter SDK.
- Mobile application — not suitable for web static hosting.

## Credits & Team

Original authors and mentors credited by the project README:

- **Team:** [Nalan Duman](https://github.com/nalanduman), [Samed Biçer](https://github.com/samedbcr), [Fatih Kurçenli](https://github.com/fatihkurcenli), [Muhammed Burak Çakır](https://github.com/mburakcakir), [Yusuf Şirin](https://github.com/yusufexak), [Furkan Sevgili](https://github.com/Furknn)
- **Mentors:** [Veli Bacık](https://github.com/VB10), [Bora Kaşmer](https://github.com/borakasmer) — [VBT Bilgi Teknolojileri](https://www.vbt.com.tr)
