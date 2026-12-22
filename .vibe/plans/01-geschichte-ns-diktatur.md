---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: commit
prePushFailures: 0
failedChecks: { checks-pass: 1, plan-file: 1 }
---

# Plan: geschichte-ns-diktatur, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-21. Explore, Plan, Code, Commit.*

## Goal

Lernende erklären, wie die Nationalsozialisten 1933 die Demokratie beseitigten, wie Ideologie, Propaganda und Terror die Diktatur trugen, und beurteilen Handlungsspielräume zwischen Mitmachen, Wegsehen und Widerstand (Issue lernapps/apps#521, Epic #546).

## Key decisions

- Archetyp `explainer`: Seiten mit Text, Quellen, Schaubild und Übungen; G-01/G-03 als vue-component.
- `scope`: nicht nötig (keine open-task, kein Fremdmaterial).
- Quellen einordnen, Stufen ordnen (ordering ohne Zahlen), Handlungsspielräume beurteilen (single/multiple-choice mit Begründung), Perspektiven zuordnen (matching).

## Notes

Strang `geschichte/nationalsozialismus`, Karte `geschichte` (https://lernapps.net/apps/map/geschichte.json). Kompetenzen (Stufe 9-10, intern):
- Kap. 1 Machtübernahme: `machtuebernahme-1933` (Schritt 8, braucht `scheitern-von-weimar` → Recap), `ermaechtigungsgesetz` (9), `gleichschaltung` (10).
- Kap. 2 Weltbild und Propaganda: `ns-ideologie` (1, braucht `imperialismus` → Recap), `propaganda` (2).
- Kap. 3 Terror, Alltag, Widerstand: `terror-und-verfolgung` (11), `totalitaere-diktatur` (12), `alltag-im-ns-staat` (13), `widerstand` (14).
Alle `practisedBy` leer (Lücken). Didaktik: Treppe in die Diktatur (G-03 Weimar-Schaubild, Pfeile `weg` mit Datum), Quellen mit Kärtchen, Handlungsspielräume beurteilen.
Scope: Herrschaft und Gesellschaft; Krieg → Zweiter-Weltkrieg-App, Holocaust → Holocaust-App, Weimar → Weimar-App (Links als Text). Sprachen DE/EN. Regeln: Nachtrag 5 (kein NS-Symbol in eigenen Grafiken, Propaganda nur eingeordnet, keine Gewaltfotos, Täter-Sprache in Anführungszeichen, keine Rollenspiel-Übungen).
Lernwege: Treppe wird Stufe für Stufe durchgestrichen und die Lernenden ordnen/erklären selbst; Quellen werden mit Kärtchen eingeordnet; Handlungsspielräume werden an belegten Lebensläufen beurteilt. Fehlvorstellungen: „Hitler putschte“, „Gesetz war illegal“, „alle waren Täter/niemand wusste“, „Propaganda = nur Lügen“, „Widerstand = 20. Juli“.
Scope drin: Machtübernahme bis Gleichschaltung 1933/34, Ideologie, Propaganda, Terror, Alltag, Widerstand. Draußen: Krieg, Holocaust, Verfolgung der Juden im Detail (eigene Apps, Links). Sprachen: de, en.
Quellen: Wortlaut (Wels-Rede, RGBl-Texte, Flugblatt) über die Bilder-Session; Fachliteratur (Kershaw, Evans, Wehler; Bundeszentrale für politische Bildung, LeMO); alles Ungeprüfte im PR als ungeprüft.

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Auftrag des Orchestrators: autonom weiterarbeiten, Checkpoints melden statt warten

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

(Antworten des Auftraggebers = Orchestrator, Auftrag #521 und `konzepte/epic/regeln.md` inkl. Nachtrag 5.)

- Goal: Treppe in die Diktatur (Verfassungsschaubild Weimar Stück für Stück durchgestrichen), Rede von Otto Wels im Wortlaut, Propaganda als Quelle entschlüsseln, Handlungsspielräume an echten Lebensläufen beurteilen.
- Learners: Geschichte, Stufe 9-10 (intern; die Stufe steht nirgends in Titeln oder Texten). Vorwissen: Weimarer Republik (Recap), Imperialismus (Recap).
- Model and focus: Explainer mit G-01 `ZeitstrahlAnzeige` und G-03 `SchaubildAnzeige`; Schwerpunkt Quellen einordnen und Urteilen, keine Spielelemente.
- Hurdles: „Hitler putschte sich an die Macht“ (falsch: ernannt, dann Gesetze); „alle waren Täter“ oder „keiner wusste etwas“; Propaganda als Schmuck; Widerstand = nur 20. Juli.
- Content: Claude aus Quellen; Bilder über die Bilder-Session; Zeugnisse nur im Wortlaut.
- Amount: 3 Kapitel, 9 Bausteine, ca. 11 Seiten.
- Languages: Deutsch und Englisch, vollständig.
- Look and feel: ruhig, sachlich, kein Witz in Rückmeldungen, dark mode wie Standard.
- Terms: Täter-Sprache in Anführungszeichen und erklärt.
- Finding the app: NS-Diktatur, Machtübernahme 1933, Ermächtigungsgesetz, Propaganda, Widerstand, Weiße Rose.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-<archetype>-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] (skipped: Skizzen entfallen: Seiten bestehen aus vorhandenen Blöcken und Komponenten G-01/G-03) Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] (skipped: gezeigt im Checkpoint-Bericht an den Orchestrator) Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Auftrag des Orchestrators: autonom bis zum PR, Plan gilt

### Content method

Seiten (Kapitelordner/Seite → Kompetenz): `machtuebernahme/` recap (`scheitern-von-weimar`), `ernennung` (`machtuebernahme-1933`, Muster), `ermaechtigung` (`ermaechtigungsgesetz`), `gleichschaltung` (`gleichschaltung`); `weltbild/` recap (`imperialismus`), `ideologie` (`ns-ideologie`), `propaganda` (`propaganda`); `diktatur/` `terror` (`terror-und-verfolgung`), `totalitaer` (`totalitaere-diktatur`), `alltag` (`alltag-im-ns-staat`), `widerstand` (`widerstand`).
Nicht geübt, nur Recap/Link: Weimarer Verfassung und Präsidialkabinette (Weimar-App), Imperialismus (Recap), Krieg und Holocaust (Links, keine Seiten).
Muster: Leitfrage und Urteil je Kapitel; Quellenkärtchen als `table`; Quelle als `quote`/`figure`; Treppe = G-03 mit `weg`-Pfeilen, drei Datendateien aus `weimar/`; G-01 am Kapitelanfang (kein Maßstab-Fix nötig, Fix `zs-name-rechts` ist in der Vorlage). Übungen: Quellen einordnen (single-choice mit Quelle im Material), Stufen ordnen (ordering ohne Zahlen), Handlungsspielräume beurteilen (multiple-choice), Perspektiven zuordnen (matching), Zahlen (number) nur mit Quelle. Je Seite mindestens 4 Übungen verschiedener Art.
Engagement je Seite: Einstieg = Leitfrage/erste Aufgabe an Quelle oder Schaubild vor der Erklärung; Wechsel Lesen–Quelle–Übung; Belohnung = die Lernenden können die Stufe/Quelle/Handlungsmöglichkeit selbst erklären; Kapitel endet mit Urteil zur Leitfrage; Geschichte: die Treppe durch die Seiten (Kap. 1), eine Quelle pro Seite (Kap. 2), Lebensläufe (Kap. 3).
Warum Komponenten: G-01/G-03 vom Orchestrator vorgegeben, keine eigene Komponente.
Ein späterer Agent ergänzt ein Kapitel: Seite in `chapter.yaml` listen, Daten in `src/data`, Nachweise in `src/images`.

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype <archetype>`.
- [x] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [x] Load skill `lernapps-<archetype>`.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Kopiere G-01 und G-03 samt Weimar-Daten aus vorgaben, baue Seite machtuebernahme/ernennung (Zeitstrahl, Treppe Stufe 1, Quelle, 4+ Übungen)
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [x] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [x] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [x] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
      Creator: Auftrag des Orchestrators: weiterbauen
- [x] Kapitel machtuebernahme: recap, ermaechtigung (Wels-Rede), gleichschaltung mit Treppe und Urteil
- [x] Kapitel weltbild: recap, ideologie, propaganda (Quellenkärtchen, Plakate als Quelle)
- [x] Kapitel diktatur: terror, totalitaer, alltag, widerstand (Lebensläufe, Handlungsspielräume, Gegenwartsbezug)
- [x] Glossar, Bilder mit Nachweis, Englisch prüfen, Prüfer Lernende und Fach, Funde einarbeiten
<!-- tasks: pages (4 added): the other pages or screens, after the pattern -->
- [x] Update the content guide so that it describes the app as built (`app-content-matches`).
- [x] Run `npx --no -- lernapps check` until it passes.
- [x] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [x] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [x] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [x] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [x] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [x] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
