# Shout

A Flutter news application for discovering headlines, browsing categories, reading article details and saving stories to a personal library.

## Features

- Onboarding flow
- Authentication with sign-up, login, OTP verification, forgotten-password and reset-password screens
- Home feed with recommended and best-rated articles
- Category browsing across general, business, entertainment, health, lifestyle, politics, science, sports, technology and world news
- Article-details screen
- Saved/bookmarked articles library
- Profile and settings screens
- API integration with BLoC/Cubit state management

## Tech Stack

Flutter · Dart · BLoC/Cubit · Dio · News API · Shared Preferences · Flutter SVG

## Screenshots

<img src="docs/screenshots/shout-01.jpg" alt="Shout screenshot 1" width="240"> <img src="docs/screenshots/shout-02.jpg" alt="Shout screenshot 2" width="240"> <img src="docs/screenshots/shout-03.jpg" alt="Shout screenshot 3" width="240"> <img src="docs/screenshots/shout-04.jpg" alt="Shout screenshot 4" width="240"> <img src="docs/screenshots/shout-05.jpg" alt="Shout screenshot 5" width="240"> <img src="docs/screenshots/shout-06.jpg" alt="Shout screenshot 6" width="240"> <img src="docs/screenshots/shout-07.jpg" alt="Shout screenshot 7" width="240"> <img src="docs/screenshots/shout-08.jpg" alt="Shout screenshot 8" width="240"> <img src="docs/screenshots/shout-09.jpg" alt="Shout screenshot 9" width="240"> <img src="docs/screenshots/shout-10.jpg" alt="Shout screenshot 10" width="240"> <img src="docs/screenshots/shout-11.jpg" alt="Shout screenshot 11" width="240"> <img src="docs/screenshots/shout-12.jpg" alt="Shout screenshot 12" width="240"> <img src="docs/screenshots/shout-13.jpg" alt="Shout screenshot 13" width="240"> <img src="docs/screenshots/shout-14.jpg" alt="Shout screenshot 14" width="240"> <img src="docs/screenshots/shout-15.jpg" alt="Shout screenshot 15" width="240"> <img src="docs/screenshots/shout-16.jpg" alt="Shout screenshot 16" width="240"> <img src="docs/screenshots/shout-17.jpg" alt="Shout screenshot 17" width="240"> <img src="docs/screenshots/shout-18.jpg" alt="Shout screenshot 18" width="240"> <img src="docs/screenshots/shout-19.jpg" alt="Shout screenshot 19" width="240"> <img src="docs/screenshots/shout-20.jpg" alt="Shout screenshot 20" width="240"> <img src="docs/screenshots/shout-21.jpg" alt="Shout screenshot 21" width="240">


## Project Structure

The app is organised feature-first, with shared infrastructure separated from product features:

```text
lib/
├── core/
│   ├── constans/      # API endpoints, colours and app strings
│   ├── network/       # Dio clients, API service, errors and exceptions
│   └── utils/         # SharedPreferences helper and form validators
├── features/
│   ├── onboarding/    # views + widgets
│   ├── auth/          # data (model + repository), views and widgets
│   ├── home/          # feed views, widgets and ArticleCubit/ArticleState
│   ├── category/      # category views and widgets
│   ├── artica detailes/  # article model, repository, details view and widgets
│   └── saved/         # saved-articles view
├── shared/            # reusable button, text, icon and bottom-navigation widgets
├── main.dart          # app entry point
├── root.dart          # root navigation shell
└── splash_view.dart
```

- **State management:** BLoC/Cubit (`ArticleCubit`) for the article feed.
- **Data layer:** feature repositories and models (auth, article) talking to the API through the Dio clients in `core/network`.
- **Local storage:** Shared Preferences via the helper in `core/utils`.

## Getting Started

### Requirements

Flutter SDK and a connected device or emulator.

### Run

```bash
flutter pub get
flutter run
```

## Project Status

This project is part of Salah Ayman's application-development portfolio. Some features depend on external APIs or backend configuration.

## Author

**Salah Ayman**  
GitHub: https://github.com/salah-124
