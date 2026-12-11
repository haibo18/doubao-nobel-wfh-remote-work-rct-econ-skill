# The Working-from-Home (WFH) Randomized Controlled Trial: the Bloom–Liang–Roberts–Ying Ctrip Study and Remote-Work Productivity

- Date: 2026-12-11 17:20 (Asia/Shanghai)
- Field: Economics (Sveriges Riksbank Prize in Economic Sciences track)
- Status: Open — formal statement placeholder, NOT proved

> Honesty boundary: this repository treats "likely to win a Nobel this year" as a topic judgment based on public heat and influence. It is **not a prize prediction** and does not represent original research. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass, and `sorry` does not mean a proof is complete.

## Research Background

Remote work (working from home, WFH) became a central topic of organizational management and labor economics before and after the COVID-19 pandemic: firms feared "shirking from home" when employees left on-site supervision, while workers valued saved commuting and flexibility. The milestone that moved this question from slogan debate to credible causal identification is the 2015 Quarterly Journal of Economics paper "Does Working from Home Work? Evidence from a Chinese Experiment" (QJE 130(1): 165–218) by Nicholas Bloom (Stanford), James Liang (Ctrip), John Roberts (Stanford) and Zhichun Jenny Ying.

The setting was the call centers in Shanghai and Nantong of Ctrip, a NASDAQ-listed Chinese travel agency with about 16,000 employees. Launched on 6 December 2010 and lasting nine months: of 996 customer-service representatives in the Shanghai airfare and hotel booking departments, about 508 volunteered; after screening for at least six months of tenure, broadband access at home, and a private room at home, 249 were eligible. They were randomized by birthday parity — even birthdays to the treatment group working from home, odd birthdays to the office control group. The treatment group used a hybrid arrangement: four shifts at home and one shift per week back in the office. Both groups used identical IT equipment, work-order flow, pay and promotion rules; the only systematic difference was work location, which separates WFH (flexi-place) from bundled factors such as flexible hours (flexi-time).

Main results: over nine months home workers raised performance by about 13%, of which about 9% came from more minutes logged on shift (fewer breaks and sick days, no commute) and about 4% from more calls per minute (attributed to a quieter, more convenient home environment); there was no spillover to the control group; home workers halved attrition (about a 50% fall), reported higher satisfaction, and showed no drop in call quality; the one cost was a lower promotion rate conditional on performance, attributed to reduced face-to-face contact and training opportunities with team leaders. After the firm rolled WFH out company-wide and let experimental employees rechoose, over half switched and selection plus learning effects roughly doubled the total gain to about 22%.

Boundary note: Nicholas Bloom is also a co-author of the Economic Policy Uncertainty (EPU) index (Baker–Bloom–Davis newspaper-based index), covered separately in another repository in this series; this repository focuses on his independent WFH organizational-experiment line. The remote-work direction itself has not received the Nobel Memorial Prize in Economic Sciences; the 2026 Prize was awarded to Robert E. Hall and Michael Woodford (monetary-policy / information-economics directions), which this topic avoids.

## Open Problem

This direction is not a theorem provable in mathematics; it is an open question in empirical causal and organizational evaluation (the repository carries only a Lean 4 placeholder stub):

> Under which occupations, team sizes, home environments and hybrid schedules do the WFH gains in productivity, retention and satisfaction measured at the Ctrip call center generalize? After counting the costs of reduced promotion, weaker coordination and diminished innovation spillovers from less face-to-face contact, how does the net effect of remote/hybrid work on firms and workers vary by job and period?

Sub-questions for further study: differences in WFH effects between routine repetitive tasks and collaborative/creative jobs; how the hybrid ratio (fully remote vs 1–2 in-office days per week) relates to performance, promotion and innovation; decomposing self-selection and learning effects; differences between forced pandemic remote work and voluntary remote work; long-run effects of remote work on regional housing, commuting and the geography of labor.

## Expected Contribution

- Record a milestone study identifying the causal effect of WFH through an internal firm randomized controlled trial: group design, hybrid schedule, performance decomposition (minutes vs calls-per-minute), attrition and promotion outcomes.
- Distinguish WFH (work location) from flexible hours (work time), and draw a clear boundary with the same author's EPU uncertainty line.
- Provide a fact traceable to the QJE original, the J-PAL evaluation and the AEA working paper, for later verification of sample sizes, assignment rules and effect sizes.

## Limitations and Risks

- "Likely to win" is a topic judgment, not a prediction: the WFH experiment and remote-work economics have not received the Nobel Economics Prize; this repository makes no claim about any future award.
- The empirical causal claim cannot be proved as a theorem; `candidateStatement` is only a placeholder `True`, and `sorry` is an open goal, not a completed argument.
- Internal validity is strong (random assignment) but external validity is limited: the sample is repetitive call-center phone service, so effects do not directly extrapolate to R&D, management, creative or strongly collaborative jobs; the nine-month window and the 2010–2011 setting differ from the post-pandemic hybrid ecosystem.
- Effect sizes (13%, 50% attrition fall, 22% post-reselection gain) come from the original paper; secondary figures (e.g., per-employee annual cost savings) should be checked against the QJE original before citation.

## References

1. Original: Bloom N., Liang J., Roberts J., Ying Z. J. (2015), Does Working from Home Work? Evidence from a Chinese Experiment, *Quarterly Journal of Economics* 130(1): 165–218 (Oxford Academic): https://academic.oup.com/qje/article-abstract/130/1/165/2337855
2. J-PAL (Abdul Latif Jameel Poverty Action Lab) project page on the Ctrip evaluation (sample, assignment, performance and promotion results): https://www.povertyactionlab.org/es/print/pdf/node/1784
3. AEA 2013 conference working-paper PDF (the 996/508/249 sample chain and the five main results): https://www.aeaweb.org/conference/2013/retrieve.php?pdfid=495
4. IFPTE telework–productivity literature review (including Choudhury et al. 2020 USPTO work-from-anywhere natural experiment and later evidence): http://www.ifpte98.org/uploads/1/2/5/6/125650919/teleworking_lit_review.pdf
5. Clarivate 2025 Citation Laureates announcement (economics covers remote work, automation, inequality, and the economic impact of culture and discrimination; Bloom is the uncertainty-direction laureate): https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
6. MIT Economics 2025 Citation Laureates announcement (the Autor–Katz, Bertrand–Mullainathan and Bloom group): https://economics.mit.edu/news/david-autor-and-sendhil-mullainathan-named-2025-clarivate-citation-laureates

## Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # Section-aligned English abstract (this file)
├── Topic.lean       # Lean 4 open-problem placeholder stub (empirical topic, no natural theorem)
├── lakefile.toml    # Lake config, lean_lib named NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # Ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md     # 0.1.0 initial entry (bilingual)
```

## License

This repository is released under Apache-2.0; its content is a survey of public materials and claims no copyright over journal papers or research facts.
