# Split-Klima Montagetrainer – CLAUDE.md

Faden für jede Sitzung: vor der Arbeit lesen, am Ende aktualisieren.

## Zweck
Lernspiel zur Einarbeitung neuer Monteure bei Klima24 (zuerst für einen Elektriker, der Russisch sehr gut versteht). Er montiert eine Mono-Split-Klimaanlage am Bildschirm und nimmt sie in Betrieb. Erst wenn alles richtig angeschlossen ist, läuft der Kältekreis und die Ampel wird grün, sonst bleibt sie rot.

## Wo es läuft
- Im Browser, Handy und PC. Eine einzige Datei: `index.html`.
- Veröffentlicht als Claude-Artifact „Split-Klima Montagetrainer“, öffentlich geteilt:
  https://claude.ai/artifact/U8CTszm6o7kTiMvzGktYNm (Slug `dba803ca-1af7-44c1-ae91-7c0a931e5712`).
- Zusätzlich als installierbare Web-App über GitHub Pages: https://klima24-bonn.github.io/montage-trainer/ (Repo dafür öffentlich). Symbol auf dem Startbildschirm, Vollbild, läuft offline.
- Dateien der Web-App: `manifest.webmanifest`, `sw.js` (Offline-Speicher, Netz zuerst), `icons/`. Workflow `.github/workflows/pages.yml` veröffentlicht bei jedem Push auf `main`, nur die App-Dateien (nicht diese CLAUDE.md).
- Schriften von Google Fonts (Fira Sans, Fira Sans Condensed), sonst keine externen Abhängigkeiten.

## Arbeitsablauf
1. `index.html` in diesem Repo ändern, committen und pushen. Das aktualisiert die Web-App automatisch. Bei größeren Änderungen in `sw.js` die Version `V` hochzählen.
2. Dieselbe Datei ins Artifact veröffentlichen (`publish_files`, `as: index.html`). Das Artifact ist öffentlich, deshalb `shared_live: public` und `artifact_title` mitgeben.
3. Das Repo ist die Quelle. Das Artifact nie direkt ändern, ohne das Repo nachzuziehen.

## Aufbau (alles in index.html)
- Drei Teile, klar getrennt mit Farbe: Teil 1 Grundlagen Kältekreis (lila), Teil 2 Montage (blau), Teil 3 Inbetriebnahme (orange).
- Teil 1 (`K0C`, `K0S`, `K0Q`, `render4()` in `#sc4`, Dock `#dK0`, Zustand `K0`): 4 Bauteil-Karten (Verdichter, Verflüssiger, Expansionsventil, Verdampfer) → Puzzle (Bauteil wählen, Platz antippen, falsch = Erklärung) → Kreislauf läuft, 4 Abschnitte antippen (Druck-, Flüssigkeits-, Einspritz-, Saugleitung) → Brücke zur Split-Klima → 5 Fragen. Erledigt wird in localStorage `mt-k0` gemerkt; auf der Startseite mit ↻ wiederholbar. Teil 2 startet erst danach.
- „Was ist das?“-Knopf am aktuellen Teil in Teil 2 (Texte in `GL`, je Teil bzw. Kabelart).
- Geführter Durchlauf Teil 2 (seit 13.12.2026): keine Wahl, ein Teil nach dem anderen. Reihenfolge `GORD` = Teile aus `VIEWS.rohr`, `.kond`, `.elek`. `guideSync()` (am Anfang von `render()`) wählt das aktuelle Teil und wechselt die Station automatisch. Falscher Anschluss → Fehler `g_wrong`. Lernmodus: nur der nächste Anschluss blinkt, Rest blass (`.dimp`); Prüfmodus: kein Hinweis.
- Startseite (seit 13.12.2026 abends): kein Bild, nur 3 große Karteikarten (Teil 1 Kältekreislauf, Teil 2 Montage, Teil 3 Inbetriebnahme), jede mit Play-Knopf unten. Gesperrte Karten grau mit Schloss. Nach Abschluss eines Teils geht es automatisch zurück zu den Karten (`g_k0done`, `g_mdone`).
- Teil 1 Kreislauf: blinkende Punkte auf den 4 Leitungsabschnitten zeigen, wo man tippen muss (werden nach dem Antippen zu Häkchen).
- Bild-Beschriftungen in Teil 1: Deutsch groß, Russisch klein darunter, sobald Sprache RU oder DE+RU (`t2()`).
- Station unten: Fortschrittsbalken, „Schritt x von 15“, aktuelles Teil, Hinweis-Satz.
- Stationen: Leitungen (Saug- und Flüssigkeitsleitung, Bördeln; eigene kompakte Ansicht `#sc3`, gezeichnet in `render3()`, Anschlusspunkte in `R3`), Kondensat und Pumpe, Elektrik (L, N, PE, S1, S2; erst Leitung wählen, dann Adern).
- Inbetriebnahme mit Monteurhilfe: Druckprobe, Vakuum, Probelauf. Gesperrt, solange ein Teil fehlt.
- Menü: Sprache (DE, RU, DE+RU), Modus (Lernen mit Tipps, Prüfung ohne Tipps), Neustart, Rohrdimensionen, Kältekreis, Meldungen, Merkheft, Lernstand, Anleitung.
- Lernfragen: rund 50 Fragen DE/RU, 3 bis 4 pro Durchgang, passend zum letzten Schritt. Falsch beantwortete kommen bevorzugt wieder. Nach jeder Antwort ein Merksatz.
- Hilfe-Knopf „? Hilfe“: blinkt beim ersten Öffnen, nach zwei Fehlern hintereinander und nach 40 Sekunden ohne Aktion. Öffnet die Anleitung beim passenden Abschnitt.
- Gespeichert im Browser (nur auf diesem Gerät): `mt-lang` (Sprache), `mt-lk` (Lernstand), `mt-help` (Anleitung gesehen), `mt-k0` (Teil 1 erledigt).

