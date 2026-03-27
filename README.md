# 🚴 SmartFood Delivery — Mini IA per Consegne Intelligenti

> Parte del progetto **RiseVet Corso IA** — Modulo: Machine Learning Applicato

---

## 📌 Descrizione

**SmartFood Delivery** è un progetto didattico che simula un sistema di intelligenza artificiale per la stima dei tempi di consegna di un servizio food delivery.

Il modello analizza 5 fattori chiave (complessità dell'ordine, carico della cucina, distanza, traffico e condizioni meteo) e stima in minuti il tempo di consegna. L'obiettivo è comprendere il flusso completo di un progetto ML: dalla generazione dei dati, all'analisi esplorativa, fino alla valutazione del modello e alla simulazione in tempo reale.

---

## 🎯 Obiettivi Didattici

- Generare un dataset sintetico realistico con `numpy`
- Visualizzare i dati con grafici EDA usando `matplotlib`
- Addestrare un modello **Random Forest Regressor** con `scikit-learn`
- Valutare le performance con **MAE** e **R²**
- Simulare predizioni su nuovi ordini

---

## 🗂️ Struttura del Progetto

```
smartfood_delivery/
│
├── smartfood.py               # Script principale
├── smartfood_grafico.png      # Grafico EDA (basso vs alto per fattore)
├── smartfood_risultati.png    # Scatter plot Reale vs Predetto
└── README.md                  # Questo file
```

---

## ⚙️ Requisiti

| Libreria | Versione consigliata |
|---|---|
| Python | ≥ 3.9 |
| numpy | ≥ 1.24 |
| pandas | ≥ 2.0 |
| matplotlib | ≥ 3.7 |
| scikit-learn | ≥ 1.3 |

Installa le dipendenze con:

```bash
pip install numpy pandas matplotlib scikit-learn
```

---

## 🚀 Come Eseguire

```bash
python smartfood.py
```

Lo script esegue in sequenza:

1. Generazione del dataset (300 ordini simulati)
2. Stampa delle statistiche principali
3. Creazione e salvataggio del grafico EDA
4. Addestramento del modello Random Forest
5. Stampa delle metriche di valutazione
6. Creazione e salvataggio del grafico Reale vs Predetto
7. Simulazione su 3 nuovi ordini di esempio

---

## 📊 Dataset

Il dataset viene generato sinteticamente con `np.random.seed(2024)` per garantire la riproducibilità.

| Feature | Tipo | Range | Descrizione |
|---|---|---|---|
| `complessita` | float | 1 – 10 | Complessità dell'ordine |
| `carico` | float | 1 – 10 | Carico della cucina |
| `distanza` | float | 0.5 – 12 km | Distanza di consegna |
| `traffico` | float | 1 – 10 | Livello di traffico |
| `pioggia` | int | 0 / 1 | Condizioni meteo (70% sereno, 30% pioggia) |
| `tempo_min` | float | 8 – 100 min | **Target** — tempo di consegna stimato |

La variabile target è generata con una formula deterministica più rumore gaussiano, e clippata tra 8 e 100 minuti.

---

## 🤖 Modello ML

**Algoritmo:** `RandomForestRegressor`

| Iperparametro | Valore |
|---|---|
| `n_estimators` | 50 |
| `random_state` | 42 |
| Split train/test | 80% / 20% |

**Metriche di valutazione:**
- **MAE** (Mean Absolute Error) — errore medio in minuti
- **R²** — proporzione di varianza spiegata (1.0 = predizione perfetta)

---

## 📈 Output Grafici

### `smartfood_grafico.png` — Analisi EDA
Confronto del tempo medio di consegna tra valori **bassi** (sotto la mediana) e **alti** (sopra la mediana) per ciascun fattore. Permette di visualizzare l'impatto relativo di ogni variabile.

### `smartfood_risultati.png` — Reale vs Predetto
Scatter plot che mette a confronto i tempi reali con quelli predetti dal modello. La linea rossa tratteggiata rappresenta la predizione perfetta. I punti vicini alla linea indicano alta accuratezza.

---

## 🧪 Simulatore

Alla fine dello script vengono testati 3 ordini di esempio:

| Ristorante | Scenario |
|---|---|
| Sushi | Pioggia + alto traffico |
| Burger Express | Condizioni ottimali |
| Pizza Roma | Scenario medio |

Ogni ordine viene classificato come **VELOCE** (≤ 25 min), **NORMALE** (≤ 45 min) o **LENTO** (> 45 min).

---

## 📚 Contesto Didattico

Questo script fa parte del **Corso IA — RiseVet**, un percorso formativo sull'intelligenza artificiale applicata. Il progetto SmartFood Delivery è strutturato come un quiz interattivo: gli studenti completano i blocchi di codice mancanti scegliendo tra le opzioni fornite, imparando così i concetti fondamentali di:

- `numpy.random` per la generazione di dati
- `pandas` per l'analisi statistica
- `matplotlib` per la visualizzazione
- `scikit-learn` per il machine learning

---

## 👤 TEAM
- mattia cucè
- achraf faris
- irrera kevin
- elia palermo
- alessio scandurra

---

*Ultimo aggiornamento: 2024*
