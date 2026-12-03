---
title: "Overfitting, Underfitting and the Bias-Variance Tradeoff"
date: 2026-12-04T00:00:00+05:30
draft: false
math: true
tags:
  - Machine Learning
---

The phenomenon in which the model learns the Trainingset perfectly but fails to perform on unseen data is known as **Overfitting**. The general rule of thumb for identifying overfitting is to compare the test and training error: if the difference is too large then the model overfits on training data. Contrastingly, a model that isn't expressive enough (too simple) to account for the trainingset is known as **Underfitting.** In this case the test error and training error tend to be very large. The difference between test and training error is often referred to as the Generalization gap.

{{< figure
    src="/images/notes/bias-variance/overfitting-underfitting-error.png"
    alt="Training and test error against model complexity"
    caption="Relationship between model complexity, training error and test error. The sweet spot represents the model complexity at which test error is minimized."
    width="650"
>}}

{{< figure
    src="/images/notes/bias-variance/model-complexity-examples.png"
    alt="Underfitting, appropriate fitting and overfitting in classification and regression"
    caption="Illustration of different levels of model complexity in classification and regression tasks."
    width="650"
>}}



The test error can be decomposed into three terms:

$$
\begin{aligned}
&\underbrace{
\mathbb{E}_{\mathbf{x},y,D}
\left[(h_D(\mathbf{x})-y)^2\right]
}_{\text{Expected Test Error}} \\[12pt]
&= \underbrace{
\mathbb{E}_{\mathbf{x},D}
\left[(h_D(\mathbf{x})-\bar{h}(\mathbf{x}))^2\right]
}_{\text{Variance}} \\[12pt]
&\quad + \underbrace{
\mathbb{E}_{\mathbf{x},y}
\left[(\bar{y}(\mathbf{x})-y)^2\right]
}_{\text{Noise}} \\[12pt]
&\quad + \underbrace{
\mathbb{E}_{\mathbf{x}}
\left[(\bar{h}(\mathbf{x})-\bar{y}(\mathbf{x}))^2\right]
}_{\text{Bias}^2}
\end{aligned}
$$
The individual symbols in the bias-variance decomposition represent:

| Symbol | Meaning |
| :--- | :--- |
| $D$ | A sampled training dataset |
| $\mathbf{x}$ | Input feature vector |
| $h_D(\mathbf{x})$ | Prediction from a model trained on $D$ |
| $\bar{h}(\mathbf{x})$ | Expected prediction across different training datasets |
| $\bar{y}(\mathbf{x})$ | Expected target given input $\mathbf{x}$ |
| $y$ | Observed target |

In particular, the two expectations are:

$$
\bar{h}(\mathbf{x}) = \mathbb{E}_D[h_D(\mathbf{x})]
$$

$$
\bar{y}(\mathbf{x}) = \mathbb{E}[y \mid \mathbf{x}]
$$
The variance captures how much the model changes if it’s trained on a different trainingsets. It asks the question “how over-specialized the model is on that particular trainset?”. The Bias asks the question what is the inherent error obtained from the model even if infinite data is provided? The bias is model specific. Finally the noise is generated from the data distribution and it is unavoidable.

{{< figure
    src="/images/notes/bias-variance/bias-variance-targets.png"
    alt="Target diagrams illustrating different combinations of bias and variance"
    caption="Visual representation of bias and variance. Bias represents the deviation from the target, while variance represents the spread of predictions."
    width="480"
>}}

Often, there is a tradeoff between variance and bias. If the model is too simple with fewer parameters it may be highly biased towards a particular solution (but low variance) and have high train error, thus it underfits. If the model is too complex with many parameters can result in high variance across multiple trainingsets (but low bias), and thus overfitting. (though in modern deep learning, heavily over-parameterized models can sometimes enter a "double descent" regime where generalization actually improves again).

## source

- [https://www.cs.cornell.edu/courses/cs4780/2024sp/lectures/lecturenote11.html](https://www.cs.cornell.edu/courses/cs4780/2024sp/lectures/lecturenote11.html)
- section 8.1 [https://cs229.stanford.edu/main_notes.pdf](https://cs229.stanford.edu/main_notes.pdf)
