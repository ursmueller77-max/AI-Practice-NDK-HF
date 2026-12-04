# ADR-001 — Wetterregel für die geplanten Läufe

## Inhaltsverzeichnis

- [1 Status](#1-status)
- [2 Kontext](#2-kontext)
- [3 Möglichkeiten](#3-möglichkeiten)
- [4 Entscheid](#4-entscheid)
- [5 Begründung](#5-begründung)
- [6 Folgen und Grenzen](#6-folgen-und-grenzen)
- [7 Selbstkontrolle (Aufgabe 4)](#7-selbstkontrolle-aufgabe-4)
- [8 Verweise](#8-verweise)

<a id="1-status"></a>
## 1 Status

> **Stand:** 04. Dezember 2026 (Gerüst)
>
> **Grundlage:** Unterlage «Vorgaben für die Wetterregel», die Ausgangslage und der
> Vorfallbericht [../berichte/20261204_003_Vorfall-01.md](../berichte/20261204_003_Vorfall-01.md). Die Vorgaben liegen noch
> nicht vor.
>
> **Bearbeitungsstand:** Die geforderten Abschnitte stehen. Möglichkeiten, Entscheid und
> Begründung sind noch offen.

<a id="2-kontext"></a>
## 2 Kontext

**Offen:** Welche Wetterangaben stehen zur Verfügung, welche Bestandteile und Abläufe müssen
erhalten bleiben, und ab welchem Datum gilt die Regel? Beobachteter Regen und Prognose sind dabei
auseinanderzuhalten.

**Gültig ab:** Offen

<a id="3-möglichkeiten"></a>
## 3 Möglichkeiten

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

<a id="4-entscheid"></a>
## 4 Entscheid

**Offen:** gewählte Möglichkeit und das Verhalten in den Fällen der Tabelle oben. Dazu die
Bedingungen, unter denen Mitarbeitende eingreifen und was danach für die geplanten Läufe gilt.

<a id="5-begründung"></a>
## 5 Begründung

**Offen:** Begründung anhand von Ausgangslage, Regenvorfall und Vorgaben für die Wetterregel. Die
Grenzen der Wetterangaben sind zu benennen.

<a id="6-folgen-und-grenzen"></a>
## 6 Folgen und Grenzen

**Offen:** Folgen für die Systembeschreibung und den Betrieb, sowie was diese Entscheidung
ausdrücklich nicht umfasst. Zusätzliche automatische Läufe zwischen den beiden festen Terminen
gehören nicht zu dieser Entscheidung.

<a id="7-selbstkontrolle-aufgabe-4"></a>
## 7 Selbstkontrolle (Aufgabe 4)

- [ ] Mindestens zwei sinnvolle Möglichkeiten sind beschrieben, und deine Wahl ist begründet.
- [ ] In deiner Regel berücksichtigst du fehlende oder ungültige Angaben sowie das Eingreifen von
      Mitarbeitenden.
- [ ] Beobachtung und Prognose sind unterscheidbar; die Grenzen der Wetterdaten sind benannt.
- [ ] Der ADR enthält Kontext, Möglichkeiten, Entscheid, Begründung, Folgen und Grenzen.
- [ ] Systembeschreibung und README passen zum dokumentierten Wetterstand.
- [ ] Die relativen Links zwischen Systembeschreibung, Bericht und ADR funktionieren.

<a id="8-verweise"></a>
## 8 Verweise

- Systembeschreibung, Abschnitt Wetteranbindung und Zeitprogramm:
  [../20261204_001_Systembeschreibung.md](../20261204_001_Systembeschreibung.md)
- Vorfallbericht: [../berichte/20261204_003_Vorfall-01.md](../berichte/20261204_003_Vorfall-01.md)
- Einstieg: [../20261204_002_README.md](../20261204_002_README.md)
