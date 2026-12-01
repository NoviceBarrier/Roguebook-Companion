# Roguebook‑Companion

**Author:** NoviceBarrier

**Category:** Gaming – Tools & Enhancements

---

## Overview

Roguebook‑Companion is an open‑source helper for *Roguebook* that provides real‑time statistics, a deck‑building assistant, and several quality‑of‑life UI improvements. Designed to run alongside the game without modifying any game files, it helps players track progress, experiment with deck ideas, and enjoy a smoother gameplay experience.

---

## Features

- **Live Stats Tracker** – Monitor wins, losses, gold earned, and other key metrics during a play session.
- **Deck Builder** – Create, edit, and save decks with drag‑and‑drop support; export decks to a shareable format.
- **UI Enhancements** – Optional overlays that display useful information such as hand size, turn timer, and upcoming card draws.
- **Automation Aids** – Quick‑click shortcuts for common actions (e.g., end turn, draw card) to reduce repetitive clicking.
- **Cross‑Platform** – Works on Windows and macOS (requires .NET 6+ runtime).
- **Open Source** – Fully transparent codebase under the MIT License; contributions are welcome.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-brightgreen" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run `RoguebookCompanion.exe` (or the macOS equivalent).
4. When prompted, point the application to your Roguebook installation folder.

---

## Quick Start

```bash
# Example command line (optional)
RoguebookCompanion.exe --start
```

- The companion window will appear alongside the game.
- Use the **Stats** tab to view live metrics.
- Switch to the **Deck Builder** tab to design or load decks.
- Enable overlays from the **Settings** menu to see extra information on screen.

---

## Contributing

Contributions are encouraged! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Implement your changes, ensuring code style consistency.
4. Submit a pull request with a clear description of the changes.

For detailed guidelines, see the `CONTRIBUTING.md` file in the repository.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full details.

---

## Support

If you encounter any issues or have suggestions, please open an issue on GitHub. For general questions, you can also reach out via the Discussions tab.

Happy adventuring in the Roguebook universe!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```