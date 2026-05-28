# R Programming: Data Manipulation with `dplyr`

This repository contains my practice scripts and notes on data manipulation in R using the `dplyr` library and the `gapminder` dataset.

## 📌 Topics Covered
* **Introduction to `dplyr`**: Understanding the core data manipulation verbs.
* **Summarizing Data**: Using `summarize()` to calculate statistical metrics like `mean()`, `min()`, and `max()`.
* **Grouping Data**: Using `group_by()` to aggregate data by categories (e.g., `continent`, `country`).
* **The Pipe Operator (`%>%`)**: Writing clean, sequential, and readable R code.

## 🛠️ Environment & Tools
* **Language**: R (v4.6.0)
* **IDE**: RStudio
* **Packages**: `dplyr`, `gapminder`

## 💻 Code Snippet Example

```R
library(dplyr)
library(gapminder)

# Grouping by continent and summarizing population data
gapminder %>%
  group_by(continent) %>%
  summarize(
    minimum = min(pop),
    average = mean(pop),
    maximum = max(pop)
  )
