# 🎂 Happy Birthday Compose App
A modern Android application built with **Jetpack Compose** that demonstrates UI layout fundamentals, resource management, and state-independent UI.



## 🚀 Technical Highlights
- **Jetpack Compose:** Utilizes a declarative UI approach using `Column`, `Row`, and `Box` layouts.
- **Resource Management:** Implemented `drawable-nodpi` for high-resolution background assets to prevent OS-level scaling artifacts and optimize memory.
- **UI Architecture:** Follows the "Preview Wrapper" pattern, separating production Composables from design-time previews.
- **Responsive Design:** Uses `sp` (Scale-independent Pixels) for typography to respect system-wide user accessibility settings.

## 🛠️ Data Flow Logic
This project follows a **Unidirectional Data Flow (UDF)**:
1. **MainActivity** acts as the entry point, providing "Real Data" to the UI.
2. **GreetingText** is a stateless Composable that receives data via parameters.
3. **GreetingPreview** injects "Dummy Data" for rapid iterative design in Android Studio.

## 📸 Screenshots
| Portrait Mode | Design Preview |
| :---: | :---: |
| ![Screen 1](path/to/your/screenshot.png) | ![Preview](path/to/your/preview_screenshot.png) |

## 🧪 How to Run
1. Clone this repository.
2. Open in **Android Studio Ladybug** (or newer).
3. Build and run on an emulator (API 34+ recommended).
