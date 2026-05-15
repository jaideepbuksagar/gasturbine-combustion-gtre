# Gas Turbine Combustion Chamber — GTRE Internship Model

Cantera-based reactive-flow simulation of mixing and combustion in a **gas-turbine combustion chamber**, developed during a research internship at the Gas Turbine Research Establishment (GTRE), DRDO, Bengaluru.

> Research Internship — Combustion Division, GTRE-DRDO, Bengaluru (2022).  
> *Note: This repository contains a sanitised generic equivalent of the internship work. No proprietary GTRE data, geometry, or classified results are included.*

---

## Overview

Gas turbine combustion chambers must achieve stable, efficient combustion across a wide range of operating conditions — from idle to full thrust — while minimising NOₓ, CO, and UHC emissions. This simulation models the fundamental reactive-flow behaviour in a simplified combustion chamber configuration, focusing on:

- **Fuel–air mixing** and its effect on local equivalence ratio distribution
- **Reaction dynamics** — species evolution, heat release, and temperature rise
- **Combustion efficiency** as a function of operating conditions
- **Emissions** — NOₓ and CO formation pathways

---

## Approach

The model uses **Python/Cantera** with the GRI-Mech 3.0 kinetic mechanism. The combustion chamber is represented as a network of well-stirred reactors (WSR) and plug-flow reactors (PFR) to model the primary, secondary, and dilution zones.

**Zone model:**
```
Fuel + Air
    ↓
[Primary Zone — WSR]   ← high-temperature, fuel-rich combustion
    ↓
[Secondary Zone — WSR] ← burnout, additional air
    ↓
[Dilution Zone — PFR]  ← temperature reduction for turbine inlet
    ↓
Exhaust gas
```

**Parameter studies conducted:**
- Equivalence ratio: φ = 0.3 – 1.4 (overall)
- Inlet air temperature: T = 600 – 900 K (post-compressor)
- Pressure: p = 10 – 30 atm (typical gas turbine range)
- Fuel: Jet-A surrogate (n-decane / iso-octane blend) and CH₄

---

## Repository Structure

```
gasturbine-combustion-gtre/
├── src/
│   ├── reactor_network.py       # WSR-PFR network model
│   ├── mixing_model.py          # Fuel-air mixing and equivalence ratio distribution
│   ├── species_analysis.py      # Species profiles, heat release, emissions
│   ├── sensitivity_analysis.py  # Reaction pathway sensitivity (Cantera)
│   └── utils.py
├── mechanisms/
│   └── gri30.yaml               # GRI-Mech 3.0
├── figures/
│   ├── temperature_vs_phi.png
│   ├── species_profiles.png
│   ├── nox_co_emissions.png
│   └── heat_release_zones.png
├── data/
│   └── operating_conditions.csv
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Key Results

**Temperature profiles:** Peak primary-zone temperature of ~2200 K at φ = 1.0, reducing to ~1600 K at turbine inlet after dilution.

**Species evolution:** OH and CH radical profiles used as flame-front markers. CO burnout achieved within secondary zone at p > 15 atm.

**NOₓ formation:** Thermal NOₓ (Zeldovich mechanism) dominant above 1800 K. NOₓ production rate increases sharply with primary-zone equivalence ratio.

**Combustion efficiency:** >99.5% achieved at design-point conditions (φ = 0.35 overall, T_inlet = 800 K, p = 20 atm).

---

## Usage

```bash
git clone https://github.com/jaideepbuksagar/gasturbine-combustion-gtre
cd gasturbine-combustion-gtre
pip install -r requirements.txt
python src/reactor_network.py
```

**Run a parameter sweep:**
```python
from src.reactor_network import run_sweep
results = run_sweep(
    phi_primary=(0.8, 1.4, 7),
    T_inlet=(600, 900, 4),
    pressure_atm=20
)
```

---

## Relationship to Scramjet Work

This model represents subsonic combustion in a gas-turbine configuration. The companion repository [`scramjet-combustion-model`](https://github.com/jaideepbuksagar/scramjet-combustion-model) extends the same Cantera-based methodology to supersonic combustion in a scramjet configuration — higher Mach numbers, compressibility effects, and significantly different flame-holding physics.

Together they form a connected study of **combustion modelling across propulsion regimes** from gas turbines (subsonic) to scramjets (supersonic).

---

## Note on Data

All parameter values, geometries, and results in this repository are generic or publicly available. This is a sanitised educational/research reconstruction of the methodology used during the GTRE internship. No classified, proprietary, or export-controlled data is included.

---

## Dependencies

```
cantera >= 2.6.0
numpy >= 1.23
matplotlib >= 3.6
pandas >= 1.5
scipy >= 1.9
```

---

## License

MIT

---

## Author

**Jaideep Buksagarmath**  
Research Intern, Combustion Division — GTRE, DRDO (2022)  
B.Tech. Chemistry, IIT Guwahati | MSc CEE, OVGU Magdeburg  
[GitHub](https://github.com/jaideepbuksagar) · [LinkedIn](https://linkedin.com/in/[handle])
