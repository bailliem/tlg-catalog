# TLG Catalog: Package Usage by Domain

---

## DEMOGRAPHY & BASELINE CHARACTERISTICS

**Table**: DMT01
**Articles**: 1

### Packages Used
```
Core:
  ✓ tern              - analyze_vars() for baseline statistics
  ✓ dplyr             - mutate() for derived variables, left_join() for combining datasets
  ✓ tidyr             - For reshaping if needed

Support:
  ✓ random.cdisc.data - Load ADSL, ADVS, ADSUB
  ✓ rtables           - Table layout and formatting
  ✓ quarto            - Document rendering
  ✓ knitr             - Code execution
  ✓ testthat          - Snapshot testing
```

### Key Pattern
```r
adsl %>%
  df_explicit_na() %>%                    # tern
  mutate(AGEGR1 = ...) %>%                # dplyr
  var_relabel(AGEGR1 = "Age Group") %>%   # tern
  basic_table() %>%                       # tern
  split_cols_by("ARM") %>%                # tern
  analyze_vars(vars = c(...)) %>%         # tern
  build_table(adsl)                       # rtables
```

### Why This Package Combination?
- **tern** provides domain-aware statistical summaries
- **dplyr** handles data transformation naturally
- **rtables** creates professional hierarchical output
- Cross-dataset joins combine related data (vitals, BMI)

---

## ADVERSE EVENTS (SAFETY)

**Tables**: AET01-AET13 (13 variants)
**Listings**: AEL01-AEL03 (3 variants)
**Articles**: 16 total

### Packages Used
```
Core:
  ✓ tern              - count_patients_with_event(), count_patients_with_flags()
  ✓ dplyr             - Extensive flag creation (SER, SERWD, CTC35, etc.)
  ✓ forcats           - Factor handling for medical coding hierarchy

Advanced Processing:
  ✓ rtables           - Hierarchical (SOC → HLT → PT) table structure
  ✓ rlistings         - Patient-level AE detail listings
  ✓ stringr           - Parsing medical coding terms

Data:
  ✓ random.cdisc.data - CADAE (adverse events dataset)

Publishing:
  ✓ quarto            - Multi-variant articles (standard, with filtering, etc.)
  ✓ knitr             - Custom hooks for flag validation
  ✓ teal              - Interactive AE explorer
  ✓ teal.modules.clinical - tm_t_ae() module

Testing:
  ✓ testthat          - Heavy snapshot testing (flags must be correct)
```

### Key Pattern: Flag Creation
```r
adae %>%
  filter(ANL01FL == "Y") %>%                          # dplyr
  mutate(
    SER = with_label(AESER == "Y", "Serious AE"),    # tern
    SERWD = with_label(                               # dplyr + tern
      AESER == "Y" & AEACN == "DRUG WITHDRAWN",
      "Serious AE leading to withdrawal"
    ),
    CTC35 = with_label(                               # forcats-like logic
      AETOXGR %in% c("3", "4", "5"),
      "Grade 3-5 AE"
    )
  ) %>%

  # Build table with flag analysis
  basic_table() %>%
  split_cols_by("ACTARM") %>%
  split_rows_by("AEBODSYS") %>%                       # Medical hierarchy
  summarize_num_patients() %>%
  count_occurrences("AEDECOD") %>%
  build_table(adae) %>%
  prune_table() %>%                                   # Remove sparse rows
  sort_at_path(score_occurrences)                     # Sort by frequency
```

### Key Pattern: Hierarchical Structure
```
Adverse Events Table
├── Body System (AEBODSYS) - SOC from medical coding
│   ├── High-Level Term (AEHLT) - HLT
│   │   └── Preferred Term (AEDECOD) - PT (lowest level)
│   └── Each level shows patient counts + percentages
```

### Why This Package Combination?
- **tern** + **dplyr** = flag creation is natural and readable
- **rtables** = handles arbitrary nesting depth
- **forcats** = maintains factor ordering for medical codes
- **rlistings** = patient-level detail for auditing
- **teal** = interactive exploration without opening spreadsheets

---

## LABORATORY RESULTS

**Tables**: LBT01-LBT18 (18 variants)
**Listings**: LBL01-LBL02 (2 variants)
**Articles**: 20 total

