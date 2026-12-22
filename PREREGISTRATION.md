# Pre-registration: two locked forecasts of the seasonal change in IceCube neutrino-track rates for 2017 and 2018

Author: Wesley Perryman (independent)
Prepared with AI assistance: AI models helped write and review the code and this text. Every number here is copied from the locked forecast files, which are fingerprinted below.
Forecasts covered: two, both locked before any 2017-2018 test data were opened by this project.
- Forecast A: protocol v0.3.1.4.c, Run 1 (sections 3-5). Run 2026-12-10 09:26 CST (15:26Z); lock approved 10:02 CST (16:02Z).
- Forecast B: "v1.0", a simpler two-number forecast (section 6). First frozen 2026-12-10 04:55 CST (10:55Z); locked as v1.0 2026-12-11 06:45 CST (12:45Z).
Scoring: not yet run. The 2017-2018 test data have not been opened by this project.
Public record: Zenodo, doi:10.5281/zenodo.25253623 (https://doi.org/10.5281/zenodo.25253623) ; discussion: https://github.com/husscorpdevorios/neutrino-seasonal-prereg
Files in this record: this document only. The locked forecast files, engine and scripts fingerprinted in sections 5 and 6 will be added unchanged at scoring time, as a new version of this record, so anyone can check them against the fingerprints given here.

## 1. The question

IceCube, the neutrino detector at the South Pole, records more or fewer muon tracks depending on the season, because the temperature of the upper atmosphere changes how cosmic-ray particles decay. This is a known, published effect. We are not claiming a discovery.

What we are testing is a method: can small, fully locked forecasts, built only from earlier data, predict the size of the seasonal swing in 2017 and 2018? We are publishing both forecasts before scoring them so that anyone can check that we did not adjust either one after seeing the answer, and that we did not keep only the one that scored better.

## 2. Data

Source: IceCube Collaboration (R. Abbasi et al.), "IceCube Second Track Data Release IceTracks-DR2: Data from 2008-2022 for Neutrino Source Searches," arXiv:2605.19040. Data at Harvard Dataverse, doi:10.7910/DVN/MMIIZA. The release covers 2008-04-06 to 2022-05-23.

Both forecasts use the per-event tables and the detector up-time (good-run) tables. Events are split into a "North" sample (up-going, declination above -5 degrees) and a "South" sample (down-going, declination at or below -5 degrees). Rates are events per day of detector live time.

The test window for both is 2017-01-01 to 2019-01-01.

## 3. Forecast A: what it predicts

Training: monthly counts built from data up to 2016-08-31; the models are fitted to the 2013-2016 seasons. December 2016 counts are supplied at scoring as a fixed, fingerprinted input, because Forecast A's 2017 summer includes December 2016.

Training data checks (from the locked run):
- 581,328 events, 0 of them outside recorded live time
- 9,753 good-run intervals, merged to 9,742
- 6 events sit exactly at -5 degrees; by the definition above they count as South

For each sample and test year, Forecast A predicts R, the summer rate divided by the winter rate:
- Summer = December of the previous year plus January and February
- Winter = June, July and August

Four models, each with a mean and a 95% range:

| Model | North 2017 | North 2018 | South 2017 | South 2018 |
|---|---|---|---|---|
| No season (R = 1) | 1.000 (0.964-1.036) | 1.000 (0.964-1.036) | 1.000 (0.954-1.046) | 1.000 (0.954-1.046) |
| Average of 2013-2016 | 1.026 (0.990-1.062) | 1.026 (0.990-1.062) | 1.073 (1.027-1.119) | 1.073 (1.027-1.119) |
| Last year (2016) | 1.033 (0.987-1.080) | 1.033 (0.987-1.080) | 1.084 (1.026-1.142) | 1.084 (1.026-1.142) |
| Linear trend | 1.032 (0.951-1.113) | 1.034 (0.935-1.133) | 1.097 (1.066-1.129) | 1.107 (1.068-1.145) |

Each model's forecast is a Student-t distribution. The first three use 3 degrees of freedom; the trend model, which fits one more parameter, uses 2. All four take their spread from the year-to-year scatter of the 2013-2016 values.

A separate method test in the same pipeline makes no numeric prediction and is not scored here.

## 4. Forecast A: how it will be scored (fixed in the locked engine)

- For each sample and each test year, we compute the observed R and the log of each model's predicted probability density at that value.
- For each sample separately, the engine adds the 2017 and 2018 values and names the model with the highest total. Nothing is added across the two samples.
- Because December 2016 (part of the 2017 summer) was looked at during earlier work, the protocol treats 2017, and any ranking pooled across the two samples, as exploratory. 2018 is the clean test year, and we will report each model's 2018 log density for each sample on its own.
- We will also report whether each observed R fell inside each model's 95% range. That is for information only.
- The scoring step reads the saved forecast file and never recomputes it. If any required month is missing from the test data, scoring stops.

## 5. Forecast A: fingerprints (SHA-256)

- Forecast file (the lock): c6ee5d6feb005de018f7c8a5b8108b6873a5a2813272bb3eaedcf52ed6add0b3
- Forecasting and scoring engine: 841d2b69e7355c15a8f0d1587b9f15950cb63aee0aabac8411e2da58ff58e07d
- Training archive: 6e204176f4cd2feacec373a60a1ad12f42b1e9418f6d1f76db1bc3447c705adc
- Monthly training table: b5122d01b292958e9f104a0269e09ad2f1ba53fed3ecb8ede0a4546e829ddf88
- Known December 2016 input used at scoring: d82d3f01a335192031aaaf13c74931e34991134d29483bc4e4c53918b49c88f8

A note on reproducing the forecast hash: the 95% ranges use Student-t quantiles, and different SciPy versions differ in about the 13th significant digit. A rebuild on another machine gives the same forecast numbers to every printed digit but a different file hash. The lock above is the file produced in Google Colab (SciPy 1.16.3), and scoring uses that exact file.

Checks already done on Forecast A:
- The training data loader passed two machine-checked proofs in Lean 4.19.0 (a round-trip check and a gap-count check on the data intervals). A deliberately broken proof was correctly rejected.
- The pipeline refuses to run on a training archive whose fingerprint does not match the one above.
- Two separate review passes reproduced the training table and the forecast means.

## 6. Forecast B ("v1.0")

Forecast B is a single pooled-average forecast per sample, calibrated on 2012-2016 data. It defines the seasons differently from Forecast A:
- Summer = January, February and December of the same calendar year
- Winter = June, July and August of that year

Because its summer uses December of the same year, Forecast B's 2017 value does not depend on December 2016, so both 2017 and 2018 are clean test years for it.

| Sample | Each test year (2017 and 2018) |
|---|---|
| North (up-going) | R = 1.0219 (95%: 1.001-1.043) |
| South (down-going) | R = 1.0724 (95%: 1.038-1.106) |

How Forecast B will be scored (fixed in its scoring script):
- Hit or miss: whether the observed R falls inside the 95% range, for each sample and year.
- z: (observed R - forecast R) divided by the combined uncertainty, sqrt(counting error of that year squared + pooled uncertainty squared), with the pooled uncertainty stored in the forecast file (North 0.0044, South 0.0071).
- For each sample, the mean absolute error of the forecast compared with two baselines: R = 1, and the last calibration year (2016: North 1.0303, South 1.0833).

Forecast B is not entered in Forecast A's log-density comparison. Each forecast is reported against its own locked rule. As a sanity check only, a rolling backtest (calibrate 2012-2014, test 2015-2016) put 4 of 4 values inside the range.

Fingerprints (SHA-256):
- Forecast file (v1.0): 239da9d1c823f6e4feda6b9aa65c606f83b27ad91b008f8e38a4528f21cad9f1
- Test-table builder: 260a3dde25a50af33bb7588ade2abe99cbc33c23907ccb25e0db907b12b353c4
- Scoring script: d61d8272252a7c0530b4053237859a46286ef5d6afc864f52f512c4840333ab3
- Earlier frozen version (v0.1): 8069060e28678c3900417c32da9191508837db5276e092852a1620d748b4f059

## 7. The test archive

On 2026-12-12 the 2017-2018 test data were downloaded and sealed, unopened, into one archive covering calendar years 2017 and 2018 (UTC). The sealing script checks each downloaded file against its published size and checksum before packing it. The archive was built twice with the same fingerprint:

- Test archive (Holdout_2017_2018.zip), SHA-256: 425d35dcb7feb99ed4f722860ac23858d5542a1dcf60a504f4cb6285aa08bb0b

No counts, rates or scores have been computed from it. A second, independent rebuild must give the same fingerprint before it is used. Forecast A's December 2016 input is kept as its own fingerprinted file (section 5) and is not part of this archive. An earlier attempt on 2026-12-11 stopped on a download error before any file was saved.

## 8. History, so nothing is hidden

- 2026-12-10 04:55 CST: Forecast B's numbers were first frozen (v0.1, 95% ranges North 1.000-1.044, South 1.037-1.108).
- 2026-12-10 morning: fixes from review became Forecast A's protocol: a corrected claim about trends, the trend model and the log-density score, one rule for how uncertainty is set, summer defined as December of the previous year plus January and February, and a confirmed data end date.
- 2026-12-10 09:26 CST: Forecast A run and locked (approved 10:02 CST).
- 2026-12-11 06:45 CST: Forecast B locked as v1.0 with the same means and season definitions as v0.1, a fixed scoring script, and slightly narrower recomputed 95% ranges (shown in section 6). Its test years were later set to 2017-2018, before any test data were seen.
- 2026-12-12: the 2017-2018 test data were downloaded and sealed unopened (fingerprint in section 7).
- An optional extra check (a sidereal-time test) is switched off and is not part of either forecast.
Both forecasts are published here so that nobody can say we kept whichever one scored better.

## 9. Known limits

- Two test years, two samples, two forecasts. This is a small test.
- Forecast A's 2017 is partly contaminated: December 2016 was seen during earlier work.
- The two forecasts use different summer definitions, so their observed R values for the same year are not the same number. Each is scored on its own definition.
- The seasonal effect itself is well established. This tests forecasting methods, not new physics.
- The 2017-2022 data have been public since May 2026. "Unopened" means no one in this project has computed rates or counts from them. We cannot prove that from the outside; the reproducible build and the posted fingerprints are what we offer instead.
- We are an independent, self-directed project, not part of the IceCube Collaboration. Any errors are ours.

## 10. What comes next

1. Done 2026-12-12: the 2017-2018 test archive was sealed unopened and its fingerprint is in section 7.
2. Independent rebuild of that archive; fingerprints must match.
3. Score each forecast once against its own locked rule, and publish both results in the GitHub repository and as a new Zenodo version, whatever they show.
4. Later, a second pre-registered test: train on 2013-2018, test on 2019-2021, locked before anyone opens 2019 data.

## 11. Objections welcome

If you see a flaw in the data handling, the season definitions, the scoring rules, or anything else, please raise it before scoring by opening an issue at https://github.com/husscorpdevorios/neutrino-seasonal-prereg/issues (choose "Objection"). We will look at every objection, and if it is valid we will fix it and record the change in the repository's change log before moving forward. Any change made after this date will be listed there with its date and reason.

Data credit: IceCube Collaboration. Please cite their release (arXiv:2605.19040; doi:10.7910/DVN/MMIIZA) for any use of the data.
