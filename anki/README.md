# Anki-Karten

Karteikarten zum Üben. Eine CSV pro Themengebiet, z. B. `symfony.csv`, `mdm.csv`.

## Format

Eine Karte pro Zeile, **Semikolon-getrennt**:

```
Front;Back;Tags
```

Beispiel:

```
Was triggert ein iOS-Gerät, sein MDM-Profil abzuholen?;Eine Push-Benachrichtigung über APNs;mdm,ios,apns
Wie heißt das Test-Framework in Symfony?;PHPUnit;symfony,testing
```

## Import in Anki

1. Anki öffnen → *Datei → Importieren* → die CSV wählen.
2. Feldtrenner: **Semikolon**.
3. Feld 1 → Vorderseite, Feld 2 → Rückseite, Feld 3 → Tags.
4. Zielstapel wählen (z. B. „Learning-MDM").

## Workflow

Der Coach schlägt nach jeder Lernsession Karten im obigen Format vor und hängt
sie auf Wunsch an die passende Datei an. Keine manuelle Nacharbeit nötig.
