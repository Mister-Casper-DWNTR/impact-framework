# IMPACT

**Integrated Modeling of Policy, Adoption, and Coupled Transitions**

IMPACT is a computational framework for evaluating how policy interventions influence human behavior, producer decisions, and environmental outcomes through dynamic systems modeling, Monte Carlo simulation, and sensitivity analysis.

**Author:** Devon Casper  
**Status:** Research software under development; initial application and interactive results companion.  
**Software license:** [MIT](LICENSE). Data rights and attribution are described separately in [DATA_LICENSE.md](DATA_LICENSE.md).

## Research objective

Environmental interventions often affect several connected systems. A change in incentives may influence household purchasing decisions, but environmental outcomes depend on how producers respond to those decisions. IMPACT links these mechanisms to examine the conditions under which policy interventions generate environmental improvements and avoided damages over time.

The framework is intended to support ex ante policy evaluation, transparent sensitivity analysis, and computational reproducibility. It is designed to be extended to other interventions and sectors; only the initial grocery application is documented here. The current implementation is a directional linkage of consumer, producer, and environmental processes, not a fully bidirectional equilibrium or feedback model.

## Framework architecture

```mermaid
flowchart TD
    P[Policy intervention and economic incentives] --> A[Consumer adoption and repeat purchasing]
    A --> D[Annual purchasing participation]
    D --> T[Producer environmental performance transitions]
    T --> I[Product-level environmental intensities]
    I --> E[Quantity-weighted physical impacts]
    Q[Reference food quantities] --> E
    E --> V[Monetary damage accounting]
    B[Matched no-policy counterfactual] --> S[Avoided impacts and damages]
    V --> S
```

| Module | Initial implementation |
| --- | --- |
| Policy | Effective closure of a sustainable-product price premium |
| Consumers | Segmented generalized Bass diffusion with repeat purchasing; ten residence-by-income groups |
| Producers | Four environmental performance categories; adjacent transitions in either direction using competing hazards |
| Environmental accounting | Product-level life-cycle intensities weighted by production shares and reference food quantities |
| Valuation | Selected environmental impacts expressed as monetary damages; separate prevention-cost accounts |
| Uncertainty and robustness | Matched Monte Carlo draws, factorial demographic sensitivity, structural alternatives and valuation sensitivity |

## Initial research application

The initial application is the working paper *Aisles of Avoided Damage*. The paper title may change independently of the framework name.

The experiment considers a subsidy that reduces the price difference between sustainably and conventionally produced groceries. The aim is to investigate whether changes in consumer purchasing participation can induce improvements in producer environmental performance relative to a dynamic no-policy counterfactual.

| Experiment characteristic | Specification |
| --- | --- |
| Time horizon | 20 annual intervals (years 0–20) |
| Initial national adoption | 6.0%, 7.8%, 9.6% |
| Price-gap closure | 0%, 50%, 75%, 100% |
| Household segments | 10 |
| Demographic sensitivity configurations | 1,890 (7 × 5 × 6 × 9) |
| Monte Carlo draws | 10,000 matched draws per configuration |
| Primary scenario trajectories | 226,800,000 (not independent observations) |
| Environmental performance categories | Minimal, Low, Elevated, Severe Impact |
| Modeled food products | 39 |

Physical indicators include greenhouse gas emissions, land occupation, acidification, eutrophication, freshwater withdrawals and stress-weighted water use. The primary damage account monetizes greenhouse gas emissions, land occupation and freshwater withdrawals in constant 2019 USD. Acidification and eutrophication prevention costs are reported separately in source-price EUR; stress-weighted water use remains physical only. Reference present values use a 3% real discount rate.

Two quantity specifications are supported:

- **National food availability:** historical U.S. retail-equivalent quantities from Poore and Nemecek (2018), Table S15 (2009–2011 averages), scaled using the 2010 Census population and held fixed over the simulation horizon. See the quantity register for the volume-unit interpretation and berry-category proxy. This extension is subject to completed-run validation.
- **Standardized basket:** one functional unit of each of the 39 modeled products, retained for comparison independently of national food quantities.

National accounting represents environmental impacts associated with U.S. food availability, including impacts occurring abroad. It is not an inventory of environmental impacts within U.S. borders, a prediction of current national purchases, or a forecast of consumption growth.

## Interactive results explorer

The GitHub Pages companion is intended to provide access to the actual exported simulation statistics. It does not execute new Monte Carlo simulations in the browser. Once the data are imported and publication rights have been reviewed, readers can:

- Compare final-year outcomes across the tested demographic configurations, adoption conditions and policy levels.
- Examine annual consumer, producer, physical and monetary trajectories where retained.
- Vary one demographic factor while holding the others fixed at tested values.
- Explore product contributions, paired policy effects and available structural, valuation and other sensitivity results.
- Download displayed data as CSV and charts as SVG.

The original experiment retains endpoints for all 1,890 configurations and detailed annual paths for eight representative configurations (96 cases). National and robustness views depend on which exports have been calculated successfully. Missing data are not interpolated. The site's manifest records actual data coverage.

## Repository layout

