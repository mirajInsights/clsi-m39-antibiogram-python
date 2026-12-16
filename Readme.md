 CLSI M39-Compliant Cumulative Antibiogram Generation using Python

## Overview
This project transforms raw clinical Antimicrobial Resistance (AMR) isolate testing data into a standardized **Cumulative Antibiogram (% Susceptible)** using Python (`pandas`, `numpy`). It implements **CLSI M39** epidemiological guidelines to prevent duplicate-isolate bias and ensure statistical reliability for empirical antibiotic therapy decisions.

## Key Methodology & Clinical Logic
1. **Standardization & Mapping:** Mapped organism codes (`mo`) and antimicrobial codes (`ab`) to full clinical nomenclature using reference lookup tables.
2. **CLSI M39 Episode Deduplication:** Sorted isolates chronologically by patient and species, retaining only the **first isolate per patient, per organism, per calendar year** to avoid overestimating resistance from repeat hospital cultures.
3. **Accurate Denominator Calculation:** Calculated `% Susceptible` strictly against valid tested isolates (`S`, `I`, `R`), dynamically excluding untested (`NaN`) drugs per organism.
4. **Statistical Thresholding:** Applied the standard **N ≥ 30 first isolates** cutoff to filter out low-sample organisms with high variance.

## Tech Stack
- **Python:** `pandas`, `numpy`
- **Domain Standards:** CLSI M39 Antimicrobial Susceptibility Testing Guidelines
