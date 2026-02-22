# Package Ecosystem Implementation Guide

## Quick Decision Tree

### I want to build... → Use these packages

```
Table of Demographics/Baseline
  └─ tern, dplyr, rtables, random.cdisc.data
  └─ Pattern: df_explicit_na() → mutate() → analyze_vars() → build_table()

Safety/Adverse Events Summary
  └─ tern, dplyr, rtables, rlistings, teal
  └─ Pattern: Flag creation → count_patients_with_flags() → split_rows_by() → prune_table()

Lab Results by Visit
  └─ tern, dplyr, rtables, lubridate
  └─ Pattern: Baseline/change derivation → split_cols_by_multivar() → analyze_colvars(afun)

Binary Efficacy Endpoint
  └─ tern, binom, dplyr, rtables, teal
  └─ Pattern: Define binary response → estimate_proportion() → estimate_proportion_diff()

Survival Analysis
  └─ tern, broom, dplyr, rtables
  └─ Pattern: Define EVENT flag → summarize_coxreg() → build_table()

Scientific Graph (Line, Box, Scatter)
  └─ ggplot2, ggrepel, nestcolor, scales, svglite
  └─ Pattern: ggplot() + geom_*() + scale_color_manual() + theme_minimal()

Kaplan-Meier Plot
  └─ tern, nestcolor, svglite
  └─ Pattern: g_km(df, variables) → theme adjustments

Interactive Exploration App
  └─ teal, teal.modules.clinical, teal.modules.general, dplyr
  └─ Pattern: tdata() → init(modules = list(tm_t_ae(), tm_t_lab(), ...))

Complex Longitudinal Analysis (MMRM)
  └─ tern.mmrm, broom, dplyr, rtables
  └─ Pattern: fit_mmrm() → tidy() → summarize_ancova()

Missing Data Analysis (RBMI)
  └─ tern.rbmi, broom, dplyr, rtables
  └─ Pattern: Define imputation method → rbmi_analysis() → table results

Professional Document (Quarto)
  └─ quarto (>= 1.4), knitr, testthat, vdiffr (for graphs)
  └─ Pattern: .qmd file → code chunks → embed results → snapshot test
```

---

## Installation & Setup

### Step 1: Install R 4.0+
```bash
# Check R version
R --version  # Should be 4.0 or higher
```

### Step 2: Initialize renv
```r
# If starting new project
renv::init()

# If cloning existing project with renv.lock
renv::restore()
```

### Step 3: Install Packages by Category

#### Minimum (Demographics Table)
```r
install.packages(c("tern", "dplyr", "rtables", "random.cdisc.data", "quarto", "knitr", "testthat"))
```

#### Standard (Tables + Basic Graphs)
```r
install.packages(c(
  # Clinical Trial Core
  "tern", "tern.mmrm", "rtables", "rlistings", "random.cdisc.data", "nestcolor",

  # Data Manipulation
  "dplyr", "tidyr", "stringr", "forcats", "lubridate", "tibble",

  # Visualization
  "ggplot2", "ggrepel", "cowplot", "scales", "svglite",

  # Statistics
  "binom", "broom", "DescTools",

  # Publishing
  "quarto", "knitr",

  # Testing
  "testthat", "vdiffr", "webshot2", "withr",

  # Environment
  "renv"
))
```

#### Full Ecosystem (All 37 packages)
```r
install.packages(c(
  # All from Standard, plus:
  "tern.rbmi",
  "teal", "teal.modules.clinical", "teal.modules.general", "teal.transform",
  "shinylive", "formatters"
))
```

### Step 4: Verify Installation
```r
# Check key packages loaded
library(tern)
library(dplyr)
library(ggplot2)
library(rtables)

# Test CDISC data
adsl <- random.cdisc.data::cadsl
head(adsl)
```

---

## Common Workflows

### Workflow 1: Build a Demographics Table

