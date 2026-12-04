# Dokumentation Gartencenter — Bewässerung Aussenbereich 1

## Inhaltsverzeichnis

- [1 Änderungsprotokoll](#1-änderungsprotokoll)
- [2 Status](#2-status)
- [3 Ziel](#3-ziel)
- [4 Zweck und Zielgruppe](#4-zweck-und-zielgruppe)
- [5 Zusammenfassung](#5-zusammenfassung)
- [6 Dokumentierter Stand](#6-dokumentierter-stand)
- [7 Leseweg](#7-leseweg)
- [8 Lokal lesen und prüfen](#8-lokal-lesen-und-prüfen)
- [9 Abschluss Abend 1 — Repository und Abgabe](#9-abschluss-abend-1--repository-und-abgabe)
- [10 Selbstkontrolle (Aufgabe 2)](#10-selbstkontrolle-aufgabe-2)
- [11 Offene Punkte](#11-offene-punkte)
- [12 Hinweis zur Form](#12-hinweis-zur-form)
- [13 Quellen](#13-quellen)

<a id="1-änderungsprotokoll"></a>
## 1 Änderungsprotokoll

| Version | Stand | Änderung |
|---|---|---|
| 1.1 | 2026-12-04 | Kapitel Änderungsprotokoll, Ziel und Quellen ergänzt; Inhaltsverzeichnis nachgeführt. |
| 1.0 | 2026-12-04 | Dokument nach Dokument-Standard angelegt. |

<a id="2-status"></a>
## 2 Status

> **Dokumentierter Stand:** 04. Dezember 2026 (Gerüst)
>
> **Bearbeitungsstand:** Struktur, Leseweg, Abschlussablauf und Selbstkontrolle stehen. Die
> Inhalte sind noch nicht aus den Unterlagen übernommen; offene Stellen sind als **Offen**
> gekennzeichnet. Das Repository ist noch nicht erstellt.

<a id="3-ziel"></a>
## 3 Ziel

Einen schnellen Einstieg in die Dokumentation geben: Zweck, Zielgruppe, dokumentierter Stand und Leseweg.

<a id="4-zweck-und-zielgruppe"></a>
## 4 Zweck und Zielgruppe

Diese Dokumentation beschreibt die Bewässerung im Aussenbereich 1 des Gartencenters: den Aufbau
des Systems, die Aufgaben seiner Bestandteile und deren Zusammenspiel.

Zielgruppe: die Lehrperson zur Prüfung der Aufgaben 1 bis 4 sowie Mitarbeitende, die den
Anlagenzustand und die getroffenen Entscheide nachvollziehen müssen.

<a id="5-zusammenfassung"></a>
## 5 Zusammenfassung

**Offen:** Je eine Zeile pro Themenbereich, aus der Systembeschreibung zu übernehmen.

- Zweck und Abgrenzung: Offen
- Bestandteile und Beteiligte: Offen
- Wasserweg und Steuerung: Offen
- Automatik und Handbetrieb: Offen
- Protokolle und Beobachtungen: Offen
- Daten und Grenzen: Offen

<a id="6-dokumentierter-stand"></a>
## 6 Dokumentierter Stand

| Datei | Inhalt | Stand |
|---|---|---|
| [20261204_001_Systembeschreibung.md](20261204_001_Systembeschreibung.md) | Aufbau des Systems, Bestandteile, Wasserweg, Steuerung, Automatik und Handbetrieb, Wetteranbindung, Protokolle, Daten und Grenzen | Gerüst |
| [20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md) | Regenvorfall: Beobachtungen, Protokollauszug des Controllers C1, Schlussfolgerungen, offene Fragen | Gerüst |
| [20261204_004_Entscheidungen_ADR-001.md](20261204_004_Entscheidungen_ADR-001.md) | Architekturentscheid zur Wetterregel: Kontext, Möglichkeiten, Entscheid, Begründung, Folgen und Grenzen | Gerüst |

<a id="7-leseweg"></a>
## 7 Leseweg

1. **Einstieg:** Diese README nennt Zweck, Zielgruppe und dokumentierten Stand.
2. **System verstehen:** [20261204_001_Systembeschreibung.md](20261204_001_Systembeschreibung.md) enthält die technischen
   Angaben zum Aufbau und zum Betrieb.
3. **Vorfall nachvollziehen:** [20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md) trennt
   Beobachtungen, Gerätebefehle, Schlussfolgerungen und offene Fragen. Der
   [tatsächliche Protokollauszug des Controllers C1](20261204_003_Berichte_Vorfall-01.md#5-protokollauszug-des-controllers-c1)
   steht dort unverändert im Codeblock.
4. **Entscheid prüfen:** [20261204_004_Entscheidungen_ADR-001.md](20261204_004_Entscheidungen_ADR-001.md) begründet die
   gewählte Wetterregel und benennt ihre Grenzen.

<a id="8-lokal-lesen-und-prüfen"></a>
## 8 Lokal lesen und prüfen

- Die Dateien sind reine Textdateien und lassen sich mit jedem Texteditor öffnen.
- Für die Vorschau eignet sich ein Markdown-fähiger Editor, zum Beispiel Visual Studio Code mit
  der Vorschau-Umschaltung.
- Die Verlinkung zwischen den Dateien ist relativ aufgebaut. Sie funktioniert nur, wenn alle fünf
  Dateien im gleichen Ordner liegen.
- Kontrolle vor der Abgabe: jeden relativen Link in der Vorschau anklicken.

<a id="9-abschluss-abend-1--repository-und-abgabe"></a>
## 9 Abschluss Abend 1 — Repository und Abgabe

> **Status:** lokales Repository mit Remote `origin` vorhanden, erster Commit erfolgt. Offen sind
> die öffentliche Freigabe und der Eintrag der Abgabe-URL. Die Schritte und Befehle sind aus dem
> Arbeitsauftrag übernommen.

1. **Repository erstellen.** Bevorzugt auf GitHub (github.com), alternativ auf GitLab
   (gitlab.com), zum Beispiel mit dem Namen `gardencenter-markdown`. Leer anlegen, ohne
   automatisch erzeugte README, `.gitignore` oder Lizenz.

2. **Repository klonen.** Clone-URL kopieren, `REPOSITORY-URL` ersetzen:

   ```text
   git clone REPOSITORY-URL gardencenter-markdown
   cd gardencenter-markdown
   ```

   Danach die vier Ergebnisdateien und `README.md` direkt in den geklonten Ordner kopieren;
   Unterordner sind nicht nötig.

3. **Dateien committen.** Prüfen, vormerken, Änderungen kontrollieren:

   ```text
   git status
   git add .
   git diff --cached
   ```

   Dann ein gemeinsamer Commit für alle vier Aufgaben:

   ```text
   git commit -m "Dokumentation Gartencenter: Abend 1 abgeschlossen"
   ```

4. **Änderungen pushen.** `HEAD` bezeichnet den aktuellen Branch:

   ```text
   git push -u origin HEAD
   ```

5. **Ergebnis prüfen.** Letzten Commit und Zustand des Arbeitsordners kontrollieren, danach das
   Repository im Browser öffnen und Commit, README und alle verlinkten Dateien prüfen:

   ```text
   git log -1 --oneline
   git status
   ```

**Abgabe:** URL der Startseite des Repositories in das PDF- oder Notizdokument für die Abgabe
eintragen. Ein Link zum Profil genügt nicht. Das Repository muss zugänglich sein, zum Beispiel
öffentlich freigegeben.

<a id="10-selbstkontrolle-aufgabe-2"></a>
## 10 Selbstkontrolle (Aufgabe 2)

- [ ] Die README nennt Zielgruppe, Zweck und dokumentierten Stand.
- [ ] Die README ermöglicht einen schnellen Einstieg, fasst die wichtigsten Informationen zusammen
      und verlinkt ausführliche Details.
- [ ] Der relative Link zur Systembeschreibung funktioniert.
- [ ] Die README erklärt, wie die Dateien lokal gelesen werden und wo weitere Dokumente später zu
      finden sind.
- [ ] Alle Angaben sind nachvollziehbar und belegt.

<a id="11-offene-punkte"></a>
## 11 Offene Punkte

- Alle drei Unterlagen fehlen noch: «Ausgangslage — Systembeschreibung des Gartencenters,
  Aussenbereich 1», «Regenvorfall» und «Vorgaben für die Wetterregel». Ohne sie bleiben die
  Abschnitte in den drei Dokumenten leer.
- Die Kennungen der Bestandteile (insbesondere des Controllers C1) sind aus der Ausgangslage zu
  übernehmen, nicht zu erfinden.
- Die Zusammenfassung oben wird erst nach dem Füllen der Systembeschreibung aussagekräftig.

<a id="12-hinweis-zur-form"></a>
## 12 Hinweis zur Form

Der Arbeitsauftrag verlangt relative Links zwischen README, Systembeschreibung, Bericht und ADR.
Diese Vorgabe steht in Spannung zur internen Regel «keine Verweise und Links in Dokumenten».
Hier gilt der Arbeitsauftrag, weil die Verlinkung Teil der Bewertung ist.

Die Dateien tragen neu ein Datumspräfix (`JJJJMMTT_NNN_Bezeichnung.md`). Der Arbeitsauftrag nennt
sie ohne Präfix (`README.md`, `systembeschreibung.md`, `berichte/vorfall-01.md`,
`entscheidungen/ADR-001.md`). Zuordnung und Inhalt sind unverändert; die schlichte `README.md` im
gleichen Ordner verweist auf `README.md`.

<a id="13-quellen"></a>
## 13 Quellen

- Arbeitsauftrag Abend 1 Markdown: «Bewässerung im Gartencenter», 04. Dezember 2026.
