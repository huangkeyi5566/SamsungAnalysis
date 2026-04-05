---
title: "README.md"
output: html_document
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
```
# Samsung Analysis

## Description
This repository contains the code to process and tidy the Samsung Human Activity Recognition dataset. The main script (`run_analysis.R`) merges, cleans, and summarizes the data to produce the tidy dataset submitted in Part 1.

## Files
- `run_analysis.R`: Script to generate the tidy dataset.
- `tidy_data.txt`: Final tidy dataset.
- `CodeBook.md`: Description of all variables in the dataset.
- `data/`: (Optional) Original Samsung data files.

## How to Run
1. Download the Samsung dataset and place the files in your working directory (or in `data/` folder if you adjust the script).
2. Open R and set your working directory to the repo folder.
3. Install required packages if necessary (e.g., `dplyr`):  
   ```R
   install.packages("dplyr")
```

# Code Book
## Variables

- `subject` : integer, ID of the participant
- `activity` : factor, type of activity performed (e.g., WALKING, SITTING)
- `tBodyAcc-mean-X` : numeric, mean of body acceleration signal in X direction
- `tBodyAcc-mean-Y` : numeric, mean of body acceleration signal in Y direction
- ...
- `fBodyGyro-std-Z` : numeric, standard deviation of body gyroscope signal in Z direction