---
name: ercot-market-intelligence
description: >-
  Deep expertise in ERCOT electricity market mechanics for energy storage,
  distributed energy resources (DER), and hybrid load + generation assets.
  Covers RTC+B co-optimization, ASDC/Operating Reserve Demand Curve (ORDC)
  scarcity pricing, shadow prices and nodal congestion, CRR strategy and
  hedging, RRS/ECRS/NSRS reserve stacking, 4CP Coincident Peak avoidance, VFD
  Controllable Load Resource (CLR) participation, battery SOC modeling, and
  ERCOT settlement mechanics. Applies to Power Connection.AI energy projects,
  connectedenergy.ai platform decisions, and the Kaufman/Rockwall asset. Trigger
  on any ERCOT market strategy, dispatch optimization, revenue forecasting,
  regulatory compliance, or interconnection question.
triggers:
  - ERCOT market
  - RTC+B
  - Real-Time Co-Optimization
  - ASDC scarcity
  - ORDC operating reserve
  - shadow price nodal
  - CRR congestion revenue right
  - RRS responsive reserve
  - ECRS ERCOT contingency reserve
  - NSRS non-spinning reserve
  - 4CP coincident peak
  - VFD CLR controllable load resource
  - battery SOC ERCOT
  - ERCOT settlement
  - nodal congestion NHH
  - ERCOT interconnection
  - ERCOT ancillary services
  - battery dispatch ERCOT
  - energy storage ERCOT
  - Load Resource ERCOT
  - QSE ERCOT registration
---

# ERCOT Market Intelligence Skill

## Overview

This skill provides production-grade ERCOT market knowledge for energy storage, hybrid load/generation, and DER assets. It supports revenue modeling, dispatch optimization, regulatory compliance, and strategic decision-making for projects like the Kaufman/Rockwall cold storage + battery + solar hybrid.

Use this skill in conjunction with `ercot-energy-project-financial-model` for comprehensive project analysis.

---

## 1. ERCOT Market Structure (Node-Level Reality)

### 1.1 Market Topology

ERCOT operates a **nodal market** where prices are set at Settlement Points:

```
Pricing Hierarchy:
  Hub Prices (HB_NORTH, HB_SOUTH, HB_HOUSTON, HB_WEST) → Zone averages
  Load Zone Prices (LZ_NORTH, LZ_SOUTH, LZ_HOUSTON, LZ_WEST) → TDU customers
  Resource Nodes (RN_XXXXXX) → Individual generator/storage settlement
  Load Points (LP_XXXXXX) → Individual load settlement
  
Kaufman/Rockwall location: North Zone (LZ_NORTH / HB_NORTH)
Relevant constraint: North-Houston (NHH) transmission interface
```

### 1.2 Real-Time Market Intervals

```
Day-Ahead Market (DAM):   Hour-ahead, submitted by 10:00 CT day prior
Real-Time Market (RTM):   15-minute intervals; final settlement
Real-Time Co-Optimization (RTC): 5-minute dispatch signals
Ancillary Services (AS):  Procured in DAM and Real-Time AS (RTAS) markets
```

---

## 2. RTC+B — Real-Time Co-Optimization with Batteries

### 2.1 What RTC+B Is

RTC+B is ERCOT's co-optimization engine that simultaneously clears energy and ancillary services in the real-time market, with explicit awareness of **battery State of Charge (SOC)**. Unlike prior market designs, RTC+B:

- Internalizes battery SOC as a constraint
- Co-optimizes energy arbitrage with reserve capacity simultaneously
- Dispatches batteries to maximize total market value (not just one product)
- Effective: 2024 (phased deployment)

### 2.2 SOC Modeling Rules for ERCOT Resources

```
SOC Constraints (ERCOT telemetry requirement):
  - Minimum SOC telemetered to ERCOT every 5 minutes
  - Usable SOC: 10%–90% of rated capacity (default; confirm with manufacturer)
  - RTC+B uses SOC to determine AS headroom available

For 3 MW / 3 MWh LFP at 88% round-trip efficiency:
  Usable Energy: 3 MWh × (90% − 10%) = 2.4 MWh usable window
  At full discharge rate (3 MW): ~48 min continuous discharge
  Reserve Headroom: Depends on SOC at time of AS award
```

### 2.3 Revenue Stacking Priority (RTC+B)

