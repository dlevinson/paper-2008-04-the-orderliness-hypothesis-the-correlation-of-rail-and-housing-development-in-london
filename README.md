# The Orderliness Hypothesis: The Correlation Of Rail And Housing Development In London

## Contribution

This paper tests whether London's privately developed rail network expanded in an orderly sequence toward the densest unserved areas. Historical station and population data show how network deployment correlated with urban density while also recognizing the reinforcing process through which rail access subsequently reshaped housing development.

This folder is a cleaned public-upload package for `paper-2008-04`.

## Citation

David M. Levinson. (2008). The orderliness hypothesis: The correlation of rail and housing development in London. Journal of Transport History, 29(1), 98-114. https://doi.org/10.7227/TJTH.29.1.8

## Paper Evidence

The inspected published PDF says the paper measures correlations between station-density rank and population-density rank for London administrative districts. It uses Underground opening/closing dates from Rose, surface rail dates from Borley, station placement in current boroughs, and population data for 33 current boroughs from the 1801 census onward after recoding to current areas.

## Package Boundary

This package keeps the paper-specific correlation workbooks and supporting workbooks. The broader shared London population/network/GIS inputs are not duplicated here; they are referenced through `documentation/SHARED_DATA_POINTERS.md` and the cleaned `paper-2008-03` London coevolution package.

## Contents

- `paper/`: local reference copy of the published PDF for audit convenience.
- `data/orderliness_workbooks/`: correlation, rank, workplace-population, railway-bills, subdivision, and London trend workbooks.
- `documentation/`: source manifest, workbook overview, shared data pointer, and explicit exclusions.

## Exclusions

Drafts, referee/review material, submission instructions, figure image/PDF outputs, Pages bundles, source-document PDFs, compressed duplicates, and shared London inputs are excluded from this package. See `documentation/EXCLUDED_NONARCHIVAL_FILES.csv`.

## Rights And Provenance

The staged package contains author research workbooks and documentation. Source publications and publisher PDF retain their original terms. Before external upload, repository license text should apply only to author-created documentation and derived research tables.

Updated: 2026-05-17 12:36:30 AEST

<!-- package-hardening-status:start -->
## Package Hardening Status

Generated: 2026-05-21 20:04:48 AEST

- Pipeline: `UPLOADED`
- Sidecars added/updated: `PACKAGE_STATUS.md`, `PACKAGE_MANIFEST.csv`, `LICENSE_STATUS.md`.
- Paper reference copies are for local audit convenience and are not public-upload assets without rights review.
- Final GitHub upload should use the manifest include statuses and the license-status note.
<!-- package-hardening-status:end -->
