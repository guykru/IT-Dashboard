# IT Dashboard · Microsoft & Citrix

Einseitiges Lage-Dashboard für eine Microsoft- und Citrix-Umgebung. Es fasst täglich
zusammen, was an diesem Tag über Handeln oder Abwarten entscheidet: offene CVEs,
Soll-Stände, Lebenszyklus-Fristen und bekannte Feldprobleme.

![Vorschau](preview.png)

## Dateien

| Datei | Zweck |
|---|---|
| `it-dashboard.html` | Die Seite selbst. Einzige Quelle der Wahrheit, wird direkt bearbeitet. |
| `AUFTRAG-taeglich.md` | Der Auftrag, nach dem der tägliche Lauf arbeitet. |
| `preview.png` | Gerenderte Vorschau des oberen Seitenteils. |

## Aufbau der Datei

Die Datei beginnt bewusst mit `<title>` und hat **keinen** `<html>`/`<head>`/`<body>`-Rahmen —
sie wird als Claude-Artifact veröffentlicht, und das Artifact-Werkzeug ergänzt den
Seitenrahmen beim Veröffentlichen selbst. Wer die Datei lokal im Browser öffnen will,
legt den Rahmen temporär um eine Kopie, nicht um das Original.

Der einzige externe Verweis ist Google Fonts (IBM Plex Sans / Mono). CSS und JavaScript
stehen inline; es gibt keinen Build-Schritt und keine Abhängigkeiten.

## Die zwölf Kacheln

Ganz oben steht eine Kurzlage: Zahl der dringenden Punkte, neue Einträge seit gestern
und geschätzte Lesezeit. Einträge vom Stand-Tag oder Vortag tragen ein „neu".

1. **Lage heute** — fünf Zahlen: kritische Citrix-CVEs, Tage ohne CVAD-Wartung,
   offene Feldprobleme, Tage bis zur nächsten Lebenszyklus-Frist, Tage bis Patch Tuesday.
2. **Diese Woche tun** — die drei dringendsten Aufgaben, abgeleitet aus den Kacheln.
3. **Wochenrückblick** — montags die fünf wichtigsten Ereignisse der Vorwoche.
4. **Soll-Stände** — Zielversionen: Windows 11, Server 2025/2022, M365-Apps-Kanäle,
   Workspace App, CVAD, NetScaler-Firmware, FSLogix.
5. **Microsoft Patch- & Security-Radar** — MSRC-Feed, Nicht-Chromium-CVEs, Verdict.
6. **Citrix- & NetScaler-Radar** — NVD-Abfragen, CVEs nach Schweregrad, Firmware-Check je Linie.
7. **Service Health · Warnlage Schweiz** — Citrix Cloud, Azure, Microsoft 365/Entra als Ampel, dazu die BACS-Warnungen.
8. **Schwachstellen-Lage** — CISA-KEV-Treffer im eigenen Stack und die neuesten
   gemeldeten Schwachstellen allgemein.
9. **Releases & Lebenszyklus** — Microsoft und Citrix, Fristen, Entra, neue Citrix-Releases.
10. **Lebenszyklus-Zeitachse** — alle künftigen Termine, nächster zuerst (JS aus JSON).
11. **Bekannte Probleme im Feld** — Windows 11 Client und Windows Server.
12. **Intune** — Service-Release, Windows-relevante Änderungen, Plan for Change.

## Quellen

Alle Werte sind real abgerufen oder berechnet — nie Beispiel- oder Platzhalterdaten.
Lässt sich eine Quelle nicht abrufen, bleibt der alte Wert stehen und wird im Text
ausdrücklich als älterer Stand ausgewiesen.

- Microsoft Security Update Guide (RSS)
- NVD (Suchbegriffe `netscaler` und `citrix`, Fenster ca. 120 Tage)
- Windows Message Center
- Windows Release Health (11 25H2, Server 2025, Server 2022) und die Release-Information-Seiten für Build und KB
- Microsoft 365 Apps Update-Kanäle und Referenztabelle „Update history by date"
- Intune What's new, Entra ID What's new, FSLogix What's new
- docs.citrix.com (CVAD bzw. Citrix DaaS Local, Workspace App, WEM), Citrix-Downloads, Citrix Product Matrix, NetScaler Security Bulletins
- Statusseiten Citrix Cloud, Azure, Microsoft 365
- CISA-KEV (über den lesbaren KEV-Tracker von Sysprobs), NVD je CVE, CVE-Tagesübersichten, BleepingComputer, EPSS (FIRST)
- BACS (bacs.admin.ch, „Im Fokus")

## Konventionen

- Deutsch, Schweizer Konventionen, kein Eszett.
- Zeitstempel „Stand" oben in Europe/Zurich; die Countdowns im JavaScript rechnen
  „heute" ebenfalls fest nach Europe/Zurich, unabhängig von der Browser-Zeitzone.
- Übersicht vor Vollständigkeit: Die Seite soll rund zehn Bildschirmhöhen nicht
  überschreiten. Wächst sie darüber, wird stärker eingeklappt statt gekürzt.
- Listen mit mehr als acht Einträgen zeigen die sechs **wichtigsten** offen,
  der Rest steht in einem `<details class="more">`.
- Lange Einordnungstexte zeigen den ersten Satz offen, der Rest liegt unter
  „Einordnung anzeigen".

## Pflege

Die Seite wird von einem geplanten Task täglich aktualisiert (am 28.12.2026 noch pausiert): Quellen abrufen,
Datenwerte gezielt ersetzen, in ein bestehendes Artifact veröffentlichen und
als Commit auf `main` in dieses Repository schieben.
Struktur und CSS bleiben dabei unverändert — es werden ausschliesslich gezielte
Ersetzungen vorgenommen, jede auf genau einen Treffer geprüft, nie die ganze
Datei neu geschrieben.