```r
library(tern)
library(dplyr)
library(rtables)
library(random.cdisc.data)

# 1. Load data
adsl <- random.cdisc.data::cadsl

# 2. Prepare data
adsl <- adsl %>%
  df_explicit_na() %>%
  mutate(
    AGEGR1 = factor(case_when(
      between(AGE, 18, 40) ~ "18-40",
      between(AGE, 41, 64) ~ "41-64",
      AGE > 64 ~ ">=65"
    )),
    RACE = factor(RACE, levels = c("ASIAN", "BLACK OR AFRICAN AMERICAN", "WHITE", "OTHER"))
  ) %>%
  var_relabel(AGEGR1 = "Age Group")

# 3. Build table
lyt <- basic_table(show_colcounts = TRUE) %>%
  split_cols_by("ARM") %>%
  add_overall_col("All Patients") %>%
  analyze_vars(
    vars = c("AGE", "AGEGR1", "SEX", "RACE"),
    var_labels = c("Age (yr)", "Age Group", "Sex", "Race")
  )

# 4. Render table
result <- build_table(lyt, adsl)
result
```

**Result**:
```
                          All Patients    A: Drug X    B: Placebo    C: Combo
Age (yr)
  n                             300           100           100          100
  Mean (SD)                  45.2 (11.8)  44.8 (12.1)  45.5 (11.5)  45.3 (11.9)
  Median                       45.0         44.0         45.0         46.0

Age Group
  18-40                      100 (33.3%)   32 (32.0%)   34 (34.0%)   34 (34.0%)
  41-64                      150 (50.0%)   51 (51.0%)   50 (50.0%)   49 (49.0%)
  >=65                        50 (16.7%)   17 (17.0%)   16 (16.0%)   17 (17.0%)
```

---

### Workflow 2: Build an Adverse Events Table with Flags

```r
library(tern)
library(dplyr)
library(rtables)
library(random.cdisc.data)

# 1. Load data
adsl <- random.cdisc.data::cadsl %>% df_explicit_na()
adae <- random.cdisc.data::cadae %>% df_explicit_na()

# 2. Create flags
adae <- adae %>%
  filter(ANL01FL == "Y") %>%
  mutate(
    SER = with_label(AESER == "Y", "Serious AE"),
    SERWD = with_label(
      AESER == "Y" & AEACN == "DRUG WITHDRAWN",
      "Serious AE leading to withdrawal"
    ),
    REL = with_label(AEREL == "Y", "Related AE"),
    CTC35 = with_label(AETOXGR %in% c("3", "4", "5"), "Grade 3-5 AE")
  )

# 3. Build table
lyt <- basic_table(show_colcounts = TRUE) %>%
  split_cols_by("ACTARM") %>%
  count_patients_with_flags(
    "USUBJID",
    flag_variables = c("SER", "SERWD", "REL", "CTC35"),
    denom = "N_col"
  )

# 4. Render & prune
result <- build_table(lyt, adae, alt_counts_df = adsl) %>%
  prune_table() %>%
  sort_at_path(path = c(), scorefun = cont_n_allcols)

result
```

**Result**:
```
                                      A: Drug X    B: Placebo
Total patients with at least one AE   75 (75%)     72 (73%)
  Serious AE                          20 (20%)     15 (15%)
  Serious AE leading to withdrawal    8 (8%)       6 (6%)
  Related AE                          35 (35%)     28 (28%)
  Grade 3-5 AE                        12 (12%)     10 (10%)
```

---

### Workflow 3: Build a Lab Results Table (Value + Change)

```r
library(tern)
library(dplyr)
library(rtables)
library(random.cdisc.data)

# 1. Load & filter data
adsl <- random.cdisc.data::cadsl %>% df_explicit_na()
adlb <- random.cdisc.data::cadlb %>%
  df_explicit_na() %>%
  filter(ANL01FL == "Y", PARAM == "Alanine Aminotransferase Measurement")

# 2. Custom analysis function (context-aware)
afun <- function(x, .var, .spl_context, ...) {
  is_chg <- .var == "CHG"
  is_baseline <- .spl_context$value[which(.spl_context$split == "AVISIT")] == "BASELINE"

  # Hide change at baseline
  if (is_baseline && is_chg) return(NULL)

  in_rows(
    "n" = sum(!is.na(x)),
    "Mean (SD)" = c(mean(x, na.rm = TRUE), sd(x, na.rm = TRUE)),
    "Median" = median(x, na.rm = TRUE),
    .formats = list(
      "n" = "xx",
      "Mean (SD)" = "xx.xx (xx.xx)",
      "Median" = "xx.xx"
    )
  )
}

# 3. Build table
lyt <- basic_table(show_colcounts = TRUE) %>%
  split_cols_by("ACTARM") %>%
  split_rows_by("AVISIT", split_fun = drop_split_levels) %>%
  split_cols_by_multivar(
    vars = c("AVAL", "CHG"),
    varlabels = c("Value at Visit", "Change from Baseline")
  ) %>%
  analyze_colvars(afun = afun)

# 4. Render table
result <- build_table(lyt, adlb)
result
```

