# Data licensing, provenance and attribution

## Scope

The MIT License in [LICENSE](LICENSE) covers original IMPACT software and associated software documentation that its copyright holder is authorized to license. It does not grant rights to third-party datasets, publications, images, trademarks or materials incorporated in or used by the framework. Public availability is not the same as permission to redistribute a dataset.

No blanket license is assigned to all research data or simulation outputs by this notice. Original output releases may carry a separate data license when rights have been verified and the author has explicitly selected one. Source-derived content remains subject to applicable source rights. Nothing in this notice restricts uses already allowed by law or by a source's own license.

## Sources used by the initial application

| Source | Use in IMPACT | Rights and attribution |
| --- | --- | --- |
| Poore & Nemecek (2018), [article](https://doi.org/10.1126/science.aaq0216), [Oxford data record](https://doi.org/10.5287/bodleian:0z9MYbMyZ), [supplementary materials](https://www.josephpoore.com/data/science-2018/Science%20360%206392%20987%20-%20SUPPLEMENTARY%20MATERIALS.pdf) | Environmental intensity percentiles, functional units and historical U.S. retail-equivalent quantities (Tables S1 and S15) | Cite the authors and exact source. Redistribution license for the exact source workbook and supplemental tables has not been confirmed. Obtain from the original source; do not republish raw source files or source-derived registers until rights are established. |
| U.S. Census Bureau, [ACS API](https://www.census.gov/data/developers/data-sets/acs-5year.html), [2010 Census](https://www.census.gov/programs-surveys/decennial-census/decade.2010.html) | Household segmentation and population scaling | Attribute the Census Bureau, dataset, year and relevant tables (ACS B19001/B19080). U.S. federal government statistical data are generally public domain in the U.S.; check applicable third-party notices and terms. |
| CE Delft, [Environmental Prices Handbook 2024: EU27 version](https://cedelft.eu/publications/environmental-prices-handbook-2024-eu27-version/), version 1.1 (2025) | Environmental valuation benchmarks in EUR 2021 | Cite handbook edition and the selected factors. No redistribution license is assumed for the handbook or full tables; review the publisher's terms before reproducing them. |
| Stichting Nationale Milieudatabase, [Dutch Environmental Database](https://milieudatabase.nl/en/) | CML-based acidification and eutrophication prevention-cost factors | Cite the original 2022 source used in the application manuscript. Do not redistribute NMD database records under MIT; review the applicable source terms. The original prevention-cost price year is not established. |
| Federal Reserve, [exchange rate data](https://www.federalreserve.gov/releases/h10/), and U.S. Bureau of Labor Statistics, [CPI](https://www.bls.gov/cpi/) | USD/EUR and CPI-U conversion to 2019 USD | Cite the originating series and annual reference years. Check individual series notices and third-party content. |
| Published behavioral, agricultural and valuation studies cited in the application manuscript | Parameter calibration and sensitivity anchors | Cite original articles and distinguish extracted findings from modeling assumptions. No rights to republish article text, figures or proprietary microdata are implied. |

Primary citation: Poore, J., & Nemecek, T. (2018). Reducing food's environmental impacts through producers and consumers. *Science, 360*(6392), 987–992. https://doi.org/10.1126/science.aaq0216. Use the corrected supplementary data where applicable and preserve the original units, source period and transformation documentation.

## Other collected data (future quantity updates)

These datasets were investigated during the development of national accounting but are not the chosen primary quantity source for the current writing sample. They should not be included automatically in the public repository.

| Source | Data | Rights and attribution |
| --- | --- | --- |
| FAO, [FAOSTAT](https://www.fao.org/faostat/) and [FishStat](https://www.fao.org/fishery/static/Data/) | Food balances, production, trade, aquaculture and capture fisheries | FAO's [statistical database terms](https://www.fao.org/contact-us/terms/db-terms-of-use/en/) generally specify CC BY 4.0 with additional conditions unless the dataset metadata states otherwise. Confirm applicability to each specific release, credit FAO, indicate changes and avoid implying endorsement. |
| USDA ERS, [Food Availability](https://www.ers.usda.gov/data-products/food-availability-per-capita-data-system), and other USDA commodity reports and PSD | Food availability, wheat, sugar, meat, oil supply | Government-created information is generally public domain in the U.S.; check source-specific third-party notices. Cite the agency, table and release. |
| USDA ARS, [FoodData Central](https://fdc.nal.usda.gov/api-guide/) and FNDDS | Food codes and ingredient data | FoodData Central states that its data are public domain. Verify the terms of the exact FNDDS workbook and any externally supplied content. Cite the survey cycle and data release. |
| CDC/NCHS, [NHANES](https://wwwn.cdc.gov/nchs/nhanes/) | Dietary recalls and survey weights | Use public-use files subject to the applicable NCHS data-use conditions; no attempt to identify respondents. Cite the survey cycle and files. Do not publish restricted-use records. |
| NOAA Fisheries, [Fisheries of the United States](https://www.fisheries.noaa.gov/national/sustainable-fisheries/fisheries-united-states) | Seafood supply and consumption benchmarks | Cite the specific yearbook and tables; check third-party notices. Government-created statistical information is generally public domain in the U.S. |

## Generated data and website publication

The exporter creates browser-readable JSON, CSV and a quantity register under `docs/data/`. These files become publicly downloadable when committed to a public repository or published through GitHub Pages, even if they are not directly linked from the dashboard. Raw RDS files, calibration banks, source files, and supplemental spreadsheets may also contain source-derived content; they are not automatically covered by the software license.

The national quantity register converts published Table S15 values to annual U.S. functional units using a 2010 Census population. It retains the original daily values and therefore must be reviewed for source redistribution rights, including the copy bundled with the explorer. Other generated outputs require review for source content, including any tabulations from which restricted inputs could be recovered. Do not assume transformation alone removes source restrictions.

Before public release:

1. Confirm the author's authority to license original code and research outputs, including applicable institutional, employment, sponsor and collaborator agreements.
2. Verify the exact source terms and record the license, source identifier, release date or version, and any required notices for every file being redistributed.
3. Remove or replace unapproved data files with source links and retrieval/processing instructions. Check both the repository root and the generated `docs/data/` directory. Do not publish raw or restricted data inadvertently through Git history.
4. Verify that the results reflect a completed, validated run and that displayed values, units, price bases and assumptions are documented.
5. Publish only cleared materials and provide a separate archive license for any original data release if desired.

## Citation

Cite IMPACT using [CITATION.cff](CITATION.cff), the relevant application paper, and the original sources used. Preserve applicable license notices. Academic citation is requested but is not an additional restriction on uses allowed by MIT or other applicable licenses.

This notice documents the project's current licensing approach and unresolved source permissions. It is not a certification of third-party redistribution rights.
