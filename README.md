# 100 % accuracy without a model: hill climbing the test set

**Start from random answers, change one, keep the change if the test score does not drop. No training data and no model, and the test accuracy still reaches 100 %. A warning about looking at the same test set too often.**

![Left: 20 runs climb from 50 % to 100 % test accuracy along the theoretical curve. Right: the same trick drives the error of a regression towards zero.](images/hill-climbing.png)

## What it shows

- **90 % accuracy after about 2,600 looks at the score**, 100 % after about 12,100, on a test set of 1,650 examples. On fresh data the "model" is a coin flip.
- **The climb follows a formula.** After t looks at a test set of n labels the expected accuracy is 1 − ½·exp(−t / n). The last few labels take most of the time, as in the coupon-collector problem, which predicts 12,033 looks.
- **Regression is no safer.** The mean absolute error falls from 0.36 to 0.001 on a 0–1 scale, far below the 0.19 of always predicting the median.
- **The lesson:** every comparison on the test set leaks a little of it. Tune on validation data and open the test set once.

The code is in [Hill-Climbing.ipynb](Hill-Climbing.ipynb).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## Source

The experiment follows Jason Brownlee's tutorial [How to Hill Climb the Test Set for Machine Learning](https://machinelearningmastery.com/hill-climb-the-test-set-for-machine-learning/).
