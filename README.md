# Geostationary In-Orbit Servicing – Mission Analysis (GMAT)
*[Leggi in Italiano](#-italiano)*

Mission analysis and **GMAT** simulation of a LEO-to-GEO orbital rendezvous for Geostationary In-Orbit Servicing (inspired by *MEV-1* and ESA's *RISE*), developed for the **Aerospace Flight Dynamics** course at the **University of Padua** (A.Y. 2025/2026).

### Mission Summary
* **Trajectory:** Equatorial Hohmann transfer ($r_{LEO} = 7200\text{ km} \rightarrow r_{GEO} = 42164.14\text{ km}$) followed by a two-impulse **internal phasing** maneuver to guarantee passive safety.
* **Key Results (GMAT vs. Theory):**
  * **Total $\Delta V$:** $3.83044\text{ km/s}$ (vs. $3.82263\text{ km/s}$ theoretical, $+0.204\%$ error)
  * **Propellant Consumed:** $3639.44\text{ kg}$ (out of $4000\text{ kg}$ initial, $I_{sp} = 300\text{ s}$)
  * **Final Rendezvous State:** Range $\approx 11.6\text{ m}$, relative velocity $\approx -2.64 \times 10^{-9}\text{ km/s}$

### Repository Contents
* `script/` – GMAT mission script (`.script`) with Newton-Raphson differential correctors.
* `docs/` – Full project report in Italian (`.pdf`).
* `results/` – 3D orbit plots, velocity profiles, and fuel consumption graphs.

**Authors:** Giordano Pastorello, Houda El Mahmoudi

---

## 🇮🇹 Italiano

Analisi di missione e simulazione su **GMAT** di un rendezvous orbitale da LEO a GEO per l'**In-Orbit Servicing Geostazionario** (ispirato a *MEV-1* e alla missione ESA *RISE*), realizzato per il corso di **Dinamica del Volo Aerospaziale** dell'**Università degli Studi di Padova** (A.A. 2025/2026).

### Sintesi della Missione
* **Traiettoria:** Trasferimento equatoriale alla Hohmann ($r_{LEO} = 7200\text{ km} \rightarrow r_{GEO} = 42164.14\text{ km}$) seguito da una manovra di **phasing interno** a due impulsi per garantire la sicurezza passiva.
* **Risultati Principali (GMAT vs. Teoria):**
  * **$\Delta V$ Totale:** $3.83044\text{ km/s}$ (contro $3.82263\text{ km/s}$ teorici, scarto $+0.204\%$)
  * **Propellente Consumato:** $3639.44\text{ kg}$ (su $4000\text{ kg}$ iniziali, $I_{sp} = 300\text{ s}$)
  * **Condizioni Finali:** Distanza (Range) $\approx 11.6\text{ m}$, velocità relativa $\approx -2.64 \times 10^{-9}\text{ km/s}$

### Contenuto della Repository
* `script/` – Script della simulazione GMAT (`.script`) con solutori Newton-Raphson.
* `docs/` – Tesina completa del progetto (`.pdf`).
* `results/` – Grafici 3D delle traiettorie, profili di velocità e consumo di propellente.

**Autori:** Giordano Pastorello, Houda El Mahmoudi
```[cite: 1, 4, 6, 7, 10, 11, 12, 13]
