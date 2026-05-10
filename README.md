# Signify

# 🖐️ Gesture to Intent Translator (GTIT)

### *Bridging the communication gap through real-time ML-powered gesture recognition.*

**Gesture to Intent Translator** is an accessibility-first mobile application developed to empower individuals with speech impairments. By utilizing on-device machine learning, the app translates hand gestures into spoken language and text in real-time, facilitating seamless daily interactions.

---

## 🚀 Core Features

### 📸 Real-Time ML Inference

* **Camera Overlay:** Full-screen selfie/rear camera preview with real-time hand tracking.
* **Confidence Thresholds:** Adjustable sensitivity (default 0.75) to ensure high-accuracy translations.
* **Visual Feedback:** Huge, high-contrast labels (e.g., "WATER" in 48pt bold) with color-coded alerts (Green for needs, Red for SOS).

### 🗣️ Inclusive Communication

* **Text-to-Speech (TTS):** Integrated `flutter_tts` to announce intents instantly.
* **History Logs:** Automatically syncs detected gestures to Firebase Firestore for later review or sharing with caregivers.
* **Emergency Mode:** A triple-tap shortcut that triggers an SOS sequence, including location sharing and direct dialing.

### ♿ Accessibility First (Material 3)

* **High Contrast:** Optimized for visual clarity with a dedicated Dark/Light mode toggle.
* **Haptic Feedback:** Physical vibrations upon successful gesture detection.
* **VoiceOver/TalkBack:** Comprehensive semantic labeling for screen readers.

---

## 🛠️ Technical Architecture

### **Stack**

* **Frontend:** FlutterFlow (Flutter Framework)
* **Backend:** Firebase (Authentication, Firestore, Storage)
* **ML Engine:** `google_mlkit_hand_detection` + Custom `TFLite` Models
* **State Management:** FlutterFlow Page/App State

### **Package Dependencies**

| Package | Purpose |
| --- | --- |
| `camera` | Live camera stream processing |
| `tflite_flutter` | On-device inference for custom gesture models |
| `google_mlkit_hand_detection` | Accurate hand landmark tracking |
| `flutter_tts` | Multilingual text-to-speech output |
| `font_awesome_flutter` | High-visibility iconography |

---

## 📱 App Flow

1. **Splash:** 2-second fade-in transition with branded hand-to-speech bubble iconography.
2. **Auth:** Minimalist login supporting Anonymous access for instant use or Email for history syncing.
3. **Onboarding:** A 3-slide carousel teaching the user how to position their hand for optimal detection.
4. **Home (The Hub):** Real-time detection screen with pulse animations and a confidence progress ring.
5. **History:** List-view of past intents with swipe-to-delete and CSV export functionality.
6. **Settings:** Granular control over TTS speed, voice (en-IN), and "Helper Mode" (camera flip).

---

## 🔧 Installation & Setup

1. **Clone the project:**
```bash
git clone https://github.com/your-username/gesture-translator.git

```


2. **Firebase Config:**
* Create a Firebase project.
* Enable **Anonymous** and **Email/Password** Auth.
* Deploy Firestore rules (included in `/rules`).


3. **Model Assets:**
* Place your `.tflite` model and `labels.txt` in the `assets/` directory.


4. **Run:**
```bash
flutter pub get
flutter run

```



---

## 🧪 Hackathon Demo Guide

* **Helper vs. Performer:** Use the toggle in Settings to switch between the front camera (Self-use) and back camera (Caregiver use).
* **Sensitivity:** If in a low-light environment, adjust the Confidence Slider to **0.60** for faster detection.
* **Offline Mode:** Turn off Wi-Fi to demonstrate the local TFLite inference and Firestore queuing system.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

**Developed with ❤️ for accessibility and inclusion.**

```

```
