# Daily Habit Tracker App

A sleek, premium Flutter application designed to help users track their essential daily habits. This project was built to satisfy specific requirements for a "Daily Habit Tracker" (optimized for even roll numbers).

## ✨ Features

- **Habit Checklists**: Track three essential habits:
  - 💧 Drink Water
  - 🏃‍♂️ Exercise
  - 📚 Study
- **Dynamic UI**: interactive checkboxes with strike-through text effects upon completion.
- **Completion Validation**: A "Submit" button that validates your daily progress.
- **Success Feedback**: A celebratory "Great job!" card and snackbar notification when all habits are checked.
- **Modern Design**: Built with Google Fonts (Poppins & Inter), smooth gradients, and glassmorphism-inspired cards.

## 🚀 Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) installed correctly.
- [Android SDK](https://developer.android.com/studio) installed (required for APK builds).
- `google_fonts` package (added automatically via `pubspec.yaml`).

### Installation

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/your-username/habit-tracker-app.git
    cd habit-tracker_app
    ```

2.  **Install Dependencies**:
    ```bash
    flutter pub get
    ```

3.  **Run the App**:
    ```bash
    flutter run
    ```

## 📦 Building the APK

To generate a production-ready APK, run the following command in your terminal:

```bash
flutter build apk --split-per-abi
```

The APK(s) will be available at:
`build/app/outputs/flutter-apk/`

> [!IMPORTANT]
> Ensure your `ANDROID_HOME` environment variable is set. If you encounter errors, run `flutter doctor` to verify your Android SDK setup.

## 🛠️ Built With

- **Flutter** - UI Framework
- **Dart** - Programming Language
- **Google Fonts** - Typography

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.
