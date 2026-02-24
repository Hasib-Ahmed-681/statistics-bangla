# নির্ভরণ বিশ্লেষণ (Regression Analysis)

## নির্ভরণ বিশ্লেষণ কী?

**নির্ভরণ (Regression)** একটি নির্ভরশীল চলক (Dependent Variable, $Y$) ও এক বা একাধিক স্বাধীন চলকের (Independent Variable, $X$) মধ্যে সম্পর্কের গাণিতিক মডেল তৈরি করে।

> **সম্পর্ক vs নির্ভরণ:**
> - সম্পর্ক (Correlation): সম্পর্কের শক্তি ও দিক পরিমাপ
> - নির্ভরণ (Regression): সম্পর্কের ধরন ও ভবিষ্যদ্বাণী

---

## ১. সরল রৈখিক নির্ভরণ (Simple Linear Regression)

### মডেল:

$$Y = \beta_0 + \beta_1 X + \epsilon$$

যেখানে:
- $\beta_0$ = য-অন্তঃখণ্ড (Y-intercept)
- $\beta_1$ = ঢাল (Slope)
- $\epsilon$ = ভুলপদ (Error term), $\epsilon \sim N(0, \sigma^2)$

### ন্যূনতম বর্গ পদ্ধতি (Ordinary Least Squares - OLS):

লক্ষ্য: $\sum_{i=1}^{n} (y_i - \hat{y}_i)^2$ ন্যূনতম করা

### সূত্র:

$$\hat{\beta}_1 = \frac{n\sum x_i y_i - \sum x_i \sum y_i}{n\sum x_i^2 - (\sum x_i)^2} = \frac{S_{xy}}{S_{xx}}$$

$$\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}$$

### উদাহরণ:

| $x$ (পড়ার ঘণ্টা) | $y$ (নম্বর) | $xy$ | $x^2$ |
|:---:|:---:|:---:|:---:|
| ২ | ৫০ | ১০০ | ৪ |
| ৩ | ৬০ | ১৮০ | ৯ |
| ৫ | ৭৫ | ৩৭৫ | ২৫ |
| ৭ | ৮৫ | ৫৯৫ | ৪৯ |
| ৮ | ৯০ | ৭২০ | ৬৪ |
| $\sum = 25$ | $\sum = 360$ | $\sum = 1970$ | $\sum = 151$ |

$$\hat{\beta}_1 = \frac{5(1970) - 25(360)}{5(151) - (25)^2} = \frac{9850 - 9000}{755 - 625} = \frac{850}{130} = 6.538$$

$$\hat{\beta}_0 = \frac{360}{5} - 6.538 \times \frac{25}{5} = 72 - 32.69 = 39.31$$

$$\hat{Y} = 39.31 + 6.54X$$

**ব্যাখ্যা:** প্রতি ঘণ্টা পড়া বাড়ালে নম্বর গড়ে ৬.৫৪ বাড়ে।

---

## নির্ভরণ মডেলের মূল্যায়ন

### নির্ধারণ সহগ ($R^2$):

$$R^2 = 1 - \frac{SS_{res}}{SS_{total}} = \frac{SS_{reg}}{SS_{total}}$$

যেখানে:
- $SS_{total} = \sum(y_i - \bar{y})^2$ (মোট বিচ্যুতির বর্গ)
- $SS_{reg} = \sum(\hat{y}_i - \bar{y})^2$ (নির্ভরণজনিত)
- $SS_{res} = \sum(y_i - \hat{y}_i)^2$ (অবশিষ্টাংশ)

$R^2 = 0.65$ মানে: X চলক Y-এর ৬৫% পরিবর্তনশীলতা ব্যাখ্যা করে।

### সমন্বিত $R^2$ (Adjusted $R^2$):

$$R^2_{adj} = 1 - \frac{(1 - R^2)(n-1)}{n - k - 1}$$

যেখানে $k$ = স্বাধীন চলকের সংখ্যা

### আদর্শ ভুল (Standard Error of Estimate):

$$S_e = \sqrt{\frac{SS_{res}}{n-2}} = \sqrt{\frac{\sum(y_i - \hat{y}_i)^2}{n-2}}$$

---

## নির্ভরণ সহগের পরীক্ষণ

### ঢালের পরীক্ষণ ($H_0: \beta_1 = 0$):

$$t = \frac{\hat{\beta}_1}{SE(\hat{\beta}_1)}, \quad df = n - 2$$

$$SE(\hat{\beta}_1) = \frac{S_e}{\sqrt{S_{xx}}}$$

### F-পরীক্ষণ (সামগ্রিক মডেলের তাৎপর্যতা):

$$F = \frac{SS_{reg}/k}{SS_{res}/(n-k-1)} = \frac{MS_{reg}}{MS_{res}}$$

### ANOVA সারণি (নির্ভরণের জন্য):

| উৎস | SS | df | MS | F |
|-----|----|----|----|----|
| নির্ভরণ | $SS_{reg}$ | $k$ | $SS_{reg}/k$ | $MS_{reg}/MS_{res}$ |
| অবশিষ্ট | $SS_{res}$ | $n-k-1$ | $SS_{res}/(n-k-1)$ | |
| মোট | $SS_{total}$ | $n-1$ | | |

---

## ২. বহু রৈখিক নির্ভরণ (Multiple Linear Regression)

### মডেল:

