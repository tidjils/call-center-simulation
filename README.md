# 📞 Simulation und Analyse eines medizinischen Callcenters

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tidjils/call-center-simulation/blob/main/notebooks/callcenter_simulation_komplett.ipynb)
![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Daten](https://img.shields.io/badge/Daten-100%25%20synthetisch-green)
![Lizenz](https://img.shields.io/badge/Lizenz-MIT-lightgrey)

Persönliches Lernprojekt: Ein medizinisches Callcenter wird simuliert (Anruf → Empfang → Dossier → Rückruf durch Ärztin/Arzt) und anschliessend mit den gängigsten Data-Science-Methoden analysiert.

> ⚠️ **Wichtiger Hinweis zu den Daten**
> Alle Daten in diesem Projekt sind **vollständig synthetisch** und werden vom Notebook selbst erzeugt. Es wurden **keine Patientendaten** und keine internen Zahlen eines Arbeitgebers verwendet. Die Parameter (Anrufvolumen, Dauer, Personalbesetzung) sind grobe **Annahmen** auf Basis allgemeiner Praxiserfahrung am Empfang und **keine realen Kennzahlen**. Die Ergebnisse gelten für die Simulation, nicht für ein reales Callcenter.

## 🎯 Ziel

Gängige Algorithmen an einem realitätsnahen Fall üben. Weil die Datenmuster selbst eingebaut wurden (Stosszeiten, Personalkurve, unbekannte Patienten), lässt sich prüfen, ob die Modelle die bekannten Zusammenhänge wiederfinden.

## 🧩 Inhalt

Alles steht in einem Notebook: [`notebooks/callcenter_simulation_komplett.ipynb`](notebooks/callcenter_simulation_komplett.ipynb)

| Teil | Inhalt | Methoden |
|---|---|---|
| **1. Simulation** | 90 Tage Anrufe (~166 000), minutengenau | Poisson-Prozess, Warteschlange (FIFO), Abbrüche, Personalkurve |
| **2. Fallstudie** | Warum ist der Morgen kritisch? | KPIs, Heatmap, Nachfrage vs. Kapazität, z-Score, **Erlang C** |
| **3. Prognose** | Anrufvolumen pro Stunde vorhersagen | Zeitreihen, Ridge, Gradient Boosting, chronologische Validierung, Ausreisser-Bereinigung |
| **4. ML-Modelle** | Gesprächsdauer und Abbruchrisiko | Regression, Klassifikation, ROC/AUC, Schwellenwert, Data Leakage |

## 🔎 Zentrale Erkenntnisse (aus der Simulation)

- **Das Problem ist ein zeitlicher Versatz**, nicht zu viele Anrufe insgesamt: Die Nachfrage steigt schon ab 7 Uhr stark, das Team ist aber erst gegen 11 Uhr vollständig. Zwischen 7 und 9 Uhr liegt die Abbruchquote bei rund 40 %.
- **Erlang C** schätzt den Bedarf zu den Stosszeiten am Morgen auf deutlich mehr Personen als in der Simulation im Einsatz (ca. 11 statt 5 um 7 Uhr). Am Nachmittag ist das Team eher überdimensioniert.
- **Der Durchsatz allein sagt nichts über die Auslastung**: Wenige bearbeitete Anrufe pro Stunde können Ruhe oder Überlastung bedeuten. Erst Auslastung und Abbruchquote trennen beides.
- **Prognose**: Die einfache Mittelwertbildung (Wochentag × Stunde) ist eine starke Referenz. Das Bereinigen von Ausreissertagen im Training verbessert Gradient Boosting deutlich (MAE von 14,2 auf 11,4 Anrufe/h).
- **Gesprächsdauer**: Der Patiententyp erklärt ~95 % der Variation (unbekannte Patienten ca. +3,5 min).
- **Abbruchrisiko**: AUC ≈ 0,92. Die wichtigste Variable ist die **Auslastung** (Anrufe pro Agent und Stunde).

## 🚀 Schnellstart

**Option A: Google Colab (empfohlen, ohne Installation)**
1. Auf das Badge **Open in Colab** oben klicken.
2. *Laufzeit → Alle ausführen* (dauert wenige Minuten).
3. Am Ende von Teil 1 wird `centre_appels_simule.xlsx` erzeugt und heruntergeladen.

**Option B: Lokal**
```bash
git clone https://github.com/tidjils/call-center-simulation.git
cd call-center-simulation
pip install -r requirements.txt
jupyter notebook notebooks/callcenter_simulation_komplett.ipynb
```

Die Zellen hängen voneinander ab und müssen **der Reihe nach** ausgeführt werden. Alle Parameter stehen im Block `CONFIG` am Anfang von Teil 1; mit einem anderen Wert und erneutem Ausführen lässt sich eine Sensitivitätsanalyse durchführen. Die Simulation ist über eine feste Zufallsinitialisierung reproduzierbar.

## 🗂️ Projektstruktur

```
call-center-simulation/
├── notebooks/
│   └── callcenter_simulation_komplett.ipynb   # Simulation + Analyse + Modelle
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## 🛠️ Technologien

Python · pandas · NumPy · scikit-learn · matplotlib · openpyxl · Google Colab

## ⚖️ Grenzen

- Die Simulation ist vereinfacht: eine einzige Warteschlange, keine Pausen und keine Nachbearbeitungszeit, keine Unterscheidung einzelner Agents.
- Die Muster wurden selbst eingebaut. Auf echten Daten wären die Modelle weniger eindeutig.
- Erlang C berücksichtigt keine Abbrüche und überschätzt den Personalbedarf leicht.
- Der z-Score kann Saisonspitzen und echte Ausreissertage verwechseln.

## 🔒 Datenschutz

Gesundheitsdaten sind besonders schützenswert (nDSG / DSGVO). Dieses Projekt arbeitet bewusst nur mit synthetischen Daten. Wer es mit realen Daten erweitern möchte, braucht eine ausdrückliche schriftliche Freigabe der verantwortlichen Stelle und eine echte Anonymisierung.

## 🗺️ Mögliche Erweiterungen

- Anomalieerkennung mit Isolation Forest
- Personalplanung per Monte-Carlo-Simulation
- Prognose mit Prophet
- Analyse der Rückrufzeiten (Überlebensanalyse)
- Zusätzliche externe Variablen (Feiertage, Wetter)

## 📄 Lizenz

[MIT](LICENSE)
