# Dow Jones: Clustering nach Korrelation

**Frage:** Welche der 30 Dow-Titel bewegen sich gemeinsam, und welche ergänzen sich in einem Portfolio?

## Ablauf

1. Bereinigte Schlusskurse mit `yfinance` laden (1 Jahr)
2. Tagesrenditen berechnen
3. 30×30-Korrelationsmatrix erstellen
4. Titel mit `KMeans` anhand ihres Korrelationsmusters in 4 Gruppen teilen
5. Heatmap nach Clustern sortieren
6. Stabilitätstest mit 3 Jahren Daten

## Ergebnis: 1 Jahr

| Gruppe | Titel |
|---|---|
| Wachstum / Kapitalmarkt | AMZN, CAT, CSCO, GOOGL, GS, NVDA |
| Defensive | AMGN, JNJ, KO, MCD, MRK, PG, TRV, WMT |
| Breite Konjunktur | AAPL, AXP, BA, DIS, HD, HON, JPM, MMM, NKE, SHW, V |
| Restgruppe (kaum Zusammenhang) | CRM, CVX, IBM, MSFT, UNH |

## Ergebnis: 3 Jahre

| Gruppe | Titel |
|---|---|
| Defensive | AMGN, CVX, JNJ, KO, MCD, MRK, PG, TRV, UNH, WMT |
| Finanzen / Zyklik | AXP, BA, CAT, CSCO, GS, JPM |
| Breiter Markt | AAPL, DIS, HD, HON, IBM, MMM, NKE, SHW, V |
| Tech | AMZN, CRM, GOOGL, MSFT, NVDA |

Die Gruppennamen sind eine nachträgliche Interpretation. Der Algorithmus kennt keine Sektoren.

## Erkenntnisse

- **Defensive sind stabil:** Alle 8 Titel aus dem 1-Jahres-Fenster bleiben auch über 3 Jahre zusammen.
- **Wachstum ist instabil:** Die Gruppe teilt sich in Tech (AMZN, GOOGL, NVDA) und Finanzen/Zyklik (CAT, CSCO, GS).
- **Diversifikation:** Defensive und Tech bewegen sich weitgehend unabhängig. KO/NVDA liegt in beiden Fenstern bei etwa -0,26.
- **Gleicher Sektor heißt nicht Gleichlauf:** KO/PG liegt bei rund 0,58.

## Ausführen

```bash
pip install yfinance pandas scikit-learn matplotlib seaborn
```

## Grenzen

- Das 1-Jahres-Fenster ist im 3-Jahres-Fenster enthalten, der Stabilitätstest ist also nicht unabhängig.
- Heutige Indexzusammensetzung, rückwirkend angewendet.
- Die Zahl der Cluster (4) ist vorgegeben.
- `KMeans` ist hier eine Näherung; hierarchisches Clustering wäre die übliche Alternative.
- Korrelationen können in Stressphasen deutlich steigen.
- Rollierende Zeitfenster: Bei späterer Ausführung weichen die Ergebnisse ab. Stand der Daten: Ende Dezember 2026.

---

*Lernprojekt, keine Anlageberatung. Datenquelle: Yahoo Finance über `yfinance`.*
