# Why Did the Power Go Out?

**Chenyi Zhu · UC San Diego**

[Read the report with interactive figures](https://infinity-todd.github.io/why-did-the-power-go-out/)

Severe weather accounted for about half of major outage reports in both summer and winter. Intentional attacks showed the largest seasonal difference. They accounted for 17.0% of summer reports and 28.2% of winter reports.

## Introduction

**Does the mix of reported causes of major U.S. power outages differ between summer and winter?** Storms led the reports in both seasons. I wanted to know what else a utility might have to prepare for in summer compared with winter, including public appeals to conserve electricity.

Purdue's workbook contains **1,534 major outage records**, from January 2000 through July 2016. Each row is one report. I kept all states and jurisdictions in the file, including five Hawaii records. A storm that affected thousands of households still counts as one report in this analysis.

<div class="table-scroll" tabindex="0"><table><thead><tr><th scope="col">Workbook field</th><th scope="col">Meaning</th></tr></thead><tbody><tr><td>OBS</td><td>Unique outage record number.</td></tr><tr><td>U.S._STATE</td><td>State or jurisdiction where the outage was reported.</td></tr><tr><td>YEAR, MONTH</td><td>Calendar year and month of the event.</td></tr><tr><td>OUTAGE.START.DATE, OUTAGE.START.TIME</td><td>Calendar date and clock time when the outage began.</td></tr><tr><td>OUTAGE.RESTORATION.DATE, OUTAGE.RESTORATION.TIME</td><td>Calendar date and clock time when service was restored.</td></tr><tr><td>CAUSE.CATEGORY</td><td>One of seven reported causes. This is also the prediction target.</td></tr><tr><td>DEMAND.LOSS.MW</td><td>Demand loss in megawatts, when reported.</td></tr></tbody></table></div>

## Data Cleaning and Exploratory Data Analysis

I skipped the five introductory spreadsheet rows, used row 6 as column names and omitted the units in row 7. I dropped the empty label column and checked that each event ID was unique. I kept recorded zeros and treated the workbook's NA entries as missing. Combining the date and clock fields produced two timestamps, `OUTAGE.START` and `OUTAGE.RESTORATION`. Nine records lack a start timestamp and 58 lack a restoration timestamp. When a timestamp component was missing, I left the result missing.

**First five cleaned records.** The first report began in Minnesota on July 1, 2011. It has a restoration time but no estimate of lost demand. The table shows missing measurements as NaN.

<div class="table-scroll" tabindex="0"><table><thead><tr><th scope="col">OBS</th><th scope="col">State</th><th scope="col">Start</th><th scope="col">Restoration</th><th scope="col">Reported cause</th><th scope="col">Loss (MW)</th></tr></thead><tbody><tr><td>1</td><td>Minnesota</td><td>2011-07-01 17:00:00</td><td>2011-07-03 20:00:00</td><td>severe weather</td><td>NaN</td></tr><tr><td>2</td><td>Minnesota</td><td>2014-05-11 18:38:00</td><td>2014-05-11 18:39:00</td><td>intentional attack</td><td>NaN</td></tr><tr><td>3</td><td>Minnesota</td><td>2010-10-26 20:00:00</td><td>2010-10-28 22:00:00</td><td>severe weather</td><td>NaN</td></tr><tr><td>4</td><td>Minnesota</td><td>2012-06-19 04:30:00</td><td>2012-06-20 23:00:00</td><td>severe weather</td><td>NaN</td></tr><tr><td>5</td><td>Minnesota</td><td>2015-07-18 02:00:00</td><td>2015-07-19 07:00:00</td><td>severe weather</td><td>250.0</td></tr></tbody></table></div>

**Which causes dominate the reports?** Severe weather accounts for 763 of 1,534 reports (49.7%), followed by intentional attacks at 418 (27.2%). The rarest category is islanding, where part of the grid operates separately, with 46 reports (3.0%).

<iframe class="chart" loading="lazy" src="assets/causes.html" title="Distribution of the seven reported outage causes"></iframe>

[Distribution of the seven reported outage causes (interactive figure)](https://infinity-todd.github.io/why-did-the-power-go-out/assets/causes.html)

**How does that mix change by season?** I restricted this comparison to 2000–2015 because the workbook ends before August 2016. Of 1,475 records in those years, nine lacked a date and 584 began in spring or fall. This leaves **513 summer reports** (June–August) and **369 winter reports** (December–February). Each percentage uses its own season's total. Records with missing megawatt loss still contribute.

<iframe class="chart" loading="lazy" src="assets/seasons.html" title="Summer and winter shares of each reported cause"></iframe>

[Summer and winter shares of each reported cause (interactive figure)](https://infinity-todd.github.io/why-did-the-power-go-out/assets/seasons.html)

Severe weather accounted for 54.2% of summer reports and 51.8% of winter reports. Public appeals were about three times as common as a share of summer reports (9.4% vs. 3.0%). Fuel supply emergencies illustrate why the denominator matters. Summer had two more reports (18 vs. 16), yet winter had the larger share (4.3% vs. 3.5%).

<div class="table-scroll" tabindex="0"><table><thead><tr><th scope="col">Reported cause</th><th scope="col">Summer reports</th><th scope="col">Winter reports</th><th scope="col">Summer share</th><th scope="col">Winter share</th></tr></thead><tbody><tr><td>severe weather</td><td>278</td><td>191</td><td>54.2%</td><td>51.8%</td></tr><tr><td>intentional attack</td><td>87</td><td>104</td><td>17.0%</td><td>28.2%</td></tr><tr><td>system operability disruption</td><td>41</td><td>28</td><td>8.0%</td><td>7.6%</td></tr><tr><td>public appeal</td><td>48</td><td>11</td><td>9.4%</td><td>3.0%</td></tr><tr><td>equipment failure</td><td>23</td><td>11</td><td>4.5%</td><td>3.0%</td></tr><tr><td>fuel supply emergency</td><td>18</td><td>16</td><td>3.5%</td><td>4.3%</td></tr><tr><td>islanding</td><td>18</td><td>8</td><td>3.5%</td><td>2.2%</td></tr></tbody></table></div>

## Assessment of Missingness

A demand-loss value is missing in **705 of 1,534** reports (46.0%). One reason the loss might be **not missing at random (NMAR)** is that a small drop in load can be hard to distinguish from ordinary fluctuations. Two reports could have the same recorded cause, yet the one with a smaller actual loss might be less likely to receive a megawatt estimate. If utilities used different meter thresholds, knowing each threshold and the load just before the outage could help explain which estimates were left blank. Missingness might then be MAR after accounting for those measurements. The workbook cannot distinguish these explanations by itself.

For each test, the null was independence between the missingness indicator and the comparison variable. I compared the distribution of that variable in records with and without a measured loss using total variation distance (TVD). For seven cause categories or two day types, a larger TVD means a larger difference. I shuffled missingness labels 10,000 times, counted ties, used the plus-one permutation p-value, and tested at 0.05.

<div class="table-scroll" tabindex="0"><table><thead><tr><th scope="col">Comparison variable</th><th scope="col">Eligible reports</th><th scope="col">Observed TVD</th><th scope="col">p-value</th></tr></thead><tbody><tr><td>Reported cause</td><td>1,534</td><td>0.17870</td><td>0.00010</td></tr><tr><td>Weekend vs. weekday onset</td><td>1,525</td><td>0.00548</td><td>0.79992</td></tr></tbody></table></div>

The results show an association with reported cause. For example, 56.5% of public appeals lack a demand-loss value, compared with 15.2% of islanding reports. Discarding every record without an estimate would change which causes are represented.

<iframe class="chart" loading="lazy" src="assets/missing.html" title="Share of demand-loss values missing within each cause"></iframe>

[Share of demand-loss values missing within each cause (interactive figure)](https://infinity-todd.github.io/why-did-the-power-go-out/assets/missing.html)

Weekend and weekday rates were close: 148 of 317 weekend reports (46.7%) and 554 of 1,208 weekday reports (45.9%) lacked a value. Here the test failed to reject independence. There is little evidence that weekend onset predicts missingness in this sample.

## Hypothesis Testing

**Null hypothesis.** The distribution of reported causes is the same in summer and winter among major outages reported in 2000–2015.

**Alternative hypothesis.** At least one cause accounts for a different share of reports in the two seasons.

I compared all seven categories using TVD, half the sum of the absolute differences between the two seasonal shares. The causes have no natural ordering, and a shift in either direction matters. Under the null, I treated season labels as exchangeable and shuffled them across the 882 reports while holding each season's sample size fixed. I chose 0.05 as the significance level for this planned comparison.

The observed **TVD was 0.12052**. Only 20 of 10,000 shuffled distances reached it (raw fraction 0.0020, plus-one **p = 0.00210**). I reject the null. The reports provide evidence of a seasonal difference in the mix of causes, with the largest observed gap for intentional attacks. Differences in geography, year or reporting practices could contribute to that association.

## Framing a Prediction Problem

When a new outage is first reported, **can its state and start time help predict the cause eventually recorded?** This is a seven-class classification problem. An analyst could use the prediction as a first guess while crews investigate. The response is `CAUSE.CATEGORY`. At onset the state and calendar information are known. Restoration time, eventual duration, measured impact and cause details would require later information and are excluded.

I use **macro F1** because I want the model to recognize an equipment failure as well as a storm. F1 balances how often a cause is identified correctly with how many actual cases the model finds. Macro F1 averages those scores equally across the seven causes. Predicting severe weather every time would already get about half the test reports right by accuracy alone. The prediction task uses all seasons and all available years. A random split within this historical sample does not test performance in future years.

## Baseline Model

I used two original columns: state and calendar month. Both were treated as nominal, giving **two nominal, zero ordinal and zero quantitative** inputs. One-hot encoding lets each month have its own seasonal effect. A single scikit-learn pipeline performs the encoding and fits multinomial logistic regression.

Nine reports lacked a usable month, leaving 1,525 eligible records. The stratified 80/20 split allocated 1,220 to training and 305 to testing. Always choosing severe weather achieved macro F1 0.095 and accuracy 49.8%. The baseline reached **macro F1 0.238 and accuracy 62.3%**. On the test set it correctly identified no equipment failures, fuel supply emergencies, islanding events, or system operability disruptions. State and month alone miss several of the causes I want to distinguish.

## Final Model

I kept state and month and added four features that are available when an outage starts.

<div class="table-scroll" tabindex="0"><table><thead><tr><th scope="col">Predictor</th><th scope="col">Reason for including it</th></tr></thead><tbody><tr><td>Six-hour start band</td><td>Demand varies over the day. In training, 36 of 55 public appeals began from noon through 17:59 (65.5%), compared with 205 of 607 severe-weather events (33.8%). Six-hour bands pool nearby hours.</td></tr><tr><td>State × season</td><td>The meaning of winter or summer for the grid can vary with local climate and infrastructure.</td></tr><tr><td>Weekend indicator</td><td>Weekend demand and operating schedules can differ from weekdays.</td></tr><tr><td>Standardized start year</td><td>The grid and reporting practices can change over time. A year term allows the relative frequency of labels to drift.</td></tr></tbody></table></div>

The pipeline creates the features, one-hot encodes the categorical inputs, standardizes year and fits logistic regression. Using training data only, I compared three regularization settings (C = 0.1, 1, 10) and two class-weight choices (ordinary and inverse-frequency balanced). Five-fold stratified cross-validation selected **C = 1, ordinary class weights**, with mean validation macro F1 0.3508. I refit that configuration on the entire training set and evaluated it on the original 305 test reports.

<div class="table-scroll" tabindex="0"><table><thead><tr><th scope="col">Model</th><th scope="col">Test macro F1</th><th scope="col">Test accuracy</th></tr></thead><tbody><tr><td>Always severe weather</td><td>0.095</td><td>49.8%</td></tr><tr><td>Baseline</td><td>0.238</td><td>62.3%</td></tr><tr><td>Final</td><td>0.304</td><td>64.3%</td></tr></tbody></table></div>

The final model correctly labeled 196 of the 305 test reports, six more than the baseline. The F1 for public appeals rose from 0.316 to 0.500, and the F1 for system operability disruptions rose from 0.000 to 0.194. Equipment failure, fuel supply emergency and islanding still received zero F1. Each had only 9–11 test reports.

## Fairness Analysis

Is the model less accurate in states with **fewer than 30 training reports**? These lower-coverage states offer fewer local examples to learn from. Higher-coverage states have at least 30. Across the 48 states in training, the 75th percentile was 31 reports. The cutoff puts states near or above that quartile in the higher-coverage group. I compared held-out **accuracy** because the question asks how often a report in each group receives the correct cause.

**Null hypothesis.** Per-report accuracy is equal in the two coverage groups. **Alternative hypothesis.** Accuracy is lower in the lower-coverage group.

I used higher-coverage accuracy minus lower-coverage accuracy as the statistic. Larger positive differences support the alternative. I kept the final model's predictions fixed, shuffled coverage labels across the 305 test reports 10,000 times, and used a one-sided test at 0.05.

<div class="table-scroll" tabindex="0"><table><thead><tr><th scope="col">State coverage</th><th scope="col">Correct predictions</th><th scope="col">Test reports</th><th scope="col">Accuracy</th></tr></thead><tbody><tr><td>Lower coverage</td><td>69</td><td>101</td><td>68.3%</td></tr><tr><td>Higher coverage</td><td>127</td><td>204</td><td>62.3%</td></tr></tbody></table></div>

The observed gap was **−6.06 percentage points**. The one-sided **p-value was 0.88361**, so I fail to reject the null. The model was actually more accurate on this sample of lower-coverage states. That result leaves open whether it performs equally well on particular causes. For example, a state can score well overall if most of its reports involve severe weather. Reports tied to the same storm may also be related.

---

**Sources.** [Purdue source workbook](https://engineering.purdue.edu/LASCI/research-data/outages/outage.xlsx) · [Data dictionary, Table 1](https://par.nsf.gov/servlets/purl/10065107) · [DSC 80 project](https://dsc80.com/proj04/)

I used OpenAI Codex to help draft and check the code, figures, and interpretation.
