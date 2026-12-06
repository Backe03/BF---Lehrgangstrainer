# BF-LernAPP – v0.4 (06.12.2026)

## Inhalt und Grenzen
- 360 Einträge in der Wissensbank: 61 aus v0.2 (einschließlich der 19 aus v0.1), 289 neu formulierte Single-Choice-Fragen, 10 neue Mehrfachauswahlfragen. Der Altbestand enthält bereits Rechenvarianten. Inhaltlich verwandte Fragen kommen vor.
- 640 zusätzliche, programmatisch erzeugte Rechenvarianten aus 16 Aufgabenmustern. Sie sind im Menü getrennt von der Wissensbank auswählbar. Zusammen 1.000 Trainingsaufgaben, **nicht** 1.000 unabhängige Wissensfragen.
- Alle 18 nummerierten Lernfelder des Stoffplans A und des Führungslehrgangs in Stoffplan B sind als Filter und Kurzskripte vertreten. Das ist keine vollständige Abdeckung aller Themenfelder, praktischen Kompetenzen oder Feinlernziele.
- Jede Antwort enthält eine Erklärung und einen Quellen- oder Lernzielbezug. Der Prüfstatus unterscheidet konkreten Regelwerksbezug, noch offene Einzelfundstellen und Altbestand. Es gibt keine fachliche Freigabe durch eine Feuerwehrschule.
- Keine Originalprüfungsfragen. Keine Verwendung als Einsatzanweisung. Gültige bayerische Vorschriften, örtliche Dienstanweisungen, Herstellervorgaben und praktische Ausbildung haben Vorrang. Rechenaufgaben sind Modellaufgaben, keine realen Einsatzplanungen.

## Installation (ein Upload, erst bei eigener Freigabe)
1. Auf dem iPhone in der aktuellen App den Lernstand über Sicherung exportieren und sicher ablegen. Bei v0.1 gegebenenfalls die dort vorhandene Backup-Funktion nutzen.
2. ZIP auf dem Computer entpacken. In https://github.com/Backe03/BF-LernAPP auf dem Branch main die Dateien `index.html`, `app.js`, `questions.js`, `sw.js`, `manifest.json`, `icon.png`, `icon512.png`, `.nojekyll` und `README.md` in das Stammverzeichnis hochladen. `PRUEFBERICHT.md` ist optional. Nicht den ZIP-Ordner selbst hochladen.
3. Ein gemeinsamer Commit. GitHub Pages Deployment prüfen. Die Adresse https://backe03.github.io/BF-LernAPP/ ist die neue Adresse nach der Repository-Umbenennung.
4. iPhone-App online öffnen, Version v0.4 prüfen. Gegebenenfalls nach abgeschlossener Einheit neu laden. Nicht vorsorglich Website-Daten löschen oder die App entfernen, da dies den lokalen Lernstand löschen kann.
5. Erst nach einem Online-Aufruf den Flugmodus-Test durchführen. Bei Problemen zurück zum bisherigen Commit; vor einem Rückwechsel Lernstand sichern.

## Technik
- Keine Serverdatenbank, keine externen Skripte oder Frameworks, keine Anmeldung zum Lernen. Für das Absenden einer Meldung bei GitHub ist eine GitHub-Anmeldung nötig.
- Bestehende 61 IDs und LocalStorage-Schlüssel `bf-progress` bleiben erhalten. Alt-Backups und neue Backups können importiert werden. Frühere Lernfortschritte liegen weiterhin lokal auf dem jeweiligen Gerät und werden nicht automatisch synchronisiert.
- Karteikarten, offene Fragen mit Selbstbewertung, Single- und Multiple-Choice, Prüfungsmodus, fällige Wiederholungen, Merkliste, Statistik, Kurzskripte und Quellenbibliothek.
- Offline-Cache enthält die App und Fragendaten. Externe Originalquellen benötigen Internet. iOS kann lokal gespeicherte Daten unter Umständen entfernen; Sicherungen sind daher sinnvoll.
- Ein echter iPhone-/Safari-Test und ein Live-Test des Service Workers stehen noch aus; siehe PRUEFBERICHT.md.

## Neu in v0.4
- Nach der Bewertung einer Frage ein zweites Mal auf die Fragenkachel oder eine Antwort tippen: nächste Frage, ohne zum Weiter-Button scrollen zu müssen. Links, Merken, Meldeformular und explizite Bedienelemente sind ausgenommen. Bei Mehrfachauswahl zuerst „Antwort prüfen“; bei Karteikarten zuerst selbst bewerten. Der Weiter-Button bleibt zusätzlich erhalten.
- Zufallsmischung der Fragen und Antwortmöglichkeiten je Einheit. Beim direkten Neustart desselben Fragenpools auf demselben Gerät wird, wenn mindestens zwei Fragen verfügbar sind, nicht erneut mit derselben Frage begonnen. Zwischen Geräten können einzelne Fragen trotzdem zufällig übereinstimmen.
- Neuer Name BF-LernAPP, ausgeschriebener Führungslehrgang und Fußzeile „Alle Angaben ohne Gewähr“.
- Die Fragenbank ist bytegenau unverändert gegenüber v0.3.

## Fragen melden
1. „Frage melden“ antippen, Grund auswählen und optional eine Korrektur oder Fundstelle eingeben. Im Prüfungsmodus steht die Funktion erst in der Auflösung zur Verfügung, damit keine Lösungen vorzeitig sichtbar werden.
2. „Meldung speichern“ speichert den Entwurf auf diesem Gerät. Unter „Meldungen“ lassen sich Entwürfe auch offline ansehen oder als `bf-fragemeldungen.json` exportieren.
3. Online „GitHub-Meldung öffnen“ antippen. Titel und Text mit Fragen-ID, App-Version, Frage, Antwortoptionen, Erklärung und Quelle sind vorausgefüllt. Bei GitHub anmelden, Text prüfen und „Submit new issue“ anklicken. Erst damit ist die Meldung veröffentlicht.
4. In GitHub unter https://github.com/Backe03/BF-LernAPP/issues findet der Repository-Inhaber alle abgeschickten Meldungen. Bei Bedarf Issues aktivieren: Repository → Settings → General → Features → Issues.
5. Lokale Entwürfe werden nicht automatisch synchronisiert oder nach dem Absenden gelöscht. Die App kann den GitHub-Status nicht prüfen. Nach erfolgreicher Übermittlung kannst du den Entwurf manuell löschen. GitHub Issues sind öffentlich; keine personenbezogenen Daten oder internen Unterlagen eingeben.

Die GitHub-Pages-App enthält keine Zugangsdaten, keinen API-Token und keine automatische Schreibfunktion für das Repository.