$$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + ... + \beta_k X_k + \epsilon$$

### ম্যাট্রিক্স রূপ:

$$\mathbf{Y} = \mathbf{X}\boldsymbol{\beta} + \boldsymbol{\epsilon}$$

$$\hat{\boldsymbol{\beta}} = (\mathbf{X}'\mathbf{X})^{-1}\mathbf{X}'\mathbf{Y}$$

### উদাহরণ:
$$\text{নম্বর} = \beta_0 + \beta_1(\text{পড়ার ঘণ্টা}) + \beta_2(\text{উপস্থিতি}) + \epsilon$$

---

## OLS অনুমানের শর্তাবলী (Assumptions)

### ১. রৈখিকতা (Linearity)
$Y$ ও $X$ এর মধ্যে সম্পর্ক রৈখিক।

### ২. স্বাধীনতা (Independence)
ভুলপদগুলো পরস্পর স্বাধীন।

**পরীক্ষা:** ডারবিন-ওয়াটসন পরীক্ষণ (Durbin-Watson Test)

### ৩. সমবিচরণ (Homoscedasticity)
ভুলপদের ভেদাঙ্ক সর্বত্র সমান: $Var(\epsilon_i) = \sigma^2$

**পরীক্ষা:** ব্রুশ-প্যাগান পরীক্ষণ (Breusch-Pagan Test)

### ৪. স্বাভাবিকতা (Normality)
ভুলপদ স্বাভাবিক বিন্যাস অনুসরণ করে: $\epsilon \sim N(0, \sigma^2)$

**পরীক্ষা:** শাপিরো-উইল্ক পরীক্ষণ, Q-Q চিত্র

### ৫. বহুসরলরৈখিকতা না থাকা (No Multicollinearity)
স্বাধীন চলকগুলো পরস্পর অত্যন্ত সম্পর্কিত নয়।

**পরীক্ষা:** VIF (Variance Inflation Factor): VIF > ১০ হলে সমস্যা

---

## ৩. বহুপদী নির্ভরণ (Polynomial Regression)

$$Y = \beta_0 + \beta_1 X + \beta_2 X^2 + ... + \beta_k X^k + \epsilon$$

**ব্যবহার:** বক্ররৈখিক সম্পর্কের জন্য

---

## ৪. লজিস্টিক নির্ভরণ (Logistic Regression)

নির্ভরশীল চলক দ্বিমুখী (Binary: ০/১) হলে ব্যবহৃত।

### মডেল:

$$P(Y=1) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 X_1 + ... + \beta_k X_k)}}$$

### লগ-অডস (Logit):

$$\ln\left(\frac{p}{1-p}\right) = \beta_0 + \beta_1 X_1 + ... + \beta_k X_k$$

**উদাহরণ:** পরীক্ষায় পাস/ফেল ভবিষ্যদ্বাণী

---

## ৫. অন্যান্য নির্ভরণ পদ্ধতি

### রিজ নির্ভরণ (Ridge Regression):
$$\hat{\beta}_{ridge} = (\mathbf{X}'\mathbf{X} + \lambda\mathbf{I})^{-1}\mathbf{X}'\mathbf{Y}$$
বহুসরলরৈখিকতা সমস্যার সমাধান।

### ল্যাসো নির্ভরণ (LASSO):
$$\min \sum(y_i - \hat{y}_i)^2 + \lambda \sum|\beta_j|$$
চলক নির্বাচনে সহায়ক।

### ইলাস্টিক নেট (Elastic Net):
রিজ ও ল্যাসোর সমন্বয়।

---

## অবশিষ্টাংশ বিশ্লেষণ (Residual Analysis)

$$e_i = y_i - \hat{y}_i$$

### যা পরীক্ষা করতে হবে:
1. **অবশিষ্টাংশ vs ভবিষ্যদ্বাণী মান:** প্যাটার্ন না থাকা উচিত
2. **স্বাভাবিকতা:** Q-Q চিত্র সরলরেখায় থাকা উচিত
3. **স্থিতিশীলতা:** সমান ছড়ানো থাকা উচিত
4. **স্বাধীনতা:** ক্রমানুসারে প্যাটার্ন না থাকা উচিত

### প্রভাবশালী পর্যবেক্ষণ (Influential Observations):
- **কুকের দূরত্ব (Cook's Distance):** $D_i > 1$ হলে প্রভাবশালী
- **লেভারেজ (Leverage):** $h_{ii} > 2(k+1)/n$ হলে উচ্চ প্রভাব

---

## সারসংক্ষেপ

| ধরন | সূত্র | ব্যবহার |
|-----|-------|---------|
| সরল রৈখিক | $Y = \beta_0 + \beta_1 X$ | একটি X ও Y |
| বহু রৈখিক | $Y = \beta_0 + \sum \beta_i X_i$ | একাধিক X |
| বহুপদী | $Y = \beta_0 + \beta_1 X + \beta_2 X^2$ | বক্ররৈখিক |
| লজিস্টিক | $P = \frac{1}{1+e^{-z}}$ | বাইনারি Y |

---

**পূর্ববর্তী অধ্যায়:** [পারস্পরিক সম্পর্ক](../09-পারস্পরিক-সম্পর্ক/README.md)  
**পরবর্তী অধ্যায়:** [ভেদ বিশ্লেষণ (ANOVA)](../11-ভেদ-বিশ্লেষণ/README.md)
