# PrecastIQ: AI-Powered Cycle Time Optimization for Precast Yards

> L&T CreaTech 2026, Problem Statement 1 · Team Concrete Queens · IIT Guwahati

**[Live Demo](https://precastiq.vercel.app/)** · **[Demo Video](https://drive.google.com/file/d/1LFoakOrTNKUovkC3wwHhVadoIP6JNVC6/view)** · **[Research References](https://docs.google.com/document/d/1hmYVD8dVUkvi-wL7D6pF03Tc4gW7CfjPMiGwzNy1vMk/edit)**

## Problem

Precast yards commonly de-mould on a fixed ~24 hour cycle, although strength depends on the concrete's temperature and time history. Removing moulds early risks defects; removing them late leaves moulds idle.

## Solution

PrecastIQ uses maturity-based strength estimation and climate-aware curing to recommend when to de-mould. The proposed target is a cycle of **16 hours instead of 24 (33% shorter)**.

## Modules

| # | Module | In the prototype | Planned |
|---|--------|------------------|---------|
| 01 | Smart Maturity Engine | Estimates de-mould time from cement grade, W/C ratio, curing method, temperature, target strength and admixture | Embedded DS18B20 sensors reporting every 30 minutes over LoRaWAN |
| 02 | Climate Adaptation Layer | Curing protocols for 6 Indian climate zones, with live weather from Open-Meteo | Direct IMD integration and automatic protocol switching |
| 03 | RL Optimizer | Simulated State → Action → Reward → Update loop with rule-based recommendations | RL agent trained on pilot pour data |
| 04 | Cost-Cycle Engine | Chart of 5 curing strategies; recommendation changes with the penalty value | Costs calibrated per yard |
| 05 | Yard Sequencer | Gantt chart and summary from mould, crane, zone and shift inputs | Constraint-based crane and mould scheduling |

### Maturity method (Nurse-Saul, ASTM C1074)

```
M(t) = Σ (Ta − T0) Δt
```

`Ta` is the average concrete temperature, `T0` the datum temperature (−10°C in the prototype) and `Δt` the time interval. The prototype estimates concrete temperature from ambient temperature and curing method. Its coefficients are illustrative and need calibration against cube tests.

## Prototype Status

This is a concept demonstration. It has no connected sensors and no trained ML or RL model. Dashboard figures, module status, alerts and strength curves are sample data.

## Run Locally

Download `index.html` and open it in a browser. No build step or server is needed. Charts and live weather need an internet connection.

**Built with:** HTML, CSS, JavaScript, Chart.js 4.4, Open-Meteo API

## Estimated Impact

These are projections based on assumptions, not measured results.

| Item | Estimate |
|------|----------|
| De-mould cycle | 24 h → 16 h |
| Indirect savings per yard | ₹10.47 lakh/month |
| Running cost per yard | ₹12,100/month |
| Net benefit per yard | ₹10.35 lakh/month |
| Benefit-cost ratio (running costs only) | 86.5 : 1 |

**Case study basis:** Wadala Precast Yard, Mumbai (Mumbai Coastal Road Project, Package CS10).

## Roadmap

| Phase | Months | Key actions | Cycle-time reduction target |
|-------|--------|-------------|-----------------------------|
| 1. Pilot | 0–3 | 1 yard, 50 sensors (₹25,000–40,000 hardware), advisory mode | 10–15% |
| 2. Enhance | 3–9 | IMD integration, RL training, automated alerts | 18–22% |
| 3. Scale | 9–18 | 10 yards, federated learning, SAP/Oracle integration | 20–30% |
| 4. Productize | 18–24 | White-label SaaS platform | Commercial launch |

The 33% figure above is the full design target (24 h → 16 h).

## References

1. ASTM C1074, *Standard Practice for Estimating Concrete Strength by the Maturity Method*.
2. Carino NJ, Lew HS (2001). *The Maturity Method: From Theory to Application*. NIST.
3. [Giatec: Concrete Maturity Method FAQs](https://www.giatecscientific.com/education/concrete-maturity-method-frequently-asked-questions-faqs/)
