# Ransomware Attacks and Their Impact on the Availability of Smart Healthcare Systems

A Python simulation testbed that models how ransomware spreads through a hospital network and how much three defensive controls (network segmentation, access control, backup and recovery) protect system availability.

> **Disclaimer:** This project is for educational and defensive research only. It is a discrete-time graph model, not working ransomware. The only "encryption" is a reversible demo on five synthetic text files created by the notebook itself. There is no scanning, exploitation, propagation, persistence or C2 code, and no real patient data.

## Research Design

Two-phase mixed-methods approach:

1. **Approach 1: Incident Analysis Matrix.** Documented ransomware incidents in healthcare, hand-coded against four themes (lateral movement, absent segmentation, backup/recovery capability, absent MFA).
2. **Approach 2: Simulation.** A 40-node hospital network (IoMT devices plus EHR/records systems) attacked by modelled ransomware over 360 simulated minutes, 30 trials per scenario.

## Attack Model (MITRE ATT&CK)

| Step | Tactic | Technique | Model element |
|------|--------|-----------|---------------|
| 1 | Initial Access | T1078 Valid Accounts / T1566 Phishing | One "patient zero" node starts compromised |
| 2 | Lateral Movement | T1021 Remote Services | Per-minute spread probability within reachable pool |
| 3 | Impact | T1486 Data Encrypted for Impact | Compromised node marked unavailable |
| 4 | Impact | Availability loss | % of nodes usable each minute |

## Scenarios

| Scenario | Description | ATT&CK Mitigation |
|----------|-------------|-------------------|
| S1 | Baseline, no mitigation | none |
| S2 | Network segmented into 4 zones | M1030 Network Segmentation |
| S3 | MFA / least privilege limits reach and spread rate | M1032 MFA, M1026 Privileged Account Management |
| S4 | Baseline plus backup-and-recovery starting at minute 190 | M1053 Data Backup |

## Results (mean of 30 trials)

| Scenario | Availability (%) | Downtime (min) | MTTR (min) | Nodes affected (%) |
|----------|-----------------|----------------|------------|--------------------|
| S1 Baseline | 6.3 | 358.3 | N/A | 95.0 |
| S2 Segmented | 75.7 | 351.8 | N/A | 25.0 |
| S3 Hardened access control | 88.5 | 303.8 | N/A | 12.5 |
| S4 Backup and recovery | 36.6 | 314.0 | 121.8 | 95.0 |

**Key takeaways**

- Access control (S3) preserved the most availability, and segmentation (S2) was second.
- Backup and recovery (S4) did not reduce how many nodes were hit (still 95%), but it restored availability over time (+30.3 pp vs baseline).
- Controls that **limit spread** protect availability best, while controls that **speed recovery** reduce how long the damage lasts.

![Availability over time](figure_4_1_availability.png)

## Limitations

- Simulation parameters (spread rate, pool sizes, recovery rate) are researcher-set starting values, **not measurements from a real hospital**. Sensitivity testing is needed before treating results as findings.
- The incident dataset in the notebook is an **illustrative, manually coded example**. Rows labelled "Comparator incident N" are placeholders to be replaced with the full coded sample.
- The model is a simplification: a uniform spread probability, no attacker adaptation and no defender detection.

## Repository Contents

```
├── Ransomware_Smart_Healthcare_Simulation.ipynb   # Main notebook
├── figure_4_1_availability.png                    # Availability over time
├── table_4_1_qualitative_themes.csv
├── table_4_2_model_results.csv
├── table_4_3_comparison_with_literature.csv
├── simulation_raw_trial_results.csv               # All 120 raw runs
├── requirements.txt
└── README.md
```

## How to Run

```bash
git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
cd REPO-NAME
pip install -r requirements.txt
jupyter notebook Ransomware_Smart_Healthcare_Simulation.ipynb
```

Runs are reproducible: seeds start at `BASE_SEED = 1000`.

## References

- MITRE ATT&CK for Enterprise
- Ghafur et al. (2019); Shahzadi et al. (2025); van Boven et al. (2023); Straw et al. (2024); Razaulla et al. (2023); Neprash et al. (2022); Ewoh and Vartiainen (2024)

## Author

Charles Ojo | Cybersecurity Analyst | www.linkedin.com/in/charles-ojo-103735187

## License

MIT
