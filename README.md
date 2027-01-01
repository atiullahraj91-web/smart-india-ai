# SMART INDIA AI — Android MVP Starter

**Founder:** Md Atiullah Ansari  
**Contact:** 7667464515

## What is in this package
- Flutter Android app shell and current demo screens.
- Home, Services, Government Updates and Profile tabs.
- Demo service categories: government jobs, exam forms, Aadhaar/PAN information, food, grocery, rides, parcel, home services and AI assistant.
- GitHub Actions workflow to analyze the Flutter project and build a release APK in the cloud.
- Phone-first build instructions below.

## Important current status
This is a **UI prototype**, not a live super-app. The service tiles currently open demo information. It does not yet submit government applications, verify identities, take payments, dispatch rides, place food orders, or connect to a live AI model. No Aadhaar/PAN number, OTP, bank details, or payment credentials should be entered into this prototype.

## Build an APK using only an Android phone
You do not need to install Flutter on your phone. You need a GitHub account and a browser.

1. Sign in at https://github.com/ and create a **new private repository** named `smart-india-ai`.
2. Extract this ZIP on your phone. Upload the contents of the `smart_india_ai` folder to the repository (the `pubspec.yaml`, `lib` folder and `.github` folder must be at the repository's top level).
3. Open the repository's **Actions** tab. If GitHub asks, enable workflows.
4. Open **Build SMART INDIA AI Android APK** and tap **Run workflow**. You can also push a commit to the `main` branch to trigger it.
5. Wait for the workflow to finish. If it succeeds, open that run and download the artifact named `smart-india-ai-android-apk`.
6. Extract the downloaded artifact ZIP to get `app-release.apk`. Android may ask you to allow installation from that browser/files app. Install only if the build came from your own repository and the workflow succeeded.

The cloud workflow runs `flutter analyze` before building. If it reports a code error, the workflow will stop and show the log; do not treat a failed build as an APK.

## Development stages still required for a real launch
1. Confirm product scope, launch city and service-provider model.
2. Add secure authentication and user consent.
3. Build backend APIs, database, admin dashboard and audit logs.
4. Add verified government source links and update moderation; clearly label official vs informational content.
5. Add partner onboarding, availability, pricing, order/ride lifecycle and customer support.
6. Add maps/location permissions, payment gateway and refunds only after provider and compliance setup.
7. Add AI service with safety controls and privacy disclosures.
8. Test security, accessibility, performance and legal requirements before Play Store release.

## Run locally (computer with Flutter)
```bash
flutter pub get
flutter analyze
flutter run
flutter build apk --release
```

## Security and compliance notes
- Do not collect Aadhaar/PAN data until a lawful, secure and compliant integration is designed and reviewed.
- Never ask users to share OTPs, UPI PINs, passwords or full card details with support staff.
- Government notices should link to the official issuing authority and show source/date; do not imply government affiliation.
- Food, taxi, delivery and home services require real partners, safety processes, customer support and applicable local compliance.