### Packages Used
```
Core:
  ✓ tern              - analyze_colvars() with custom afun()
  ✓ dplyr             - Filter by PARAM, AVISIT, derive CHG

Advanced:
  ✓ tidyr             - Reshape if combining multiple parameters
  ✓ lubridate         - Date-based filtering (rare)
  ✓ forcats           - Visit ordering (BASELINE before post-baseline)

Output:
  ✓ rtables           - Parallel columns (Value | Change)
  ✓ rlistings         - Lab value detail listings

Data:
  ✓ random.cdisc.data - CADLB (lab results dataset)

Publishing:
  ✓ quarto            - Document rendering
  ✓ knitr             - Caching expensive computations
  ✓ teal              - Interactive lab explorer
  ✓ teal.modules.clinical - tm_t_lab() module

Testing:
  ✓ testthat          - Snapshot testing
```

### Key Pattern: Conditional Analysis
```r
# Custom analysis function: hide CHG at baseline
afun <- function(x, .var, .spl_context, ...) {
  is_chg <- .var == "CHG"
  is_baseline <- .spl_context$value[which(.spl_context$split == "AVISIT")] == "BASELINE"

  if (is_baseline && is_chg) return(NULL)  # Don't show change at baseline

  in_rows(
    "n" = sum(!is.na(x)),
    "Mean (SD)" = c(mean(x, na.rm = TRUE), sd(x, na.rm = TRUE)),
    "Median" = median(x, na.rm = TRUE)
  )
}

lyt <- basic_table() %>%
  split_cols_by("ACTARM") %>%
  split_rows_by("AVISIT", split_fun = drop_split_levels) %>%
  split_cols_by_multivar(vars = c("AVAL", "CHG")) %>%  # Parallel columns
  analyze_colvars(afun = afun)
```

### Key Pattern: Parallel Columns
```
                 A: Drug X         B: Placebo
             Value | Change   Value | Change
BASELINE      125.2      —     124.8      —
WEEK 1        123.1   -2.1    123.5   -1.3
WEEK 2        120.5   -4.7    122.1   -2.7
```

### Why This Package Combination?
- **tern** = context-aware analysis (knows about AVISIT split)
- **dplyr** = handles baseline/change calculation naturally
- **forcats** = ensures proper visit ordering
- Parallel columns = professional, efficient reporting
- **teal** = statistician can interactively subset by parameter

---

## VITAL SIGNS

**Tables**: VST01-VST02 (2 variants)
**Listings**: VSL01 (1 variant)
**Articles**: 3 total

### Packages Used
```
Core:
  ✓ tern              - analyze_colvars() (same as lab results)
  ✓ dplyr             - Similar filtering/derivation as labs

Output:
  ✓ rtables           - Same parallel columns layout as labs
  ✓ rlistings         - Vital signs detail listings

Data:
  ✓ random.cdisc.data - CADVS (vital signs dataset)

Publishing & Testing:
  ✓ quarto, knitr, testthat, teal
```

### Key Difference from Labs
**Synthetic visit creation**:
```r
# Create "Post-Baseline Maximum" synthetic visit
advs_max <- advs %>%
  filter(AVISIT != "BASELINE") %>%
  group_by(USUBJID, PARAM) %>%
  slice_max(order_by = AVAL, n = 1) %>%
  mutate(AVISIT = "Post-Baseline Maximum")

# Stack with original visits
advs <- bind_rows(advs, advs_max)
```

### Why This Package Combination?
- Nearly identical to **Lab Results** pattern
- Added complexity: synthetic visits (max/min/last over time)
- Uses **dplyr** for visit derivation

---

## EFFICACY & STATISTICAL ANALYSIS

**Tables**: AOVT01-02, RSPT01, COXT01-02, MMRMT01, RBMIT01, etc. (15+ variants)
**Graphs**: KMG01, MMRMG01-02, FSTG01-02 (5 variants)
**Articles**: 20+ total

### Packages Used

#### A. ANCOVA (Continuous Endpoints)
```
Core:
  ✓ tern              - summarize_ancova() with adjusted means
  ✓ dplyr             - Baseline/change derivation
  ✓ broom             - Tidy model output
  ✓ random.cdisc.data - ADLB or ADQS data
  ✓ rtables           - Effect + CI + p-value layout
  ✓ teal              - Interactive efficacy explorer
```

