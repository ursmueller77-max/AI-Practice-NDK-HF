# Systembeschreibung Gartencenter — Bewässerung Aussenbereich 1

## Inhaltsverzeichnis

- [1 Status](#1-status)
- [2 Gliederung und Leitfragen](#2-gliederung-und-leitfragen)
- [3 Zweck und Abgrenzung](#3-zweck-und-abgrenzung)
- [4 Bestandteile und Beteiligte](#4-bestandteile-und-beteiligte)
- [5 Wasserweg und Steuerung](#5-wasserweg-und-steuerung)
- [6 Automatik und Handbetrieb](#6-automatik-und-handbetrieb)
- [7 Wetteranbindung und Zeitprogramm](#7-wetteranbindung-und-zeitprogramm)
- [8 Protokolle und Beobachtungen](#8-protokolle-und-beobachtungen)
- [9 Daten und Grenzen](#9-daten-und-grenzen)
- [10 Entscheide](#10-entscheide)
- [11 Selbstkontrolle (Aufgabe 1)](#11-selbstkontrolle-aufgabe-1)
- [12 Quellen](#12-quellen)

<a id="1-status"></a>
## 1 Status

> **Stand:** 04. Dezember 2026 (Gerüst)
>
> **Grundlage:** «Ausgangslage — Systembeschreibung des Gartencenters, Aussenbereich 1» (liegt
> noch nicht vor).
>
> **Bearbeitungsstand:** Gliederung und Leitfragen stehen, die Angaben fehlen. Offene Stellen sind
> als **Offen** gekennzeichnet.

<a id="2-gliederung-und-leitfragen"></a>
## 2 Gliederung und Leitfragen

| Thema | Leitfragen | Stand |
|---|---|---|
| 1 Zweck und Abgrenzung | Wozu dient die Bewässerung? Welcher Bereich wird beschrieben, und was gehört nicht dazu? | Offen |
| 2 Bestandteile und Beteiligte | Welche Geräte, Bauteile und Personen kommen vor? Welche Bezeichnungen, Kennungen und Aufgaben haben sie? | Offen |
| 3 Wasserweg und Steuerung | Welchen Weg nimmt das Wasser? Welches Gerät steuert welches andere Bauteil? | Offen |
| 4 Automatik und Handbetrieb | Wann und wie lange läuft die Bewässerung? Wie greifen Mitarbeitende ein, und was gilt danach für die geplanten Läufe? | Offen |
| 5 Wetteranbindung und Zeitprogramm | Welche Wetterangaben werden verwendet, und wie grenzt sich der neue Stand vom bisherigen Zeitprogramm ab? | Offen |
| 6 Protokolle und Beobachtungen | Was wird wo festgehalten? Was belegt ein Gerätebefehl, und was kann nur vor Ort beobachtet werden? | Offen |
| 7 Daten und Grenzen | Welche Daten verarbeitet das System? Welche Messungen und Rückmeldungen fehlen? Welche Aussagen sind deshalb nicht möglich? | Offen |

<a id="3-zweck-und-abgrenzung"></a>
## 3 Zweck und Abgrenzung

**Offen:** Zweck der Bewässerung und die genaue Abgrenzung des beschriebenen Bereichs sind aus
der Ausgangslage zu übernehmen.

<a id="4-bestandteile-und-beteiligte"></a>
## 4 Bestandteile und Beteiligte

**Offen:** Geräteliste mit Bezeichnungen und Kennungen sowie die beteiligten Personen und ihre
Aufgaben fehlen noch. Der Controller wird im Arbeitsauftrag als «C1» bezeichnet; die Kennung ist
zu bestätigen.

<a id="5-wasserweg-und-steuerung"></a>
## 5 Wasserweg und Steuerung

**Offen:** Verlauf des Wasserwegs und die Steuerbeziehungen zwischen den Bauteilen sind aus der
Ausgangslage zu übernehmen.

<a id="6-automatik-und-handbetrieb"></a>
## 6 Automatik und Handbetrieb

**Offen:** Zeitprogramm, Laufzeiten und das Verhalten nach einem manuellen Eingriff fehlen noch.

<a id="7-wetteranbindung-und-zeitprogramm"></a>
## 7 Wetteranbindung und Zeitprogramm

Der neue Stand nach [entscheidungen/20261204_004_ADR-001.md](entscheidungen/20261204_004_ADR-001.md) ist hier vom bisherigen
Zeitprogramm klar zu unterscheiden. Drei Punkte sind zu beschreiben:

- **Neue Wetteranbindung — Offen:** welche Wetterangaben woher kommen und ab wann sie gelten.
- **Zusammenspiel mit der Steuerung — Offen:** wann der Controller C1 einen geplanten Lauf
  ausführt, verschiebt oder auslässt.
- **Bisheriges Zeitprogramm — Offen:** welcher Stand vorher galt und was davon unverändert bleibt.

Ohne diese Angaben bleibt die Systembeschreibung auf dem alten Stand; sie ist erst nach dem Füllen
dieses Abschnitts wieder deckungsgleich mit dem ADR.

<a id="8-protokolle-und-beobachtungen"></a>
## 8 Protokolle und Beobachtungen

**Offen:** Art und Ort der Protokollierung sowie die Grenze zwischen belegbaren Gerätebefehlen
und Beobachtungen vor Ort sind zu beschreiben. Siehe auch
[berichte/20261204_003_Vorfall-01.md](berichte/20261204_003_Vorfall-01.md).

<a id="9-daten-und-grenzen"></a>
## 9 Daten und Grenzen

**Offen:** Datenbestand, fehlende Messungen und die daraus folgenden Aussagegrenzen fehlen noch.

<a id="10-entscheide"></a>
## 10 Entscheide

- [entscheidungen/20261204_004_ADR-001.md](entscheidungen/20261204_004_ADR-001.md) — Wetterregel für die geplanten Läufe.

<a id="11-selbstkontrolle-aufgabe-1"></a>
## 11 Selbstkontrolle (Aufgabe 1)

- [ ] Alle für das Systemverständnis wichtigen Informationen aus dem Prosa-Text sind enthalten.
- [ ] Der Aufbau des Systems, die Aufgaben seiner Bestandteile und deren Zusammenspiel sind klar
      beschrieben – einschliesslich des Wasserwegs, der Steuerung sowie des automatischen und
      manuellen Betriebs.
- [ ] Gerätprotokoll, Beobachtungen und Grenzen der vorhandenen Daten sind klar unterscheidbar.
- [ ] Dokumentstand, Zahlen, Zeiten und Kennungen stimmen mit der Quelle überein.
- [ ] Die Beschreibung enthält keine erfundenen Funktionen oder Aussagen ohne Belege.
- [ ] Die Markdown-Vorschau ist übersichtlich und gut lesbar.

<a id="12-quellen"></a>
## 12 Quellen

- Arbeitsauftrag Abend 1 Markdown: «Bewässerung im Gartencenter», 04. Dezember 2026.
- «Ausgangslage — Systembeschreibung des Gartencenters, Aussenbereich 1» — **liegt noch nicht
  vor**, Inhalte deshalb offen.
