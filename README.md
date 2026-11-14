# Vanguard A/B Test Analysis

**GryffinData Analytics — Ironhack Data Analytics Project**

*Collaborative educational case study using a Vanguard-labeled dataset; not commissioned by or affiliated with Vanguard.*

## Project overview

This project evaluates an A/B test of Vanguard’s redesigned digital customer journey. The analysis compares the existing **Control** experience with the redesigned **Test** experience to determine whether the redesign improved successful completion, reduced journey abandonment, and created a smoother user experience.

The project combines Python analysis, statistical testing, Tableau dashboarding, and business storytelling.

## Business question

> Does the redesigned experience meaningfully improve the percentage of clients who validly complete the process?

Success was evaluated using two separate standards:

- **Statistical significance:** Is the observed difference unlikely to be explained by random variation?
- **Business significance:** Does Test improve completion by at least **5% relative to Control**?

A result can be statistically significant without meeting the business target.

## Team

- **Kyle Haustein** — data foundation, demographic analysis, valid completion, uplift, and business metrics
- **Marta Marta Guzmán** — journey-duration and efficiency analysis
- **Shilpa vk** — navigation behavior, interaction friction, and customer-journey insights

## Data and unit of analysis

The source data include:

- client demographics
- A/B test assignment
- timestamped digital-process events

The raw web-behavior dataset contains one row per recorded event. For analysis, events were grouped into customer journeys using:

```text
Variation + Client ID + Visit ID
```

The final journey-level dataset contains approximately **69,447 journeys**.

## Primary KPI definitions

| KPI | Definition |
|---|---|
| **Valid completion rate** | Percentage of journeys that reached `Start → Step 1 → Step 2 → Step 3 → Confirm` in the required order. Repeated or backward actions were allowed if the full sequence was ultimately completed. |
| **Absolute uplift** | Test completion rate minus Control completion rate, expressed in percentage points. |
| **Relative lift** | Absolute uplift divided by the Control completion rate. This was compared with Vanguard’s 5% business target. |
| **Step reach** | Percentage of journeys that recorded a given process step at least once. |
| **Journeys lost** | Number of journeys that reached one process step but did not reach the next step. |
| **Median journey duration** | Time between the first and last event in a journey. Median was used because duration data were right-skewed and contained extreme outliers. |
| **Average step interactions per visit** | Average number of times a process step was recorded within visits that reached that step. Values above 1 suggest repeated or revisited steps but do not prove a technical error. |
| **Age-group relative improvement** | Relative completion improvement of Test over Control calculated separately for each age group. |

## Analytical workflow

1. Imported and inspected the demographic, experiment, and web-behavior datasets.
2. Cleaned identifiers, categories, timestamps, and missing values.
3. Reconstructed chronological customer journeys.
4. Created journey-level completion, reach, timing, and interaction features.
5. Checked whether Control and Test were reasonably balanced across available demographics.
6. Compared valid completion rates with a two-sample Z-test for proportions.
7. Examined journey-duration distributions using medians and a Mann–Whitney U test.
8. Compared step reach and journeys lost between consecutive process stages.
9. Analyzed repeated step interactions as a proxy for possible navigation friction.
10. Evaluated completion uplift across age groups.
11. Built a Tableau dashboard and a business-facing presentation.

## Key findings

### 1. Test improved valid completion

| Variation | Valid completion rate |
|---|---:|
| Control | **45.98%** |
| Test | **48.10%** |

- **Absolute uplift:** +2.12 percentage points
- **Relative lift:** approximately +4.6%
- **Business target:** +5% relative lift

The redesigned experience improved valid completion, but the relative improvement fell slightly below the predefined business target.

### 2. The completion difference was statistically significant

A two-sample Z-test for proportions found that Test completion was statistically higher than Control:

```text
p < 0.001
```

This means the observed lift is unlikely to be explained by random sampling variation alone. It does not mean the business target was achieved.

### 3. Test retained more users after the initial stage

Control experienced a sharper loss between **Start and Step 1**, while Test retained more users through much of the main journey.

Transition metrics are sensitive to their denominator, so the project distinguishes clearly between:

- raw step reach
- journeys lost
- valid ordered completion

### 4. More users completed Test, but the journey took longer

| Variation | Median journey duration |
|---|---:|
| Control | approximately **160 seconds** |
| Test | approximately **168 seconds** |

The typical Test journey took about **8 seconds longer**. Because duration data were strongly right-skewed, medians and non-parametric testing were more appropriate than relying only on averages.

### 5. Interaction patterns suggest remaining friction

Test recorded more average interactions at **Start**, **Step 1**, and **Confirm**.

