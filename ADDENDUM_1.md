# Addendum 1 to the pre-registration of two IceCube seasonal forecasts

Base document: PREREGISTRATION.md (SHA-256 e82fde5fcef731ced356f13c171f1f45000f0ecd99081ed5b013bcc93a231eb8), Zenodo doi:10.5281/zenodo.25253623.
Approved by the author before scoring (UTC): 2026-12-20 03:29 UTC (2026-12-19 9:29 p.m. US Central)
Author: Wesley Perryman (independent). Prepared with AI assistance.

This addendum adds exact definitions, a primary/secondary reporting order and safeguards. It changes no forecast file, engine, scoring script or test archive; their fingerprints in the base document still apply. Where this addendum and the base document differ, this addendum applies. It was written in response to a skeptical pre-posting review of the base text and was approved before any 2017-2018 result was computed.

## 1. What is public before scoring, and what that means

- Before scoring, only the text is public: the base document and this addendum. The locked forecast files, engine and scripts will be posted unchanged at scoring time. Until then, readers can check the rules as written here, but not the code that applies them. The fingerprints show only that those files will not change after this date; they do not show that the code is correct. To make objections possible anyway, every rule the code applies is written out below.
- The IceTracks-DR2 data for 2017-2022 have been public from IceCube since May 2026. "Unopened" and "blind" in this project are self-reported and mean only this: nobody in the project viewed counts or rates from the 2017-2018 test window, or scored it. We cannot prove that from the outside.
- Correction to base section 7 ("No counts, rates or scores have been computed from it"): during sealing, the archive builder computed monthly event counts and live exposure internally to validate the archive. It displayed only pass/fail status and the archive fingerprint. Forecast evaluation and scoring were deferred.
- December 2016 was looked at during earlier work. This is the disclosed exception that makes Forecast A's 2017 exploratory.
- Freeze and lock dates before posting are project-reported. The Zenodo and GitHub timestamps are the outside timestamps.

## 2. Primary and secondary results

- **Primary:** Forecast A, test year 2018, each sample (North, South) on its own. For each sample we report the Student-t log density of each of the four locked models at the observed R, name the highest, and name any ties. There is no single pass/fail verdict. There is one 2018 outcome per sample, so the ranking describes that outcome only.
- **Secondary:** Forecast B, scored on its own locked rule (section 5): for each sample and year, observed R, 95% hit or miss and z; for each sample, the two-year mean absolute error of the forecast and of the two baselines.
- **Exploratory:** Forecast A's 2017 values and the engine's two-year sum per sample (because December 2016 was seen), any ranking pooled across samples, and any analysis chosen after results are seen.
- This changes base section 4, which named the engine's two-year per-sample sum as the ranking. That sum is still computed and shown next to its 2017 and 2018 parts, labeled exploratory.
- No combined claim is made across Forecasts A and B. Results for every cell are published, including misses and comparisons where a baseline does better.

## 3. Exact definitions

**Common to both forecasts**
- Times are UTC, as Modified Julian Dates (MJD) from the IceTracks-DR2 IC86 event and good-run (uptime) tables.
- Samples: North if declination > -5 degrees; South if declination <= -5 degrees. The IceCube release paper puts events at exactly -5 degrees in the North; our rule puts them in the South. We keep our rule because both forecasts were locked with it (6 training events sit exactly at -5 degrees).
- Months are calendar months in UTC. Live days for a month = total good-run time inside that month, in days, computed from MJD differences. Leap days (29 February 2012 and 2016) count like any other day; there is no leap-year adjustment.
- Observed ratio, both forecasts: R = (n_summer / L_summer) / (n_winter / L_winter). Event counts n and live days L are each summed over the three months of the season, then divided (pooled exposure). This is not an average of monthly rates.
- Counting error of R: sigma_stat = R x sqrt(1/n_summer + 1/n_winter). Live time is treated as exact.
- Seasons: Forecast A summer = December of the previous year + January + February. Forecast B summer = January + February + December of the same calendar year. Winter = June + July + August for both. The two forecasts therefore have different observed targets, and each is scored on its own.

**Forecast A data rules (applied by the locked engine)**
- Input is an archive holding exactly events.csv and goodruns.csv with fixed column names.
- A repeated event key (run_id, event_id, subevent_id) stops the run. Duplicates are refused, not dropped.
- Events and good-run intervals outside the data window stop the run, so the archive builder clips them first.
- Good-run intervals are sorted, and intervals that overlap or touch are merged (in training, 9,753 intervals merged to 9,742). Live days for a month = merged time inside the month. An event counts only if it lies inside a merged interval.
- A month is used only if it lies fully inside the data window. Any used month with zero live time, or any season with zero events, stops scoring. Any event outside live time stops scoring.

