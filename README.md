# Predicting Parkinson's Disease Using Voice Recordings

**PH1976 — Fundamentals of Data Analytics and Predictions**

**Project deadline:** December 14, 2026  
**Target submission:** December 11, 2026  
**Team:** Regina and Jiawei

We will use a private GitHub repository to collaborate on our analytical code while working independently in RStudio.

## 1. Initial Setup (One Time Only)

**On the GitHub website:**

- Accept the GitHub collaborator invitation.
- Open our [repository](https://github.com/spaceunicorn-jhu/parkinsons-voice-ml).
- Click the green **Code** button and copy the HTTPS repository URL.

**In RStudio on your computer:**

- Select File → New Project → Version Control → Git.
- Paste the repository URL.
- Choose where to save the project on your computer.
- Click **Create Project**.

This process (cloning) downloads a copy of our shared repository to your computer. You only need to do this once. If you encounter any authentication issues, we can work through them together.

## 2. Practice Using GitHub Before Analysis (Optional)

The file `__PRACTICE.R` is available for practicing the GitHub workflow before starting the analysis.

1. Pull the latest files from GitHub in RStudio.
2. Open `__PRACTICE.R` on your computer.
3. Add or modify a few lines of R code.
4. Save the file.
5. Stage the file in the Git tab.
6. Commit with the message "Practice GitHub workflow."
7. Pull again, then push.
8. Open the GitHub website to verify that your changes appear in the repository.

Feel free to repeat this process until you're comfortable with the workflow. You can add, modify, or delete any code in this practice file without affecting our analysis.

## 3. Project Organization

We will use a shared RStudio Project (`.Rproj`) with separate R Markdown files for each major analytical task.

| File | Proposed Responsibility |
| --- | --- |
| `00_MasterAnalysis.Rmd` | Joint |
| `01_InitialEDA.Rmd` | Regina / Jiawei |
| `02_Preprocessing.Rmd` | Joint |
| `03_ProcessedEDA.Rmd` | Regina / Jiawei |
| `04_Logistic.Rmd` | Regina |
| `05_RandomForest.Rmd` | Regina |
| `06_KNN.Rmd` | Jiawei |
| `07_SVM.Rmd` | Jiawei |
| `08_ModelComparison.Rmd` | Joint |
| `09_FinalPredictions.Rmd` | Joint |

For both EDA files, Regina will focus on outcome distribution and missingness, and Jiawei will focus on feature distributions and correlations, as applicable.

We will also have three folders:

| Folder | Contents |
| --- | --- |
| `data/` | Raw and preprocessed datasets, CV fold assignments |
| `figures/` | Graphical outputs (PNG, 300 dpi) |
| `results/` | Numerical outputs, tables, fitted models, and final predictions |

All R Markdown files will use the formatting template **Flatly**. We will both have access to all files but will primarily edit our assigned files and sections.

## 4. Daily Workflow

All of these steps are performed in RStudio on your own computer, not on the GitHub website.

1. **Open:** Open the RStudio Project saved on your computer.
2. **Pull:** In the Git tab, click Pull (or Pull with Rebase) to download the latest versions of our project files.
3. **Work:** Edit, run, and save your R Markdown files as usual.
4. **Stage:** In the Git tab, check the boxes next to the files whose changes you want to share.
5. **Commit:** Click Commit, enter a short description of your changes, and confirm the commit.
6. **Pull:** Download any additional changes uploaded by the other person while you were working.
7. **Test:** Check that the code still runs.
8. **Push:** Click Push to upload your committed changes to GitHub.

**Saving is not the same as sharing.** The other person will not receive your changes until you push them to GitHub and they pull them onto their computer.

One pull updates all tracked project files. You do not need to update each file individually or visit the GitHub website during this workflow.

## 5. Collaboration Guidelines

- **Pull before working.**
- **Commit and push at the end of each work session.**
- **Email before major shared edits.** If you're working on a file the other person may be working on, send a blank email with the subject line "Working on ___ now."
- **Use relative file paths.** Use `data/train.csv`, not paths specific to your computer.
- **Write descriptive commit messages.** In the Commit window, briefly describe your changes (e.g., "Select optimal k for KNN using five-fold cross-validation").
- **Ensure reproducibility.** Include all necessary package-loading (e.g., `library(class)`), data-loading (e.g., `read.csv("data/pd_speech_features_trainPh1976.csv")`), and analytical code so either of us can knit the R Markdown file without manually preparing the R Environment.
- **Organize outputs.** Save figures in `figures/` and results tables in `results/` using descriptive filenames.

We can read, run, and review each other's code at any time. Git automatically merges most non-overlapping edits. Unlike Google Docs, however, changes are not synchronized in real time, and conflicting edits to the same lines of code may require manual resolution.

## 6. Task Allocation and Timeline

| Date | Task | Regina | Jiawei | Joint |
| --- | --- | --- | --- | --- |
| Thu Dec 3 | Setup and Initial EDA | **EDA:** Outcome distribution, class imbalance, missingness, patient IDs, recordings per patient. **Setup:** GitHub, RStudio project structure, analytical templates, and draft model comparison framework (08). | **EDA:** Raw feature distributions, ranges, outliers, correlations, within-patient variability. | |
| Fri Dec 4 | **Checkpoint 1 (email)** | | | Decisions: Handling repeated recordings, duplicates, missingness, outliers, and shared preprocessing procedures. |
| Sat Dec 5 | Preprocessing and Final EDA | Review Jiawei's preprocessing code and data. **Finalize EDA:** Patient-level sample size, outcome distribution, and missingness. | *Implement agreed preprocessing procedures.* **Finalize EDA:** Processed feature distributions, correlations, redundancy, and variability by outcome. | |
| Sat Dec 5 | **Checkpoint 2 (email)** | | | Review and approve processed EDA findings, proposed CV and evaluation framework, primary model selection metric, and model-specific analytical considerations. |
| Sun Dec 6 | CV and Model Development | *Implement and verify agreed patient-level CV folds and finalize shared evaluation and comparison framework (08).* Develop, tune, and evaluate regularized logistic regression and random forest. | Review Regina's code, including fold assignments, class balance, and evaluation procedures. Develop, tune, and evaluate KNN and SVM. | |
| Mon Dec 7 | **Checkpoint 3 (Teams)** | | | Code walkthrough, compare model performance, refine if needed, and jointly select the final model. |
| Tue Dec 8 – Thu Dec 10 | Draft Report and Presentation | Introduction; regularized logistic regression and random forest (Methods/Results). | Discussion; KNN and SVM (Methods/Results). | Preprocessing, CV methods, overall model comparison, and final test predictions. |
| Fri Dec 11 | **Checkpoint 4 (Google Meet)** | | | Finalize report and presentation. Record presentation on Google Meet. Verify reproducibility and all submission files. Submit on Canvas. |

*Italics indicate primary coding responsibility for shared analytical tasks.*

- **Ongoing:** Draft report and presentation materials as we conduct the analyses.
- **Important for analysis:** Maintain patient-level cross-validation folds and prevent data leakage by estimating data-dependent preprocessing parameters within each CV training fold.

## 7. Project Deliverables

| Deliverable | Submission Format |
| --- | --- |
| Written report | Google Docs → PDF, maximum 5 pages |
| Presentation | Google Slides → Google Meet, 15-minute recording |
| Analytical source code | All ten `.Rmd` files (00–09) |
| Execution instructions | `README.md` (Section 8) |
| Combined analytical documentation | `00_MasterAnalysis.html` (optional) |
| Final predictions | `results/final_predictions.csv` |

### Final Predictions

The file `results/final_predictions.csv` must contain exactly two columns:

| id | class |
| --- | --- |
| Patient ID | 0 or 1 |

- 0 = No Parkinson's disease
- 1 = Parkinson's disease
- One prediction per test patient
- No missing predictions

**Note:** The assignment specifies 76 test patients, but the supplied test dataset contains 51 unique patient IDs. The discrepancy is pending instructor clarification.

A master R Markdown file will combine our individual analyses into one comprehensive analytical document. The written report will focus on our key findings and interpretation.

## 8. Combining Our Analyses (Final Step)

Knit `00_MasterAnalysis.Rmd` to execute all nine analytical files in numerical order and generate a single comprehensive HTML document.

No copying and pasting is necessary.

This should meet the requirement on Canvas to document the code execution order.
