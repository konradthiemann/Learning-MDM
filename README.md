# Learning-MDM

Eigenständiges Lern- und Übungsprojekt zur Vorbereitung auf die Stelle
**„Softwareentwicklung Mobile Device Management (iOS oder Android)"** bei IServ.

Ziel: in möglichst kurzer Zeit **PHP/Symfony**, **MDM-Protokolle** und das nötige
Backend-Umfeld (REST, Webhooks, async, Docker, Linux) auf ein bewerbungsfähiges
Niveau bringen – mit KI-Unterstützung als Lern-Coach.

## Wie dieses Repo funktioniert

Dieses Repo ist **unabhängig** vom globalen Claude-Setup. Alle Anweisungen für
den Lern-Coach liegen hier im Projekt:

- `CLAUDE.md` – die Regeln, nach denen der Coach arbeitet (Sprache, Stil, Anki-Format …)
- `.claude/agents/symfony-mdm-coach.md` – der Coach-Agent
- `docs/PLAN.md` – der Fahrplan und die nächsten Schritte
- `docs/mdm-grundlagen.md` – MDM-Wissen kompakt
- `docs/lernfortschritt.md` – Fortschritt & erledigte Themen
- `anki/` – Karteikarten als CSV (Anki-Import)
- `notes/` – transkribierte handschriftliche Notizen

Du arbeitest mit Claude Code **im Wurzelverzeichnis dieses Repos**. Dann gelten
die Regeln aus `CLAUDE.md` und der Coach-Agent ist verfügbar.

## Status

Setup-Phase. Die Symfony-App selbst kommt in Schritt 1 der Roadmap dazu
(siehe `docs/PLAN.md`).
