[![GitHub version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/AMRverse/AMRrulebrowser)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18751840.svg)](https://doi.org/10.5281/zenodo.18751840) • [🇫🇷](README.fr.md) • [🇧🇷](README.pt-BR.md) • [🇪🇸](README.es.md)


<img src="logo.png" width="180" align="center">


<!-- <p align="left">
  <em><b>Web browser to interactively explore AMRrules</b></em>
</p> -->

This web browser was developed for the interactive exploration of organism-specific rules for the interpretation of AMR genotype data, stored in the [AMRrules database](https://db.amrrules.org/).

The primary instance of the browser is hosted at [https://browse.amrrules.org/](https://browse.amrrules.org/).

The AMRrules framework is described [here](https://docs.amrrules.org) and details of the rule specification format are available at [AMRrules Specification v1.1](https://spec.amrrules.org/).

### Available rules

This browser loads the latest version of the rules, sourced from the [AMRrules database](https://db.amrrules.org/). Rule curation is a work in progress, under active development by the [ESGEM-AMR](https://esgem-amr.amrrules.org/) Working Group. 

## Examples of usage/search

You can construct shareable links to open the browser pre-filtered by organism or search terms.

- Browse a specific organism (uses underscores instead of spaces):

  - `https://browse.amrrules.org/?organism=Escherichia_coli`

- Search for a drug across all organisms:

  - `https://browse.amrrules.org/?drug=amikacin`

- Search for a specific organism and drug:

  - `https://browse.amrrules.org/?organism=Escherichia_coli&search=ampicillin`

- Search for a gene:

  - `https://browse.amrrules.org/?gene=blaTEM`

- Find a specific rule by ruleID:

  - `https://browse.amrrules.org/?ruleID=ACI0001`

Notes:

- `?organism=` accepts underscores in place of spaces and is case-insensitive.
- `?drug=`, `?gene=`, `?ruleID=`, `?rule=`, `?search=`, or `?q=` perform searches within the browse results.
- You can combine `?organism=` with any search parameter to search within a specific organism.
- The browser always displays in browse mode with an organism selector dropdown, regardless of how you access it.
- For maximum portability on simple static servers use the query-style links above (path-style links require an SPA-aware server).

## Features

- **Direct organism browsing**: Select organisms from the dropdown to view all rules without forced searching
- **Multi-parameter search**: Search by drug, gene, ruleID, or any field, optionally filtered to a specific organism
- **Shareable links**: Construct links with pre-filled searches that others can use
- **Customizable column visibility**: Use the "Columns to display" button to show/hide columns. By default, the following columns are hidden (can be shown if needed):
  - `txid` (NCBI taxonomy ID - click organism name for taxonomy link)
  - `breakpoint condition`
  - `ARO accession`
  - `rule curation note`
- **Help links**: Info icons ⓘ next to certain column headers link to detailed specification documentation
- **Download options**: Export search/browse results as TSV file
- **Responsive design**: Works on desktop and mobile devices with horizontal scrolling for large tables
