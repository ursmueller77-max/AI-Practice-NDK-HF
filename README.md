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
- [10 Offene Punkte](#10-offene-punkte)
- [11 Hinweis zur Form](#11-hinweis-zur-form)
- [12 Quellen](#12-quellen)

<a id="1-änderungsprotokoll"></a>
## 1 Änderungsprotokoll

| Version | Stand | Änderung |
|---|---|---|
| 1.3 | 2026-12-10 | Zusammenfassung aus der Systembeschreibung ergänzt; dokumentierter Stand nachgeführt; offene Punkte aktualisiert. |
| 1.2 | 2026-12-04 | Kapitel Selbstkontrolle ausgelagert; Prüfpunkte stehen nur noch in 20261204_005_Aufgabe_Selbstkontrolle.md. |

<a id="2-status"></a>
## 2 Status

> **Dokumentierter Stand:** 10. Dezember 2026
>
> **Bearbeitungsstand:** Alle Dokumente sind inhaltlich aus den Unterlagen erstellt. Das Repository
> ist öffentlich erreichbar und enthält alle Commits.
>
> **Noch zu tun:** Kästchen der Selbstkontrolle prüfen, Abgabe-URL eintragen.

<a id="3-ziel"></a>
## 3 Ziel

Einen schnellen Einstieg in die Dokumentation geben: Zweck, Zielgruppe, dokumentierter Stand und
Leseweg.

<a id="4-zweck-und-zielgruppe"></a>
## 4 Zweck und Zielgruppe

Diese Dokumentation beschreibt die Bewässerung im Aussenbereich 1 des Gartencenters: den Aufbau des
Systems, die Aufgaben seiner Bestandteile und deren Zusammenspiel, den Regenvorfall vom 20. Oktober
2026 und die Wetterregel, die daraus entstanden ist.

Zielgruppe: die Lehrperson zur Prüfung der Aufgaben 1 bis 4 sowie Mitarbeitende, die den
Anlagenzustand und die getroffenen Entscheide nachvollziehen müssen.

<a id="5-zusammenfassung"></a>
## 5 Zusammenfassung

- **Zweck und Abgrenzung:** Rund 180 Topfpflanzen stehen im Freien und werden zweimal täglich
  bewässert, ohne unnötigen Wasserverbrauch und ohne dass Töpfe über längere Zeit nass bleiben.
  Beschrieben ist nur der Aussenbereich (A1); andere Verkaufsflächen werden getrennt betreut.
- **Bestandteile und Beteiligte:** Wasseranschluss (W1), Ventil (V1), Düsengruppe (D1), Controller
  (C1), seit dem 21. Oktober 2026 der Wetterdienst (M1); beteiligt sind Verkaufsteam,
  verantwortliche Person am Steuergerät und die Leitung des Aussenbereichs.
- **Wasserweg und Steuerung:** W1 → V1 → D1, bodennahe Mikrosprühdüsen auf das Substrat; C1 sendet
  Öffnungs- und Schliessbefehl an V1. Ein Befehl belegt den Befehl, nicht den Wasseraustritt.
- **Automatik und Handbetrieb:** täglich 06:00 und 18:00 Uhr, je zehn Minuten; die Handtaste erlaubt
  manuelle Läufe und verändert die geplanten Termine nicht.
- **Wetteranbindung:** M1 liefert Regenbeobachtung der vergangenen und Schauerprognose für die
  kommende Stunde. Bei beobachtetem Regen fällt der Lauf aus, bei blosser Prognose wird er einmal um
  eine Stunde verschoben, bei fehlenden Angaben findet er statt.
- **Protokolle und Beobachtungen:** Das Geräteprotokoll hält Datum, Uhrzeit und Betriebsart jedes
  Befehls fest, keine Wassermenge. Beobachtungen stehen handschriftlich im Betriebsjournal.
- **Daten und Grenzen:** Keine Bodenfeuchte- und Temperaturmessung, keine Rückmeldung aus (D1). Ob
  die Wetterregel Wasser spart oder Pflanzen schützt, ist nicht gemessen.

<a id="6-dokumentierter-stand"></a>
## 6 Dokumentierter Stand

| Datei | Inhalt | Stand |
|---|---|---|
| [20261204_001_Systembeschreibung.md](20261204_001_Systembeschreibung.md) | Aufbau des Systems, Bestandteile, Wasserweg, Steuerung, Automatik und Handbetrieb, Wetteranbindung, Protokolle, Daten und Grenzen | erstellt |
| [20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md) | Regenvorfall: Beobachtungen, Protokollauszug des Controllers C1, Schlussfolgerungen, offene Fragen | erstellt |
| [20261204_004_Entscheidungen_ADR-001.md](20261204_004_Entscheidungen_ADR-001.md) | Architekturentscheid zur Wetterregel: Kontext, Möglichkeiten, Entscheid, Begründung, Folgen und Grenzen | erstellt |
| [20261204_005_Aufgabe_Selbstkontrolle.md](20261204_005_Aufgabe_Selbstkontrolle.md) | Prüfpunkte aller vier Aufgaben und der Abgabe als eine Liste | erstellt |

<a id="7-leseweg"></a>
## 7 Leseweg

1. **Einstieg:** Diese README nennt Zweck, Zielgruppe und dokumentierten Stand.
2. **System verstehen:** [20261204_001_Systembeschreibung.md](20261204_001_Systembeschreibung.md)
   enthält die technischen Angaben zum Aufbau und zum Betrieb.
3. **Vorfall nachvollziehen:** [20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md)
   trennt Beobachtungen, Gerätebefehle, Schlussfolgerungen und offene Fragen. Der
   [tatsächliche Protokollauszug des Controllers C1](20261204_003_Berichte_Vorfall-01.md#5-protokollauszug-des-controllers-c1)
   steht dort unverändert im Codeblock.
4. **Entscheid prüfen:** [20261204_004_Entscheidungen_ADR-001.md](20261204_004_Entscheidungen_ADR-001.md)
   begründet die gewählte Wetterregel und benennt ihre Grenzen.
5. **Prüfen vor der Abgabe:** [20261204_005_Aufgabe_Selbstkontrolle.md](20261204_005_Aufgabe_Selbstkontrolle.md)
   führt die Prüfpunkte aller Aufgaben.

<a id="8-lokal-lesen-und-prüfen"></a>
## 8 Lokal lesen und prüfen

- Die Dateien sind reine Textdateien und lassen sich mit jedem Texteditor öffnen.
- Für die Vorschau eignet sich ein Markdown-fähiger Editor, zum Beispiel Visual Studio Code mit der
  Vorschau-Umschaltung.
- Die Verlinkung zwischen den Dateien ist relativ aufgebaut. Sie funktioniert nur, wenn alle fünf
  Dateien im gleichen Ordner liegen.
- Kontrolle vor der Abgabe: jeden relativen Link in der Vorschau anklicken.

<a id="9-abschluss-abend-1--repository-und-abgabe"></a>
## 9 Abschluss Abend 1 — Repository und Abgabe

> **Status:** Das Repository ist öffentlich erreichbar, alle Commits sind gepusht. Offen ist nur der
> Eintrag der Abgabe-URL.

1. **Repository erstellen.** Bevorzugt auf GitHub (github.com), alternativ auf GitLab (gitlab.com),
   zum Beispiel mit dem Namen `gardencenter-markdown`. Leer anlegen, ohne automatisch erzeugte
   README, `.gitignore` oder Lizenz.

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

Prüfpunkte: `20261204_005_Aufgabe_Selbstkontrolle.md`, Abschnitt Aufgabe 2.

<a id="10-offene-punkte"></a>
## 10 Offene Punkte

- Die Wirkung der Wetterregel ist nicht gemessen: ob sie Wasser spart oder Pflanzen schützt, ist
  offen.
- Die Vorfallnotiz nennt weder Regenmenge noch Wassermenge; ein Pflanzenschaden wurde nicht
  untersucht.
- Die Kästchen in `20261204_005_Aufgabe_Selbstkontrolle.md` sind zu prüfen und abzuhaken.
- Die URL der Repository-Startseite ist in das Abgabedokument einzutragen.

<a id="11-hinweis-zur-form"></a>
## 11 Hinweis zur Form

Der Arbeitsauftrag verlangt relative Links zwischen README, Systembeschreibung, Bericht und ADR.
Diese Vorgabe steht in Spannung zur internen Regel «keine Verweise und Links in Dokumenten». Hier
gilt der Arbeitsauftrag, weil die Verlinkung Teil der Bewertung ist.

Die Dokumente tragen ein Datumspräfix (`JJJJMMTT_NNN_Bezeichnung.md`). Der Arbeitsauftrag nennt sie
ohne Präfix (`README.md`, `systembeschreibung.md`, `berichte/vorfall-01.md`,
`entscheidungen/ADR-001.md`). Zuordnung und Inhalt sind unverändert; `README.md` bleibt als Einstieg
ohne Präfix.

<a id="12-quellen"></a>
## 12 Quellen

- «Ausgangslage — Systembeschreibung des Gartencenters, Aussenbereich 1», 12. Oktober 2026.
- «Vorgangsnotiz 01 — Bewässerung nach Regen», 20. Oktober 2026.
- «Vorgaben für die Wetterregel — Entscheidungsrahmen 01», 21. Oktober 2026.
- Arbeitsauftrag Abend 1 Markdown: «Bewässerung im Gartencenter», 04. Dezember 2026.
