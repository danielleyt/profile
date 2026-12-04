# Audit Committees and Financial Reporting Quality

ACCT3112 final group project (The University of Hong Kong). The knitted report is in `index.html`; the source is in the `.Rmd` file.

**Live report:** https://USERNAME.github.io/audit-committees-reporting-quality/

## Question

Do the characteristics of audit committee members (independence, tenure, outside board seats and gender) relate to restatements, internal control weaknesses and earnings management in large U.S. firms? How do markets react when a firm announces a restatement, and does the reaction depend on the committee?

## Data

All data come from Wharton Research Data Services (WRDS), which is licensed, so **no data files are included in this repository**:

- **ISS Directors (US):** committee membership, director independence, tenure, other public boards and gender.
- **Audit Analytics:** financial restatements and SOX 404 internal control opinions.
- **Compustat North America:** annual firm fundamentals used to estimate discretionary accruals and control variables.
- **CRSP:** daily stock returns and the market index, used for the event study.

The final sample covers U.S. non-financial firms in fiscal years 2006 to 2018 (about 12,000 firm-years) and about 6,900 restatement announcements.

## Methods

- **Restatements and internal control weaknesses:** logit models with industry and year fixed effects and standard errors clustered by firm.
- **Earnings management:** absolute discretionary accruals from the modified Jones model, estimated by industry and year, then OLS with the same fixed effects.
- **Market reaction:** market-model event study with cumulative abnormal returns over days -1 to +1 around restatement announcements, compared across committee types.
- **Robustness:** lagged committee measures, excluding the financial crisis, all years, large firms, firm fixed effects and an alternative accruals measure.

Everything is done in R (`tidyverse`, `fixest`, `ggplot2`, `modelsummary`, R Markdown).

## Main findings

- Committee independence, the share of busy members and the share of women do **not** significantly predict restatements or internal control weaknesses. Independence barely varies because almost all committees are fully independent.
- Longer average committee tenure is associated with significantly smaller absolute discretionary accruals (about 4% of the mean per standard deviation of tenure).
- Restatement announcements are followed by an average three-day abnormal return of -1.33%. The reaction is more negative for committees with many busy members (-0.83% versus -0.40%), but the difference is not statistically significant.
- These are associations, not causal effects, and they apply mainly to large firms.

## Files

| File | What it is |
|---|---|
| `index.html` | The knitted report (shown on the live page) |
| `ACCT3112_Project_Final.Rmd` | R Markdown source: code and text (rename to match your file) |
| `refs.bib` | References |

## Reproducing the analysis

You need a WRDS account with access to the four databases above. Open the `.Rmd` in RStudio, set your WRDS username and password in `~/.Renviron` (never in the file), knit once with the parameter `refresh = TRUE` to download the data into `data/raw/`, then knit normally.
