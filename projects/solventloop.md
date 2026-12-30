# SolventLoop

SolventLoop examines how much external energy a vacuum distillation column could save while recovering N-methyl-2-pyrrolidone (NMP) from water. I used DWSIM flowsheets and MATLAB checks to compare a conventional column, feed preheating, and four-stage mechanical vapour recompression (MVR).

| Engineering question | Result on the stated basis |
| --- | --- |
| What did feed preheating save after allowing for exchanger losses? | The corrected nominal case used 2.51% less reboiler duty per kilogram of recovered NMP. It assumed a 2 kPa pressure drop on each exchanger side and 0.5 kW of heat loss. |
| Did the preheating result survive changes in the feed and exchanger performance? | Sixteen matched comparisons passed the study criteria. The lowest calculated exchanger temperature approach was 14.33 K across these comparisons. |
| How much energy did MVR displace? | For 16 deterministic scenarios, external heat plus electricity, counted equally in kWh, fell 70.55–73.99% against the corresponding same-column passive case. |
| Would that justify a retrofit? | Against the same-column passive case, the illustrative USD 500,000 installation had an NPV of about −USD 332,098. The capital break-even point was approximately USD 235,756. |

The passive case uses a 1,000 kg/h feed at 40 wt% NMP. The original idealised screen covered 18 matched pairs. The corrected comparison includes exchanger losses. The MVR economics depend on the reference case, utility prices and assumed capital cost.

This was a self-directed, AI-assisted computational study. High-temperature fluid properties, equipment quotes and plant measurements would be needed for an installation decision.

For access to my working files or permission to reuse my original materials, [Contact me on LinkedIn](https://www.linkedin.com/in/rohith-s-ragavan/). Published research is available under the terms stated by its publisher.
