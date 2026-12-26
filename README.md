# 2027 US Cruise Port Parking Rates & Hotels Dataset (14 Major Homeports)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Interactive Calculator](https://img.shields.io/badge/Interactive%20Tool-PortParkStay.app-0369A1)](https://portparkstay.app/calculator)

Open **2027 US cruise port parking dataset** covering **14 major US cruise homeports**, **56 official and off-site parking lots**, **70 Park-and-Cruise hotel packages**, and **29 cruise terminals** — curated by [**PortParkStay**](https://portparkstay.app).

* **Last verified:** `2026-12-25` (`v2027.01`)
* **Interactive Break-Even Calculator:** [Compare pier garages vs. off-site lots vs. Park-and-Cruise hotels at PortParkStay.app](https://portparkstay.app/calculator)
* **Sister Airport Parking Dataset:** [`asvirts/us-airport-parking-rates-2027`](https://github.com/asvirts/us-airport-parking-rates-2027) ([FlyParkStay.com](https://flyparkstay.com))

## All 14 US Cruise Ports Ranked (Cheapest to Most Expensive 7-Day Pier Parking, 2027)

| Rank | Cruise Port | Official Min Daily | 7-Day Official | Cheapest Off-Site (7-Day) | Cheapest Hotel |
|---:|---|---:|---:|---|---:|
| 1 | [**Norfolk**](https://portparkstay.app/ports/norfolk) (VA) | $15/day | **$105** | $12/day ($84) | $139/nt |
| 2 | [**Mobile**](https://portparkstay.app/ports/mobile) (AL) | $15/day | **$105** | $11/day ($77) | $145/nt |
| 3 | [**Port Canaveral**](https://portparkstay.app/ports/port-canaveral) (FL) | $17/day | **$119** | $10/day ($70) | $159/nt |
| 4 | [**Jacksonville**](https://portparkstay.app/ports/jacksonville) (FL) | $17/day | **$119** | $10/day ($70) | $112/nt |
| 5 | [**Tampa**](https://portparkstay.app/ports/tampa) (FL) | $18/day | **$126** | $10/day ($70) | $155/nt |
| 6 | [**Galveston**](https://portparkstay.app/ports/galveston) (TX) | $19/day | **$133** | $14/day ($98) | $145/nt |
| 7 | [**Fort Lauderdale**](https://portparkstay.app/ports/fort-lauderdale) (FL) | $20/day | **$140** | $10/day ($70) | $149/nt |
| 8 | [**Baltimore**](https://portparkstay.app/ports/baltimore) (MD) | $20/day | **$140** | $11/day ($77) | $149/nt |
| 9 | [**Long Beach**](https://portparkstay.app/ports/long-beach) (CA) | $20/day | **$140** | $13/day ($91) | $159/nt |
| 10 | [**Los Angeles / San Pedro**](https://portparkstay.app/ports/los-angeles) (CA) | $22/day | **$154** | $14/day ($98) | $129/nt |
| 11 | [**Miami**](https://portparkstay.app/ports/miami) (FL) | $25/day | **$175** | $13/day ($91) | $149/nt |
| 12 | [**New Orleans**](https://portparkstay.app/ports/new-orleans) (LA) | $25/day | **$175** | $14/day ($98) | $149/nt |
| 13 | [**Seattle**](https://portparkstay.app/ports/seattle) (WA) | $29/day | **$203** | $16/day ($112) | $165/nt |
| 14 | [**Cape Liberty**](https://portparkstay.app/ports/cape-liberty) (NJ) | $30/day | **$210** | $15/day ($105) | $169/nt |

## Files Included

| File | Records | Description |
|---|---:|---|
| [`data/cruise_ports_summary.csv`](data/cruise_ports_summary.csv) *(+ `.json`)* | 14 | Port-level summary across 14 US cruise homeports (official min/max daily, off-site min daily, 7-day savings, official authority URLs). |
| [`data/cruise_port_parking_lots.csv`](data/cruise_port_parking_lots.csv) *(+ `.json`)* | 56 | All 56 official terminal garages and off-site shuttle parking lots with covered flags, distance, and shuttle cadence. |
| [`data/cruise_port_hotels.csv`](data/cruise_port_hotels.csv) *(+ `.json`)* | 70 | All 70 Park-and-Cruise hotels with nightly rates, included vs. extra-day parking costs, and shuttle fees per person. |
| [`data/cruise_port_terminals.csv`](data/cruise_port_terminals.csv) *(+ `.json`)* | 29 | All 29 cruise terminals with cruise lines served and street addresses. |

## Quick Usage

```python
import pandas as pd

base = "https://raw.githubusercontent.com/asvirts/us-cruise-port-parking-rates-2027/main/data"
ports = pd.read_csv(f"{base}/cruise_ports_summary.csv")
lots = pd.read_csv(f"{base}/cruise_port_parking_lots.csv")

# Biggest 7-day savings by switching from official pier parking to off-site shuttle lots
print(ports[["short_name", "official_7day_min_usd", "offsite_7day_min_usd", "max_7day_offsite_savings_usd"]]
      .sort_values("max_7day_offsite_savings_usd", ascending=False))
```

## License & Citation

Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

> Source: [PortParkStay 2027 US Cruise Port Parking Rates Dataset](https://portparkstay.app) (CC BY 4.0).

```bibtex
@dataset{portparkstay_cruise_parking_2027,
  author       = {Virts, Andrew},
  title        = {2027 US Cruise Port Parking Rates and Park-and-Cruise Hotels Dataset},
  year         = {2026},
  publisher    = {PortParkStay},
  url          = {https://portparkstay.app}
}
```
