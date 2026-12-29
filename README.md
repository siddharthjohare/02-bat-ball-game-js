# 🏏 Bat Ball Stump Game

An interactive browser-based cricket game built with **HTML5**, **CSS3**, and **JavaScript (ES6+)**. Players choose between Bat, Ball, or Stump to compete against the computer, with real-time results and persistent score tracking via `localStorage`.

---

## 🚀 Live Demo
👉 **[Play Bat Ball Stump Game](https://02-bat-ball-game-js.vercel.app/)**

---

## ✨ Features
- **Interactive Gameplay:** Choose **Bat**, **Ball**, or **Stump** against a randomized computer move.
- **Instant Result Calculation:** Clearly displays your move, the computer's move, and whether you Won, Lost, or Tied.
- **Persistent Score Tracking:** Saves Wins, Losses, and Ties using browser `localStorage` so scores stay intact after page refresh.
- **Reset Score Option:** Quickly reset the scoreboard anytime to start fresh.
- **Responsive UI:** Styled with CSS3 gradients, hover animations, and clean button layouts.

---

## 🔄 How it Works
1. **User Move:** Clicking Bat, Ball, or Stump triggers the `playGame()` function.
2. **Computer Move & Logic:** `Math.floor(Math.random() * 3)` picks the computer's move, and conditional logic determines the Win, Loss, or Tie outcome.
3. **Save & Render:** The updated score object is saved to `localStorage` using `JSON.stringify()`, and `showResult()` updates the DOM (`#move`, `#result`, `#score`) immediately.

---

## 📦 Tech Stack
- **Markup:** HTML5
- **Styling:** CSS3 (Gradients, Transitions, Hover Effects)
- **Logic:** Vanilla JavaScript (ES6+, DOM Manipulation, `Math.random()`)
- **Storage:** Browser `localStorage` (`JSON.parse` / `JSON.stringify`)

---

## 📂 Project Structure
```text
├── images/      # Game icons for Bat, Ball, and Stump
├── index.html   # Main markup and game UI layout
├── style.css    # Styling, gradients, and button animations
└── script.js    # Game logic, score tracking, and LocalStorage sync
```

---

## 🖥️ Run Locally
```bash
git clone [https://github.com/siddharthjohare/02-bat-ball-game-js.git](https://github.com/siddharthjohare/02-bat-ball-game-js.git)
cd 02-bat-ball-game-js
```
Open `index.html` in your browser (or use the **Live Server** extension in VS Code).

---

## 🔧 Future Improvements
- Add sound effects for clicks, wins, and losses
- Add a best-of-5 or match-over mode
- Replace inline `onclick` handlers with `addEventListener` in `script.js`
