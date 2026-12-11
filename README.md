# Driver bonuses as a MIP, on real NYC rideshare data

*Where Should the Next Driver Bonus Go? Causal Inference and MIP on Real NYC Rideshare Data*.

- **Real:** Lyft trips from NYC TLC High Volume For-Hire Vehicle records (NYC Open Data dataset `nt46-nv3c`),
  weekday evenings 5-8pm, March 3-28 2025, 12 pickup zones. "Long wait" = picked up 10+ minutes after the request.
- **Assumed:** how many long waits a driver bonus prevents in each zone (seeded response curves, see `analysis.ipynb`).

## Files

| File | What it does |
| --- | --- |
| `fetch_tlc.ipynb` | Queries NYC Open Data once per evening (20 queries) and writes `lyft_evening_waits_mar2025.csv` |
| `analysis.py` | Builds real shortfalls, fits response curves, solves LP vs MIP, runs the optimizer's-curse check |
| `lyft_evening_waits_mar2025.csv` | The 240-row output of `fetch_tlc.ipynb`, included so you can skip step 1 |
| `requirements.txt` | Pinned package versions |

## The question

A marketplace has a fixed bonus budget and many places it could spend it.
Where does the next dollar do the most good? Answering that using: **causal inference** 
to estimate what a bonus actually changes in each zone, and **optimization (MIP)** 
to turn those estimates into a plan.

## What was found ($50k budget, 12 zones, 4 weeks)

| Strategy | Long waits prevented |
| --- | --- |
| LP (continuous relaxation) | 877 |
| Split budget by trip volume | 978 |
| Split budget by long-wait gap | 971 |
| **MIP (one spend level per zone per week)** | **1,134** |
| Oracle (knows the true response curves) | 1,182 |

- The MIP prevents about **16% more long waits** than the common-sense
  rules for the same money, and gets within **4%** of a perfect-knowledge plan.
- Rules of thumb ("busiest zones get the most") fail because the zone with the
  most trips isn't always the zone where a dollar changes the most.

## The catch: the optimizer's curse

An optimizer picks the options whose estimates look best, so it also picks
the options whose estimates are most likely to be too high. In my repeated
runs, the plan's promised result was **overstated 80% of the time, by 4.6%
on average**. So, the optimizer is only as good as the causal
estimates you feed it, so discount its forecast or validate it with an
experiment.

## Takeaways

1. Measure the *causal* effect of spend per zone, not just where the demand is.
2. Use a MIP to allocate the budget: it handles real-world menus of spend levels.
3. Expect the plan's forecast to be optimistic, and test before you scale.