```
Priority 1 — RRS (Responsive Reserve Service)
  Fast response (< 10 min), highest-priced AS product
  Battery ideally positioned: instant response capability
  
Priority 2 — ECRS (ERCOT Contingency Reserve Service)  
  Response within 30 min; added 2022 for grid stability
  Stacks with RRS when SOC allows
  
Priority 3 — NSRS (Non-Spinning Reserve Service)
  30-min response; lowest AS price
  Use only when RRS + ECRS fully committed

Priority 4 — Energy Arbitrage
  RT LMP buy low (off-peak) / sell high (peak)
  Fill remaining capacity after AS obligations met

Priority 5 — ASDC Opportunistic Dispatch
  When ASDC triggers scarcity pricing — override arbitrage, dispatch fully
```

### 2.4 Model Revenue (RTC+B Framework)

```python
# Simplified annual revenue model for 3 MW / 3 MWh battery

# Inputs (from Assumptions sheet)
rrs_mw = 2.0          # MW committed to RRS (reserve headroom)
rrs_price = 10.50     # $/MW-hr clearing price (2025 avg estimate)
rrs_hrs_day = 18      # hrs/day RRS eligible (exclude pre-charge windows)

ecrs_mw = 0.5         # MW committed to ECRS
ecrs_price = 8.00     # $/MW-hr
ecrs_hrs_day = 12     # hrs/day

arbitrage_mwh_day = 1.8   # usable MWh/day for arbitrage (SOC-constrained)
arbitrage_spread = 25.00  # $/MWh avg spread (RT high - RT low - efficiency loss)

asdc_events_yr = 14       # days/yr ASDC fires
asdc_premium = 275        # $/MWh additional above standard RT price
asdc_mwh_per_event = 2.4  # usable MWh discharged per event

# Annual Revenue
rrs_annual = rrs_mw * rrs_price * rrs_hrs_day * 365
ecrs_annual = ecrs_mw * ecrs_price * ecrs_hrs_day * 365
arbitrage_annual = arbitrage_mwh_day * arbitrage_spread * 365
asdc_annual = asdc_events_yr * asdc_premium * asdc_mwh_per_event

total_battery_revenue = rrs_annual + ecrs_annual + arbitrage_annual + asdc_annual
```

---

## 3. ASDC — Ancillary Service Demand Curve (Scarcity Pricing)

### 3.1 Mechanism

ASDC = ERCOT's Operating Reserve Demand Curve (ORDC). When real-time reserves fall below certain thresholds, ERCOT imposes an **adder** on real-time energy prices:

```
Reserve Level → ASDC Adder:
  > 2,000 MW reserves:  $0/MWh adder
  1,000–2,000 MW:       Interpolated $0–$1,000/MWh
  500–1,000 MW:         Interpolated $1,000–$3,000/MWh  
  < 500 MW (EMMA):      $3,000–$9,000/MWh (near Value of Lost Load)
  EEA Watch:            Can reach VOLL = $5,000–$9,000/MWh

Note: VOLL cap changed under SB 2 (2021); monitor PUCT rulemaking for updates.
```

### 3.2 ASDC Revenue Strategy for Battery

When ASDC fires (typically summer afternoons, Feb cold snap, rare):

1. **Do not pre-commit** reserves during ASDC windows to AS products
2. **Dispatch battery fully** into real-time energy at scarcity prices
3. **VFD load reduction** coincides: combined effect = earn ASDC prices while avoiding demand charge
4. **Target events**: June–August afternoons (15:00–20:00 CPT); Winter Feb events

### 3.3 Historical ASDC Frequency (Reference)

| Period | Notable Events | Peak Price |
|---|---|---|
| Summer 2019 | Multiple; grid stress | ~$9,000/MWh |
| Feb 2021 (Uri) | Extended; historic | $9,000/MWh cap |
| Summer 2022–2024 | 8–18 events/yr | $1,000–$5,000/MWh |
| Model assumption | 14 events/yr @ avg $275 adder | Conservative |

---

## 4. Shadow Prices & Nodal Congestion

### 4.1 North-Houston (NHH) Constraint

The NHH interface is one of ERCOT's most consistently congested transmission paths. It connects North Zone generation to Houston load:

```
Congestion Effect on Kaufman/Rockwall (North Zone):
  When NHH is constrained:
    - LZ_NORTH prices DECREASE (generation-side, export blocked)
    - LZ_HOUSTON prices INCREASE (load-side, import blocked)
    
For a battery in North Zone:
  Charging during constrained periods = buying at depressed prices
  Discharging during constrained periods = earning at suppressed prices (limited)
  
CRR Strategy: Hold North-to-Houston CRR path to capture congestion rents
```

