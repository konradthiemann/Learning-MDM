# Fahrplan — Learning-MDM

Vorbereitung auf die IServ-Stelle „Softwareentwicklung Mobile Device Management
(iOS oder Android)". Lernen durch Bauen **einer** wachsenden Symfony-Codebase,
begleitet vom `symfony-mdm-coach`.

---

## 1. Ziele

**Hauptziel:** in kurzer Zeit bewerbungsfähiges Wissen in PHP/Symfony + MDM aufbauen
und mit einem öffentlichen Repo belegen, dass ich schnell lerne.

Teilziele, abgeleitet aus der Stellenanzeige:

- PHP/Symfony: Controller, Routing, Doctrine ORM, DI, Services.
- REST-APIs, Webhooks, asynchrone Prozesse (Symfony Messenger).
- MDM: Apple MDM-Protokoll **oder** Android Management API (Entscheidung in Schritt 4).
- Mandantenfähigkeit, Skalierung, Sicherheit (Schulkontext, DSGVO).
- Linux, Docker, Deployment-Grundlagen (Pluspunkte der Anzeige).

**Nicht-Ziele (bewusst weggelassen):** kein Eigenbau einer Lern-App in Nuxt/Node,
keine Vektor-DB/RAG zu Beginn. Bestehende Tools (Claude Code) erledigen das.

---

## 2. Reihenfolge — wie es jetzt weitergeht

### Phase 0 — Setup (jetzt, fast fertig)

- [x] Repo-Struktur, `CLAUDE.md`, Coach-Agent, Doku angelegt.
- [ ] **Du:** Repo auf GitHub pushen (`git@github.com:konradthiemann/Learning-MDM.git`),
      siehe Befehle unten.
- [ ] **Du:** Globales Claude-Setup auf Shopify umstellen — dieses Repo bleibt
      durch seine eigene `CLAUDE.md` davon unberührt.
- [ ] Claude Code im Repo-Root öffnen und prüfen, dass der Coach-Agent erkannt wird.

### Phase 1 — Symfony-Fundament (Schritt 1–3)

Reine Backend-Basis, plattformunabhängig. Hier lernst du Symfony, bevor MDM dazukommt.

1. **Symfony-Skeleton + erste REST-API.** `GET /api/v1/devices` gibt eine Liste
   von Schul-Tablets als JSON zurück. Lernfokus: Controller, Routing, JSON-Response.
2. **Persistenz mit Doctrine.** Entity `Device`, Migration, Repository, CRUD.
   Lernfokus: ORM (Analogie zu deinem Erfahrungsschatz mit Datenmodellen im FE).
3. **Asynchron mit Symfony Messenger.** Befehl „Gerät sperren" als Message in eine
   Queue legen, Worker verarbeitet sie. Lernfokus: async Prozesse, Webhooks.

### Phase 2 — MDM-Kern (Schritt 4–6)

4. **Plattform-Entscheidung + erster MDM-Endpoint.** iOS oder Android (siehe §5).
   - iOS: `POST /api/v1/mdm/checkin`, Server antwortet mit Plist/XML-Konfigprofil
     (z. B. WLAN-/Kamera-Beschränkung). Lernfokus: MDM-Protokoll, Plist.
   - Android: Policy als JSON gegen die Android Management API modellieren.
     Lernfokus: EMM-Integration, FCM.
5. **Mandantenfähigkeit.** Jede Schule sieht nur ihre Geräte. Lernfokus:
   Tenant-Scoping, Rechteprüfung, sichere Queries.
6. **Realistisches Szenario: „Klassenarbeits-Modus".** Lehrkraft sperrt per
   Endpoint alle iPads eines Raums → async Push-Simulation → Geräte holen neues
   Profil. Bündelt alles Gelernte zu einer vorzeigbaren Demo.

### Querschnitt (laufend, ab Phase 1)

- **Docker** für die App + DB (Pluspunkt der Anzeige), sobald Schritt 1 läuft.
- **PHPUnit-Tests** ab Schritt 2 mitschreiben.
- **Anki-Karten** nach jeder Session pflegen.

---

## 3. Tools / Skills / Agents / Ordner / Repo — was wozu

| Baustein | Was | Wo |
|---|---|---|
| **KI-Tooling** | Claude Code, im Repo-Root gestartet | — |
| **Modell** | Sonnet 4.6 fürs tägliche Coden, Opus 4.8 für knifflige Architektur | — |
| **Projekt-Regeln** | `CLAUDE.md` (Sprache, Stil, Anki, Sicherheit) | Repo-Root |
| **Coach-Agent** | `symfony-mdm-coach` | `.claude/agents/` |
| **Fahrplan** | dieses Dokument | `docs/PLAN.md` |
| **MDM-Wissen** | Konzepte kompakt | `docs/mdm-grundlagen.md` |
| **Fortschritt** | Lern-Log | `docs/lernfortschritt.md` |
| **Karteikarten** | CSV `Front;Back;Tags` | `anki/` |
| **Notizen** | transkribierte Handschrift | `notes/` |
| **Symfony-App** | das wachsende Testprojekt | `app/` (ab Schritt 1) |
| **Git-Remote** | `git@github.com:konradthiemann/Learning-MDM.git` | GitHub |

---

## 4. Erste Befehle (Phase 0 abschließen)

```bash
cd "Learning-MDM"
git add -A
git commit -m "Setup: Lern-Repo, CLAUDE.md, Coach-Agent, Plan"
git branch -M main
git push -u origin main
```

Symfony-Skeleton (Schritt 1), wenn PHP/Composer lokal vorhanden sind:

```bash
composer create-project symfony/skeleton app
cd app && composer require webapp
```

(Der Coach führt dich Schritt für Schritt – nichts davon musst du allein wissen.)

---

## 5. Offene Entscheidung: iOS oder Android

Wird in **Schritt 4** relevant, Phase 1 ist unabhängig davon.

- **iOS (Apple MDM-Protokoll):** Du betreibst einen eigenen MDM-Server, der das
  Protokoll spricht (Plist/XML, Check-in, Command-Queue, APNs). Protokoll-lastig,
  technisch „tiefer" – stärkerer Lerneffekt und Gesprächsstoff im Interview.
- **Android (Management API):** Integration gegen Googles Cloud-API, Policies als
  JSON, Push über FCM. Schneller produktiv, weniger Low-Level.

Empfehlung: **iOS**, wenn du Tiefe zeigen willst; **Android**, wenn du in kurzer
Zeit ein lauffähiges Ergebnis brauchst. Details in `docs/mdm-grundlagen.md`.

---

## 6. Ideen für später (optional)

- Foto-zu-Notiz-Routine: Handschrift fotografieren → Claude transkribiert nach `notes/`.
- Pomodoro/Timer: simpel extern halten; am Sessionende den Coach um Zusammenfassung bitten.
- Wenn die Notizen viele werden: erst dann über Suche/RAG nachdenken.
- README mit Architektur-Diagramm und „Was ich gelernt habe" als Bewerbungs-Beleg.