An interaction value above 1 means that some users repeated or revisited a step. This may indicate navigation friction, uncertainty, refreshing, or repeated actions, but it should not automatically be labeled as a confirmed error.

### 6. Younger clients responded most strongly

Relative completion improvement by age group:

| Age group | Relative improvement |
|---|---:|
| Under 40 | **8.73%** |
| 40–59 | **1.50%** |
| 60+ | **3.56%** |

Only the Under-40 group exceeded the 5% relative-improvement target.

## Business impact scenario

If the observed **2.12-percentage-point** uplift persisted across **1,000,000 comparable annual journeys**:

```text
1,000,000 × 2.12% = approximately 21,200 additional valid completions
```

This is a scale projection, not a measured revenue result. The available dataset does not provide enough information to calculate revenue, funded-account value, or assets under management per completion.

## Recommendation

Use the redesigned experience as the preferred direction, but do not treat the current Test version as fully optimized.

Recommended next actions:

1. Retain the redesign elements that improved completion.
2. Run a focused UX and engineering sprint on Steps 1 through 3.
3. Review repeated interactions, input validation, navigation flow, and confirmation behavior.
4. Retest the optimized version against the 5% relative-improvement target.
5. Continue monitoring duration, completion, step reach, and interaction metrics after deployment.

## Dashboard and presentation

The Tableau dashboard compares:

- valid completion
- journeys lost between process steps
- median duration
- average step interactions per visit
- demographic performance

The presentation and dashboard use a shared visual system:

| Purpose | Color |
|---|---|
| Control | `#516067` |
| Test | `#A74A43` |
| Target / benchmark | `#C38D4F` |
| Primary text | `#38322C` |
| Neutral background | `#D8CFC0` |

## Repository structure

The files currently published in this repository are organized as follows:

```text
vanguard-ab-test/
├── README.md
├── VanGuard README.md
├── Notebooks/
│   ├── Vanguard_EDA.ipynb
│   ├── 03a_completion_and_dropoff.ipynb
│   ├── 03b_time_and_efficiency.ipynb
│   ├── 03c_errors_and_navigation.ipynb
│   ├── 04a_completion_hypothesis_testing.ipynb
│   ├── 04b_additional_hypothesis_test.ipynb
│   ├── 04c_experiment_evaluation.ipynb
│   └── Tableau Master dataframe.ipynb
├── Tableau files/
│   └── Project 2 Dashboard.twbx
├── Presentations/
│   └── Gryffindata Project Presentation.pptx
├── raw data/
│   └── source demographic, assignment, and web-event files
└── processed data/
    └── derived metrics and analysis-ready datasets
```

## Explore the analysis

- [Completion and drop-off analysis](Notebooks/03a_completion_and_dropoff.ipynb)
- [Completion hypothesis testing](Notebooks/04a_completion_hypothesis_testing.ipynb)
- [Journey duration and efficiency analysis](Notebooks/03b_time_and_efficiency.ipynb)
- [Interaction and navigation analysis](Notebooks/03c_errors_and_navigation.ipynb)
- [Tableau packaged dashboard](Tableau%20files/Project%202%20Dashboard.twbx)
- [Stakeholder presentation](Presentations/Gryffindata%20Project%20Presentation.pptx)

You can browse the notebooks directly on GitHub. To run them locally, install Python and Jupyter with the analysis packages listed below, and review each notebook's file paths to point to your local copy of the source and processed data. There is currently no requirements.txt in this repository. The packaged Tableau workbook can be downloaded and opened with a compatible Tableau application.

## Tools used

- Python
- pandas
- NumPy
- SciPy
- statsmodels
- Matplotlib
- Seaborn
- Jupyter Notebook
- Tableau
- Git and GitHub
- PowerPoint / Canva

## Important interpretation notes

- **Valid completion** is not the same as simply reaching the Confirm page.
- **2.12 percentage points** and **4.6% relative lift** describe different quantities.
- A very small p-value indicates statistical evidence, not guaranteed business value.
- Average step interactions are a friction proxy, not a confirmed error rate.
- Final-stage drop-off results must always state the numerator and denominator.
- Revenue or AUM impact should not be claimed without a defensible value per completion.
- Similar demographic distributions support balance checks but do not independently prove random assignment.

## Project conclusion

The redesigned journey produced a statistically significant increase in valid completion and showed meaningful improvement at Vanguard’s scale. However, it fell just short of the 5% relative-improvement target and increased typical journey duration. The strongest business decision is therefore to retain the redesign’s successful elements, improve the remaining interaction friction, and run a follow-up controlled test.
