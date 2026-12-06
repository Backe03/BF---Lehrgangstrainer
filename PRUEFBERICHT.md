# Prüfbericht – Lernpaket v0.3
Stand: 06.12.2026

## Recherchegrundlage
- Bayern: BayMBl. 2024 Nr. 130, Bekanntmachung vom 12.02.2024, Anlage S. 1–4 (Stoffplan A und Führungslehrgang in Stoffplan B). https://www.verkuendung-bayern.de/baymbl/2024-130/
- AGBF Arbeitskreis Ausbildung: Empfehlung für einen bundesweit einheitlichen Lernzielkatalog für einen Grundlehrgang im mittleren feuerwehrtechnischen Dienst, November 2023 (74 Seiten); insbesondere Inhaltsübersicht und Erläuterungen zur Didaktik. https://www.agbf.de/downloads-ak-ausbildung
- FachV-Fw §§ 19 und 22, Bayern.Recht, Text gilt ab 01.01.2025.
- BayFwG, Bayern.Recht, Text gilt ab 16.07.2025, insbesondere Art. 1–4, 6–9, 12–14 und 18.
- BayBO, Bayern.Recht, Text gilt ab 01.05.2026, insbesondere Art. 10–12 und 31–33.
- BeamtStG: Inhaltsübersicht, insbesondere Abschnitt 6.
- FwDV 3, FwDV 7, FwDV 100 und FwDV 500: Auszüge aus öffentlich zugänglichen Fassungen der Landesfeuerwehrschule Baden-Württemberg. Bayerische Einführung und örtliche Ergänzungen müssen separat verifiziert werden.
- Feuerwehr-Lernbar Bayern und AGBF-Downloadübersichten: ergänzende Recherche- und Quellenbibliothek. Nicht alle Dokumente im Einzelnen ausgewertet.

## Prüfungen durchgeführt
1. Datenstruktur: 1.000 eindeutige IDs, 1.000 exakt verschiedene Fragetexte, jeweils vier verschiedene Antwortoptionen, gültige Lernfeldcodes; 61 alte IDs beibehalten. Exakte Duplikate geprüft, keine vollständige semantische Dublettenprüfung.
2. Zweite rechnerische Kontrolle: alle 640 neuen Rechenvarianten mit einer separaten Dezimalrechnung anhand der im Fragetext enthaltenen Zahlen rekonstruiert; alle innerhalb der Rundungstoleranz von 0,0005. Dies ist keine Validierung eines realen Einsatzmodells.
3. JavaScript-Syntax: Node-Prüfung von app.js, questions.js und sw.js bestanden.
4. Mobiler DOM-Test mit Chromium (390 × 844): alter Lernstand mit simuliertem LocalStorage, Single-Choice, Karteikarten, offene Fragen, zehn Fragen im Prüfungsmodus mit verzögerter Auflösung, Lernskripte, Statistik, Quellenbibliothek, Sicherungsansicht und korrekte Sammlungszahlen; keine JavaScript-Seitenfehler. Der Zugriff auf einen lokalen HTTP-Server war in der Testumgebung blockiert, daher DOM-Test mit eingebundenen Skripten statt Live-Hosting. Kein echter Safari-, Service-Worker-, Offline-, Import-/Export- oder GitHub-Deployment-Test.

## Fachlicher Prüfstatus der 360 Wissensbank-Einträge
- 102 mit konkretem Regelwerksbezug, ohne unabhängige Freigabe.
- 187 mit Lernzielbezug, konkrete fachliche Einzelfundstelle noch offen.
- 61 Altbestand, Fundstellen nicht vollständig nachgeprüft.
- 10 neue Mehrfachauswahl-Übungsfragen ohne unabhängige Freigabe.

Alle Antworten wurden beim Formulieren auf Plausibilität bedacht; eine zweite vollständige fachliche Einzelprüfung aller Antworten anhand aktueller Originalstellen wurde nicht erreicht. Die noch offenen Fragen sind in der App gekennzeichnet. Die App ist ein Arbeitsstand, keine fachlich freigegebene Endversion.

## Lernfeldabdeckung
| Stoffplan | Lernfeld | Wissensbank-Einträge |
|---|---|---:|
| A | 1 Recht | 8 |
| A | 2 Berufsalltag / Dienstbetrieb | 10 |
| A | 3 Vorbeugender Brandschutz | 8 |
| A | 4 Einsatztaktik / Vorbereitung | 9 |
| A | 5 Geräte, Fahrzeuge, PSA | 21 |
| A | 6 Kommunikation / Einsatzstellen | 43 |
| A | 7 Brandbekämpfung | 53 |
| A | 8 Technische Hilfeleistung | 13 |
| A | 9 ABC | 19 |
| A | 10 Sonstige Ausbildungsteile | 3 |
| B | 1 Recht | 41 |
| B | 2 Berufsalltag / Dienstbetrieb | 43 |
| B | 3 Vorbeugender Brandschutz | 22 |
| B | 4 Einsatztaktik / Vorbereitung | 33 |
| B | 5 Brandbekämpfung | 17 |
| B | 6 Technische Hilfeleistung | 7 |
| B | 7 ABC | 7 |
| B | 8 Sonstige Ausbildungsteile | 3 |
| | Gesamt | 360 |

Die Zahlen belegen Präsenz der Hauptlernfelder, nicht Vollständigkeit. Besonders zu vertiefen: konkrete Fahrzeug-/Gerätetypen, FwDV 1 und 10 einschließlich aktueller bayerischer Einführung, Wasserförderung in realen Systemen, Sonderlöschverfahren, Einsatzpraxis Atemschutz, technische Rettung, ABC-Sonderlagen, Einsatzrecht und Beamtenpflichten im Detail, örtliche Verfahren, AGBF-Einzeldokumente, prüfungsnahe Fallbeispiele. Lehrgangsspezifische Unterlagen Würzburg lagen nicht vor. Rettungssanitäterausbildung ist nach § 19 FachV-Fw ein separater Teil des Vorbereitungsdienstes; sie wird hier nicht vollständig abgedeckt.

## Ergänzung v0.4 – Bedienungsupdate (06.12.2026)
Die Wissensbank und Rechenvarianten sind unverändert. Die fachlichen Einschränkungen aus v0.3 gelten weiterhin. Neue JavaScript-Syntaxprüfung bestanden. Mobiler Chromium-DOM-Test (390 × 844, simuliertes LocalStorage, eingebundene Skripte): erste Antwort bewertet genau einmal, zweiter Tipp auf Antwort oder Überschrift geht weiter; Merken und Meldeformular lösen kein Weiterblättern aus; Meldungsdaten bleiben beim Wiederaufbau aus dem simulierten Speicher erhalten; JSON-Export und vorausgefüllte GitHub-URL geprüft; Zufallsmischung, Karteikarten, Prüfungsmodus mit verzögerter Auflösung und Fußzeile geprüft. Keine JavaScript-Seitenfehler. Navigation zu lokalem HTTP/HTTPS- bzw. Datei-Hosting war in der Testumgebung blockiert. Echter Safari-/iPhone-, Service-Worker-, Live-Offline- und GitHub-Submit-Test stehen aus. Keine echte Meldung auf GitHub angelegt und kein Repository verändert.
