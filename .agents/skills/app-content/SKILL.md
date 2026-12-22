---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Die NS-Diktatur“ (Geschichte, Strang `geschichte/nationalsozialismus`), Teil des Epics lernapps/apps#546, Issue #521. Verbindlich sind außerdem `konzepte/epic/regeln.md` (Nachträge 3, 4, 5) im Branch `vorgaben` dieses Repos.

## Curriculum

Lehrpläne Hessen, Bayern, Nordrhein-Westfalen (Geschichte, Nationalsozialismus), laut Lernlandkarte https://lernapps.net/apps/map/geschichte.json. Die Klassenstufe steht nirgends in Titeln oder Texten. Nachbar-Apps: Weimarer Republik https://lernapps.net/geschichte-weimarer-republik/, Zweiter Weltkrieg https://lernapps.net/geschichte-zweiter-weltkrieg/, Holocaust https://lernapps.net/geschichte-holocaust/.

## Competencies

Kapitel `machtuebernahme` (Die Machtübernahme 1933):
- `recap` (`scheitern-von-weimar`, nur Wiederholung)
- `ernennung`: `machtuebernahme-1933` – wie Hitler am 30. Januar 1933 Kanzler wurde.
- `ermaechtigung`: `ermaechtigungsgesetz` – wie das Gesetz Demokratie und Rechtsstaat beseitigte; Rede von Otto Wels.
- `gleichschaltung`: `gleichschaltung` – Länder, Parteien, Gewerkschaften, Vereine.

Kapitel `weltbild` (Weltbild und Propaganda):
- `recap` (`imperialismus`)
- `ideologie`: `ns-ideologie`; `propaganda`: `propaganda`.

Kapitel `diktatur` (Terror, Alltag und Widerstand):
- `terror`: `terror-und-verfolgung`; `totalitaer`: `totalitaere-diktatur`; `alltag`: `alltag-im-ns-staat`; `widerstand`: `widerstand`.

## Content structure

Jede Seite: Abschnitte `einstieg` (Leitfrage, Ziel, Zeitstrahl nur am Kapitelanfang), dann Erklärung mit Quelle (`quote` oder `figure` mit Quellenkärtchen als `table`), `uebung`. Kapitelende `gleichschaltung`, `propaganda`, `widerstand`: Urteil zur Leitfrage. Höchstens 350 Wörter Lesetext je Seite, mindestens 4 Übungen verschiedener Art. Jede Seite endet mit „Wie es weitergeht“ oder dem Gegenwartsbezug (letzte Seite). Kapitel 1 zeigt die Treppe als Schaubild (G-03) auf `ermaechtigung` und `gleichschaltung` (Datendateien `treppe-*.yaml` mit `weg`-Pfeilen); `ernennung` nennt sie nur im Hinweiskasten.

## Terminology

Du-Form, einfache Sprache. Sprache der Täter in Anführungszeichen und beim ersten Vorkommen auf jeder Seite erklärt („Machtergreifung“ vermeiden, besser „Machtübernahme“ oder „Machtübertragung“; „Volksgemeinschaft“, „Führer“, „Gleichschaltung“, „Rassenlehre“, „Arier“). Keine NS-Symbole in eigenen Grafiken, Icons oder Titeln. Fachwörter als `definition`, jeder Begriff nur einmal in der App. Zahlen mit Spanne und Quelle. Englisch: plain English, Fachbegriffe wie in England (Nazi seizure of power, Enabling Act, Gleichschaltung).

## Exercise patterns

- Quelle einordnen: `single-choice` mit der Quelle im `material` (Kärtchen: Was? Wer? Wann? Für wen? Warum?).
- Stufen ordnen: `ordering` ohne Zahl in den Optionen.
- Handlungsspielräume beurteilen: `multiple-choice` oder `single-choice` mit Begründung, nie als Rollenspiel (Nachtrag 5: kein „Stell dir vor, du bist …“).
- Perspektiven zuordnen: `matching`.
- `number` nur mit belegter Zahl.
Rückmeldungen sachlich, ohne Witz, ohne Lösung im `reason`. Falsche Optionen sind glaubhafte Fehlvorstellungen, gleich lang (Nachtrag 3).

