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

## Results

Looking at all of the applicants together, about 34.6% of women were admitted compared to about 44.3% of men, which at first looks like evidence of bias against women in the admissions process. However, when men and women applying to the **same major** are compared, the gap mostly disappears. Women were admitted at a higher rate than men in four of the seven majors (A, B, D, and F), and where men had the advantage (C, E, and Other), the difference was only about 3 to 4 percentage points.

The overall gap comes from **which majors** people applied to. Women applied more often to the more competitive majors, which lowered their overall admission rate. Based on this data, gender does **not** appear to play a significant role in an applicant's chance of admission.

The graph below shows the difference between the male and female admission rates in each major (green bars mean women were admitted more often, and blue bars mean men were):

<img width="617" height="352" alt="Screenshot 2026-12-03 at 10 26 44 AM" src="https://github.com/user-attachments/assets/e686fd8b-05f1-4fce-acd1-de2da5b740db" />
