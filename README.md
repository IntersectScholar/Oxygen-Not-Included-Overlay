# Oxygen-Not-Included-Overlay

**Author:** IntersectScholar

**Category:** Games – Trainers & Mods

---

## Overview

The *Oxygen Not Included Overlay* is an open‑source companion that adds a lightweight on‑screen display to **Oxygen Not Included**. It provides real‑time statistics and several quality‑of‑life adjustments, helping players keep track of colony metrics without pausing the game.

---

## Features

- **Live Stats** – View temperature, gas concentrations, power usage, and more directly on the screen.
- **Customizable Panels** – Enable or hide individual data panels to suit your play style.
- **Performance‑Friendly** – Designed to run with minimal impact on frame rate.
- **Hotkey Support** – Toggle overlays and switch panels with configurable shortcuts.
- **Steam Integration** – Detects the game automatically when launched via Steam.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive into a folder of your choice.

3. Run `OverlayLauncher.exe`. The program will locate your **Oxygen Not Included** installation and inject the overlay.

---

## Usage

| Action | Default Key |
|--------|--------------|
| Show/Hide Overlay | **F9** |
| Cycle Panels | **Ctrl + Tab** |
| Open Settings Menu | **Ctrl + O** |

You can edit `config.ini` (generated after first launch) to change hotkeys, select which statistics are displayed, and adjust visual style (font size, colors, opacity).

---

## Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes.

Please follow the existing code style and include tests for any new functionality.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.

---

*Enjoy a clearer view of your colony and focus on what matters most!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```