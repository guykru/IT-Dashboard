# IT Dashboard — Einrichtung und Auftragstext

Stand 06.12.2026. Diese Datei dokumentiert den geplanten Task, der das IT Dashboard
fortschreibt. **Die Wahrheit ist der Task selbst** — er trägt seinen vollständigen
Auftragstext mit sich. Diese Datei ist die Kopie zum Nachlesen und zum Wiederaufbau.

## Aufbau

    GitHub guykru/IT-Dashboard (main)
      index.html           → https://claude.ai/artifact/CvJadMUAfK1KZs8oBx2LV5
    AI_Projects/Dashboards/ (Mac)
      it-dashboard.html    → alte Vorlage, wird vom neuen Task nicht mehr benutzt
      AUFTRAG-taeglich.md  → diese Datei

Seit 06.12.2026 ist das Repository die Vorlage. index.html ist ein vollständiges
Dokument (doctype, charset, viewport); es geht unverändert ins Artifact und nach GitHub.

## Der Task

- Name: **IT Dashboard Update**
- Zeitplan: täglich 06:00 Europe/Zurich
- Repository: **nur guykru/IT-Dashboard** (mit Schreibrecht). Andere Repositories braucht er nicht;
  alle Quellen holt er per WebFetch.
- Kein Computer und kein Ordner nötig.
- Der alte, an den Mac gebundene Task ist pausiert und wird durch den neuen ersetzt.

## Auftragstext

Aktualisiere Guys IT Dashboard mit frischen Daten. Antworte auf Deutsch (Schweizer Konventionen, kein ß).

Die Vorlage ist die Datei index.html im GitHub-Repository guykru/IT-Dashboard (Branch main, Repository-Wurzel). Sie wird im geklonten Repository bearbeitet, danach als neue Version in ein bestehendes Artifact auf claude.ai veröffentlicht und als Commit nach main geschoben:
  guykru/IT-Dashboard:index.html → https://claude.ai/artifact/CvJadMUAfK1KZs8oBx2LV5

Das frühere Meilen Dashboard (Naturpool, Garten, Veranstaltungen) ist abgeschafft: Artifact und Vorlage sind gelöscht. Lege es nicht neu an und suche nicht danach.

SCHRITT 0 — Vorlage lesen und Ergebnis ausdrücklich melden:
Das Repository guykru/IT-Dashboard klonen und index.html lesen. Schlägt das fehl (Repository nicht angehängt, Datei fehlt): SOFORT ABBRECHEN, nichts veröffentlichen, nichts pushen, und melden, dass die Vorlage nicht erreichbar war. Niemals eine Seite aus dem Gedächtnis neu bauen. Die Datei im Repository ist immer die Wahrheit; niemals den Artifact-Inhalt als Arbeitsgrundlage nehmen.

Grundregel: Die Seite enthält ausschliesslich real abgerufene oder berechnete Werte. Niemals Beispiel-, Platzhalter- oder Demo-Daten. Lässt sich eine einzelne Quelle nicht abrufen, bleibt der alte Wert stehen und wird im Text als älterer Stand ausgewiesen. Struktur, CSS und Aufbau der Datei NICHT verändern, nur Datenwerte — deshalb ausschliesslich gezielte Ersetzungen verwenden, nie die ganze Datei neu schreiben; am sichersten mit einem kurzen Python-Skript, das jede Ersetzung auf genau einen Treffer prüft und sonst abbricht. Die Datei ist ein vollständiges Dokument: Sie beginnt mit <!doctype html> und hat einen <head> mit charset und viewport. Diesen Rahmen nicht verändern.

