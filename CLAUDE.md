# Split-Klima Montagetrainer – CLAUDE.md

Faden für jede Sitzung: vor der Arbeit lesen, am Ende aktualisieren.

## Zweck
Lernspiel zur Einarbeitung neuer Monteure bei Klima24 (zuerst für Dimitri, Elektriker, versteht Russisch sehr gut). Er montiert eine Mono-Split-Klimaanlage am Bildschirm und nimmt sie in Betrieb. Erst wenn alles richtig angeschlossen ist, läuft der Kältekreis und die Ampel wird grün, sonst bleibt sie rot.

## Wo es läuft
- Im Browser, Handy und PC. Eine einzige Datei: `index.html`.
- Veröffentlicht als Claude-Artifact „Split-Klima Montagetrainer“, öffentlich geteilt:
  https://claude.ai/artifact/U8CTszm6o7kTiMvzGktYNm (Slug `dba803ca-1af7-44c1-ae91-7c0a931e5712`).
- Ungenutzt im Repo: `manifest.webmanifest`, `sw.js`, `icons/` und die Manifest-Zeilen in `index.html` (Versuch installierbare Web-App, 13.12.2026 verworfen). Stören nicht; Entfernen nur nach Rückfrage.
- Schriften von Google Fonts (Fira Sans, Fira Sans Condensed), sonst keine externen Abhängigkeiten.

## Arbeitsablauf
1. `index.html` in diesem Repo ändern, committen und pushen.
2. Dieselbe Datei ins Artifact veröffentlichen (`publish_files`, `as: index.html`). Das Artifact ist öffentlich, deshalb `shared_live: public` und `artifact_title` mitgeben.
3. Das Repo ist die Quelle. Das Artifact nie direkt ändern, ohne das Repo nachzuziehen.

## Aufbau (alles in index.html)
- Übersicht: Innengerät, Außengerät, Kondensatpumpe, Unterverteilung. Fehlende Teile blass und gestrichelt, montierte kräftig. Ampel, Fehlerzähler und Zeit oben.
- Bereiche in freier Reihenfolge: Leitungen (Saug- und Flüssigkeitsleitung, Bördeln), Kondensat und Pumpe, Elektrik (L, N, PE, S1, S2; erst Leitung wählen, dann Adern).
- Inbetriebnahme mit Monteurhilfe: Druckprobe, Vakuum, Probelauf. Gesperrt, solange ein Teil fehlt.
- Menü: Sprache (DE, RU, DE+RU), Modus (Lernen mit Tipps, Prüfung ohne Tipps), Neustart, Rohrdimensionen, Kältekreis, Meldungen, Merkheft, Lernstand, Anleitung.
- Lernfragen: rund 50 Fragen DE/RU, 3 bis 4 pro Durchgang, passend zum letzten Schritt. Falsch beantwortete kommen bevorzugt wieder. Nach jeder Antwort ein Merksatz.
- Hilfe-Knopf „? Hilfe“: blinkt beim ersten Öffnen, nach zwei Fehlern hintereinander und nach 40 Sekunden ohne Aktion. Öffnet die Anleitung beim passenden Abschnitt.
- Gespeichert im Browser (nur auf diesem Gerät): `mt-lang` (Sprache), `mt-lk` (Lernstand), `mt-help` (Anleitung gesehen).

## Aktueller Stand (13.12.2026)
- Handy-Layout kompakter (Kopf, Statusleiste, Tasten unten), Hinweistext auf der Startseite am Handy ausgeblendet. Artifact-Version `1797187761-aed1`.
- Eigene Adresse/Web-App verworfen (GitHub Pages nur mit bezahltem Plan, Cloudflare nicht von Claude aus einrichtbar). Es bleibt beim Artifact-Link.
- WhatsApp öffnet Links im eigenen kleinen Browser, das lässt sich von der Seite nicht ändern. Tipp: „⋮ → In Chrome öffnen“, dann „Zum Startbildschirm hinzufügen“.
- Die ursprünglichen Bauteile aus dem ersten Chat (Einzeldateien und Testskripte) sind nicht mehr vorhanden. Ab jetzt wird direkt in `index.html` gearbeitet.

## Entscheidungen
- Keine feste Reihenfolge der Bereiche, wie auf der Baustelle.
- DE+RU: Deutsch groß, Russisch klein darunter. Beschriftungen im Bild bleiben deutsch, damit die Fachbegriffe hängen bleiben.
- Meldungen verschwinden nach ein paar Sekunden von selbst.
- Lernstand nur lokal im Browser, kein Server, kein Login.
- Verteilung nur über den öffentlichen Artifact-Link, kein eigenes Hosting (13.12.2026).

## Verknüpfte Unterlagen
- Schriftliche Anleitung DE/RU als Claude-Doc „Anleitung Montagetrainer · Инструкция к тренажёру“: https://claude.ai/artifact/F7aVVJi7TFPU4tGeDD2xcC
- Die Anleitung steckt zusätzlich im Trainer (`const GUIDE`). Bei Änderungen beide Stellen von Hand angleichen.

## Offene Ideen
- Keine offenen Wünsche festgehalten. Rückmeldung von Dimitri aus der Praxis steht noch aus.