**Result**:
```
                       A: Drug X               B: Placebo
                   Value | Change          Value | Change
BASELINE
  n                  100       —              100       —
  Mean (SD)        125.2 (6.4) —            124.8 (7.1) —
  Median            125.0       —             124.0      —

WEEK 1
  n                  98     98              99     99
  Mean (SD)        122.1 (5.2) -3.1 (4.2)  123.5 (6.1) -1.3 (3.8)
  Median            122.0      -3.0         123.5      -1.0
```

---

### Workflow 4: Build a Binary Response Table (Efficacy)

```r
library(tern)
library(dplyr)
library(binom)
library(rtables)
library(random.cdisc.data)

# 1. Prepare data
anl <- random.cdisc.data::cadsl %>%
  filter(PARAMCD == "INVET") %>%
  left_join(
    random.cdisc.data::cadrs %>%
      filter(PARAMCD == "INVET"),
    by = c("USUBJID", "PARAMCD")
  ) %>%
  mutate(
    is_rsp = AVALC %in% c("CR", "PR"),
    ARM = relevel(factor(ARM), ref = "A: Drug X")
  )

# 2. Build table with multiple analysis layers
lyt <- basic_table(show_colcounts = TRUE) %>%
  split_cols_by(var = "ARM", ref_group = "A: Drug X") %>%
  # Response rate + CI
  estimate_proportion(vars = "is_rsp", table_names = "est_prop") %>%
  # Treatment difference
  estimate_proportion_diff(
    vars = "is_rsp",
    show_labels = "visible",
    var_labels = "Unstratified Analysis",
    table_names = "est_prop_diff"
  ) %>%
  # Statistical test
  test_proportion_diff(vars = "is_rsp", table_names = "test_prop") %>%
  # Odds ratio
  estimate_odds_ratio(vars = "is_rsp", table_names = "est_or")

# 3. Render table
result <- build_table(lyt, df = anl)
result
```

**Result**:
```
                                          A: Drug X    B: Placebo    Comparison
Best Overall Response
  n                                           100          100

Responder (CR/PR)
  n (%)                                  45 (45.0%)   30 (30.0%)

Unstratified Analysis
  Estimate (95% CI)                                              15.0% (1.6%, 28.4%)
  p-value (Chi-squared)                                                   0.0281

Odds Ratio
  Estimate (95% CI)                                              1.88 (1.06, 3.33)
```

---

### Workflow 5: Create a Professional Graph

```r
library(ggplot2)
library(ggrepel)
library(nestcolor)
library(scales)
library(dplyr)
library(random.cdisc.data)

# 1. Prepare data
data <- random.cdisc.data::cadlb %>%
  filter(PARAM == "Alanine Aminotransferase Measurement") %>%
  group_by(ARM, AVISIT) %>%
  summarise(
    mean_val = mean(AVAL, na.rm = TRUE),
    sd_val = sd(AVAL, na.rm = TRUE),
    .groups = "drop"
  )

# 2. Create ggplot2 visualization
plot <- ggplot(data, aes(x = AVISIT, y = mean_val, color = ARM, group = ARM)) +
  # Geometry layers
  geom_line(size = 1) +
  geom_point(size = 3) +
  geom_errorbar(
    aes(ymin = mean_val - sd_val, ymax = mean_val + sd_val),
    width = 0.2,
    size = 0.8
  ) +

  # Scale layers
  scale_color_manual(
    name = "Treatment Arm",
    values = nestcolor::nest_palette  # Consistent colors
  ) +
  scale_y_continuous(
    labels = label_number(accuracy = 1),
    limits = c(0, NA)
  ) +

  # Labels & theme
  labs(
    title = "Mean Lab Value Over Time",
    subtitle = "Error bars show ± 1 SD",
    x = "Visit",
    y = "Lab Value (U/L)"
  ) +
  theme_minimal() +
  theme(
    plot.title = element_text(face = "bold", size = 14),
    legend.position = "right",
    panel.grid.minor = element_blank()
  )

# 3. Display
plot

# 4. Save as SVG
ggsave("plot.svg", plot, width = 9, height = 6, device = "svg")
```

