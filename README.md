
# 🎯 TheUnselector (Working Title) — ADHD Decision Wheel

**A lightweight, offline-first decision wheel designed to break ADHD choice paralysis.**

Staring at a long to-do list when every task feels equally urgent often leads to freezing instead of acting. **Spin12** removes the friction of prioritizing by capping your active pool at **12 tasks**, dividing a visual wheel into equal slices, and picking one task for you with a single tap.

## ✨ Core Features (Version 1)
* **Hard 12-Task Cap:** Prevents infinite backlog overwhelm before it starts.
* **Dynamic Circle Geometry:** Automatically divides the wheel into `N` equal wedges (`360° / N`) as you add or finish tasks.
* **Zero-Guilt Decision Loop:** Once the wheel lands on a task, choose to:
  * **Done:** Removes the slice and expands the remaining wedges.
  * **Reroll:** Reject the pick without guilt and spin again (often revealing what you *actually* wanted to do).
  * **5-Min Start:** Kick off a low-pressure 5-minute timer just to overcome starting friction.
* **100% Offline & Private (PWA):** Works without internet, saves locally on your device, and installs directly to Android, iOS, Linux, Windows, or macOS.

## 🛠️ Tech Stack
## 🛠️ Tech Stack
* **Frontend & UI (V1):** Python 3.10+ with **Flet** (Flutter-powered UI & Canvas—zero HTML/CSS/React required)
* **Offline & Install:** Auto-generated Progressive Web App (`flet build web`) & Flet `client_storage` (local device persistence)
* **Future Sync API (V2):** REST API (Python FastAPI/Flask) + SQLite for optional cross-device login


## 🚀 Quick Start
Clone the repository and open `index.html` in any modern browser—no build tools or dependencies required:
```bash
git clone https://github.com
cd spin12
```

## 📄 License
Open-source under the **MIT License** (or **GPL-3.0**).
