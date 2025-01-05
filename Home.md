## Overview
---
The Aadhar Sanstha mobile application is created using Dart and Flutter. It is an app for the workers of the Aadhar Sanstha organization, to make their manual data collection and data entry tasks simpler and more efficient. The application is created to work in a no network zone as the workers of the Aadhar organization collect data from regions that have no internet connectivity. The application is available as an APK file until it is published on the Play Store and App Store. This documentation serves as a guide for new developers to understand the structure and components of the application.

---
## Project Structure<br>

├── .vscode<br>
├── android<br>
├── assets<br>
├── ios<br>
├── lib<br>
│   ├── Database<br>
│   │   ├── anc_profile.dart<br>
│   │   ├── patient.dart<br>
│   │   ├── profile_patient.dart<br>
│   ├── Datbase<br>
│   │   ├── connectivity.dart<br>
│   │   ├── database_helper.dart<br>
│   │   ├── saved.dart<br>
│   ├── constants<br>
│   │   ├── baseurl.dart<br>
│   │   ├── drop_down_lists.dart<br>
│   │   ├── fields.dart<br>
│   │   ├── strings.dart<br>
│   ├── l10n<br>
│   │   ├── app_en.arb<br>
│   │   ├── app_mr.arb<br>
│   ├── views<br>
│       ├── create_ANC.dart<br>
│       ├── create_profile.dart<br>
│       ├── delivery_outcome.dart<br>
│       ├── edit_profile.dart<br>
│       ├── events.dart<br>
│       ├── form.dart<br>
│       ├── home_page.dart<br>
│       ├── list_ANC.dart<br>
│       ├── login.dart<br>
│       ├── page_create_anc.dart<br>
│       ├── patient_profile.dart<br>
│       ├── pregnancy_form_page.dart<br>
│       ├── signup.dart<br>
│       ├── update_ANC.dart<br>
│       ├── users.dart<br>
│       ├── main.dart<br>
├── linux<br>
├── test<br>
├── web<br>
├── .gitignore<br>
├── .metadata<br>
├── README.md<br>
├── analysis_options.yaml<br>
├── l10n.yaml<br>
├── pubspec.lock<br>
├── pubspec.yaml<br>
