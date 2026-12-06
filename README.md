# 0.006 Seconds: A Telemetry Analysis of the 2021 Italian GP Qualifying

*"A small difference can change something bigger."*

In the 2021 Formula 1 Italian Grand Prix qualifying session at Monza, 
Lando Norris outqualified his McLaren teammate Daniel Ricciardo by just 
0.006 seconds, the gap between 4th and 5th on the grid, and between 
starting ahead or behind in the sprint race that followed.

This project doesn't ask *what* that gap changed. It asks *why* it existed.

---

## The Question

Most data analyses in motorsport focus on outcomes: who was faster, who 
won, what the standings look like. This one starts from a single number, 0.006s, and works backward through telemetry data to understand where 
and how that gap was built across 5.793 km of one of the fastest circuits 
in the world.

---

## Tools

- **Python** — pandas, numpy, matplotlib
- **FastF1** — open-source library for accessing official F1 telemetry data
- Data source: FastF1 cache (official timing and telemetry, 2021 season)

---

## How to Run

1. Install dependencies:
   ```bash
   pip install fastf1 pandas numpy matplotlib
   ```
2. On first run, FastF1 will download and cache session data automatically.
   This may take a few minutes depending on your connection.
3. Open `F1_NOR_vs_RIC_Monza2021.ipynb` and run all cells in order.

---

## What the Analysis Found

The investigation moved through several layers:

- **Sector times** revealed Norris was faster in S1 and S2, Ricciardo in S3
- **Average speed** showed Ricciardo was actually faster on every straight
- **Throttle usage** showed Norris pushed the accelerator more across the lap
- **Brake data** showed Norris spent more time braking in S1 and S2
- **Tyre condition** was identical — same compound, same age, both fresh

Zooming into each of Monza's three chicanes with speed and brake overlays 
revealed something specific: Norris made a visible braking error at the 
Variante del Rettifilo, requiring a second brake input mid-corner. 
Ricciardo, by contrast, drove a cleaner line through Ascari and was 
measurably faster out of that corner.

Despite this, Norris won the session by six thousandths of a second.

---

## Honest Limitations

The telemetry available through FastF1 includes speed, throttle, and a 
boolean brake channel (on/off — not brake pressure). This is enough to 
identify *where* differences occurred, but not always *why*. The S1 and 
S2 advantages for Norris could not be fully isolated to a single corner 
or moment — the gap across those sectors appears to be distributed across 
the full distance rather than concentrated in one place.

This is the honest conclusion of the analysis: 0.006 seconds, at this 
scale, may simply be the residual of a thousand micro-decisions that 
telemetry at this resolution cannot fully decompose.

---

## Why This Project

I built this to demonstrate that data analysis is not domain-specific. 
The same tools used to analyze financial or business data can be applied 
to any structured dataset — including one generated at 300 km/h. 
FastF1 was new to me going into this project; the analysis and the 
questions it raises are the point.