### 4.2 Shadow Price Calculation

```
Shadow price (SP) = LZ_NORTH LMP − HB_NORTH hub price
                  = congestion component at that node

Historical NHH shadow price adder: -$5 to -$25/MWh (negative = cheap power at node)
This creates charging opportunity for battery during constrained periods.

CRR value: Hold MW-sized CRR on NHH path → earn congestion rents when constraint binds
CRR settlement: (LZ_HOUSTON − LZ_NORTH) × CRR_MW × hrs_congested
```

---

## 5. CRR — Congestion Revenue Rights

### 5.1 CRR Types

```
Point-to-Point CRR (PTP):  Rights on specific source-to-sink path
Auction Revenue Right (ARR): Entitlement to CRR auction proceeds (Load-serving entities)
Option CRR vs. Obligation CRR:
  - Option: Pays only when you benefit (no negative settlement)
  - Obligation: Two-way settlement (can go negative)
```

### 5.2 CRR Strategy for Kaufman/Rockwall

```
Recommended CRR Strategy:
  1. Acquire PTP Obligation CRR: NHH source → LZ_HOUSTON sink
  2. MW position: sized to battery MW or subset
  3. Hold for: Summer months when NHH congestion is highest
  4. Expected rent: $8–$20/MWh during peak congestion hours
  5. Auction participation: Annual and monthly auctions (ERCOT CRR portal)
  
Hedge effectiveness: ~60–80% (not perfect — depends on exact node vs. hub)
CRR complements arbitrage: when congestion depresses local price → buy cheap;
CRR settles positive → double benefit
```

### 5.3 CRR Auction Calendar

```
Annual Auction: ~November for following calendar year
Monthly Auctions: ~2 weeks before operating month
Reconfiguration Auctions: Weekly
```

---

## 6. Ancillary Services — Products & Qualification

### 6.1 RRS (Responsive Reserve Service)

```
Purpose: Automatic response to frequency deviations (under-frequency)
Response: < 10 minutes, must sustain for 30 minutes
Qualification: ERCOT qualification test required
Battery advantage: Instant MW response (far superior to thermal)
Price range 2024–2025: $7–$16/MW-hr (highly volatile; ASDC-correlated)
Annual procurement: ~2,800 MW procured each hour
```

### 6.2 ECRS (ERCOT Contingency Reserve Service)

```
Purpose: Added 2022; responds to contingency events within 30 min
Response: Achieves full MW within 30 minutes, sustains 60 minutes
Battery + VFD: Both can participate simultaneously
Price range 2024–2025: $5–$13/MW-hr
```

### 6.3 NSRS (Non-Spinning Reserve Service)

```
Purpose: Slower response reserve; 30-min notice
Battery: Can participate from offline state (start within 30 min)
Price range 2024–2025: $0.50–$3.50/MW-hr (much lower than RRS/ECRS)
Use case: Opportunistic; fill capacity when RRS + ECRS already committed
```

---

## 7. 4CP — Coincident Peak Demand

### 7.1 What 4CP Is

4CP = Four Coincident Peak. ERCOT records the **highest 15-minute load interval** in each of the 4 summer months (June, July, August, September). TDUs (like Oncor) use these readings to set **transmission demand charges** for the following year.

```
4CP transmission charge (Oncor example):
  Annual transmission allocation ~ $60–$100/kW/yr (2025 estimate)
  Charged based on your kW demand during the single 15-min peak per month
  
4CP Avoidance Value for 3 MW battery:
  If battery reduces facility peak by 1.5 MW during all 4 CP intervals:
  Value = 1,500 kW × $80/kW/yr = $120,000/yr transmission savings
```

### 7.2 4CP Identification Strategy

```
Prediction window: 4CP typically occurs:
  - June–September (always)
  - Weekday afternoons: 15:00–20:00 CPT
  - Hot days when wind is low and solar begins to ramp down
  
Tools:
  - ERCOT Load Forecast (LF) → Watch for ERCOT-wide load approaching 70,000+ MW
  - GridInfo or ERCOT API: RT_SYSTEM_LAMBDA as scarcity proxy
  - Commercial 4CP prediction services (GridStatus, Curtailment Analytics, etc.)
  - connectedenergy.ai platform should provide real-time alerts
  
Action: When 4CP alert triggers → dispatch battery, ramp VFD pre-cooling load to minimum
```

