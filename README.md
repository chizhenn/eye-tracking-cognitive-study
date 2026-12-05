# Eye Wonder: Eye-Tracking Study on AI Images & Optical Illusions

A cognitive science study using Tobii Pro eye-tracking data from 85+ participants. It asks two research questions:
1. How do the few people who spot hard AI-generated images look at them?
2. Do men and women view optical illusions differently, and can gaze data predict gender?

Cognitive Science group project. My role was project lead: planning, coordination, and aligning the analysis with the research questions.

**Tech stack:** Python, pandas, NumPy, SciPy, scikit-learn, imbalanced-learn (SMOTE), Matplotlib, Seaborn, Tobii Pro Lab

## Research Question 1: Spotting AI-Generated Images
Notebook: `eye_tracking_ai_vs_real_images.ipynb`
- **Focus:** the hardest image pair, which only 7 of 87 participants (8%) got right.
- **Metrics computed:** fixation count and duration, gap duration, decision time, gaze entropy (X/Y), pupil dilation, and region revisits.
- **Findings:** high performers scanned in an exploratory way (gaze entropy about 71–73% of maximum), stayed physiologically calm (pupil difference 0.08 mm), and revisited the **face region** most, which is where AI artefacts appear.

## Research Question 2: Gender & Optical Illusions
- AOI (area-of-interest) hits across 6 illusions, compared with t-tests: significant gender differences were found (p < 0.05). Males showed broader gaze coverage.
- A Random Forest with SMOTE on per-participant AOI features predicted gender with 65% test accuracy. That is no better than always guessing the majority class, and female recall was only 17%. This is limited by the small, imbalanced sample (58 males vs 27 females).

![Gaze heatmaps and paths by gender](gaze_gender_duck_rabbit.png)

## Data
The eye-tracking data was collected from classmates and is not included.
