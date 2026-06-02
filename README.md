# 🍉 SLICE — Neon Blade Pop-Art Slicer

> **By [@code_with_aavi](https://www.instagram.com/code_with_aavi/)**

A Fruit-Ninja-style reflex arcade with a bold pop-art / Japanese comic-book aesthetic. Swipe through flying shapes, dodge bombs, and chain slices for score multipliers.

---

## 🎮 How to Play

1. Open `slice/slice.html` in any browser
2. Click and drag (or swipe on touch) to slash through flying shapes
3. Avoid the black bombs
4. Chain multiple slices in one stroke for combo bonuses

---

## 🎯 Scoring

- Each shape sliced = 1 point base
- **Combo multiplier** — every 3 kills in your combo adds +1× to score
- **Golden shape (⭐)** — worth 10 base points + combo multiplier
- Combos expire if you go ~3 seconds without a hit

---

## 💣 Shapes

| Shape | Effect |
|-------|--------|
| Coloured fruit shapes | +1 score each |
| ⭐ Golden shape | +10 score, rare |
| 💣 Black bomb | Lose a life — do not slice! |

---

## 🕹 Game Modes

| Mode | Rules |
|------|-------|
| **Classic** | 60-second timer, 3 lives |
| **Zen** | Endless, no bombs, no lives |
| **Arcade** | Endless, 3 lives, difficulty scales with score |

---

## ✨ Visual Details

- Pop-art theme: halftone dots, diagonal speed lines, thick black outlines
- Bold Bangers / Impact font with stroked-text comic callouts
- Each shape splits into two half-circles with pulp visible on cut
- Juice particle splatter on every slice
- Bomb explosion = 60-particle red/black burst + screen shake
- Combo counter appears as a giant tilted yellow + magenta callout

---

## 🔊 Audio

Synthesized SFX via Web Audio API — slice ping, combo chime, bomb thump, golden fanfare, start fanfare, game-over descent.

---

## 📊 End-of-Run Stats

Score · Sliced count · Missed · Best combo · Goldens collected · Time · Accuracy % · All-time best (localStorage)

---

## 📸 Follow

Instagram: **[@code_with_aavi](https://www.instagram.com/code_with_aavi/)**