#### B. Binary Response (RSPT01 - "Best Overall Response")
```
Core:
  ✓ tern              - estimate_proportion, estimate_proportion_diff,
                        test_proportion_diff, estimate_odds_ratio,
                        estimate_multinomial_response
  ✓ dplyr             - Create binary response indicator (is_rsp)
  ✓ binom             - Underlying CI methods

Data Processing:
  ✓ forcats           - relevel() to set reference arm
  ✓ random.cdisc.data - CADRS (response dataset)

Output:
  ✓ rtables           - Multi-section table (prop, diff, test, OR)
  ✓ teal              - Interactive response explorer
```

**Code Pattern**:
```r
anl <- anl %>%
  mutate(
    is_rsp = AVALC %in% c("CR", "PR"),      # dplyr
    ARM = relevel(ARM, ref = "A: Drug X")   # forcats
  )

lyt <- basic_table() %>%
  split_cols_by(var = "ARM", ref_group = "A: Drug X") %>%
  estimate_proportion(vars = "is_rsp") %>%           # tern + binom
  estimate_proportion_diff(vars = "is_rsp") %>%      # tern + binom
  test_proportion_diff(vars = "is_rsp") %>%          # tern + stats
  estimate_odds_ratio(vars = "is_rsp") %>%           # tern + broom
  estimate_multinomial_response(var = "rsp_lab") %>% # tern
  build_table(df = anl)
```

#### C. Survival Analysis (COXT01-02)
```
Core:
  ✓ tern              - summarize_coxreg() with hazard ratios
  ✓ broom             - Tidy cox model output
  ✓ random.cdisc.data - CADTTE (time-to-event data)
  ✓ dplyr             - Create EVENT flag from CNSR

Statistical:
  ✓ stats             - Implicit: base survival package

Output:
  ✓ rtables           - Effect + CI + p-value for HR
```

#### D. Mixed Models (MMRMT01)
```
Core:
  ✓ tern.mmrm         - fit_mmrm() for complex longitudinal data
  ✓ broom             - tidy(mmrm_fit) for results
  ✓ dplyr             - Data preparation

Advanced:
  ✓ random.cdisc.data - ADLB with multiple visits

Output:
  ✓ rtables           - Adjusted means + CI
  ✓ teal              - Diagnostic plots
```

#### E. Missing Data (RBMIT01)
```
Core:
  ✓ tern.rbmi         - Reference-based multiple imputation
  ✓ dplyr             - Data setup
  ✓ broom             - Tidy imputation results

Regulatory:
  ✓ random.cdisc.data - ADLB with missing data

Output:
  ✓ rtables           - Sensitivity analysis results
```

### Efficacy Graphs
```
Core:
  ✓ tern              - g_km() for Kaplan-Meier
  ✓ ggplot2           - Line plots, error bars for PK
  ✓ nestcolor         - Consistent arm colors
  ✓ ggrepel           - Label placement (if points overlap)
  ✓ cowplot           - Multi-panel layouts (rare)
  ✓ scales            - Axis formatting
  ✓ svglite           - SVG export

Interactive:
  ✓ teal              - Interactive plot modules
  ✓ teal.modules.general - tm_g_lineplot, tm_g_scatterplot
```

### Why This Package Combination?
- **tern** = all standard efficacy methods pre-implemented
- **broom** = standardizes model output across different methods
- **binom** = multiple CI methods support regulatory preferences
- **tern.mmrm** + **tern.rbmi** = advanced missing data handling
- **ggplot2** + **nestcolor** = publication-ready graphs

---

## PHARMACOKINETIC (PK)

**Tables**: PKPT02, PKPT08 (2 variants)
**Graphs**: PKCG01-03, PKPG01-06 (9 variants)
**Listings**: PKCL02 (1 variant)
**Articles**: 12 total