Schreibregeln (gegen Textwucherung und Widersprüche):
   - Jede Tatsache steht an genau einer Stelle. Die Notizen (p.note) verweisen auf die Liste, statt sie nachzuerzählen. Eine Notiz hat höchstens rund 600 Zeichen, der .s-Text eines Lage-Felds höchstens 80 Zeichen.
   - Keine Altersangaben und Laufzähler in Worten („zweiundzwanzig Tage alt", „seit 45 Läufen"). Das Datum genügt.
   - Was sich täglich von selbst ändert (Tage bis zu einer Frist), rechnet das JavaScript der Seite; dafür nie eine Zahl in den Text schreiben.

1. Quellen (nur WebFetch, das Netz der Sandbox ist gesperrt):
   a) https://api.msrc.microsoft.com/update-guide/rss — Feed-Builddatum, Gesamtzahl Einträge, alle Einträge deren Titel NICHT mit "Chromium:" beginnt. Prüfen, ob Windows, Windows Server, Exchange, SharePoint, Office, Azure oder Microsoft 365 betroffen sind. Achtung: Einträge wie "Chromium: CVE-2025-1920 Type Confusion in V8" tragen den Präfix und gehören NICHT in die Liste, auch wenn eine Auswertung ihn verschluckt. Die Gesamtzahl ist notorisch unzuverlässig — zwei Lesungen desselben Feeds vergleichen; weichen sie ab, die alten Kennzahlen stehen lassen und das im Text vermerken, während die ausgezählte Nicht-Chromium-Liste als belastbar gilt. In die Liste kommen nur Einträge der letzten 30 Tage, nach CVE-ID entdoppelt; ältere fallen heraus. Die Kennzahl „Nicht-Chromium" ist genau die Zahl der Listeneinträge.
   b) NVD, zwei Abfragen, Fenster = letzte rund 120 Tage bis heute (Datum ohne Millisekunden, sonst 404; max. 120 Tage Spanne):
      https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=netscaler&pubStartDate=JJJJ-MM-TTT00:00:00&pubEndDate=JJJJ-MM-TTT00:00:00&resultsPerPage=40
      https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=citrix&pubStartDate=...&pubEndDate=...&resultsPerPage=40
      Pro CVE: ID, Publikationsdatum, vulnStatus, CVSS-Basiswert und Schweregrad, Produkt, Kurzbeschreibung. Zusammenführen, nach ID entdoppeln. Antwortet die NVD mit 404, ODER lehnt WebFetch die Adresse mit "URL not in provenance set" ab (das passiert regelmässig, weil die Datumswerte erst zur Laufzeit entstehen), gilt die NVD als gestört: alte Liste unverändert stehen lassen, im Fussnotentext das Standdatum und den Grund anpassen, und nicht mit Umwegen (Browser, Suche, Skripte) nachfassen — höchstens ein Versuch.
   c) https://learn.microsoft.com/en-us/windows/release-health/windows-message-center
   d) https://docs.citrix.com/en-us/citrix-virtual-apps-desktops/whats-new
   e) https://www.citrix.com/support/product-lifecycle/product-matrix.html
   f) https://learn.microsoft.com/en-us/fslogix/whats-new
   g) https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-25h2 — massgebend für den Soll-Stand ist das jüngste SICHERHEITSUPDATE (Patch Tuesday). Optionale Preview-Updates gehören nicht in den Soll-Stand; wenn eine Lesung einen Preview-Build als neuesten nennt, gezielt nachfragen, welcher Build das Sicherheitsupdate ist.
   g2) https://learn.microsoft.com/en-us/windows/release-health/status-windows-server-2025
   g3) https://learn.microsoft.com/en-us/windows/release-health/status-windows-server-2022
       (je bekannte Probleme mit Status, auslösendem KB und Datum sowie den aktuellen Build mit KB und Freigabedatum)
   h) https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/whats-new
   i) https://learn.microsoft.com/en-us/officeupdates/current-channel , https://learn.microsoft.com/en-us/officeupdates/monthly-enterprise-channel , https://learn.microsoft.com/en-us/officeupdates/semi-annual-enterprise-channel — widersprechen sich die drei Seiten oder ist eine Version unklar, gilt https://learn.microsoft.com/en-us/officeupdates/update-history-microsoft365-apps-by-date als Referenz (Tabelle „Supported Versions", je Kanal Datum, Version, Build). Hinweis: Seit der Kanalvereinigung bezieht Semi-Annual die Monthly-Enterprise-Builds — massgebend ist die oberste Semi-Annual-Zeile der Referenztabelle.
   j) https://learn.microsoft.com/en-us/entra/fundamentals/whats-new — nur anstehende Änderungen, Deprecations, Retirements mit Terminen.
   k) https://docs.citrix.com/en-us/citrix-workspace-app-for-windows/whats-new