```text
impact-framework/
├── LICENSE
├── CITATION.cff
├── README.md
├── DATA_LICENSE.md
├── CHANGELOG.md
├── build_data.py
├── .gitignore
└── docs/
    ├── index.html
    ├── style.css
    ├── app.js
    ├── .nojekyll
    └── data/                 # Generated browser-readable summaries
```

The original R/R Markdown simulation and analysis scripts and the reproducibility archive should be linked or added separately when their publication is approved. The static explorer package alone is not a complete replication package for the numerical experiment.

## Reproduce or update the explorer

### Requirements

- Python 3.10 or newer (standard library only for `build_data.py`).
- Completed, validated analysis exports and the exact demographic grid from the reproducibility archive.
- A modern web browser. No paid hosting, API keys or server-side R are required for the explorer.

For the upstream R Markdown analysis, the current report uses `rmarkdown`, `knitr`, `data.table`, `ggplot2` and `scales`. The original high-performance computing experiment was performed on Boise State University's Borah cluster. The full national re-accounting can be computationally intensive.

### 1. Prepare the browser data

Run from the repository root (replace the example paths with your local paths):

```powershell
py -3 build_data.py --analysis "C:/path/to/Aisles_Comparison_Output_USD2019_Poore_Nemecek_2009_2011" --research-dir "C:/path/to/Research"
```

The `--analysis` argument is the completed R Markdown **output directory**, not the Rmd itself. The research directory contains the extracted `03_Reproducibility` archive. If needed, specify the grid directly using `--grid "C:/path/to/demographic_factorial_grid.csv"`. For a completed basket-only report, use its output directory and add `--basket-only`.

Before importing, check `analysis_run_info.txt` and, for national accounting, `basket_reproduction_QA.csv`. Confirm that the report completed with the intended settings; a reused output directory may contain stale files. The exporter validates the expected schema and coverage and generates a manifest and lazy-loaded JSON under `docs/data/`. It does not modify the original simulation archives. Review all generated data and the bundled quantity register for redistribution rights **before publishing**; see [DATA_LICENSE.md](DATA_LICENSE.md).

### 2. Preview locally

```powershell
py -3 -m http.server 8000 --directory docs
```

Open <http://localhost:8000>. Use the local HTTP server rather than opening `index.html` directly. Stop it with Ctrl+C. Inspect representative graphs, filters, CSV downloads and unavailable-data notices before publishing.

### 3. Publish with GitHub Pages

Clone or open the existing `impact-framework` repository, place these files and the explorer files at the repository root, and commit and push the reviewed contents to `main`. Do not overwrite an existing remote history with a new unrelated Git repository.

In GitHub, open **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, select `main` and `/docs`, then save. The published URL is shown by GitHub when deployment succeeds.

See [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) and [site limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits). The published site limit is 1 GB. Keep large raw simulation archives outside the website and link to an approved permanent research archive instead.

### 4. Update after a new run

Run the importer against the new validated output directory, inspect the local site, update [CHANGELOG.md](CHANGELOG.md), and commit the approved regenerated data. Record the upstream model version, parameter settings, quantity specification and data provenance for each release. Archive the exact code and permissible data used for a paper before making later changes.

## Interpretation and limitations

IMPACT provides conditional simulation outcomes, not experimentally identified causal effects. Monte Carlo percentile intervals represent uncertainty under the specified inputs and model, not empirical confidence intervals. The demographic grid is a set of experimental assumptions, not a probability distribution. Paired policy effects must be calculated within matched draws; a difference of medians is not necessarily the median paired effect.

Consumer participation represents demand pressure rather than quantities purchased. The producer response and valuations depend on calibration and transfer assumptions; positive avoided impacts may partly follow from the model structure. Reduced deterioration relative to a counterfactual does not necessarily constitute improvement relative to year zero. Policy persistence during an ongoing subsidy does not establish persistence after withdrawal. Subsidy spending and implementation costs are excluded, so avoided damages do not establish net social benefits or cost-effectiveness.

## Citation and attribution

Use GitHub's **Cite this repository** option or [CITATION.cff](CITATION.cff) to cite IMPACT. Include the release tag or commit hash used and cite the relevant research application and original data providers. A formal release DOI, manuscript citation and archive link can be added once established. The current repository documentation does not assert that a paper has been accepted or published.

Primary environmental data: Poore, J., & Nemecek, T. (2018). Reducing food's environmental impacts through producers and consumers. *Science, 360*(6392), 987–992. <https://doi.org/10.1126/science.aaq0216>. See also the [source data record](https://doi.org/10.5287/bodleian:0z9MYbMyZ), corrected supplementary materials and [DATA_LICENSE.md](DATA_LICENSE.md) for additional source attribution.

## Future development

Potential extensions include updated national food quantities, product-specific purchasing, endogenous prices and quantities, empirical producer-response estimation, policy costs, explicit feedback mechanisms, and spatially differentiated environmental impacts. These are planned research directions, not features claimed for the current implementation.

## License

The [MIT License](LICENSE) applies to original software and associated software documentation that the copyright holder is authorized to license. Third-party data, papers, graphics and source materials retain their own terms. See [DATA_LICENSE.md](DATA_LICENSE.md). Academic citation is requested independently of the license's legal notice-retention requirement.
