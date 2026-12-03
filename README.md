# Was UC Berkeley Biased Against Women in 1973 Admissions?

## Introduction

This repository holds my work for Assignment 4.3, where I am using GitHub to organize and share Assignment 4.1. The project is my Quarto document from Assignment 4.1, which analyzes 1973 admissions data from the University of California, Berkeley to answer one question: **did an applicant's gender play a significant role in their chance of being admitted?**

The data includes 12,763 applicants, with each applicant's major (A through F, or Other), gender, and whether they were accepted or rejected.

**Repository layout:**

- **code** holds the Quarto document (Assignment 4.1.qmd)
- **data** holds a description of the data (directory_metadata) and the data file itself is kept on my computer and listed in .gitignore

## Implementation

I turned an R script into a Quarto document combining the code, results, and written explanation, then rendered it as a PDF. The analysis uses:

- read.csv() to load the data
- dplyr (group_by() and summarize()) to calculate admission rates by gender and by major
- tidyr (pivot_wider()) to find the difference between male and female admission rates in each major
- knitr and kableExtra to make tables, and ggplot2 to make bar graphs

For example, this code finds the admission rate for each gender within each major:

```{r}
#| label: wrangle-admit-rates
#| include: false

# See admission rates broken down by gender and major
# Admission rate for each gender within each major
admission_rates_gender_major <- data %>%
  # Make one group for each major and gender pair
  group_by(Major, Gender) %>%
  # For each group, calculate 3 numbers
  summarize(
    # The number of applicants
    Total = n(),
    # The number of applicants who were accepted
    Accepted = sum(Admission == "Accepted"),
    # The share accepted
    Admission_Rate = Accepted / Total
  ) 

# Check of the first few rows (left out of the PDF)
head(admission_rates_gender_major)
```
I also used Quarto features such as labeled code chunks, figure and table captions, cross-references, alt text, a citation with a References section, and a Code Appendix.

**Issues I ran into and how I solved them:**

- **The PDF would not build at first.** The first time the PDF tool ran, it timed out while building a list of fonts. Rendering again fixed it every time the PDF tool timed out.
- **The table of contents was empty and figures showed "Figure ??".** My project folder was in OneDrive, which I now understand can lead to complications with syncing files. I solved this by rendering in a folder local to my computer.
- **The number of applicants showed up blank.** My inline code used the data before the chunk that loaded it, and because Quarto runs from top to bottom, moving the data loading chunk before that code fixed it.
- **A table was split across two pages.** Giving each table a tbl- label, a caption, and tbl-pos: H kept each one together.