---

### Workflow 6: Build Interactive Teal App

```r
library(teal)
library(teal.modules.clinical)
library(dplyr)
library(tern)
library(random.cdisc.data)

# 1. Prepare data with tdata()
app_data <- tdata(
  ADSL = random.cdisc.data::cadsl %>% df_explicit_na(),
  ADAE = random.cdisc.data::cadae %>% df_explicit_na(),
  ADLB = random.cdisc.data::cadlb %>% df_explicit_na(),
  code = "
    ADSL <- random.cdisc.data::cadsl %>% df_explicit_na()
    ADAE <- random.cdisc.data::cadae %>% df_explicit_na()
    ADLB <- random.cdisc.data::cadlb %>% df_explicit_na()
  "
)

# 2. Build app with clinical modules
app <- init(
  data = app_data,
  modules = list(
    tm_t_ae(
      label = "Adverse Events",
      dataname = "ADAE",
      arm_var = "ACTARM",
      llt_colnames = c("AEDECOD"),
      hlt_colnames = c("AEBODSYS"),
      add_total = TRUE
    ),
    tm_t_lab(
      label = "Lab Results",
      dataname = "ADLB",
      arm_var = "ACTARM",
      param_var = "PARAMCD"
    ),
    tm_t_vs(
      label = "Vital Signs",
      dataname = "ADVS",
      arm_var = "ACTARM"
    )
  ),
  title = "Clinical Trial Data Explorer"
)

# 3. Run app (will open in browser)
shinyApp(ui = app$ui, server = app$server)
```

**User Can**:
- Filter by treatment arm
- Search for specific adverse events
- View lab results across visits
- Export filtered data
- Generate custom tables

---

## Testing Your Code

### Option 1: Manual Testing

```r
# Create a test file: test-my-table.R
library(testthat)
library(tern)
library(dplyr)

test_that("My Demographics Table", {
  # Setup
  adsl <- random.cdisc.data::cadsl %>%
    df_explicit_na() %>%
    mutate(AGEGR1 = ...)

  # Build table
  lyt <- basic_table() %>%
    split_cols_by("ARM") %>%
    analyze_vars(vars = c("AGE", "SEX"))

  result <- build_table(lyt, adsl)

  # Snapshot test
  expect_snapshot(result)
})

# Run test
test_file("test-my-table.R")

# Accept new output
snapshot_accept()
```

### Option 2: Visual Testing (Graphs)

```r
library(vdiffr)

test_that("My Graph", {
  # Create plot
  plot <- ggplot(...) + geom_point() + ...

  # Visual regression test
  expect_doppelganger("My graph", plot)
})
```

---

## Performance Optimization Tips

### 1. Use Caching (for Expensive Computations)
```yaml
# In Quarto YAML
execute:
  cache: true
  freeze: auto
```

### 2. Parallelize Table Construction
```r
# Instead of sequential splits, use multiple dimensions
lyt <- basic_table() %>%
  split_cols_by("ARM") %>%
  split_cols_by("GENDER") %>%  # Creates sub-columns within each arm
  analyze_vars(...)
```

### 3. Subset Data Early
```r
# Filter before analysis (faster than post-processing)
adlb <- adlb %>%
  filter(PARAM == "ALT") %>%
  filter(AVISIT != "SCREENING")

# Then build table (smaller dataset)
lyt %>% build_table(adlb)
```

