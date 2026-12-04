# Systembeschreibung Gartencenter — Bewässerung Aussenbereich 1

## Inhaltsverzeichnis

- [1 Änderungsprotokoll](#1-änderungsprotokoll)
- [2 Status](#2-status)
- [3 Ziel](#3-ziel)
- [4 Gliederung und Leitfragen](#4-gliederung-und-leitfragen)
- [5 Zweck und Abgrenzung](#5-zweck-und-abgrenzung)
- [6 Bestandteile und Beteiligte](#6-bestandteile-und-beteiligte)
- [7 Wasserweg und Steuerung](#7-wasserweg-und-steuerung)
- [8 Automatik und Handbetrieb](#8-automatik-und-handbetrieb)
- [9 Wetteranbindung und Zeitprogramm](#9-wetteranbindung-und-zeitprogramm)
- [10 Protokolle und Beobachtungen](#10-protokolle-und-beobachtungen)
- [11 Daten und Grenzen](#11-daten-und-grenzen)
- [12 Entscheide](#12-entscheide)
- [13 Quellen](#13-quellen)

<a id="1-änderungsprotokoll"></a>
## 1 Änderungsprotokoll

| Version | Stand | Änderung |
|---|---|---|
| 1.2 | 2026-12-04 | Kapitel Selbstkontrolle ausgelagert; Prüfpunkte stehen nur noch in 20261204_005_Aufgabe_Selbstkontrolle.md. |
| 1.1 | 2026-12-04 | Kapitel Änderungsprotokoll, Ziel und Quellen ergänzt; Inhaltsverzeichnis nachgeführt. |
| 1.0 | 2026-12-04 | Dokument nach Dokument-Standard angelegt. |

<a id="2-status"></a>
## 2 Status

> **Stand:** 04. Dezember 2026 (Gerüst)
>
> **Grundlage:** «Ausgangslage — Systembeschreibung des Gartencenters, Aussenbereich 1» (liegt
> noch nicht vor).
>
> **Bearbeitungsstand:** Gliederung und Leitfragen stehen, die Angaben fehlen. Offene Stellen sind
> als **Offen** gekennzeichnet.

<a id="3-ziel"></a>
## 3 Ziel

Aufbau der Bewässerung im Aussenbereich 1, die Aufgaben ihrer Bestandteile und deren Zusammenspiel nachvollziehbar beschreiben.

<a id="4-gliederung-und-leitfragen"></a>
## 4 Gliederung und Leitfragen

| Thema | Leitfragen | Stand |
|---|---|---|
| Zweck und Abgrenzung | Wozu dient die Bewässerung? Welcher Bereich wird beschrieben, und was gehört nicht dazu? | Offen |
| Bestandteile und Beteiligte | Welche Geräte, Bauteile und Personen kommen vor? Welche Bezeichnungen, Kennungen und Aufgaben haben sie? | Offen |
| Wasserweg und Steuerung | Welchen Weg nimmt das Wasser? Welches Gerät steuert welches andere Bauteil? | Offen |
| Automatik und Handbetrieb | Wann und wie lange läuft die Bewässerung? Wie greifen Mitarbeitende ein, und was gilt danach für die geplanten Läufe? | Offen |
| Wetteranbindung und Zeitprogramm | Welche Wetterangaben werden verwendet, und wie grenzt sich der neue Stand vom bisherigen Zeitprogramm ab? | Offen |
| Protokolle und Beobachtungen | Was wird wo festgehalten? Was belegt ein Gerätebefehl, und was kann nur vor Ort beobachtet werden? | Offen |
| Daten und Grenzen | Welche Daten verarbeitet das System? Welche Messungen und Rückmeldungen fehlen? Welche Aussagen sind deshalb nicht möglich? | Offen |

<a id="5-zweck-und-abgrenzung"></a>
## 5 Zweck und Abgrenzung

**Offen:** Zweck der Bewässerung und die genaue Abgrenzung des beschriebenen Bereichs sind aus
der Ausgangslage zu übernehmen.

<a id="6-bestandteile-und-beteiligte"></a>
## 6 Bestandteile und Beteiligte

**Offen:** Geräteliste mit Bezeichnungen und Kennungen sowie die beteiligten Personen und ihre
Aufgaben fehlen noch. Der Controller wird im Arbeitsauftrag als «C1» bezeichnet; die Kennung ist
zu bestätigen.

<a id="7-wasserweg-und-steuerung"></a>
## 7 Wasserweg und Steuerung

**Offen:** Verlauf des Wasserwegs und die Steuerbeziehungen zwischen den Bauteilen sind aus der
Ausgangslage zu übernehmen.

<a id="8-automatik-und-handbetrieb"></a>
## 8 Automatik und Handbetrieb

**Offen:** Zeitprogramm, Laufzeiten und das Verhalten nach einem manuellen Eingriff fehlen noch.

<a id="9-wetteranbindung-und-zeitprogramm"></a>
## 9 Wetteranbindung und Zeitprogramm

Der neue Stand nach [20261204_004_Entscheidungen_ADR-001.md](20261204_004_Entscheidungen_ADR-001.md) ist hier vom bisherigen
Zeitprogramm klar zu unterscheiden. Drei Punkte sind zu beschreiben:

- **Neue Wetteranbindung — Offen:** welche Wetterangaben woher kommen und ab wann sie gelten.
- **Zusammenspiel mit der Steuerung — Offen:** wann der Controller C1 einen geplanten Lauf
  ausführt, verschiebt oder auslässt.
- **Bisheriges Zeitprogramm — Offen:** welcher Stand vorher galt und was davon unverändert bleibt.

Ohne diese Angaben bleibt die Systembeschreibung auf dem alten Stand; sie ist erst nach dem Füllen
dieses Abschnitts wieder deckungsgleich mit dem ADR.

<a id="10-protokolle-und-beobachtungen"></a>
## 10 Protokolle und Beobachtungen

**Offen:** Art und Ort der Protokollierung sowie die Grenze zwischen belegbaren Gerätebefehlen
und Beobachtungen vor Ort sind zu beschreiben. Siehe auch
[20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md).

<a id="11-daten-und-grenzen"></a>
## 11 Daten und Grenzen

**Offen:** Datenbestand, fehlende Messungen und die daraus folgenden Aussagegrenzen fehlen noch.

<a id="12-entscheide"></a>
## 12 Entscheide

- [20261204_004_Entscheidungen_ADR-001.md](20261204_004_Entscheidungen_ADR-001.md) — Wetterregel für die geplanten Läufe.

Prüfpunkte: `20261204_005_Aufgabe_Selbstkontrolle.md`, Abschnitt Aufgabe 1.

<a id="13-quellen"></a>
## 13 Quellen

- Arbeitsauftrag Abend 1 Markdown: «Bewässerung im Gartencenter», 04. Dezember 2026.
- «Ausgangslage — Systembeschreibung des Gartencenters, Aussenbereich 1» — **liegt noch nicht
  vor**, Inhalte deshalb offen.
