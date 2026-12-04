# ADR-001 — Wetterregel für die geplanten Läufe

## Inhaltsverzeichnis

- [1 Änderungsprotokoll](#1-änderungsprotokoll)
- [2 Status](#2-status)
- [3 Ziel](#3-ziel)
- [4 Kontext](#4-kontext)
- [5 Möglichkeiten](#5-möglichkeiten)
- [6 Entscheid](#6-entscheid)
- [7 Begründung](#7-begründung)
- [8 Folgen und Grenzen](#8-folgen-und-grenzen)
- [9 Selbstkontrolle (Aufgabe 4)](#9-selbstkontrolle-aufgabe-4)
- [10 Verweise](#10-verweise)
- [11 Quellen](#11-quellen)

<a id="1-änderungsprotokoll"></a>
## 1 Änderungsprotokoll

| Version | Stand | Änderung |
|---|---|---|
| 1.1 | 2026-12-04 | Kapitel Änderungsprotokoll, Ziel und Quellen ergänzt; Inhaltsverzeichnis nachgeführt. |
| 1.0 | 2026-12-04 | Dokument nach Dokument-Standard angelegt. |

<a id="2-status"></a>
## 2 Status

> **Stand:** 04. Dezember 2026 (Gerüst)
>
> **Grundlage:** Unterlage «Vorgaben für die Wetterregel», die Ausgangslage und der
> Vorfallbericht [20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md). Die Vorgaben liegen noch
> nicht vor.
>
> **Bearbeitungsstand:** Die geforderten Abschnitte stehen. Möglichkeiten, Entscheid und
> Begründung sind noch offen.

<a id="3-ziel"></a>
## 3 Ziel

Die Wetterregel für die geplanten Läufe als Architekturentscheid festhalten und begründen.

<a id="4-kontext"></a>
## 4 Kontext

**Offen:** Welche Wetterangaben stehen zur Verfügung, welche Bestandteile und Abläufe müssen
erhalten bleiben, und ab welchem Datum gilt die Regel? Beobachteter Regen und Prognose sind dabei
auseinanderzuhalten.

**Gültig ab:** Offen

<a id="5-möglichkeiten"></a>
## 5 Möglichkeiten

Mindestens zwei Möglichkeiten sind zu beschreiben, je mit dem Verhalten des Controllers C1 bei
geplanten Läufen. Die Fälle sind für jede Möglichkeit auszufüllen:

| Fall | Möglichkeit A | Möglichkeit B |
|---|---|---|
| Regen wird gemessen | Offen | Offen |
| Nur Prognose liegt vor | Offen | Offen |
| Wetterangabe fehlt | Offen | Offen |
| Wetterangabe ungültig | Offen | Offen |
| Lauf wird verschoben | Offen | Offen |

- **Möglichkeit A — Offen:** Kurzbeschreibung, Vor- und Nachteile.
- **Möglichkeit B — Offen:** Kurzbeschreibung, Vor- und Nachteile.

<a id="6-entscheid"></a>
## 6 Entscheid

**Offen:** gewählte Möglichkeit und das Verhalten in den Fällen der Tabelle oben. Dazu die
Bedingungen, unter denen Mitarbeitende eingreifen und was danach für die geplanten Läufe gilt.

<a id="7-begründung"></a>
## 7 Begründung

**Offen:** Begründung anhand von Ausgangslage, Regenvorfall und Vorgaben für die Wetterregel. Die
Grenzen der Wetterangaben sind zu benennen.

<a id="8-folgen-und-grenzen"></a>
## 8 Folgen und Grenzen

**Offen:** Folgen für die Systembeschreibung und den Betrieb, sowie was diese Entscheidung
ausdrücklich nicht umfasst. Zusätzliche automatische Läufe zwischen den beiden festen Terminen
gehören nicht zu dieser Entscheidung.

<a id="9-selbstkontrolle-aufgabe-4"></a>
## 9 Selbstkontrolle (Aufgabe 4)

- [ ] Mindestens zwei sinnvolle Möglichkeiten sind beschrieben, und deine Wahl ist begründet.
- [ ] In deiner Regel berücksichtigst du fehlende oder ungültige Angaben sowie das Eingreifen von
      Mitarbeitenden.
- [ ] Beobachtung und Prognose sind unterscheidbar; die Grenzen der Wetterdaten sind benannt.
- [ ] Der ADR enthält Kontext, Möglichkeiten, Entscheid, Begründung, Folgen und Grenzen.
- [ ] Systembeschreibung und README passen zum dokumentierten Wetterstand.
- [ ] Die relativen Links zwischen Systembeschreibung, Bericht und ADR funktionieren.

<a id="10-verweise"></a>
## 10 Verweise

- Systembeschreibung, Abschnitt Wetteranbindung und Zeitprogramm:
  [20261204_001_Systembeschreibung.md](20261204_001_Systembeschreibung.md)
- Vorfallbericht: [20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md)
- Einstieg: [README.md](README.md)

<a id="11-quellen"></a>
## 11 Quellen

- Arbeitsauftrag Abend 1 Markdown: «Bewässerung im Gartencenter», 04. Dezember 2026.
- Unterlage «Vorgaben für die Wetterregel» — **liegt noch nicht vor**.
- Ausgangslage «Systembeschreibung Gartencenter, Aussenbereich 1» — **liegt noch nicht vor**.
- Vorfallbericht «Regenvorfall», Datei 20261204_003_Berichte_Vorfall-01.md.