---

## 8. VFD Controllable Load Resource (CLR)

### 8.1 VFD in ERCOT Markets

A **Variable Frequency Drive** system controlling cold storage HVAC creates a **Controllable Load Resource (CLR)** in ERCOT:

```
CLR registration allows:
  - Load reduction counted as a "generation" resource
  - Participate in AS markets (RRS, ECRS) as demand response
  - Reduce demand during 4CP intervals
  - Pre-cool during off-peak (charge thermal mass)
  
Pre-Cooling Strategy:
  Off-peak window (22:00–06:00 CPT):
    - Run refrigeration at full capacity
    - Drive temperatures below setpoint (thermal mass absorption)
    - Charge battery simultaneously (low prices)
  
  Peak window (15:00–20:00 CPT during 4CP threat):
    - VFD ramps to minimum (or off): load reduces by [X] kW
    - Battery discharges to cover refrigeration deficit
    - Thermal mass absorbs temperature rise for [X] hrs
    
Combined VFD + Battery dispatch value during peak:
  = (VFD_load_reduction_kW × 4CP_charge_rate) + (battery_discharge_MWh × RT_peak_price)
```

### 8.2 CLR Participation Factor

```
CLR Participation Factor (CPF) = fraction of load that can be curtailed
  Conservative: 40–50% (maintain minimum refrigeration temps)
  Aggressive: 60–70% (with thermal mass pre-cooling buffer)
  Confirm: ERCOT CLR qualification test required
  
CLR registration: Through QSE; requires telemetry to ERCOT
```

---

## 9. QSE Registration & ERCOT Resource Registration

### 9.1 Resource Registration Steps

For battery + VFD CLR combined project:

1. **Select or become a QSE** (Qualified Scheduling Entity) — the intermediary between resource and ERCOT
2. **Battery Registration**: As a Private Use Network (PUN) or as a registered ERCOT resource
3. **CLR Registration**: Separate resource type; requires qualification testing
4. **Telemetry**: Real-time SOC, MW output, availability must feed to ERCOT SCADA
5. **Settlement**: Through QSE; final settlement 55 days after operating month

### 9.2 Interconnection Timeline

```
Typical ERCOT interconnection timeline for 3 MW battery:
  Distribution-level (< 10 MW): ~6–12 months
  Oncor coordination required: Distribution study, protection coordination
  Costs: $50k–$250k (interconnection study + upgrades, project-dependent)
  
Status for Kaufman/Rockwall: [Open Item VQ-08 — confirm study status]
```

---

## 10. Key ERCOT Data Sources

| Data Type | Source | Access |
|---|---|---|
| Historical AS prices | ERCOT Market Information List | ercot.com → Market Information |
| Nodal LMP (real-time) | ERCOT LMP Data | ercot.com → Nodal Prices |
| 4CP historical data | ERCOT Settlement Data | Via QSE or ERCOT account |
| CRR auction results | ERCOT CRR Auction Info | ercot.com/mktinfo/crr |
| Load forecasts | ERCOT System-Wide LF | ERCOT API (public) |
| Interconnection queue | ERCOT GIS & Queue | ercot.com/gridinfo/resource |
| ASDC/ORDC history | ERCOT Settlement Reports | Via QSE |
| Nodal congestion | ERCOT Congestion Reports | ercot.com/gridinfo |

---

## 11. Regulatory & Protocol References

| Topic | Citation |
|---|---|
| RTC+B design | ERCOT Nodal Protocols § 6 (Real-Time Market Operations) |
| AS products | ERCOT Nodal Protocols § 6.5 (Ancillary Services) |
| ASDC/ORDC | ERCOT Nodal Protocols § 6.5.7 |
| CLR participation | ERCOT Nodal Protocols § 6.4 (Controllable Load Resources) |
| 4CP / transmission | ERCOT Nodal Protocols § 9; Oncor OATT |
| CRR | ERCOT Nodal Protocols § 7 (Congestion Revenue Rights) |
| Battery registration | ERCOT Nodal Protocols § 2.9 (Resource Registration) |
| QSE requirements | ERCOT Nodal Protocols § 16 (QSE Requirements) |

---

## Adjacent Skills

- **`ercot-energy-project-financial-model`** — Apply this ERCOT knowledge to build the Kaufman/Rockwall financial model
- **`power-connection-platform`** — For platform-level deal context, connectedenergy.ai integration, and broker/supplier market relationships