## Aktueller Stand (13.12.2026)
- Handy-Layout kompakter (Kopf, Statusleiste, Tasten unten), Hinweistext auf der Startseite am Handy ausgeblendet. Artifact-Version `1797196518-0558`.
- Web-App über GitHub Pages läuft seit 13.12.2026 (erster erfolgreicher Lauf). Repo dafür öffentlich, weil Pages für private Repos einen bezahlten Plan braucht. Im Repo deshalb keine Namen, Kundendaten, Preise oder Zugangsdaten. Hinweis: Der allererste Lauf hing 10 Minuten in „deployment_queued“ und brach ab, der zweite ging durch.
- Leitungen-Ansicht (`#sc3`, viewBox 420×400) überarbeitet 13.12.2026 abends: Innengerät als Wandgerät, Außengerät mit Lüfter, Anschlüsse oben am Außengerät, alles mit RU-Untertitel. Passt aufs Handy (390×700) komplett.
- Kondensat und Elektrik haben seit 13.12.2026 abends eigene, aufgeräumte Bilder (`#sc5`, `render5()`, Daten in `RS`: Anschlusspunkte, Hintergrund, Kabelhöhen `mid`). Kondensat: Innengerät mit Kondensatablauf, Klemmen Innengerät, Kondensatpumpe (Zulauf, Druckausgang, L/N/PE), Abwasser. Elektrik: Unterverteilung, Innengerät-Klemmen, Wand, Außengerät mit Gruppen „Netz 230 V“ und „zum Innengerät“. Das alte Gesamtbild `#sc` wird in Teil 2 nicht mehr gezeigt.
- Handy: In Teil 1, Teil 2 und der Anlagen-Ansicht ist die Seite fest auf Bildschirmhöhe (Flex-Layout), Bild schrumpft, unterer Bereich scrollt selbst. Kein Seitenscrollen mehr nötig (13.12.2026, nach „komme unten nicht hin“).
- Kondensatpumpe als Pumpe gezeichnet (Motor „M“, Tank mit Wasser, Pumpensymbol), Klemmen der Pumpe in eigenem Kasten.
- Startkarte „Start · So sieht es aus“ (`demo`): ganzes Anlagenbild `#sc` mit allen Teilen angeschlossen (SOLL) und laufender Animation, Erklärung unten, Knopf „Lass uns das System kennenlernen“ → Teil 1.
- Nach erfolgreicher Inbetriebnahme öffnet sich einmal automatisch dieselbe Ansicht als „Die Anlage läuft ✓“ (`fin`, `S.finSeen`); auf Karte 3 danach „Anlage in Betrieb ansehen“. Ablauf `fin` nach echter IBN noch nicht im Test durchgespielt.
- Inbetriebnahme überarbeitet (13.12.2026 spät): Bild `#sc2` kompakter (untere Geräte um 90 nach oben, viewBox 445×610), Handy fest auf Bildschirmhöhe wie Teil 2, Statuszeile aus, Ablauf-Liste am Handy ersetzt durch Etappen-Leiste (`msBar()`), im Lernmodus „💡 Warum?“-Erklärung je Schritt (`WHY`), russische Bildtexte auch in `#sc2` (`ru2In`). Schlauch-Kacheln kompakt. Ganzer IBN-Ablauf nach dem Umbau nicht automatisch durchgespielt, nur Schritt „Schläuche anschließen“.
- Unten im Lernmodus ein „von → nach“-Kasten (`.route`) mit dem aktuellen Ziel hervorgehoben.
- In Teil 2 ist die Statuszeile ausgeblendet, nur Meldungen erscheinen oben. Unten Schrittzähler „x/15“ rechts, kürzere Hinweise (`PS2`).
- Bei DE+RU bekommen die Beschriftungen im Hauptbild (`#sc`, `data-t`) eine russische Beschriftung (`ru2Sc()`, am Ende von `render()`). Position je Begriff in `R2`: unter (Standard), rechts (`r`), links (`l`), über (`a`), keine (`x`, z. B. mm-Angaben). Russische Texte liegen oben auf dem Bild; alle Bildtexte haben einen weißen Rand zur Lesbarkeit.
- Artifact und Repo haben dieselbe `index.html` (Manifest-Zeilen stören im Artifact nicht).
- WhatsApp öffnet Links im eigenen kleinen Browser, das lässt sich von der Seite nicht ändern. Lösung: App einmal in Chrome öffnen und installieren, dann übers Symbol starten.
- Die ursprünglichen Bauteile aus dem ersten Chat (Einzeldateien und Testskripte) sind nicht mehr vorhanden. Ab jetzt wird direkt in `index.html` gearbeitet.

