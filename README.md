<p align="center">
<img src="assets/images/logo.png" width="140" alt="Evently App Logo">
</p>

<h1 align="center">EVENTLY</h1>

<p align="center">
<strong>Make Every Moment Count.</strong>
</p>

<p align="center">A simple and intuitive event management application designed to help you organize, save, and keep track of your important moments.
</p>

---

## Overview

**Evently** is a Flutter mobile application that helps users organize their personal events, tasks,
and special occasions in one place.

Users can create and manage events with specific dates and times, mark their favorite events, and
easily find what they are looking for through search functionality.

The application also provides a personalized experience with Firebase-powered authentication, cloud
data storage, multiple language support, and customizable themes.

---

## Download APK

Try Evently on your Android device.

[Download Evently APK
](https://drive.google.com/drive/folders/1bCk4bG8EbvZJQoevcos4Ld3N7UlNag3U?usp=sharing)

> Note: This APK is provided for testing and demonstration purposes.

---

## Features

### Authentication & Account Management

- User registration and sign in using email and password.
- Google Sign-In.
- Forgot password functionality.
- Firebase Authentication integration.

### Event Management

- Create new events with titles, descriptions, dates, and times.
- Edit existing events.
- Delete events.
- View and manage personal events.
- Store event data using Cloud Firestore.

### Favorites & Search

- Add events to favorites.
- Remove events from favorites.
- Search for events easily.

### UI & User Experience

- Modern and intuitive user interface.
- Light and Dark themes.
- Arabic and English language support.
- Smooth onboarding experience.
- User-friendly navigation.
- Local preferences persistence.

---

## Screenshots

Evently supports both Light and Dark themes, along with Arabic and English languages.

### Light Theme

<p align="center">
<img src="assets/readme/screenshots/light/onboarding.png" width="230" alt="Onboarding - Light Theme">
<img src="assets/readme/screenshots/light/login.png" width="230" alt="Login - Light Theme">
<img src="assets/readme/screenshots/light/home.png" width="230" alt="Home - Light Theme">
</p>

<p align="center">
<img src="assets/readme/screenshots/light/event_details.png" width="230" alt="Event Details - Light Theme">
<img src="assets/readme/screenshots/light/add_event.png" width="230" alt="Add Event - Light Theme">
<img src="assets/readme/screenshots/light/favorites.png" width="230" alt="Favorites - Light Theme">
</p>

### Dark Theme

<p align="center">
<img src="assets/readme/screenshots/dark/onboarding.png" width="230" alt="Onboarding - Dark Theme">
<img src="assets/readme/screenshots/dark/login.png" width="230" alt="Login - Dark Theme">
<img src="assets/readme/screenshots/dark/home.png" width="230" alt="Home - Dark Theme">
</p>

<p align="center">
<img src="assets/readme/screenshots/dark/event_details.png" width="230" alt="Event Details - Dark Theme">
<img src="assets/readme/screenshots/dark/add_event.png" width="230" alt="Add Event - Dark Theme">
<img src="assets/readme/screenshots/dark/favorites.png" width="230" alt="Favorites - Dark Theme">
</p>

---

## Tech Stack

| Technology              | Purpose                           |
|-------------------------|-----------------------------------|
| Flutter                 | Cross-platform mobile development |
| Dart                    | Application programming language  |
| Provider                | State management                  |
| Firebase Core           | Firebase initialization           |
| Firebase Authentication | User authentication               |
| Cloud Firestore         | Cloud database                    |
| Google Sign-In          | Google authentication             |
| Easy Localization       | Arabic and English localization   |
| SharedPreferences       | Local data persistence            |
| Flutter Native Splash   | Native splash screen              |
| Smooth Page Indicator   | Onboarding page indicators        |

---

## Firebase Integration

Evently uses Firebase services to provide its core backend functionality.

- **Firebase Authentication:** Handles user registration, sign in, and account authentication.
- **Cloud Firestore:** Stores and manages users' event data.
- **Google Sign-In:** Allows users to authenticate using their Google accounts.
- **Firebase Core:** Initializes Firebase services within the application.

---

## State Management

The application uses **Provider** for state management.

Providers are responsible for managing application state and separating business logic from the user
interface.

---

## Localization

Evently supports two languages:

- **English**
- **Arabic**

The application uses Easy Localization to manage translations and provide a localized user
experience.

---

## Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Firebase project
- Android emulator or physical Android device

### Installation

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd Evently
```

3. Install dependencies:

```bash
flutter pub get
```

4. Configure Firebase for your project and provide the required Firebase configuration files.

5. Run the application:

```bash
flutter run
```

---

## Project Structure

```text
lib/
├── models/
│
├── providers/
│
├── ui/
│   ├── home/
│   ├── login/
│   └── onboarding/
│
├── utils/
│
├── auth_service.dart
├── firebase_options.dart
├── firebase_utils.dart
│
└── main.dart
```

---

<p align="center">
Built with Flutter 💙
</p>
