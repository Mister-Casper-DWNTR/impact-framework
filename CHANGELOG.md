# Changelog

Notable changes to IMPACT are recorded here. The format follows the categories of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Release versions will be assigned when a reviewed repository snapshot is tagged; no release number or publication date is asserted by this initial entry.

## [Unreleased]

### Added

- IMPACT (Integrated Modeling of Policy, Adoption, and Coupled Transitions) as the framework name, independent of the title of its initial research application.
- Initial research documentation for a segmented consumer diffusion and repeat-purchase model, linked to competing-hazard producer transitions, physical environmental accounting and monetary valuation.
- Research explorer for GitHub Pages, with precomputed endpoint comparisons, annual trajectories where available, demographic sensitivity, robustness diagnostics, and CSV and SVG export.
- Python data preparation and validation script for converting the analysis exports into browser-readable summaries.
- National quantity-weighted accounting extension using historical U.S. retail-equivalent food availability from Poore and Nemecek (2018), with a separate quantity register.
- MIT software license, machine-readable citation metadata and source-specific data rights notice, pending confirmation of authority to publish and license the relevant materials.

### Changed

- Reporting of primary environmental damages uses constant 2019 USD; original simulation archives retain their source units and price bases.
- National food quantities use the 2009–2011 source profile scaled to the 2010 Census population, in place of the provisional 2021 multi-source quantity estimates. The original standardized-basket accounting remains available for comparison. The earlier quantity research is retained for future development.
- Repository documentation is organized around IMPACT rather than the working paper title.

### Validation and known limitations

- The original Borah experiment is complete. National re-accounting across the full demographic grid has been initiated; completion and end-to-end reproduction checks have not yet been confirmed.
- The original summary archives retain full endpoint coverage and detailed trajectories for eight representative configurations. The explorer must not imply that all configurations have annual paths or all robustness diagnostics.
- The browser importer must be tested with the actual completed analysis exports before publication. The explorer does not execute new simulations.
- Third-party data redistribution rights and institutional ownership must be reviewed before the repository or generated website data are made public.
- No release tag, archival DOI or final manuscript citation has been assigned in this changelog.

## Release record template

For each future release, record the version/tag, date, application paper, model commit, input data versions, configuration scope, quantity specification, validation status, and any archival DOI. Document scientific changes separately from visualization or interface changes so that users can reproduce results from a specific version.
