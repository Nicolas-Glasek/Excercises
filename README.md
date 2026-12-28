# Excercieses
Praxisübungen zu Python, Quantitative Finance und Machine Learning: Jupyter-Notebooks, mit denen ich Methoden Schritt für Schritt an Marktdaten erarbeite. Lernprojekt, keine Anlageberatung.

# Dow Jones Clustering mit KMeans

Übungsprojekt: Die 30 Titel des Dow Jones werden nach annualisierter Rendite und Volatilität gruppiert. Ziel ist, den Ablauf eines einfachen Machine-Learning-Projekts zu verstehen, nicht eine Handelsstrategie zu bauen.

## Ablauf

1. **Daten laden:** Kurse für 1 Jahr mit `yfinance` (splits- und dividendenbereinigt)
2. **Daten prüfen:** Dimensionen und fehlende Werte
3. **Kennzahlen:** Tagesrenditen, annualisierte Rendite (Mittelwert × 252) und Volatilität (Standardabweichung × √252)
4. **Skalieren:** z-Werte, damit beide Merkmale gleich viel zählen
5. **Clustern:** `KMeans` mit 4 Gruppen (`n_init=10`, `random_state=0`)
6. **Interpretieren:** Gruppenprofile und Streudiagramm

## Ergebnis

Datenfenster: 26.12.2025 bis 24.12.2026 (250 Tagesrenditen)

| Cluster | Einordnung | Ø Rendite | Ø Volatilität | Titel |
|---|---|---|---|---|
| 0 | Defensiver Kern | +18 % | 24 % | AAPL, DIS, HD, HON, JNJ, JPM, KO, MCD, MMM, PG, SHW, TRV, V, WMT |
| 1 | Nachzügler | -11 % | 34 % | AXP, BA, GOOGL, GS, MSFT, NKE, UNH |
| 2 | Hohes Risiko | -9 % | 49 % | CAT, CRM, IBM, NVDA |
| 3 | Gewinner | +41 % | 32 % | AMGN, AMZN, CSCO, CVX, MRK |

## Ausführen

```bash
pip install yfinance pandas scikit-learn matplotlib
```

Danach das Notebook in Jupyter öffnen und alle Zellen ausführen. Da `period="1y"` ein rollierendes Fenster ist, weichen die Ergebnisse bei späterer Ausführung ab.

## Grenzen

- Nur zwei Merkmale; Korrelationen, Sektoren und Bewertung bleiben unberücksichtigt.
- Gleicher Cluster bedeutet nicht gleiches Verhalten im Portfolio.
- Die Gruppen beschreiben die Vergangenheit und sind keine Prognose.
- Die Zahl der Cluster (4) ist gesetzt und noch nicht auf Stabilität getestet.
- Heutige Indexzusammensetzung, rückwirkend angewendet.

## Nächster Schritt

Clustering nach Korrelation der Tagesrenditen, um Klumpenrisiken sichtbar zu machen.

---

*Lernprojekt, keine Anlageberatung. Datenquelle: Yahoo Finance über `yfinance`. Idee angelehnt an einen Newsletter von PyQuant News.*
