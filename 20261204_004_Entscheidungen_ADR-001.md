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
- [9 Verweise](#9-verweise)
- [10 Quellen](#10-quellen)

<a id="1-änderungsprotokoll"></a>
## 1 Änderungsprotokoll

| Version | Stand | Änderung |
|---|---|---|
| 1.8 | 2026-12-10 | Quellenangaben mit Seitenzahlen ergänzt. |
| 1.7 | 2026-12-10 | Vermerk bei fehlenden Wetterangaben der verantwortlichen Person zugeordnet. |
| 1.6 | 2026-12-10 | Verschiebung nur beim Abendlauf zugelassen; Morgenlauf bleibt auf 06:00 Uhr. |




<a id="2-status"></a>
## 2 Status

> **Stand:** 10. Dezember 2026
>
> **Grundlage:** «Vorgaben für die Wetterregel — Entscheidungsrahmen 01» vom 21. Oktober 2026, die
> Ausgangslage vom 12. Oktober 2026 und der Vorfallbericht
> [20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md) vom 20. Oktober 2026.
>
> **Status des Entscheids:** angenommen. Die Leitung des Aussenbereichs (A1) übernimmt die Regel ab
> dem 21. Oktober 2026.

<a id="3-ziel"></a>
## 3 Ziel

Die Wetterregel für die geplanten Läufe als Architekturentscheid festhalten und begründen.

<a id="4-kontext"></a>
## 4 Kontext

Die Bewässerung im Aussenbereich (A1) lief bisher starr zu den Terminen 06:00 Uhr und 18:00 Uhr, je
zehn Minuten, unabhängig vom Wetter. Der Vorfall vom 20. Oktober 2026 zeigt den Fall: Es regnete von
etwa 17:25 bis 17:45 Uhr, um 18:00 Uhr lief die Bewässerung trotzdem, und am Folgemorgen waren
einige geprüfte Töpfe noch auffällig nass.

Der Wetterdienst (M1) kann für den Aussenbereich angebunden werden. Er liefert zwei getrennte
Angaben für die Umgebung von A1: ob in der vergangenen Stunde Regen beobachtet wurde und ob für die
kommende Stunde ein Schauer vorhergesagt ist. Beide Angaben können fehlen oder ungültig sein. Eine
Prognose ist keine Beobachtung, und weder Beobachtung noch Prognose messen die Feuchtigkeit der
einzelnen Töpfe.

Erhalten bleiben müssen die beiden festen Termine, der Wasserweg von Wasseranschluss (W1) über
Ventil (V1) zur Düsengruppe (D1) und die Handtaste am Steuergerät.

**Gültig ab:** 21. Oktober 2026

<a id="5-möglichkeiten"></a>
## 5 Möglichkeiten

Beide Möglichkeiten verwenden die Wetterangaben von M1, unterscheiden sich aber darin, welches
Gewicht die Prognose hat.

- **Möglichkeit A — Beobachtung entscheidet über den Ausfall, Prognose über eine Verschiebung:**
  Der Lauf fällt nur aus, wenn in der vergangenen Stunde Regen beobachtet wurde. Eine reine
  Schauerprognose verschiebt den Lauf einmal um eine Stunde, lässt ihn aber nicht ausfallen.
- **Möglichkeit B — eine Schauerprognose lässt den Lauf ausfallen:** Beobachteter Regen und
  vorhergesagter Schauer werden gleich behandelt. Bei Prognose wird der Lauf ausgelassen, es wird
  nichts verschoben.

Verhalten des Controllers (C1) in den einzelnen Fällen:

| Fall | Möglichkeit A | Möglichkeit B |
|---|---|---|
| Regen in der vergangenen Stunde beobachtet | Lauf fällt aus, kein Nachholen | Lauf fällt aus, kein Nachholen |
| Nur Schauer prognostiziert | Abendlauf einmal um eine Stunde verschoben, Morgenlauf findet statt | Lauf fällt aus |
| Wetterangabe fehlt | Lauf findet statt, Vermerk im Betriebsjournal | Lauf findet statt, Vermerk im Betriebsjournal |
| Wetterangabe ungültig | Lauf findet statt, Vermerk im Betriebsjournal | Lauf findet statt, Vermerk im Betriebsjournal |
| Verschiebung | einmal, um eine Stunde, nur Abendlauf | keine |

<a id="6-entscheid"></a>
## 6 Entscheid

Gewählt wird **Möglichkeit A**. Ab dem 21. Oktober 2026 gilt für den Aussenbereich (A1):

1. Wurde in der vergangenen Stunde Regen beobachtet, fällt der geplante Lauf aus. Er wird nicht
   nachgeholt.
2. Wurde kein Regen beobachtet, ist aber für die kommende Stunde ein Schauer vorhergesagt, wird der
   Lauf um 18:00 Uhr einmal um eine Stunde auf 19:00 Uhr verschoben und dann ausgeführt. Der Lauf um
   06:00 Uhr findet zum geplanten Termin statt; er wird nicht verschoben, weil 07:00 Uhr im Fenster
   zwischen 06:00 und 18:00 Uhr läge.
3. Fehlt eine Wetterangabe oder ist sie ungültig, findet der Lauf zum geplanten Termin statt. Der
   Ausfall der Angabe wird im Betriebsjournal vermerkt.

**Vermerk bei fehlenden Angaben:** Können die Wetterangaben nicht gelesen werden, trägt die
verantwortliche Person den Ausfall bei der nächsten Begehung ins Betriebsjournal ein, mit Datum,
geplantem Termin und der Angabe «fehlend» oder «ungültig». Der Controller kann diesen Vermerk nicht
erzeugen, weil das Geräteprotokoll keine Wetterangaben enthält.

**Eingriff durch eine Person:** Eine verantwortliche Person greift ein, wenn zwei geplante Termine
hintereinander ohne gültige Wetterangabe verstrichen sind oder wenn Töpfe bei einer Begehung trocken
wirken. Sie startet bei Bedarf einen manuellen Lauf über die Handtaste und hält Anlass und
Beobachtung im Betriebsjournal fest.

Die beiden festen Termine (06:00 und 18:00 Uhr), der Wasserweg und die Handtaste bleiben unverändert.

<a id="7-begründung"></a>
## 7 Begründung

- **Beobachteter Regen ist eine Tatsache, eine Prognose nicht.** Die Vorgabe unterscheidet
  ausdrücklich zwischen beobachtetem Regen und Vorhersage. Nur die Beobachtung rechtfertigt einen
  Ausfall.
- **Der Vorfall vom 20. Oktober stützt Regel 1.** Zwanzig Minuten vor dem Termin hatte es geregnet,
  die Töpfe waren noch nass. Ein Ausfall in diesem Fall verhindert genau die Situation, die den
  Vorfall ausgelöst hat.
- **Die Prognose wird nur beim Abendlauf genutzt.** Eine Verschiebung auf 19:00 Uhr liegt ausserhalb
  des Fensters zwischen 06:00 und 18:00 Uhr. Eine Verschiebung des Morgenlaufs auf 07:00 Uhr würde
  einen zusätzlichen automatischen Lauf in diesem Fenster erzeugen und damit die Vorgabe verletzen.
  Ein verschobener Abendlauf findet noch am selben Tag statt; trifft der Schauer nicht ein, ist die
  Bewässerung nur eine Stunde später.
- **Fehlende Angaben führen zum Lauf.** Bei unklarer Datenlage ist zu wenig Wasser schädlicher als
  ein Lauf zu viel; der Ausfall wird deshalb nur bei belegtem Regen angeordnet. Zusätzlich entsteht
  durch den Vermerk im Betriebsjournal eine Spur für die Leitung.
- **Die Regel bleibt im vorgegebenen Rahmen.** Die festen Termine, der Wasserweg und die Handtaste
  bleiben erhalten; zusätzliche automatische Läufe zwischen 06:00 und 18:00 Uhr werden nicht
  eingeführt.

<a id="8-folgen-und-grenzen"></a>
## 8 Folgen und Grenzen

Folgen für den Betrieb:

- Bei Ausfall oder Verschiebung entsteht kein zusätzlicher Aufwand; der Controller entscheidet.
- Bei fehlenden oder ungültigen Angaben entsteht Protokollaufwand im Betriebsjournal.
- Ein verschobener Lauf findet nur beim Abendlauf statt, um 19:00 Uhr.
- Die Systembeschreibung enthält den neuen Wetterstand; dort ist der bisherige starre Betrieb
  weiterhin beschrieben.

Grenzen dieser Entscheidung:

- Die Wetterangaben gelten für die Umgebung von A1, nicht für die Feuchtigkeit der einzelnen Töpfe.
- Es gibt keine Bodenfeuchte- und keine Temperatursensoren; trockene Töpfe erkennt das System nicht.
- Eine Prognose kann falsch sein. Fällt ein Lauf wegen Regen aus, obwohl die Töpfe trocken geblieben
  wären, wird das nicht erkannt.
- Es wird keine Wassermenge gemessen. Ob die Regel Wasser spart oder Pflanzen schützt, ist nicht
  gemessen und bleibt offen.
- Nicht Gegenstand dieses Entscheids: zusätzliche automatische Läufe zwischen 06:00 und 18:00 Uhr,
  eine Bewässerung nach Bedarf einzelner Pflanzen und Änderungen am Wasserweg.

<a id="9-verweise"></a>
## 9 Verweise

- Systembeschreibung, Abschnitt Wetteranbindung und Zeitprogramm:
  [20261204_001_Systembeschreibung.md](20261204_001_Systembeschreibung.md)
- Vorfallbericht: [20261204_003_Berichte_Vorfall-01.md](20261204_003_Berichte_Vorfall-01.md)
- Einstieg: [README.md](README.md)

Prüfpunkte: `20261204_005_Aufgabe_Selbstkontrolle.md`, Abschnitt Aufgabe 4.

<a id="10-quellen"></a>
## 10 Quellen

- «Vorgaben für die Wetterregel — Entscheidungsrahmen 01», 21. Oktober 2026, Leitung des
  Aussenbereichs 1, Seite 1.
- «Ausgangslage — Systembeschreibung des Gartencenters, Aussenbereich 1», 12. Oktober 2026,
  Seiten 1–2.
- «Vorfallnotiz 01 — Bewässerung nach Regen», 20. Oktober 2026, Seite 1, mit Protokollauszug
  des Controllers (C1).
- Arbeitsauftrag Abend 1 Markdown: «Bewässerung im Gartencenter», 04. Dezember 2026,
  Seiten 5–6.
