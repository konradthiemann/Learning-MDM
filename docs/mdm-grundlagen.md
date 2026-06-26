# MDM-Grundlagen (im IServ-Kontext)

Kompaktes Nachschlagewissen. Wird beim Lernen erweitert.

## Worum geht es bei IServ?

IServ ist eine **Schulplattform**. Das MDM verwaltet in erster Linie die
**Geräte der Endnutzer** – schuleigene iPads, Android-Tablets und Laptops von
Schülern und Lehrkräften, nicht primär die Mitarbeitergeräte des Unternehmens.

Es ist ein **B2B2C-Szenario**: IServ verkauft an Schulträger (Städte/Landkreise)
und Schulen; diese verwalten darüber tausende Endgeräte zentral, sicher und
pädagogisch sinnvoll.

Kernanforderungen, die sich daraus ergeben (und in der Anzeige stehen):

- **Pädagogischer Fokus / „Unterrichtsmodus":** Lehrkraft sperrt per Klick alle
  Tablets im Raum, öffnet eine Lern-App, schränkt Internet während einer Arbeit ein.
- **Mandantenfähigkeit:** Ein Träger verwaltet viele Schulen; jede Schule sieht
  nur ihre eigenen Geräte.
- **Automatisierte Einschreibung:** Neue Geräte werden über Apple Business Manager
  (ABM) bzw. Android Zero-Touch automatisch mit dem MDM verknüpft.

## Technischer Ablauf (Beispiel „Kamera sperren", iOS)

1. Lehrkraft klickt im IServ-Frontend „Kamera sperren".
2. Symfony-Backend nimmt die Anfrage an, **prüft Rechte**, erzeugt einen
   **asynchronen Job** (Symfony Messenger / Queue).
3. Server kann ein iPad im Standby nicht direkt erreichen → er triggert **APNs**
   (Apple Push Notification service) als „Weckruf".
4. Das iPad meldet sich beim MDM-Server, lädt ein **Konfigprofil (Plist/XML)**
   und deaktiviert die Kamera.

## Wichtige Asymmetrie: Apple vs. Android

Das ist ein Punkt, der im Interview Tiefe zeigt — die beiden Plattformen
funktionieren grundlegend unterschiedlich:

| | **Apple MDM** | **Android (Management API)** |
|---|---|---|
| Wer steuert das Gerät | **Dein eigener MDM-Server** spricht das Apple-MDM-Protokoll | **Googles Cloud-API** (AMAPI); du sprichst dagegen |
| Konfiguration | Plist / XML-Profile | Policies als JSON |
| Push / Weckruf | **APNs** | **FCM** (Firebase Cloud Messaging) |
| Charakter | Protokoll-lastig, viel Low-Level | API-Integration, weniger Protokoll |
| Auto-Enrollment | Apple Business Manager (ABM), DEP | Zero-Touch / Managed Google Play |

Deshalb sagt die Anzeige „iOS **oder** Android" — das sind zwei verschiedene Welten.

## Drei Dinge, an die du im Schulkontext immer denkst

- **Skalierung:** Montag 8:00 Uhr melden sich tausende Geräte gleichzeitig an.
  Das System muss asynchron arbeiten (Queues/Webhooks), um nicht zu kippen.
- **Sicherheit:** Schüler versuchen aktiv, Sperren zu umgehen. Jede Anfrage strikt
  validieren, Rechte prüfen.
- **Datenschutz:** Strenge DSGVO. Keine privaten Daten tracken (z. B. keine
  Standorte außerhalb der Schulzeit). Datensparsamkeit als Default.

## Begriffe schnell

- **APNs** – Apples Push-Dienst; weckt iOS-Geräte, damit sie Befehle abholen.
- **FCM** – Googles Pendant für Android.
- **Plist** – Apples XML-basiertes Property-List-Format für Konfigprofile.
- **MDM-Protokoll** – Check-in + Command/Result-Zyklus zwischen Gerät und Server.
- **ABM / DEP** – Apple Business Manager / Device Enrollment Program (Auto-Enrollment).
- **Mandantenfähigkeit** – ein System, viele isolierte Tenants (hier: Schulen).
