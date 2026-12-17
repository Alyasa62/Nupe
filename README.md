# Nupe

An Android app that detects explicit content on the screen and blocks it. It works over other apps, and the detection runs on the phone.

## How it works

Nupe runs as an Accessibility Service. When the screen changes it does two checks:

- **Text:** screen text and OCR are matched against a keyword list, in English and Roman Urdu. A match shows a red warning bubble.
- **Image:** it takes a screenshot, at most once per second, and passes it to a TensorFlow Lite model. For explicit content it presses back and covers the screen with a 10 second timer. Suggestive content only sends a notification.

Text alone never blocks the screen, otherwise just typing a word could lock you out.

## Stack

Kotlin, Jetpack Compose, Hilt, TensorFlow Lite (GPU, then NNAPI, then CPU), ML Kit text recognition, Coroutines.

## How to run

1. Open the project in Android Studio and run it on a real phone. Image detection needs Android 11 or above.
2. The app asks for three things on first launch: accessibility, display over other apps, and no battery restrictions.

<img src="app/src/main/res/drawable/setup_step1_accessibility.jpg" width="300" alt="Nupe turned on in accessibility settings"> <img src="app/src/main/res/drawable/setup_step2_overlay.jpg" width="300" alt="Display over other apps permission">

## Not finished yet

- The Sanctuary screen that opens after a block is only a placeholder.
- Debug logs still print detected text to logcat. These have to go before any release.
- The keyword check is a simple contains, so it gives some false warnings.