**Forecast B data rules (applied by the locked table builder)**
- Repeated event keys are dropped (first kept). Exactly repeated good-run intervals are dropped. Partly overlapping intervals are not merged; their time is summed. Each interval is clipped to calendar months.
- Events are counted by calendar month and sample.
- The same code built the 2012-2016 calibration table, so calibration and test data are treated alike.
- Pre-score check, added here without changing the scoring script: for 2017 and 2018, each of January, February, June, July, August and December must have live days > 0, and events > 0 in each sample. If not, scoring stops and the failing months are reported. The script that runs this check and feeds the sealed archive to the table builder has SHA-256 1a63c0eec55479302714720335a36e08f380491c5d8084812b3a5474d0970ed0. It prints only pass/fail, never counts.

## 4. Forecast A: the four models, exactly

For each sample, let v(2013), ..., v(2016) be the observed R for the 2013-2016 seasons, m their mean, s their sample standard deviation (n - 1), and b the least-squares slope against year, centered at 2014.5 (sum of squared centered years = 5). Let r = sqrt(sum of squared trend residuals / 2). For test year Y:

| Model | Center | Scale | Degrees of freedom |
|---|---|---|---|
| No season | 1 | s x sqrt(1 + 1/4) | 3 |
| Average of 2013-2016 | m | s x sqrt(1 + 1/4) | 3 |
| Last year (2016) | v(2016) | s x sqrt(2) | 3 |
| Linear trend | m + b x (Y - 2014.5) | r x sqrt(1 + 1/4 + (Y - 2014.5)^2 / 5) | 2 |

- 95% range = center +/- t(0.975, df) x scale.
- Score = log of the Student-t density: log t_df((R - center) / scale) - log(scale).
- These formulas reproduce the locked forecast file's centers, scales and ranges.
- Why South's trend range is narrower than the others: the four South values (1.0561, 1.0707, 1.0823, 1.0841) lie close to a straight line, so the trend residual r is small (South r = 0.0047 against s = 0.0129). The trend scale for 2017 is 0.0073, against 0.0145 for the Average model. This follows from the rule above, not from a separate choice. In the North, where the values do not follow a line, the trend range is the widest.
- Limits: each model rests on four yearly values, with 2 or 3 degrees of freedom. That gives little statistical power. A log-density ranking can turn on a single year and is sensitive to the tails, especially for the trend model. Rankings are descriptive only.

## 5. Forecast B: uncertainty, and the change from v0.1 to v1.0

- 95% range = R_forecast +/- 1.96 x sigma_1, rounded to three decimals. Endpoints count as hits.
- sigma_1 = sqrt(sigma_pool^2 + c^2). sigma_pool is the inverse-variance pooled counting error of the five 2012-2016 calibration ratios (North 0.0044, South 0.0071). c is the root-mean-square of those five years' counting errors, the counting error expected for one test year (about 0.0099 North and 0.0158 South). So the range's half-width (North 0.021) is set mostly by one year's counting error, not by sigma_pool.
- z = (R_observed - R_forecast) / sqrt(sigma_stat^2 + sigma_pool^2), with sigma_stat from the observed year.
- Both terms are counting (Poisson) errors only, with no separate term for year-to-year scatter. Forecast A's spread comes from year-to-year scatter instead, so the two forecasts' ranges are built differently.
- The calibration ratios scatter less than sigma_1 (North 0.0083 against 0.0108; South 0.0077 against 0.0173), so the range is not tight. Four hits out of four would be weak evidence.
- From v0.1 to v1.0 the forecast means did not change. v0.1 (2026-12-10) gave sigma_1 to two significant figures (North 0.011, South 0.018) with a one-line description of the same two parts. v1.0 (2026-12-11) recomputed sigma_1 to four decimals with the formula above (North 0.0108, South 0.0173), which narrowed the half-widths by 0.0004 (North) and 0.0014 (South). Both versions were fixed before any 2017-2018 data were downloaded (the test archive was sealed on 2026-12-12). The project's records do not keep the exact computation behind v0.1's two-figure values. The v1.0 ranges are the locked ones. As a check, we will also report whether each observed R falls inside the slightly wider v0.1 ranges (North 1.000-1.044, South 1.037-1.108), labeled as a sensitivity check.
- Forecast B's test years were set to 2017-2018 on 2026-12-11 in the project log, before any test data were downloaded. That narrowing is not in the hashed forecast file, and the project log is not outside-timestamped.

## 6. Why the calibration years differ

- Forecast A trains on 2013-2016 because its training archive starts on 2012-01-01 and its summer needs December of the previous year. A 2012 summer would need December 2011, which the archive does not hold (the locked protocol text records "2012 lacks Dec 2011").
- Forecast B's summer uses December of the same year, so 2012 is usable, and B calibrates on 2012-2016.
- Limitation: Forecast B's "summer" joins January and February (the end of one southern summer) with December (the start of the next). It is not one continuous season. It was chosen so that B's 2017 value does not use December 2016.

## 7. Checks already done, and their limits

- The two Lean 4.19.0 proofs (named roundTrip and gapCount) are general facts about rebuilding a sorted list from its first value and the gaps between values. They do not verify the statistical models, the rate calculations, the scoring code or the data. Base section 5's wording "on the data intervals" should be read with that limit.
- The other checks in base section 5 (the fingerprint pin on the training archive and two review passes) stand as written.

## 8. Software, and how to check the numbers

