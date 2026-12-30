# BatteryReclaim Lab

Where does the lithium go after leaching, and how much product revenue would a recycling route need to cover its listed costs? I examined these questions in two literature-based studies of lithium iron phosphate (LFP) battery recycling.

| Study | Basis | Finding |
| --- | --- | --- |
| Lithium recovery | 1,000 kg of source black mass containing 29.0 kg of lithium | After assumed entrainment, purification, precipitation, isolation and washing losses, the model assigns 19.15 kg Li to candidate product, or 66.02% of feed lithium. |
| Pilot cost reconstruction | A separate paper's 2-tonne powder ledger | The source lists CNY 44,962.50 in costs and CNY 58,975 in historical revenue. Crediting 76.24% of each revenue stream would cover the listed costs. |

The first figure is modeled elemental lithium in a candidate product. Product purity and saleability require measurements. The second calculation uses historical prices and excludes additional site energy, labour and capital costs. The two studies describe different feedstocks and boundaries.

I used Python for the balances and sensitivity analysis, Excel for independent formula checks, and MATLAB with CoolProp for pure-water thermal checks. Source papers underpinning the two cases are linked below.

- [Selective leaching study](https://doi.org/10.1007/s40831-026-01568-y)
- [Pilot process study](https://doi.org/10.11949/0438-1157.20240004)

For access to my working files or permission to reuse my original materials, [Contact me on LinkedIn](https://www.linkedin.com/in/rohith-s-ragavan/). Published research is available under the terms stated by its publisher.