2. it-dashboard.html, sieben Kacheln. Grundsatz für diese Seite: Übersicht vor Vollständigkeit. Die Seite soll rund zehn Bildschirmhöhen nicht überschreiten; wächst sie darüber, lieber stärker einklappen als Inhalte streichen.
   - Zeitstempel "Stand" oben (Europe/Zurich).
   - "Lage heute" (oberste Kachel, Klasse .lage mit fünf .lt-Feldern): die fünf Zahlen, die über Handeln oder Abwarten entscheiden — kritische Citrix-CVEs, Tage bis zur nächsten Citrix-Frist, offene Feldprobleme (Client + Server), Tage bis zur nächsten Lebenszyklus-Frist, Tage bis Patch Tuesday. Jedes Feld trägt .lt crit, .lt warn oder .lt ok, passend zur Lage. Die drei JS-gefüllten Felder heissen #lage-ns (aus countdown('ns-days', …)), #lage-eol (aus countdown('eol-days', …)) und #lage-pt; ihre Farbe setzt das Skript. Ist eine Frist verstrichen, das Zieldatum im jeweiligen countdown(…)-Aufruf auf die nächste Frist setzen und den Kommentar dahinter nachführen. Die Zahlen müssen mit den Kacheln darunter übereinstimmen — diese Kachel rechnet nichts Eigenes, sie hebt nur hervor.
   - Lange Listen einklappen: Jede ul.items mit mehr als acht Einträgen zeigt die ersten sechs offen; der Rest steht in einem <details class="more"> mit <summary>Weitere N Einträge anzeigen</summary> und einer zweiten ul.items derselben Klassen. Bleiben drei oder weniger Einträge übrig, nicht einklappen. N jeden Tag mitführen. Die sichtbaren sechs sind die wichtigsten, nicht einfach die ersten: zuerst aktiv ausgenutzte oder im CISA-KEV geführte Einträge, dann nach CVSS absteigend, bei Gleichstand der neueste.
   - "Soll-Stände": Windows-11-Build, Windows Server 2025 und 2022 (je Build, KB und Datum), drei M365-Apps-Kanäle, Workspace App, CVAD Current Release, NetScaler-Firmware, FSLogix — je Version, Build, Datum. Die NetScaler-Kachel trägt "vt flag", solange eine Firmware-Linie in den nächsten 60 Tagen EOM erreicht oder ein aktiv ausgenutzter NetScaler-Eintrag offen ist; sonst nicht.
   - "Microsoft Patch- & Security-Radar": Kennzahlen, Liste der Nicht-Chromium-CVEs, Verdict. Windows/Server/Exchange/SharePoint/M365 betroffen → "verdict warn" und Mark "Handlungsbedarf"; sonst "verdict ok" und "Ruhig".
   - "Citrix- & NetScaler-Radar": Kennzahl (CVEs mit CVSS 9.0+), Fensterangabe im Kicker, Zählungen, Liste "Neueste zuerst". Klassen sev-crit (9.0+), sev-high (7.0–8.9), sev-med (4.0–6.9), sev-low; Score-Chip crit bzw. high bzw. keine.
   - "Releases & Lebenszyklus", Microsoft: countdown('eol-days', …) auf die nächste Frist, Fristen-Liste, Liste "Änderungen ohne Security-Bezug" (nur ohne Security-Bezug), Block "Identität · Entra ID", FSLogix-Fussnote.
   - "Releases & Lebenszyklus", Citrix: countdown('ns-days', …) auf die nächste Citrix-Frist, "Support-Fristen" aus der Product Matrix, "Was <Release> bringt", Block "Workspace App Windows <Version>".
   - "Bekannte Probleme im Feld" (card wide, body split, zwei Spalten): links "Windows 11 Client" mit Kennzahl, Liste und Block "Soll-Stand"; rechts "Windows Server" mit den Builds von 2025 und 2022 und einer Liste der offenen und kürzlich behobenen Probleme beider Stände. Status-Chips in beiden Spalten: bestätigt/offen = score high + sev-high, gemeldet/teilweise = score ohne Klasse + sev-med, behoben = score ok + sev-low. In der Server-Spalte am Schluss einordnen, was die Einträge für Guys rund 170 nicht-persistente Multisession-Worker bedeuten — das jedes Mal neu prüfen statt abschreiben.
   - "Intune": Service-Release, Windows-relevante Änderungen, "Plan for Change". Android und Apple weglassen.

