🇬🇧 English | [🇻🇳 Tiếng Việt](README.vi.md)
# SAGIN-UAV-NOMA Simulation Project

A Monte Carlo simulation and performance analysis framework for **Space-Air-Ground Integrated Networks (SAGIN)** assisted by **UAV Relays** and **Non-Orthogonal Multiple Access (NOMA)**.

This repository provides theoretical derivations (**Closed-form** and **High-SNR Asymptotic** expressions) validated against **Monte Carlo** simulations across **7 evaluation scenarios** focusing on Outage Probability (OP).

---

## System Overview

- **Network Architecture:** A high-altitude source/satellite ($\text{S}$) communicates with two ground users ($\text{D}_1$: far user, $\text{D}_2$: near user) via $N$ Decode-and-Forward (DF) UAV relays ($\text{U}_1, \dots, \text{U}_N$).
- **Relay Selection:** Best-UAV relay selection (`src/noma/select_best_uav.m`) to maximize end-to-end link performance.
- **Multiple Access:** Downlink NOMA with Successive Interference Cancellation (SIC) at the near user ($\text{D}_2$).
- **Channel Model:** Independent Rayleigh fading with distance-dependent path-loss ($\lambda = d^{-\nu}$).
- **Performance Metric:** Outage Probability (OP) for both $\text{D}_1$ and $\text{D}_2$.
<p align="center">
  <img src="figures/System_Model.drawio.png" alt="System model of the UAV-assisted NOMA SAGIN" width="600">
  <br>
  <em>Figure 1: System model — Satellite S, N UAV relays, and two ground users D<sub>1</sub>, D<sub>2</sub>.</em>
</p>

---

## Default Simulation Parameters

| Parameter | Symbol | Default Value |
| :--- | :---: | :---: |
| Power allocation coefficients | $\alpha_1, \alpha_2$ | $0.75, \; 0.25$ |
| Target data rates | $R_1, R_2$ | $0.8, \; 1.5\text{ bps/Hz}$ |
| Number of UAV relays | $N$ | $\{1, 2, 4, 8\}$ |
| Transmit SNR range | $\text{SNR}$ | $0\text{ to }40\text{ dB}$ |
| Normalized heights ($\text{S}$, UAV) | $h_\text{S}, h_\text{U}$ | $3.0, \; 0.4$ |
| Path-loss exponents ($\text{S} - \text{U}$, $\text{U} - \text{D}$, $\text{S} - \text{D}$) | $\nu_\text{SU}, \nu_\text{UD}, \nu_\text{SD}$ | $2.0, \; 3.0, \; 3.5$ |
| Monte Carlo trials | $N_{\text{trials}}$ | $10^6$ |

---

## Simulation Scenarios

| Scenario | Script | Description |
| :---: | :--- | :--- |
| **1** | [`simulations/sim1_op_vs_snr.m`](simulations/sim1_op_vs_snr.m) | Outage Probability vs. SNR (Closed-form Theory vs. Monte Carlo for $\text{D}_1, \text{D}_2$) |
| **2** | [`simulations/sim2_uav_number.m`](simulations/sim2_uav_number.m) | Impact of the number of UAV relays ($N$) |
| **3** | [`simulations/sim3_asymptotic.m`](simulations/sim3_asymptotic.m) | High-SNR Asymptotic Analysis (Closed-form vs. Asymptotic vs. Simulation) |
| **4** | [`simulations/sim4_power_alloc.m`](simulations/sim4_power_alloc.m) | Impact of power allocation coefficients ($\alpha_1, \alpha_2$) |
| **5** | [`simulations/sim5_uav_position.m`](simulations/sim5_uav_position.m) | Impact of UAV location and link distance ($d$) |
| **6** | [`simulations/sim6_noma_vs_oma.m`](simulations/sim6_noma_vs_oma.m) | Performance comparison between NOMA and OMA |
| **7** | [`simulations/sim7_uav_vs_direct.m`](simulations/sim7_uav_vs_direct.m) | Evaluation of UAV relay benefits (UAV-assisted vs. Direct link) |

---

## Project Structure

```text
SAGIN-UAV-NOMA-Simulation/
├── .gitignore                  # Ignore temporary MATLAB, LaTeX, and OS files
├── LICENSE                     # MIT License
├── README.md                   # Project documentation
├── startup.m                   # Automatically adds src/ to the MATLAB path
│
├── src/                        # Shared core library
│   ├── channel/                # Channel modeling
│   │   ├── calculate_channel_params.m
│   │   └── rayleigh_channel.m
│   ├── noma/                   # UAV-NOMA algorithms & analytical expressions
│   │   ├── select_best_uav.m
│   │   ├── gamma_1.m
│   │   ├── gamma_2.m
│   │   ├── sim_OP_NOMA.m
│   │   ├── CF_OP_D1.m
│   │   ├── CF_OP_D2.m
│   │   ├── ASYM_OP_D1.m
│   │   └── ASYM_OP_D2.m
│   └── baselines/              # Baseline schemes (OMA & Direct-link)
│       ├── select_best_uav_OMA.m
│       ├── gamma_OMA.m
│       ├── sim_OP_OMA.m
│       ├── CF_OP_D1_OMA.m
│       ├── CF_OP_D2_OMA.m
│       ├── sim_OP_noUAV.m
│       ├── CF_OP_D1_noUAV.m
│       └── CF_OP_D2_noUAV.m
│
├── simulations/                # 7 evaluation scenarios
│   ├── sim1_op_vs_snr.m
│   ├── sim2_uav_number.m
│   ├── sim3_asymptotic.m
│   ├── sim4_power_alloc.m
│   ├── sim5_uav_position.m
│   ├── sim6_noma_vs_oma.m
│   └── sim7_uav_vs_direct.m
│
└── figures/                    # Exported system model & result figures
```

---

## Prerequisites

- **Software:** MATLAB R2020b or later.
- **Font Support:** `Times New Roman` (pre-configured in scripts for publication-ready figures).

---

## How to Run

1. Clone or download this repository to your local machine.
2. Open MATLAB in the repository root folder (or directly open any script in `simulations/`). Each simulation script automatically adds `src/` to the MATLAB path.
3. Run any scenario from the MATLAB Command Window, for example:
   ```matlab
   run('simulations/sim1_op_vs_snr.m')
   ```
4. The script computes theoretical curves and runs Monte Carlo simulations (`1e6` trials per SNR point by default), then plots the publication-formatted figure.

> **Note:** Running `Ntrials = 1e6` may take from several seconds up to a few minutes depending on your CPU. For a quick test run, you can temporarily reduce `Ntrials` (e.g., `1e5` or `5e5`) in the corresponding script.

---

## Authors & License

- **Author:** Nguyen Minh Quan — Faculty of Telecommunications 2, PTIT (Ho Chi Minh City campus).
- **Research Topic:** Student Scientific Research (NCKH 2026), project code 15-SV-2026-VT2 — Posts and Telecommunications Institute of Technology (PTIT).
- **License:** Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.
