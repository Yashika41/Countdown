# ⏳ Countdown Timer

A sleek, browser-based countdown timer built with HTML, CSS, and JavaScript. Set any target time and watch it count down to zero — with start, pause, and reset controls for full flexibility.

---

## ✨ Features

- ⏱️ User sets a custom countdown duration
- ▶️ Start — begins the countdown
- ⏸️ Pause — freezes the timer at the current value
- 🔄 Reset — returns the timer to the originally set time
- ⚠️ Alert/notification when the countdown reaches zero
- Clean, minimal UI with large, readable time display
- Fully responsive — works on all screen sizes

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML | Timer layout and input controls |
| CSS | Styling, display formatting, responsiveness |
| JavaScript | Countdown logic using `setInterval`, DOM updates |

---

## 📁 Project Structure

```
Countdown/
├── index.html     # Timer UI and input structure
├── style.css      # Styling and layout (60.6% of codebase)
├── script.js      # Timer logic and controls
└── (no README previously — you're reading it now!)
```

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Yashika41/Countdown.git
   ```
2. Open `index.html` in any modern browser
3. Enter your desired countdown time and hit Start!

---

## 💡 How It Works

The timer uses JavaScript's `setInterval()` to decrement the displayed time every second. When the counter hits zero, it clears the interval and triggers an alert to notify the user. Pause works by clearing the interval without resetting the value, and Resume restarts it from where it left off.

---

## 👩‍💻 Developer

**Yashika Sharma**
- GitHub: [@Yashika41](https://github.com/Yashika41)
- LinkedIn: [yashika-sharma-213775223](https://linkedin.com/in/yashika-sharma-213775223)