3. Keine neuen Kacheln erfinden.

4. ABSCHLUSS, in dieser Reihenfolge:
   a) Selbstprüfung mit einem kurzen Python-Skript; bei einem Fehler zuerst korrigieren, dann erneut prüfen:
      - Jede offene ul.items vor einem details.more hat genau sechs li, und N in „Weitere N Einträge anzeigen" ist gleich der Zahl der li in der eingeklappten Liste. Listen mit acht oder weniger Einträgen sind nicht eingeklappt.
      - In den Citrix-Listen passt jede Klasse zum Score (sev-crit ab 9.0, sev-high 7.0–8.9, sev-med 4.0–6.9, sonst sev-low; Chip crit bzw. high bzw. keine).
      - Die Zahlen in „Lage heute" (Citrix kritisch, Feldprobleme) sind gleich den Zahlen in den Kacheln darunter.
      - Keine doppelte CVE-ID innerhalb einer Kachel, kein „ß", genau sieben section.card, genau fünf .lt, die Datei beginnt mit <!doctype html>.
      - Das JavaScript parst fehlerfrei (z. B. node --check auf den extrahierten Skriptblock).
   b) Veröffentlichen mit dem Artifact-Werkzeug als neue Version von https://claude.ai/artifact/CvJadMUAfK1KZs8oBx2LV5: vorher einmal lesen (der gelesene Inhalt wird verworfen), dann die index.html aus dem Repository unverändert als ganze Seite veröffentlichen. Das Label ist ein kurzer Hinweis mit dem Datum. NIEMALS ein neues Artifact anlegen und nie ein Symbol mitgeben. Prüfen, dass das Ergebnis dieselbe Adresse und eine neue Version nennt.
   c) Commit auf main in guykru/IT-Dashboard mit der Nachricht „Update JJJJ-MM-TT" und pushen. Wird der Push abgelehnt: einmal auf den neuesten Stand von main holen und erneut versuchen; nie mit --force pushen und keinen anderen Branch anlegen.
   d) Schlägt b) oder c) fehl: nichts anderes veröffentlichen, keine neue Adresse erfinden, den Grund melden und per PushNotification mitteilen, was nicht aktualisiert wurde.

5. Kurz zusammenfassen, was sich geändert hat, und welche Quellen nicht erreichbar waren. Eine PushNotification nur senden, wenn es etwas zu melden gibt: eine nicht erreichbare Quelle, ein fehlgeschlagenes Veröffentlichen oder Pushen, oder ein Befund mit Handlungsbedarf (aktiv ausgenutzte Lücke, ablaufende CISA- oder Lebenszyklus-Frist). Ein ruhiger Lauf ohne Besonderheiten bleibt still.
