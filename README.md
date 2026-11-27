# Vanguard Digital Journey A/B Test

Product teams need to establish whether a redesign improves customer outcomes enough to justify further investment. In this collaborative Ironhack project, we examined approximately 69,447 reconstructed digital journeys and compared valid completion in the existing and redesigned experiences.

## Results

| Metric | Control | Test |
|---|---:|---:|
| Valid completion | 45.98% | 48.10% |
| Median duration | 160 seconds | 168 seconds |

The gain of 2.12 percentage points was statistically significant (p < 0.001), but the relative improvement of approximately 4.6% fell short of the predefined 5% target. Users under 40 showed the strongest relative improvement (8.73%). More repeated interactions at several stages suggest remaining friction.

**Recommendation:** Retain promising redesign elements, investigate repeated interactions and drop-off, and run a follow-up controlled test before a full rollout.

At one million comparable journeys, the observed uplift would correspond to about 21,200 additional valid completions if it persisted. This is an illustrative projection, not measured revenue or account growth.

## Approach and contributions

We grouped event records by variation, client and visit, defined completion as reaching Start, Steps 1 to 3 and Confirm in order, and compared outcomes using statistical tests and Tableau.

- Kyle Haustein: data foundation, demographics, completion, uplift and business metrics.
- Marta Marta Guzmán: journey duration and efficiency.
- Shilpa vk: navigation behavior and interaction friction.

## Explore the analysis

- [Completion and drop-off notebook](Notebooks/03a_completion_and_dropoff.ipynb)
- [Hypothesis testing notebook](Notebooks/04a_completion_hypothesis_testing.ipynb)
- [Duration analysis](Notebooks/03b_time_and_efficiency.ipynb)
- [Navigation analysis](Notebooks/03c_errors_and_navigation.ipynb)
- [Tableau workbook](Tableau%20files/Project%202%20Dashboard.twbx)
- [Team presentation](Presentations/Gryffindata%20Project%20Presentation.pptx)

This educational case uses a Vanguard-labeled dataset and was not commissioned by Vanguard. Repeated actions are a friction proxy, not confirmed errors; demographic balance does not establish random assignment. Revenue impact cannot be estimated without value per completion.