### Packages Used
```
Core:
  ✓ tern              - g_km() for concentration curves (indirectly)
  ✓ dplyr             - Heavy filtering (TIME, PARAMCD)
  ✓ tidyr             - Reshape concentration data (wide ↔ long)

Visualization:
  ✓ ggplot2           - Scatter plots, line plots, error bars
  ✓ ggrepel           - Individual ID labels (prevents overlap)
  ✓ nestcolor         - Arm color consistency
  ✓ scales            - Log scales (for dose-response curves)
  ✓ svglite           - SVG export

Output:
  ✓ rtables           - Summary table (mean, SD, range by time)
  ✓ rlistings         - Individual concentration listings

Data:
  ✓ random.cdisc.data - CADPK (pharmacokinetic data)

Interactive:
  ✓ teal              - PK concentration explorer
  ✓ teal.modules.general - tm_g_lineplot for concentrations
```

### Key Pattern: Time-Concentration Curve
```r
library(ggplot2)
library(dplyr)
library(nestcolor)

pk_summary <- cadpk %>%
  filter(PARAMCD == "CONC") %>%
  group_by(ARM, TIME) %>%
  summarise(
    mean_conc = mean(AVAL, na.rm = TRUE),
    sd_conc = sd(AVAL, na.rm = TRUE),
    .groups = "drop"
  )

plot <- ggplot(pk_summary, aes(x = TIME, y = mean_conc, color = ARM, group = ARM)) +
  geom_line(size = 1) +
  geom_point(size = 3) +
  geom_errorbar(aes(ymin = mean_conc - sd_conc, ymax = mean_conc + sd_conc),
                width = 0.1) +
  scale_color_manual(values = nestcolor::nest_palette) +
  scale_y_continuous(trans = "log10") +  # Log scale
  labs(title = "Mean PK Concentration Over Time",
       x = "Time (hours)", y = "Concentration (ng/mL)")
```

### Why This Package Combination?
- **ggplot2** + **nestcolor** = professional visualization
- **ggrepel** = individual concentration points don't clutter
- **scales** = log transformations common in PK
- **tidyr** = frequent reshaping of time-concentration data
- **teal** = pharmacokineticists explore dose-response interactively

---

## SAFETY INTEGRATED TABLES

**Tables**: RMPT01-06 (6 variants)
**Articles**: 6 total

### Packages Used
```
Core:
  ✓ tern              - Multiple analysis functions chained
  ✓ dplyr             - Extensive filtering and flag creation
  ✓ rtables           - Complex hierarchies (multiple splitting dimensions)

Data:
  ✓ random.cdisc.data - CADAE, ADSL, multiple datasets joined

Output:
  ✓ quarto            - Multi-variant articles
  ✓ teal              - Interactive safety summary
  ✓ teal.modules.clinical - Multiple clinical modules

Testing:
  ✓ testthat          - Heavy snapshot testing
```

### Key Pattern: Risk Management Plan Table
```r
# Combines multiple safety metrics:
# - Patient counts by arm
# - Event rates + percentages
# - Serious events
# - Related events
# - Grade 3+ events
# All in hierarchical structure

lyt <- basic_table(show_colcounts = TRUE) %>%
  split_cols_by("ACTARM") %>%
  split_rows_by("METRIC_CATEGORY") %>%  # Safety metric type
  summarize_num_patients() %>%
  count_patients_with_flags(...) %>%
  count_occurrences(...) %>%
  build_table(adae, alt_counts_df = adsl)
```

---

## GRAPHS (NON-EFFICACY)

**Graph Types**: Change from baseline (CIG01), Mean plots (MNG01), Box-whisker (BWG01), Bar (BRG01), Line (LTG01), IP plot (IPPG01)
**Articles**: 7-8 non-efficacy graphs

### Packages Used
```
Core:
  ✓ ggplot2           - Core visualization
  ✓ dplyr             - Data aggregation (mean, SD by group)
  ✓ nestcolor         - Colors

Formatting:
  ✓ scales            - Percent formatting, axis labels
  ✓ ggrepel           - Smart labels (if needed)
  ✓ cowplot           - Multi-panel (rare)

Output:
  ✓ svglite           - SVG export
  ✓ teal              - Interactive versions
  ✓ teal.modules.general - General plotting modules
```

