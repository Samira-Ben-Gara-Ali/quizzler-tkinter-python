# Tkinter Quiz (Quizzler) – OpenTDB

Small True/False quiz app built with **Python + Tkinter**.  
Questions are fetched from the public **Open Trivia Database (OpenTDB)** API, then displayed in a minimal GUI with score and instant feedback.

---

##  Features
- Fetches fresh questions from OpenTDB (category/difficulty configurable)
- Clean **Tkinter** UI with **True / False** buttons
- **Score** tracking & color feedback (✅ correct / ❌ wrong)
- Auto-advance to the next question until the quiz ends

---

##  Tech Stack
- Python 3.8+
- Tkinter (built-in on Windows/macOS; on Debian/Ubuntu: `sudo apt-get install python3-tk`)
- `requests` (HTTP client)

Install dependency:
```bash
pip install requests
