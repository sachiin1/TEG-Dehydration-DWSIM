# TEG Natural Gas Dehydration: Absorber Simulation in DWSIM

Author: Sachin Kumar, Chemical Engineering, NIT Agartala

## Objective
Find the lean TEG rate and purity needed to bring water in the dry gas down to 0.00008 mole fraction.

## Model
- DWSIM, Peng-Robinson property package
- Absorber: 5 equilibrium stages, 7000 kPa
- Wet gas: 11,500 kmol/h, 47 °C, water mole fraction 0.00223
- Lean TEG: 57 °C

![DWSIM flowsheet diagram](TEG_dehydration_PFD.svg)

The diagram shows the full process. The absorber is simulated in detail. No lean/rich heat exchanger is used; regeneration is simplified to heating and a single-stage flash, and the recycle loop is open.

## Results

| Lean TEG (kg/h) | Purity (wt%) | Water in dry gas (mole fraction) |
|---|---|---|
| 5,200 | 98.86 | 0.00174 |
| 50,000 | 98.86 | 0.000254 |
| 100,000 | 98.86 | 0.00022 |
| 20,000 | 99.9 | 0.000619 |
| 30,000 | 99.9 | 0.000289 |
| 40,000 | 99.9 | 0.000143 |
| 50,000 | 99.9 | 0.000079 |

The target was met at 50,000 kg/h with 99.9 wt% TEG.

Simplified regeneration gave hot lean TEG at about 196 °C with a TEG mole fraction of 0.973 (roughly 99.7 wt%). This is below the 99.9 wt% used to meet the target.

## Limitations
- The property model has not been validated for the TEG and water system.
- The required rate is about 10 times the base case in the source study.
- No regeneration column or closed recycle. Energy use and cost were not studied.

## Source
Feed data: Salman et al., TEG natural gas dehydration study, [ORBi, University of Liège](https://orbi.uliege.be/bitstream/2268/320543/1/1-s2.0-S1004954120301099-main%20%283%29.pdf)

Prepared with help from an AI assistant.
