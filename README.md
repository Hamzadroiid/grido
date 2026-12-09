<p align="center">
  <img src="images/icon.png" width="120" alt="Grido icon">
</p>

<h1 align="center">Grido: Daily Logic Puzzles</h1>

<p align="center">
  Three calm logic puzzles, fresh daily challenges and endless practice grids.<br>
  Native iOS app built with SwiftUI.
</p>

<p align="center">
  <img src="images/1-home.png" width="19%" alt="Today">
  <img src="images/2-stars.png" width="19%" alt="Stars">
  <img src="images/3-sunmoon.png" width="19%" alt="Suns & Moons">
  <img src="images/4-path.png" width="19%" alt="Path">
  <img src="images/5-practice.png" width="19%" alt="Practice">
</p>

## The games

| | Game | Rules |
|---|---|---|
| ★ | **Stars** | One star per row, column and color zone. Stars never touch, not even diagonally. |
| ☀ | **Suns & Moons** | As many suns as moons in every line, never three alike in a row, `=` and `×` constraints between cells. |
| ➜ | **Path** | Draw a single path through every cell, passing the numbers in order. |

## Features

- **Daily challenges**: one puzzle per game each day, the same for every player, harder towards the weekend
- **Practice mode**: unlimited puzzles in 3 difficulty levels
- **Streaks and statistics**: current and best streak, last 7 days, best times
- **Hints, undo, clear**, with a time penalty so results stay fair
- **Sharing** results and a daily reminder notification
- **English and French**

## Under the hood

- **SwiftUI** (iOS 17+), `@Observable` models, boards drawn with `Canvas`, haptic feedback
- **Puzzle generators that guarantee a unique solution**, written from scratch:
  - Stars: random layout, region growth, then repair of any alternative solution
  - Suns & Moons: row-bitmask solver with column pruning (10×10 in under a second)
  - Path: random Hamiltonian path (backbite) and a bitboard DFS solver with flood-fill pruning
- **Deterministic seeded RNG**, so every player gets the same daily grid offline
- **2 years of daily challenges pre-generated** at build time by a command-line tool, with on-device fallback
- **Monetization**: Google AdMob (banner, interstitial, rewarded hints) with GDPR consent (UMP) and App Tracking Transparency, plus a "Remove Ads" purchase with **StoreKit 2**
- **Swift Testing** suite: solver correctness, uniqueness, determinism, game logic, progress tracking
- No account, no server: progress stays on the device

## Status

Coming soon to the App Store.

The source code is private. This repository is a project overview.

## Author

Made by [Hamzadroiid](https://github.com/Hamzadroiid).