## Entscheidungen
- Feste Reihenfolge, kein Auswählen (13.12.2026, vorher freie Reihenfolge). Grund: Mit freier Wahl wusste man nicht, wo man anfangen soll.
- DE+RU: Deutsch groß, Russisch klein darunter. Beschriftungen im Bild bleiben deutsch, damit die Fachbegriffe hängen bleiben.
- Meldungen verschwinden nach ein paar Sekunden von selbst.
- Lernstand nur lokal im Browser, kein Server, kein Login.
- Verteilung über GitHub Pages als Web-App, Artifact-Link bleibt zusätzlich bestehen (13.12.2026).

## Verknüpfte Unterlagen
- Schriftliche Anleitung DE/RU als Claude-Doc „Anleitung Montagetrainer · Инструкция к тренажёру“: https://claude.ai/artifact/F7aVVJi7TFPU4tGeDD2xcC
- Die Anleitung steckt zusätzlich im Trainer (`const GUIDE`). Bei Änderungen beide Stellen von Hand angleichen.

## Offene Ideen
- Wunsch: in der Start-Animation auch Drücke zeigen, die sich ändern (Hoch-/Niederdruck-Anzeige). Noch nicht gebaut.
- Eingebaute Anleitung (`GUIDE`) und schriftliche Anleitung (Claude-Doc) beschreiben Teil 1 noch nicht und das Doc noch die freie Reihenfolge. Nachziehen.
- Lernfragen aus Teil 1 sind nicht in der Lernkartei (`QB`/`LK`). Rückmeldung aus der Praxis steht noch aus.
