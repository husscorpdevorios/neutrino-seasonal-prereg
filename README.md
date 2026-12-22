# Neutrino seasonal forecasts: public pre-registration

This repository holds two forecasts that were locked before the data they predict were opened. It is public so anyone can check them and raise objections before they are scored.

- The full pre-registration: [PREREGISTRATION.md](PREREGISTRATION.md)
- Addendum 1, approved before scoring (exact definitions, primary and secondary results, objection rules): [ADDENDUM_1.md](ADDENDUM_1.md)
- Permanent dated copy: Zenodo, doi:10.5281/zenodo.25253623 (https://doi.org/10.5281/zenodo.25253623)
- Forecast A file fingerprint (SHA-256): c6ee5d6feb005de018f7c8a5b8108b6873a5a2813272bb3eaedcf52ed6add0b3
- Forecast B file fingerprint (SHA-256): 239da9d1c823f6e4feda6b9aa65c606f83b27ad91b008f8e38a4528f21cad9f1
- The locked forecast files and scripts will be posted here unchanged at scoring time, so anyone can check them against these fingerprints.

Please read these limits first:
- Before scoring, only the text is public. The code will be posted unchanged at scoring time, so for now you can check the rules as written, not the code. The fingerprints show the files will not change; they do not show the code is correct.
- The 2017-2022 IceCube data have been public since May 2026. "Unopened" means only that nobody in this project viewed counts or rates from the 2017-2018 test window or scored it. That is self-reported; we cannot prove it from the outside.

## In one paragraph

IceCube's muon-track rates swing with the seasons because of upper-atmosphere temperature. That effect is well known. This project tests forecasting methods. Forecast A has four simple models trained on 2013-2016 IceCube data, compared by a log-density score. Forecast B is a single pooled average calibrated on 2012-2016, scored by whether each result lands inside its 95% range. Both predict the summer-to-winter rate ratio for 2017 and 2018 in two sky regions, and both were fixed on 2026-12-10 and 2026-12-11, before any 2017-2018 data were opened.

## Raise an objection

Open an issue and pick the "Objection" template: https://github.com/husscorpdevorios/neutrino-seasonal-prereg/issues

Objections close on 2027-01-05 05:59 UTC (Monday 2027-01-04, 11:59 p.m. US Central). Useful objections point to something specific: a definition, a data step, a scoring rule, a fingerprint that does not match, or a reason the test cannot tell the models apart. Every objection gets a reply. If it holds up, it is logged as an erratum in [CHANGELOG.md](CHANGELOG.md). The locked files and rules are not edited; any fix is reported as a separately labeled sensitivity analysis next to the locked result (Addendum 1, section 10).

## What happens next

1. Done 2026-12-12: the 2017-2018 test archive was sealed unopened. SHA-256: 425d35dcb7feb99ed4f722860ac23858d5542a1dcf60a504f4cb6285aa08bb0b
2. An independent rebuild must give the same fingerprint.
3. Each forecast is scored once against its own locked rule, and both results are posted here and on Zenodo whatever they show.

## Data credit

IceCube Collaboration, IceTracks-DR2 (arXiv:2605.19040; doi:10.7910/DVN/MMIIZA). This project is independent and not part of the IceCube Collaboration.

## License

The text in this repository is shared under CC BY 4.0 (see [LICENSE.md](LICENSE.md)). The IceCube data are not included here.
