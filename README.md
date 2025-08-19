# AI Astrologer (Simple Demo)

A zero-dependency, browser-only astrology demo. Collects birth details and generates friendly, rule-based readings (Sun sign + numerology + daily outlook), plus a free-text Q&A.

> **Disclaimer**: This app is for entertainment/demonstration only—no medical, legal, or financial advice.

## ✨ Features
- Clean UI (Tailwind via CDN, no build step).
- Inputs: Name, Birth Date, Birth Time, Birth Place.
- Outputs: Sun sign, life path number (numerology), seeded daily outlook, key insights.
- Q&A: One free-text question with lightweight intent detection (career/love/health/money/study/general).
- Privacy: Everything runs locally in the browser. No external APIs.
- Extras: Export session JSON; copy summary to clipboard; auto-save to LocalStorage.

## 🚀 Quick Start
Just open `index.html` in any modern browser. That’s it.


## 🧩 How It Works (brief)
- **Sun Sign**: Determined by birth date ranges (Western zodiac).
- **Life Path Number**: Pythagorean reduction of YYYYMMDD (master numbers 11/22/33 respected).
- **Daily Outlook**: Seeded pseudo-random score and note so the same person gets consistent results for a given day.
- **Q&A**: Tiny rule-based engine picks a response bucket using keyword matching, then tailors text with sign/numerology context.


## ⚠️ Notes
- Time and place are collected but not used for precise astrology (would require ephemeris/timezones). This demo stays lightweight and offline.
- Feel free to extend to natal chart features if you later add libraries or a backend.



© 2025 Your Name
