# 🚩 Minesweeper – High Contrast Pro Edition

A modern, browser-based **Minesweeper clone** with high-contrast visuals, smooth gameplay, customizable difficulty, and persistent records.

---

## 🌐 Live Demo (Optional)

> Add your deployed link here:

```
https://christopherleecross-a11y.github.io/minesweeper-pro/
```

---

## ✨ Features

* 🎯 Classic Minesweeper gameplay
* 🌓 Light / Dark theme toggle
* 🔍 Zoom mode for better visibility
* ⏱️ Real-time timer
* 🚩 Flagging system with mine counter
* 🧠 Smart first-click safety (no instant loss)
* 🔁 Recursive reveal (flood fill)
* ⚡ Chording (auto-reveal neighbors)
* 🏆 Local leaderboard (best times per difficulty)
* 📋 Copy result to clipboard

---

## 🎮 How to Play

1. Click any cell to start the game
2. Avoid mines 💣
3. Numbers indicate how many mines are adjacent
4. Right-click to **place/remove flags 🚩**
5. Reveal all non-mine cells to win

---

## 🎛️ Controls

| Action                | Result                                       |
| --------------------- | -------------------------------------------- |
| Left Click            | Reveal cell                                  |
| Right Click           | Place/remove flag                            |
| Click revealed number | Chord (auto-reveal neighbors if flags match) |
| Theme button          | Toggle light/dark mode                       |
| Zoom button           | Enlarge grid                                 |
| Restart               | Start a new game                             |

---

## 🎚️ Difficulty Levels

| Level  | Grid Size    | Mines |
| ------ | ------------ | ----- |
| Easy   | 9 × 9        | 10    |
| Medium | 16 × 16      | 40    |
| Expert | 30 × 16      | 99    |
| Custom | User-defined |       |

---

## 🏆 Leaderboard

* Tracks **best completion time** per difficulty
* Stored in browser `localStorage`
* Only records **non-custom games**
* Option to reset records

---

## 📤 Share Feature

After winning:

* Click **"Copy Results"**
* Copies a message like:

```
🚩 Minesweeper [Expert] - 85s (PlayerName)
```

---

## 📁 Project Structure

```
minesweeper-pro/
│── minesweeper.html
│── README.md
```

---

## 🚀 Deployment

### Option 1: GitHub Pages (Recommended)

1. Create a new GitHub repository:

   ```
   minesweeper-pro
   ```

2. Upload your file:

   * `minesweeper.html`

3. Rename:

   ```
   minesweeper.html → index.html
   ```

4. Go to:

   ```
   Settings → Pages
   ```

5. Configure:

   * Source: `Deploy from a branch`
   * Branch: `main`
   * Folder: `/ (root)`

6. Save and access your site:

   ```
   https://your-username.github.io/minesweeper-pro/
   ```

---

### Option 2: Local Run

Open directly in your browser:

```
minesweeper.html
```

---

### Option 3: Drag & Drop Hosting

Quick deploy options:

* Netlify
* Vercel
* GitHub Pages

---

## 🛠️ Tech Stack

* HTML5
* CSS3 (variables, theming)
* Vanilla JavaScript

---

## 💾 Data Storage

* Uses `localStorage` for:

  * Best times (Easy / Medium / Expert)

---

## ⚠️ Known Limitations

* No mobile-specific UI optimization
* No multiplayer mode
* No sound effects

---

## 🔮 Future Improvements

* 📱 Mobile responsiveness
* 🌍 Online leaderboard
* 🎨 Additional themes
* 🔊 Sound effects
* 🧩 Advanced stats tracking

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork the repo and submit a pull request.

---

## 📜 License

Free to use, modify, and distribute.

---

## ⭐ Support

If you enjoyed this project, consider giving it a ⭐ on GitHub!

---

Good luck clearing the grid! 💣