- Forecast A was locked in Google Colab with SciPy 1.16.3, which is recorded for the lock run. Python and NumPy versions were not recorded for that run. The same Colab setup reported Python 3.13.18 and SciPy 1.16.3 on 2026-12-09.
- Forecast B's numbers are stored in its forecast file at four decimals, so any setup reproduces them to the printed digits.
- How to check: scoring reads the posted locked files and checks them against their fingerprints. A rebuild on another machine should match the forecast numbers to the printed digits (Forecast A agrees to about the 13th significant digit), not the file fingerprint. At scoring we will record full versions (Python, NumPy, SciPy, pandas, platform).

## 9. The test archive and how to rebuild it

Source: IceTracks-DR2, Harvard Dataverse doi:10.7910/DVN/MMIIZA. The six original-format CSV files below cover the UTC window (detector season IC86-VI runs into 2017). Values copied from the download receipt (SHA-256 1168eebf9ab6af04d9139e44e16c4412d69a164107b15bf8043e06a143fa4d39); all six match the receipt.

| File | Dataverse id | Bytes | MD5 | SHA-256 |
|---|---|---|---|---|
| uptime IC86_VI | 13597954 | 43750 | 7314aaf0c9c22822adc8fc1b95620c7a | 01fa2be27ecfed9f811ee2666ac4973aa76e996e6a032c6bf5a0e980ae0b11f1 |
| events IC86_VI | 13597970 | 16540202 | 8efa6de1ab3cadba8a08dbd30e147f43 | 37cf9e40fd68082ad2fdb094fa1011ce8a503f0e52ba5a350eea305cff147db7 |
| events IC86_VII | 13597929 | 19317402 | 0c0ec587630f075076fd0a32186c13a4 | 8cb60ad7dfdb2529c988e99eef439a379172caf9ecbe29d6c791b9b56bb59665 |
| uptime IC86_VII | 13597975 | 50645 | 82519eda4ecaca1bf065e6497457deb3 | e261fff2f6d0886a8305a948ba30931f7b9b3fba63dd7384acfe0e8c55f414d0 |
| uptime IC86_VIII | 13597932 | 45675 | b14e46eebd083630480ac90853d96313 | daa1bc6e55b8cc11626ca10e3ee0797962378fdf182c4f3d9accc96dd859399a |
| events IC86_VIII | 13597916 | 17228738 | f8c416b8a1418c4e3a3f77a502c4dfa9 | 680cad97a342e77173e108bdda3aa29570c0e61c29bc3fda4bc1c8cd66eb2183 |

- Archive builder source SHA-256: ebac9e2943af72fb996cbd8595557da69fb4b94440201a9304c0cf56a1354eca (reviewed 2026-12-19). It clips events to [2017-01-01, 2019-01-01) UTC and good-run intervals to the same bounds. It does not drop duplicate events. It runs the engine's own input check, which refuses to seal on any duplicate key, any event outside merged live time, or any of the 48 month-sample cells without positive live time. Because the archive sealed, it passed those checks.
- Archive recipe: members events.csv then goodruns.csv; uncompressed; every timestamp 1980-01-01 00:00:00; Unix creator, permissions 0600; fixed header lines; rows grouped by detector season and stably sorted by MJD within each; fixed number formats (MJD 8 decimals, declination 3, energy 2).
- The builder's fingerprint identifies the code that was reviewed. It does not by itself prove that this code produced the sealed archive (SHA-256 425d35dcb7feb99ed4f722860ac23858d5542a1dcf60a504f4cb6285aa08bb0b). An independent, byte-identical rebuild is what shows that, and it is required before scoring.
- The engine file relies on library names (numpy, math, json, hashlib, re, scipy.stats) that its notebook imports; a rebuild needs that import block.

## 10. Objections and how they are handled

This section replaces base section 11.

- Objections are open on the public GitHub issue tracker (https://github.com/husscorpdevorios/neutrino-seasonal-prereg/issues, template "Objection") until 2027-01-05 05:59 UTC (Monday 2027-01-04, 11:59 p.m. US Central). The deadline will not move.
- Each objection received by then gets a dated written disposition before scoring.
- The locked forecast files, scripts and the primary and secondary rules above will not be edited. A valid objection is logged as an erratum. If it calls for a fix, the fix is run as a separately labeled sensitivity analysis next to the locked-rule result, which is always reported, or it is carried into a future pre-registration.
- Any analysis motivated by the results, once seen, is labeled exploratory.
- Results for both forecasts are published, including misses and comparisons where a baseline does better.

## 11. Before scoring, in order

1. The author approves this addendum and enters the UTC approval time above.
2. The base document and this addendum are posted on GitHub and Zenodo. The objection window starts only once both are public.
3. The objection window closes; dispositions are posted.
4. The test archive's fingerprint is checked, the independent rebuild is matched, and Forecast B's pre-score month check is run.
5. The author gives the explicit go. Then each forecast is scored once, and both results are posted whatever they show.

Data credit: IceCube Collaboration, IceTracks-DR2 (arXiv:2605.19040; doi:10.7910/DVN/MMIIZA). This project is independent and not part of the IceCube Collaboration.
