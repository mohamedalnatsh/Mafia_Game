# مافيا الفرسان | Mafia: The Knights Edition

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

🌐 [العربية](README.ar.md)

An offline, pass-and-play Mafia game that runs entirely in the browser with no game master: the app deals the secret roles, runs the night actions, the discussion, the vote and the victory check on one shared device.

**[Open the live demo](https://mohamedalnatsh.github.io/Mafia_Game/)**

---

## Overview

One phone or tablet goes around the circle. Each player opens their own role card with a 3D flip, acts during the night, then hands the device on. The app keeps the game state, the timers and the score, so a group can play without a moderator reading a script. The interface is a medieval dark-crimson and gold theme, in Arabic and English, and the whole game is installable as an offline PWA.

## Features

- **20 roles**, godfather, mafia, spy, framer, slasher, sniper, witch, bodyguard, doctor, colonel, investigator, hunter, mayor, cupid, idiot, jester, executioner, kamikaze, copycat and citizen, each with its own card artwork.
- **Circular seating order** (`ترتيب الجلسة`) so the device passes clockwise and nobody loses track of whose turn it is.
- **3D card reveal** with a sealed-document look (`وثيقة سرية`) for every role.
- **Full night and day loop**, night action screens, morning results, discussion timer, voting, execution and settlement.
- **Random events** and an audio engine for the night and vote transitions.
- **Session recovery**, the running game is saved in `localStorage`, so a refresh or a locked screen does not end the game.
- **Persistent leaderboard**, wins, losses, points and per-role results are kept across sessions.
- **Arabic and English** interface with a language toggle, plus an install button and a service worker for offline play.

## Tech Stack

| Area | Stack |
| :--- | :--- |
| Markup | HTML5 |
| Styling | CSS3 (grid, flexbox, 3D transforms, custom properties) |
| Logic | Vanilla JavaScript ES6+, split into modules under `js/` |
| State | Web Storage API (`localStorage`) |
| Offline | Service worker + web app manifest (installable PWA) |
| Hosting | GitHub Pages |

## Screenshots

![Start menu](imges/Start_menu.png)

Role cards live in `imges/` (`card_*.webp`).

## Getting Started

No build step and no dependencies. Clone the repository:

```bash
git clone https://github.com/mohamedalnatsh/Mafia_Game.git
cd Mafia_Game
```

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Usage

1. Choose the number of players and the role set.
2. Pass the device around and let each player flip their card and read their role.
3. Follow the night prompts, then the morning, the discussion timer and the vote.
4. The app checks the victory conditions and records the result in the leaderboard.

## Notes

The game is built for a single shared device, so it needs no accounts, no network and no backend. Add it to the home screen for offline play.

## Project Structure

```text
Mafia_Game/
├── index.html              # screens for setup, night, day, voting, results
├── css/                    # base, components, modals, role cards
├── js/
│   ├── config_state.js     # tunable game settings
│   ├── roles_data.js       # role definitions and balance
│   ├── localization_data.js
│   ├── player_setup.js     # player count and seating order
│   ├── role_distribution.js
│   ├── night_phase_entry.js, night_actions.js, night_core_logic.js
│   ├── morning_phase.js
│   ├── day_discussion_ui.js, voting_phase.js
│   ├── game_phases.js, game_settlement.js, victory_actions.js
│   ├── random_events.js, scoring_badges.js, stats_ui.js
│   ├── session_state.js, session_restore.js
│   ├── audio_engine.js, timers_audio.js
│   └── pwa_handler.js, ui_modals.js, ui_templates.js, main_entry.js
├── imges/                  # role cards, start menu, app icons
├── manifest.json
├── sw.js                   # offline cache
└── generate-icons.html     # helper to regenerate the app icons
```

## Author

**Mohamed Abdalnabi (AL-Natsha)**, front-end and software developer.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- Portfolio: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- Email: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## License

No license file is included in this repository. Ask the author before reusing the code.
