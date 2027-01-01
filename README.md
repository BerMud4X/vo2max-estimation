# Estimating VO2max without a gas mask

**[Try the app](https://bermud4x.github.io/vo2max-estimation/)**

**VO2max** is the maximum amount of oxygen your body can use during intense exercise, in millilitres per minute and per kilogram of body weight (mL/kg/min). The higher it is, the greater your endurance potential. Measuring it properly requires a laboratory, a gas mask and an analyser.

This project asks a simple question: **how close can we get using only top speed, maximum heart rate, age, weight, height and sex?**

## In short

Yes, VO2max can be estimated without a mask, with a **mean absolute error (MAE) of 4.5 mL/kg/min**, about 10%. That gives an amateur a rough idea of their level, but it is not precise enough for elite athletes, for following small progress or for medical use.

![Estimated against measured VO2max](images/estimated_vs_measured.png)

*Each dot is a test from a person the model has never seen. On the dashed line, the estimate would be perfect.*

## The data

The data comes from the University of Málaga [1]: **992 treadmill tests** by 857 amateur and professional athletes, aged 10 to 63. The speed increases until exhaustion while a mask measures the oxygen consumed.

![One test: oxygen consumption and speed over time](images/one_test.png)

## Method

1. **Measure the real VO2max.** For each test, I take the best average over about 30 seconds rather than the single highest value, which could be a sensor error, then divide it by body weight.
2. **Remove inconsistent tests.** 11 tests have no oxygen data. 32 others do not match the speed reached: some runners consumed far more oxygen than expected, possibly because the treadmill was inclined, and three consumed far too little, which suggests a measurement problem. 949 tests remain.
3. **Hide the mask.** The model only receives information available without laboratory equipment.
4. **Test on new people.** The model learns from 759 tests and is evaluated on 190 others. No one appears in both groups.

![Maximum speed against measured VO2max](images/speed_vs_vo2max.png)

## Results

| Method | MAE (mL/kg/min) |
|---|---|
| Track equation: 3.5 × speed [2] | 10.6 |
| Treadmill equation: 2.209 + 3.163 × speed [2] | 7.8 |
| Mean-only baseline (same answer for everyone) | 7.3 |
| Regression with speed only | 5.2 |
| **Regression with all the information** | **4.5** |

- **Published equations aim too high here.** They describe the cost of running at a steady speed, while the top speed of this kind of test is only held briefly.
- **Speed matters most, then body weight and sex.** Maximum heart rate adds almost nothing.
- **More complex models do not help.** In cross-validation, the linear regression (4.6) does at least as well as a random forest (4.8) and XGBoost (5.0), which tend to memorise the data.
- **The model is less reliable at the extremes.** It overestimates people with a VO2max below 35 by about 7 points and underestimates those above 60 by about as much.

### The formula

The whole model fits in one line:

> **VO2max ≈ 16.5 + 1.83 × speed − 0.228 × weight + 0.127 × height − 0.067 × age − 0.013 × heart rate** (minus 5.3 for women)

Speed is the maximum speed reached (km/h), weight is in kg, height in cm, age in years, and heart rate is the maximum in beats per minute.

For example, a 30-year-old man of 70 kg and 175 cm, who reaches 17 km/h with a maximum heart rate of 190, gets an estimate of about **49 mL/kg/min**.

## Limits

- The runner must still perform a **maximal** effort, on the flat, with the speed increasing gradually. Such a test is demanding: ask a doctor first if you have any health concern.
- The documentation does not give the treadmill gradient. My explanation for the inconsistent tests is therefore an assumption, and I set the exclusion rule after looking at the data. With these 32 tests included, the error rises from 4.6 to **5.2** (cross-validation).
- Only 15% of the tests are from women, and all the data comes from one laboratory.

## Going further

The full analysis, with code, charts and robustness checks, is in [vo2max_estimation.ipynb](vo2max_estimation.ipynb). To run it:

1. Download `subject-info.csv` and `test_measure.csv` from [PhysioNet](https://physionet.org/content/treadmill-exercise-cardioresp/1.0.1/) and place them in this folder.
2. Install the dependencies (the project was built with Python 3.14):
   ```
   pip install -r requirements.txt
   ```
3. Open the notebook and run all cells.

## The app

The [VO2max estimator](https://bermud4x.github.io/vo2max-estimation/) is a small web page ([index.html](index.html)) where anyone can enter their test results and get an estimate. It runs entirely in the browser: you can also open the file directly, or host it on any static web server.

**Tools:** Python, pandas, scikit-learn, XGBoost, matplotlib

## References

1. Mongin D, García Romero J, Alvero Cruz JR. *Treadmill Maximal Exercise Tests from the Exercise Physiology and Human Performance Lab of the University of Malaga* (version 1.0.1). PhysioNet, 2021. [doi:10.13026/7ezk-j442](https://doi.org/10.13026/7ezk-j442). Data under the CC BY-NC-SA 4.0 licence, not included in this repository. Original publication: [doi:10.1080/15438627.2021.1954513](https://doi.org/10.1080/15438627.2021.1954513)
2. Léger L, Mercier D. *Gross energy cost of horizontal treadmill and track running*. Sports Medicine, 1984. [doi:10.2165/00007256-198401040-00003](https://doi.org/10.2165/00007256-198401040-00003)