### 4. Use `drop_split_levels = TRUE`
```r
# Removes empty categories automatically
split_rows_by("AVISIT", split_fun = drop_split_levels)
```

---

## Troubleshooting

### Problem: Table shows "NA" for all values
**Solution**: Check that data is properly filtered and prepared
```r
# Verify
head(data)
summary(data)

# Check for required columns
names(data)

# Ensure proper labels
data %>% var_relabel(VAR = "Label") %>% head()
```

### Problem: Graph colors are inconsistent
**Solution**: Always use `nestcolor::nest_palette`
```r
# Bad
scale_fill_manual(values = c("red", "blue", "green"))

# Good
scale_fill_manual(values = nestcolor::nest_palette)
```

### Problem: Snapshot test fails after package update
**Solution**: Review the diff, then accept if correct
```r
# View what changed
snapshot_review()

# Accept new snapshots
snapshot_accept()

# Commit updated snapshot files
git add tests/testthat/_snaps/
git commit -m "Update snapshots after package update"
```

### Problem: Teal app won't load
**Solution**: Check package versions and data preparation
```r
# Verify packages installed
library(teal)
library(teal.modules.clinical)

# Check data structure
str(adsl)
str(adae)

# Ensure data is prepared
adsl <- adsl %>% df_explicit_na()
adae <- adae %>% df_explicit_na()
```

---

## Best Practices

### 1. Always Start with `df_explicit_na()`
```r
# Good
adsl <- adsl %>% df_explicit_na()
adae <- adae %>% df_explicit_na()

# Not recommended
# Skip this and miss important missing data patterns
```

### 2. Use `var_relabel()` Everywhere
```r
# Good
data <- data %>%
  mutate(AGEGR1 = ...) %>%
  var_relabel(AGEGR1 = "Age Group")

# Not recommended
# Skip labeling and lose context in output
```

### 3. Set Reference Groups Explicitly
```r
# Good
anl %>% mutate(ARM = relevel(ARM, ref = "A: Drug X"))

# Not recommended
# Let defaults be assumed (can vary across updates)
```

### 4. Filter Data Before Table Construction
```r
# Good
adlb <- adlb %>% filter(PARAM == "ALT", AVISIT != "SCREENING")
lyt %>% build_table(adlb)

# Less efficient
adlb %>%
  filter(PARAM %in% c("ALT", "AST", "BILI")) %>%
  # Then prune_table() removes extras at render time
  build_table(...)
```

### 5. Document Custom `afun()` Functions
```r
# Good - clear intent
# Custom analysis function: hide change at baseline
afun <- function(x, .var, .spl_context, ...) {
  is_chg <- .var == "CHG"
  is_baseline <- .spl_context$value[...] == "BASELINE"
  if (is_baseline && is_chg) return(NULL)  # Hide CHG at baseline
  ...
}

# Not recommended
# Unexplained logic is hard to maintain
afun <- function(x, .var, .spl_context, ...) {
  if (.var == "CHG" && .spl_context$value[...] == "BASELINE") return(NULL)
  ...
}
```

---

## Resources

### Documentation
- **tern**: https://insightsengineering.github.io/tern/
- **rtables**: https://insightsengineering.github.io/rtables/
- **Quarto**: https://quarto.org/
- **ggplot2**: https://ggplot2.tidyverse.org/
- **teal**: https://insightsengineering.github.io/teal/

### Reference Implementations
- TLG Catalog: https://github.com/insightsengineering/tlg-catalog/
- Browse 137 examples for your use case

### Getting Help
- Stack Overflow: Tag with `tern`, `rtables`, `quarto`
- GitHub Issues: Report bugs on respective repositories
- Community: R4DS Online Learning Community

---

## Next Steps

1. **For Learning**: Start with demographics table (Workflow 1)
2. **For Safety Tables**: Study AE examples in TLG Catalog (Workflow 2)
3. **For Efficacy**: Implement binary response (Workflow 4)
4. **For Graphs**: Create line plot (Workflow 5)
5. **For Interactivity**: Build Teal app (Workflow 6)
6. **For Publishing**: Convert to Quarto document with testing

---

**Generated**: February 2026
**Version**: 1.0
