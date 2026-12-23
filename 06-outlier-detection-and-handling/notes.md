# Module 06 · Outlier Detection & Handling: My Notes

These are my notes from the lecture slides. The notebooks in this folder put them into practice on the Titanic and marks datasets.

## What is an outlier?

An outlier is a value that sits far away from the rest of the data, the "odd one out". Think of one billionaire in a middle-class neighbourhood, or a sudden traffic spike when a post goes viral.

Outliers come from two sources:
- **real variation**: the extreme value is genuine
- **mistakes**: typos, sensor glitches, wrong units

## Why they matter

- **They distort averages.** One extreme value can drag the mean far from what's typical.
- **They confuse models.** Models look for general patterns, and a few extreme points can pull the fit the wrong way.
- **Sometimes they *are* the answer.** In fraud detection or medical diagnosis, the unusual case is exactly what we're looking for, so don't delete it blindly.

## Part 1: Detecting outliers

### Z-score method

The z-score measures how many standard deviations a value is from the mean:

$$z = \frac{x - \mu}{\sigma}$$

- Rule of thumb: **|z| > 3 means an outlier.** In a normal distribution, 99.7% of values fall within ±3σ (see Module 05).
- z > 3 is unusually high, z < −3 unusually low.
- **Best for roughly bell-shaped data** (e.g. Age in Titanic).

### IQR method

IQR uses the middle 50% of the data, so it doesn't assume a bell curve. It's based on percentiles, which extreme values barely affect. A **box plot** shows this method visually.

Build two "fences":

- Lower fence = **Q1 − 1.5 × IQR**
- Upper fence = **Q3 + 1.5 × IQR**

Anything outside the fences is an outlier.

- **Best for skewed data** (e.g. Fare in Titanic, where a few tickets were extremely expensive).

## Part 2: Handling outliers

| Approach | What it does | Trade-off |
| --- | --- | --- |
| **Trimming (deleting)** | Remove the outlier rows | Simple, but you lose data |
| **Capping / clipping** | Replace values beyond the fences with the fence value (`clip()`) | Keeps every row, but limits the extremes |
| **Winsorization** | Cap at chosen percentiles, e.g. anything above the 99th percentile becomes the 99th-percentile value, and the same for the 1st | Keeps the dataset size and stops extremes from distorting the mean |

## Practical advice

There's no single correct rule. Treat it as an experiment: train the model three ways (**keep** the outliers, **remove** them, **cap** them), compare the results, and keep whichever works best for the problem.

In my notebook I used the **z-score to trim Age** and the **IQR to cap Fare**.