## Figures

Je Komponente eine Zeile. Bei der ersten Nutzung steht eine kleine Szene (was man sieht, was man bedient), später nur die Aufgabe. Neue Teile (Ausschnitt, Durchstreichung) werden dort erklärt, wo sie zuerst vorkommen.

| Name | Einführung | Bedienung | Begriffe | Beschriftungen |
|---|---|---|---|---|
| Zeitstrahl `ZeitstrahlAnzeige` (G-01), am Kapitelanfang | `machtuebernahme/ernennung`; Ausschnitt: `diktatur/terror` | keine, nur ansehen | Zeitstrahl (nie „Zeitleiste“), Zeitalter, Balken, Ausschnitt | „Maßstab: großer Zeitstrahl“, „Davor schon eingetragen:“, „Eingetragen:“, „Ausschnitt“; nur Ereignisse, die die Seite erklärt |
| Schaubild `SchaubildAnzeige` (G-03), Daten `src/data/verfassung-weimar-*.yaml`, `treppe-*.yaml` (`weg` = Datum des Verlusts) | `machtuebernahme/recap`; Durchstreichung: `ermaechtigung` | keine, nur ansehen; am Handy nur Kästen und Sätze | Kasten, Pfeil, „Pfeile als Sätze“, durchgestrichen | Titel „Schaubild: …“; Legende „Wahlberechtigte“, „Amt“, „Parlament“, „Staatsoberhaupt“; „bis {Datum}“, „(Nur bis {Datum}.)“; Artikelnummern (54, 25, 48) nur in den Sätzen (aus `verfassung-weimar-verben.yaml`) |
| Quellenkärtchen (`table` mit `rowHeaders`) | `machtuebernahme/ernennung` | keine | Quellenkärtchen, „Überrest“, „Tradition“ (Erklärsatz überall gleich) | Was? Wer? Wann? Für wen? Warum? Überrest oder Tradition?; Überschrift „Quellenkärtchen: …“ |

- Originalbilder (Fotos, Plakate, Dokumente) in `src/images/` mit `source`, `author`, `licence` aus dem Nachweis der Bilder-Session (Branch `vorgaben`, Ordner `bilder/`); Bildregeln Nachtrag 5: keine Fotos von Toten, Gewalt, Erniedrigten, keine Täterfotos, Propaganda nur als eingeordnete Quelle; im PR je Bild ein Satz, warum es nötig ist.

## Sources

Reichsverfassung 1919, Verordnung zum Schutz von Volk und Staat (RGBl. I 1933, S. 83), Ermächtigungsgesetz (RGBl. I 1933, S. 141), Rede von Otto Wels (Reichstagsprotokoll, 23.3.1933), Flugblatt I der Weißen Rose. Fachliteratur: Kershaw, Hitler; Evans, Das Dritte Reich; Bundeszentrale für politische Bildung; LeMO (Deutsches Historisches Museum); Gedenkstätte Deutscher Widerstand. Im Zweifel weggelassen; Unbelegtes steht nicht in der App.

## Adding a chapter or round

1. Kompetenz in der Karte suchen (Lernlandkarte), Seitenordner unter `src/<kapitel>/` anlegen.
2. Seite in `chapter.yaml` unter `pages`, Kapitel in `src/app.yaml` unter `chapters` eintragen.
3. Seite mit Leitfrage, Quelle samt Kärtchen, mindestens vier Übungen schreiben, Deutsch und Englisch.
4. Bilder über die Bilder-Session besorgen, Nachweis übernehmen. 1 bis 3 ihrer Übungen in `selfAssessment` aufnehmen, wie Skill `lernapps-explainer-self-assessment` sagt.
5. `npx vp check --fix`, `npx vp build`, `npx --no -- lernapps check`, committen.

## Rules learned from mistakes

None yet.
