# Module 05 · The Normal Distribution: My Notes

This module was a theory lecture, with no code. These notes are my summary of it.

## What it is

The normal distribution is the classic **bell curve**. Most values pile up around the middle, and they get rarer the further you move from it. It turns up everywhere in real data: people's heights, exam and IQ scores, measurement errors. That's why so many statistics and ML techniques assume it.

## Three properties to remember

1. **Symmetry**: the left half is a mirror image of the right half. There's no skew.
2. **One center**: the mean, median and mode are all the same value, right at the peak.
3. **Total area = 1**: the area under the curve covers 100% of the possible values, so a slice of the area is a probability.

## The two numbers that define the curve

| Parameter | What it controls | What happens when it changes |
| --- | --- | --- |
| **Mean (μ)** | *where* the peak sits | A bigger μ slides the whole curve right, a smaller μ slides it left. The shape stays the same. |
| **Standard deviation (σ)** | *how spread out* the data is | A small σ gives a tall, narrow curve (values close together). A large σ gives a short, wide curve (values spread out). |

## The 68-95-99.7 rule (Empirical Rule)

For normally distributed data:

- about **68%** of values lie within **1σ** of the mean
- about **95%** lie within **2σ**
- about **99.7%** lie within **3σ**

So a value more than 3σ from the mean is *very* unusual. This is the idea behind the z-score outlier rule in Module 06.

## Z-score: standardizing a value

A z-score says how many standard deviations a value is from the mean:

$$z = \frac{x - \mu}{\sigma}$$

Positive means above average and negative means below average.

**Worked example.** An exam has μ = 1000 and σ = 100, and I score 1200.
- Difference from the mean: 1200 − 1000 = 200
- Divide by σ: 200 / 100 = **z = 2**

I'm 2 standard deviations above average. By the empirical rule, that beats roughly 97.5% of test-takers (50% below the mean + half of the 95%).

This is exactly what `StandardScaler` does to a feature (Module 08).

## IQR in terms of the normal curve

The interquartile range covers the **middle 50%** of the data, from Q1 (the 25th percentile) to Q3 (the 75th percentile): IQR = Q3 − Q1.

For normal data:
- Q1 ≈ μ − 0.6745σ and Q3 ≈ μ + 0.6745σ
- so **IQR ≈ 1.349σ**

This links the two outlier methods used later: z-scores are based on σ, the IQR fences on quartiles.

## Why it matters for ML

- Deciding whether a feature is roughly normal or skewed (seen in the KDE plots during EDA)
- Detecting outliers with z-scores or the IQR (Module 06)
- Scaling features with standardization (Module 08)
