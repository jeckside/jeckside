# Eugene Volokitin

Computational mathematics, cryptographic circuit optimization, and systems engineering: coding theory, combinatorial search, Windows diagnostics, and verifiable software. My work focuses on artifacts that can be checked independently through exact verifiers, unit tests, explicit data contracts, and readable reports.

Saint Petersburg · SUAI · [volokitineugene@gmail.com](mailto:volokitineugene@gmail.com)

## Research & Verified Records

| Repository | Result | Artifacts & Verification |
| :--- | :--- | :--- |
| **[crypto-circuit-records](https://github.com/jeckside/crypto-circuit-records)** | 91 triple-verified Boolean and XOR circuits for NIST MDS linear layers (`-3,328` XOR gates, 8 new `D_min`) and ISO/IEC S-boxes (CLEFIA, ARIA, SM4, Camellia, AES; 163-circuit Pareto archive) | Preprint (`LaTeX`) · Verilog, C, Python |
| **[qubit-stabilizer-code-records](https://github.com/jeckside/qubit-stabilizer-code-records)** | Six mutually independent primitive qubit stabilizer codes (incl. `[[69,47,6]]_2` and `[[164,144,5]]_2`) improving **91 entries** of `codetables.de/QECC` | [Zenodo DOI](https://doi.org/10.5281/zenodo.25095439) · Python, Magma |
| **[nonbinary-linear-code-records](https://github.com/jeckside/nonbinary-linear-code-records)** | Five primitive non-binary linear codes over GF(3) and GF(4) via joint nested quasi-twisted orbit optimization, improving **19 entries** of `codetables.de` (`+2` at `[221,13,127]_3`) | [Zenodo DOI](https://doi.org/10.5281/zenodo.25084522) · Magma, Python |
| **[ramsey-c4-kn-records](https://github.com/jeckside/ramsey-c4-kn-records)** | Certified `C4`-free witness graphs and zero-dependency exact verifiers for cycle-complete Ramsey numbers `R(C4, Km)`, including a new 7-regular tetracirculant for `R(C4, K14) >= 53` | [Independent Check](https://erdosproblemaday.com/submission/ceahpk) · Python, Rust |

**Upstream contribution:** Merged covering array constructions `CA(261; 4, 19, 3)` and `CA(94; 5, 17, 2)` into the Covering Array Table ([`chrispbsmolen/ca-tools#240`](https://github.com/chrispbsmolen/ca-tools/pull/240)).

## Selected Engineering

| Project | Focus | Stack |
| :--- | :--- | :--- |
| **[wakelens](https://github.com/jeckside/wakelens)** | Desktop diagnostic app explaining why a Windows PC woke from sleep (`powercfg`, wake timers, Power-Troubleshooter), with 6-language UI (incl. RTL) and Markdown evidence reports | `TypeScript` · `Electron` · `Windows` |
| **[trading-bot-showcase](https://github.com/jeckside/trading-bot-showcase)** | Public architecture overview of a private trading system: signal pipeline, look-ahead guards, replay-vs-live parity checks, and tested mock runtime | `Python` · `SQLite` · `pytest` |
| **[market-replay-lab](https://github.com/jeckside/market-replay-lab)** | Causal candle-by-candle signal replay lab with zero future leakage, `R`-unit trade accounting, and inspectable metrics | `Python` · `Backtesting` · `pytest` |
| **[muscle-load-lab](https://github.com/jeckside/muscle-load-lab)** | Local-first Android app for workout load estimation, regional muscle balance, and progression hints with tested domain logic | `Kotlin` · `Jetpack Compose` · `Room` |

### Other Projects & Utilities

- **[galaxy10-lab3](https://github.com/jeckside/galaxy10-lab3)**: Reproducible PyTorch computer vision pipeline on Galaxy10 DECaLS (SHA-256 deduplication, custom SE-CNN, ConvNeXt-Tiny transfer learning, denoising sparse autoencoder, D4 TTA).
- **[family-budget-telegram-bot](https://github.com/jeckside/family-budget-telegram-bot)**: Local-first Telegram bot for two-person budget tracking with custom billing cycles, category limits, and weekly analytics (`Python`, `aiogram 3`, `SQLite`).
- **[windows-startup-audit](https://github.com/jeckside/windows-startup-audit)**: Read-only PowerShell script for auditing Windows startup entries, Run keys, and scheduled tasks.
- **[docx-template-filler](https://github.com/jeckside/docx-template-filler)**: CLI tool for filling `.docx` templates from explicit JSON mappings without modifying the source template.

## Engineering Approach

- **Verification over assumptions:** exact independent verifiers, unit tests, SHA-256 artifact checksums, structured DB inspection, and reproducible reports.
- **Correctness by design:** causal evaluation with zero look-ahead leakage, read-only diagnostics by default, explicit data contracts.
- **Clean public/private boundaries:** exchange configs, runtime logs, account data, and raw research stay private; public repositories expose certificates, architecture, tests, and safe runnable demos.

## Technical Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | `Python` · `TypeScript` · `Kotlin` · `C` · `Rust` · `Verilog` · `PowerShell` · `Bash` |
| **Research & Verification** | `Magma` · `NumPy` · `SciPy` · `PyTorch` · `scikit-learn` · `Pandas` · `LaTeX` |
| **Apps & Interfaces** | `Electron` · `Jetpack Compose` · `Android` · `aiogram` |
| **Storage & Tooling** | `PostgreSQL` · `MongoDB` · `SQLite` · `Room` · `pytest` · `Git` |