### Example: Mean Plot with Error Bars (MNG01)
```r
library(ggplot2)
library(dplyr)
library(nestcolor)

data_summary <- adlb %>%
  group_by(ARM, AVISIT) %>%
  summarise(
    mean_val = mean(AVAL, na.rm = TRUE),
    se = sd(AVAL, na.rm = TRUE) / sqrt(n()),
    .groups = "drop"
  )

plot <- ggplot(data_summary, aes(x = AVISIT, y = mean_val, color = ARM, group = ARM)) +
  geom_line() +
  geom_point() +
  geom_errorbar(aes(ymin = mean_val - 1.96*se, ymax = mean_val + 1.96*se), width = 0.2) +
  scale_color_manual(values = nestcolor::nest_palette) +
  labs(title = "Mean Lab Value Over Time", x = "Visit", y = "Lab Value")
```

---

## INTERACTIVE APPLICATIONS

**Articles Using Teal**: 15+

### Typical Teal App Pattern
```r
library(teal)
library(teal.modules.clinical)
library(dplyr)

# Prepare data with tdata()
app_data <- tdata(
  ADSL = adsl %>% df_explicit_na(),
  ADAE = adae %>% df_explicit_na(),
  ADLB = adlb %>% df_explicit_na(),
  code = "
    ADSL <- random.cdisc.data::cadsl %>% df_explicit_na()
    ADAE <- random.cdisc.data::cadae %>% df_explicit_na()
    ADLB <- random.cdisc.data::cadlb %>% df_explicit_na()
  "
)

# Build app with clinical modules
app <- init(
  data = app_data,
  modules = list(
    tm_t_ae(
      label = "Adverse Events",
      dataname = "ADAE",
      arm_var = "ACTARM"
    ),
    tm_t_lab(
      label = "Lab Results",
      dataname = "ADLB",
      arm_var = "ACTARM"
    )
  ),
  title = "Clinical Trial Data Explorer"
)
```

### Packages Used
```
Core:
  ✓ teal              - App framework
  ✓ teal.modules.clinical - Pre-built clinical modules
  ✓ teal.modules.general - General-purpose modules
  ✓ teal.transform    - Dynamic filtering (behind-scenes)

Supporting:
  ✓ dplyr             - Data preparation
  ✓ tern              - Analysis logic
  ✓ rtables           - Table output within Teal
```

---

## SUMMARY TABLE: PACKAGE DISTRIBUTION BY DOMAIN

| Domain | Primary Packages | Secondary | Specialty |
|--------|-----------------|-----------|-----------|
| Demographics | tern, rtables, dplyr | forcats, tidyr | none |
| Adverse Events | tern, dplyr, rtables | forcats, stringr | rlistings, teal |
| Lab Results | tern, dplyr, rtables | forcats, tidyr | lubridate, teal |
| Vital Signs | tern, dplyr, rtables | forcats | teal |
| Efficacy (ANCOVA) | tern, dplyr, broom | rtables | stats |
| Efficacy (Binary) | tern, binom, dplyr | rtables, forcats | teal |
| Efficacy (Survival) | tern, broom, dplyr | rtables | stats::survival |
| Efficacy (MMRM) | tern.mmrm, broom | dplyr, rtables | teal |
| Efficacy (RBMI) | tern.rbmi, broom | dplyr, rtables | none |
| PK Tables | tern, rtables, dplyr | tidyr | rlistings |
| PK Graphs | ggplot2, nestcolor | dplyr, scales | ggrepel, svglite |
| Survival Graphs | tern, ggplot2, nestcolor | dplyr | cowplot |
| General Graphs | ggplot2, nestcolor | dplyr, scales | ggrepel, cowplot |
| Safety Summary | tern, dplyr, rtables | forcats | rlistings |
| Interactive Apps | teal, teal.modules.* | dplyr, tern | teal.transform |

---

## UNIVERSAL ACROSS ALL DOMAINS

These packages appear in virtually every article:

```
Setup & Data:
  • random.cdisc.data  - Load synthetic CDISC data
  • tern               - Statistical analysis & labeling
  • dplyr              - Data transformation

Output:
  • rtables            - Table construction
  • quarto             - Document rendering
  • knitr              - Code execution

Testing:
  • testthat           - Snapshot testing

Environment:
  • renv               - Package versioning (implicit)
```

---

## CONCLUSION

Each domain uses a **core 3-4 package combination**:
1. **tern** (always)
2. **dplyr** (always)
3. **Domain-specific** (tern.mmrm, ggplot2, binom, etc.)
4. **Output** (rtables, rlistings, or ggplot2)

This modular design allows articles to be **independent and self-contained** while maintaining **consistency** across the catalog.
