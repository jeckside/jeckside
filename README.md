<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Eugene (jeckside) — Practical software, causal analytics, and evidence-driven tooling" src="./assets/banner-dark.svg" width="100%" />
</picture>

I build reliable tools across **Python, TypeScript, and Kotlin** — spanning Windows system diagnostics, causal trading replay systems, local-first mobile apps, and reproducible computer vision pipelines. Everything public here is structured around inspectable results: explicit data contracts, deterministic tests, and readable reports.

---

## Selected Projects

| Project | Focus | Stack |
| :--- | :--- | :--- |
| **[wakelens](https://github.com/jeckside/wakelens)** | Desktop diagnostic app explaining why a Windows PC woke from sleep (`powercfg`, wake timers, Power-Troubleshooter), with 6-language UI (incl. RTL) and Markdown evidence reports | `TypeScript` · `Electron` · `Windows` |
| **[trading-bot-showcase](https://github.com/jeckside/trading-bot-showcase)** | Public architecture overview of a private trading system: signal pipeline, look-ahead guards, replay-vs-live parity checks, and tested mock runtime | `Python` · `SQLite` · `pytest` |
| **[market-replay-lab](https://github.com/jeckside/market-replay-lab)** | Causal candle-by-candle signal replay lab with zero future leakage, `R`-unit trade accounting, and inspectable metrics | `Python` · `Backtesting` · `pytest` |
| **[muscle-load-lab](https://github.com/jeckside/muscle-load-lab)** | Local-first Android app for workout load estimation, regional muscle balance, and progression hints with unit-tested domain logic | `Kotlin` · `Jetpack Compose` · `Room` |
| **[family-budget-telegram-bot](https://github.com/jeckside/family-budget-telegram-bot)** | Local-first Telegram bot for two-person budget tracking with custom billing cycles, category limits, and weekly analytics | `Python` · `aiogram 3` · `SQLite` |
| **[galaxy10-lab3](https://github.com/jeckside/galaxy10-lab3)** | Reproducible CV pipeline on Galaxy10 DECaLS: SHA-256 deduplication, custom SE-CNN, ConvNeXt-Tiny transfer learning, denoising sparse autoencoder, and D4 TTA | `Python` · `PyTorch` · `CUDA` |

### Interface Previews

<table>
  <tr>
    <td align="center" valign="middle">
      <a href="https://github.com/jeckside/wakelens">
        <img src="https://raw.githubusercontent.com/jeckside/wakelens/main/docs/assets/wakelens-v030-dashboard-en.png" height="270" alt="WakeLens Dashboard" />
      </a>
      <br />
      <sub><a href="https://github.com/jeckside/wakelens"><b>WakeLens</b></a> — Windows wake diagnostics &amp; evidence cards</sub>
    </td>
    <td align="center" valign="middle">
      <a href="https://github.com/jeckside/muscle-load-lab">
        <img src="https://raw.githubusercontent.com/jeckside/muscle-load-lab/main/docs/screenshots/mll-dark-final.png" height="270" alt="Muscle Load Lab Dashboard" />
        &nbsp;
        <img src="https://raw.githubusercontent.com/jeckside/muscle-load-lab/main/docs/screenshots/mll-dark-week-fixed.png" height="270" alt="Muscle Load Lab Weekly Analytics" />
      </a>
      <br />
      <sub><a href="https://github.com/jeckside/muscle-load-lab"><b>Muscle Load Lab</b></a> — Android training load &amp; weekly analytics</sub>
    </td>
  </tr>
</table>

### Utilities & Diagnostics

- **[windows-startup-audit](https://github.com/jeckside/windows-startup-audit)** — read-only PowerShell diagnostics for auditing Windows startup entries, Run keys, and scheduled tasks.
- **[docx-template-filler](https://github.com/jeckside/docx-template-filler)** — CLI utility for populating `.docx` templates from explicit JSON mappings without modifying the source template.

---

## Engineering Approach

- **Evidence over guesswork** — debugging backed by logs, unit tests, structured DB inspection (SQLite, PostgreSQL, MongoDB), and reproducible reports.
- **Correctness by design** — causal evaluation with zero look-ahead leakage, read-only diagnostics by default, explicit data contracts.
- **Clean public / private boundaries** — exchange configs, runtime logs, account data, and raw research stay private; public repositories expose architecture, tests, and safe runnable demos.

---

## Tech Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=4B8BBE) ![TypeScript](https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6) ![Kotlin](https://img.shields.io/badge/Kotlin-161b22?style=flat-square&logo=kotlin&logoColor=A97BFF) ![PowerShell](https://img.shields.io/badge/PowerShell-161b22?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjNTM5MUZFIiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cG9seWxpbmUgcG9pbnRzPSI1IDE3IDExIDExIDUgNSIvPjxsaW5lIHgxPSIxMyIgeTE9IjE5IiB4Mj0iMjAiIHkyPSIxOSIvPjwvc3ZnPg%3D%3D) ![Bash](https://img.shields.io/badge/Bash-161b22?style=flat-square&logo=gnubash&logoColor=4EAA25) |
| **Apps & UI** | ![Electron](https://img.shields.io/badge/Electron-161b22?style=flat-square&logo=electron&logoColor=9FEAF9) ![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-161b22?style=flat-square&logo=jetpackcompose&logoColor=4285F4) ![Android](https://img.shields.io/badge/Android-161b22?style=flat-square&logo=android&logoColor=3DDC84) ![aiogram](https://img.shields.io/badge/aiogram-161b22?style=flat-square&logo=telegram&logoColor=26A5E4) |
| **Data & ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-161b22?style=flat-square&logo=pytorch&logoColor=EE4C2C) ![Pandas](https://img.shields.io/badge/Pandas-161b22?style=flat-square&logo=pandas&logoColor=E2E8F0) ![scikit-learn](https://img.shields.io/badge/scikit--learn-161b22?style=flat-square&logo=scikitlearn&logoColor=F7931E) |
| **Storage & Tooling** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=699ECA) ![MongoDB](https://img.shields.io/badge/MongoDB-161b22?style=flat-square&logo=mongodb&logoColor=47A248) ![SQLite](https://img.shields.io/badge/SQLite-161b22?style=flat-square&logo=sqlite&logoColor=4DA6FF) ![pytest](https://img.shields.io/badge/pytest-161b22?style=flat-square&logo=pytest&logoColor=0A9EDC) ![Git](https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=F05032) |
