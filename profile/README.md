# rENM Framework

**A Modular System for Reconstructing and Analyzing Long-Term Ecological Niche Dynamics**

[![Version](https://img.shields.io/github/v/release/rENM-Framework/rENM?display_name=tag&sort=semver)](https://github.com/rENM-Framework/rENM-documentation/blob/main/FRAMEWORK-CHANGELOG.md) [![License: MIT](https://img.shields.io/badge/license-MIT-green)](#license) [![Zenodo Community](https://img.shields.io/badge/Zenodo-rENM--Framework-blue)](https://zenodo.org/communities/renm-framework/records)

---

👉 **Start here** — User manual, installation instructions, and workflow examples: [rENM-Framework-User-Manual.pdf](https://github.com/rENM-Framework/rENM-documentation/blob/v0.2.0/rENM-Framework-User-Manual.pdf) (Framework v0.2.0).

📚 **More information** — Technical reference manuals and project bibliography: [rENM-Framework/rENM-documentation](https://github.com/rENM-Framework/rENM-documentation).

🧾 **Framework versions** — The rENM Framework is a set of independently versioned R packages. A given "Framework version" is a specific, tested combination of package versions. That combination is recorded in [FRAMEWORK-CHANGELOG.md](https://github.com/rENM-Framework/rENM-documentation/blob/main/FRAMEWORK-CHANGELOG.md), which maps each Framework version to its component package versions, DOIs, and any related publication.

📦 **v0.2.0** is the current Framework release. All seven packages are tagged `v0.2.0` and archived in the [rENM Framework Zenodo Community](https://zenodo.org/communities/renm-framework/records), each with its own DOI. **v0.1.0** is the version described in our bioRxiv preprint. It is frozen and remains citable. See the [Framework changelog](https://github.com/rENM-Framework/rENM-documentation/blob/main/FRAMEWORK-CHANGELOG.md) for what changed between them and why.

---

## What is rENM?

**Retrospective ecological niche modeling (rENM)** integrates historical species occurrence records with historical environmental data to reconstruct and analyze the spatio-temporal dynamics of species' responses to changing environmental conditions. The **rENM framework** is a **modular suite of R packages** designed to support rENM analyses.

By revealing long-term patterns, rENMs provide an **empirical basis** for addressing biological questions and assessing both the **current and future conservation status of species**. Rather than treating ecological niche models as static representations, the rENM framework uses **time-structured modeling** to reveal:

- Long-term trends in climatic suitability for a species
- Changes in the pace of these long-term trends
- Changes in the relative importance of environmental predictors across decades
- Bioclimatic velocity and directional change in suitability
- Hot spots of accelerating suitability decline

Although this analytical approach is broadly applicable across CONUS taxa, the current implementation of the rENM framework is designed to investigate **climate-driven dynamics in North American bird species**. The framework **spans 45 years (1980–2024)**, leveraging citizen science observations from the **Cornell Lab of Ornithology's eBird database** alongside environmental data derived from **NASA's MERRA-2 reanalysis**.

---

## Framework Components

| Component                                                          | Role                                                                                         |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| [`rENM`](https://github.com/rENM-Framework/rENM)                   | Top-level orchestration; the single entry point for running the complete pipeline            |
| [`rENM.core`](https://github.com/rENM-Framework/rENM.core)         | Shared infrastructure: project directory resolution, species and variable metadata, logging  |
| [`rENM.data`](https://github.com/rENM-Framework/rENM.data)         | eBird occurrence extraction and MERRA-2 variable assembly, thinning, and temporal binning    |
| [`rENM.model`](https://github.com/rENM-Framework/rENM.model)       | Ensemble ENM construction and five-year time-series assembly using the sdm framework         |
| [`rENM.analysis`](https://github.com/rENM-Framework/rENM.analysis) | Suitability trends, centroid tracking, bioclimatic velocity, hotspot detection, range change |
| [`rENM.ai`](https://github.com/rENM-Framework/rENM.ai)             | AI-ready package assembly and submission to Claude and ChatGPT for interpretive analysis     |
| [`rENM.reports`](https://github.com/rENM-Framework/rENM.reports)   | Summary tables, per-topic report pages, and final species PDF report assembly                |

Each component keeps its own `NEWS.md` with package-level change history. The [Framework changelog](https://github.com/rENM-Framework/rENM-documentation/blob/main/FRAMEWORK-CHANGELOG.md) ties these together at the Framework level.

---

## Usage

The simplest way to run the complete rENM pipeline for a species is through the top-level orchestration package:

```r
library(rENM)
rENM("CASP")
```

At this stage of development, `rENM()` functions as an unsupervised controller for the scientific workflow. A single function call runs the entire pipeline for the target species, from data assembly and time-series construction through trend analysis, AI-assisted interpretation, and report generation. The workflow overview below describes the purpose and operations of each stage in detail.

---

## Workflow Overview

**rENM → rENM.core + rENM.data → rENM.model → rENM.analysis → rENM.ai → rENM.reports**

The rENM framework's modules allow a user to do the following:

1. Orchestrate the complete pipeline for a species (`rENM`)
2. Assemble occurrence data and environmental predictors (`rENM.core`, `rENM.data`)
3. Construct multi-decadal historical ENM time series (`rENM.model`)
4. Analyze trends in climatic suitability and environmental structure (`rENM.analysis`)
5. Perform GenAI-driven interpretations of the trend analyses (`rENM.ai`)
6. Generate reproducible reports (`rENM.reports`)

---

## Example Outputs

A complete pipeline run and the report generated from it, for Cassin's Sparrow (*Peucaea cassinii*), produced with **Framework v0.2.0**. The run covers nine five-year bins spanning 1980 to 2024 and took 19.5 minutes on an Apple Mac Studio. Its opening narrative was written by Claude through the `rENM.ai` package, which is an experimental module that uses a large language model to draft a preliminary interpretation for review by domain experts. Continued refinement and validation of that capability is an area of ongoing development.

| Download | Size | What it is |
| --- | --- | --- |
| [Final report](https://zenodo.org/records/24840958/files/CASP-Final-Report.pdf?download=1) | 17 MB | The assembled 15-page analysis report, readable on its own |
| [Complete run](https://zenodo.org/records/24840958/files/rENM-Framework-v0.2.0-example-run-CASP.zip?download=1) | 136 MB | Every output the pipeline produced, 347 files, browsable locally once unzipped |
| [README](https://zenodo.org/records/24840958/files/rENM-Framework-v0.2.0-example-run-CASP-README.md?download=1) | 3 KB | What the run contains and what the archive leaves out |

These are archived at [10.5281/zenodo.24840958](https://doi.org/10.5281/zenodo.24840958). Example outputs from earlier releases, including the three-species collections produced with v0.1.0, remain available through the [rENM Framework Zenodo Community](https://zenodo.org/communities/renm-framework/records).

---

## Package Installation

Three ways to install, depending on what you want.

**To install the current release** (Framework v0.2.0):

```r
# install.packages("remotes")
remotes::install_github("rENM-Framework/rENM.core@v0.2.0")
remotes::install_github("rENM-Framework/rENM.data@v0.2.0")
remotes::install_github("rENM-Framework/rENM.model@v0.2.0")
remotes::install_github("rENM-Framework/rENM.analysis@v0.2.0")
remotes::install_github("rENM-Framework/rENM.ai@v0.2.0")
remotes::install_github("rENM-Framework/rENM.reports@v0.2.0")
remotes::install_github("rENM-Framework/rENM@v0.2.0")
```

**To reproduce the results in the bioRxiv preprint**, install the versions described there (Framework v0.1.0):

```r
remotes::install_github("rENM-Framework/rENM.core@v0.1.0")
remotes::install_github("rENM-Framework/rENM.data@v0.1.0")
remotes::install_github("rENM-Framework/rENM.model@v0.1.0")
remotes::install_github("rENM-Framework/rENM.analysis@v0.1.0")
remotes::install_github("rENM-Framework/rENM.ai@v0.1.0")
remotes::install_github("rENM-Framework/rENM.reports@v0.1.0")
remotes::install_github("rENM-Framework/rENM@v0.1.0")
```

Substitute the tag for any other Framework version listed in [FRAMEWORK-CHANGELOG.md](https://github.com/rENM-Framework/rENM-documentation/blob/main/FRAMEWORK-CHANGELOG.md); each package's tag there may differ from the Framework version number, since packages advance independently.

**To use current development**, install from `main`:

```r
remotes::install_github("rENM-Framework/rENM.core")
remotes::install_github("rENM-Framework/rENM.data")
remotes::install_github("rENM-Framework/rENM.model")
remotes::install_github("rENM-Framework/rENM.analysis")
remotes::install_github("rENM-Framework/rENM.ai")
remotes::install_github("rENM-Framework/rENM.reports")
remotes::install_github("rENM-Framework/rENM")
```

`main` is where corrections and improvements land between releases. It will not always match the behavior described in a specific paper. If your work depends on matching a publication exactly, use one of the pinned installs above.

---

## Citing the rENM Framework

All framework deliverables are registered through the [rENM Framework Zenodo Community](https://zenodo.org/communities/renm-framework/records) and carry individual DOIs. If you use the rENM Framework in your research, please cite the relevant components **and the Framework version you used** (see [FRAMEWORK-CHANGELOG.md](https://github.com/rENM-Framework/rENM-documentation/blob/main/FRAMEWORK-CHANGELOG.md) for the DOI set tied to each version). A consolidated citation list and BibTeX entries are maintained in [rENM-documentation/publications.bib](https://github.com/rENM-Framework/rENM-documentation/blob/main/publications.bib).

---

## Research Status Disclaimer

The rENM Framework is an experimental research platform currently under active development. We are releasing the software, workflows, and analytical methods to encourage exploration, evaluation, replication, and further refinement by the broader community. While the framework has produced promising results in our own studies of Cassin's Sparrow and other North American bird species, these approaches should be regarded as exploratory and investigational rather than fully validated operational methods. We hope others will test the framework, evaluate its strengths and limitations, and contribute to the continued advancement of climate-informed ecological modeling and conservation analysis.

---

## Related Publications

Schnase, John L., Mark L. Carroll, Paul M. Montesano, and Virginia A. Seamster. "The rENM Framework: A Modular System for Reconstructing and Analyzing Long-Term Ecological Niche Dynamics." Preprint, bioRxiv, August 7, 2026. <https://doi.org/10.64898/2026.08.06.741224>.

Schnase, J. L., M. L. Carroll, P. M. Montesano, and V. A. Seamster. 2026. Shifts in seasonal climatic suitability for Cassin's Sparrow (*Peucaea cassinii*) over four decades. The Southwestern Naturalist, 70(1):1-17. <https://doi.org/10.1894/0038-4909-70.1.7>

Schnase, J. L., M. L. Carroll, P. M. Montesano, and V. A. Seamster. 2025. Shifts in breeding phenology for Cassin's Sparrow (Peucaea cassinii) over four decades. Journal of Field Ornithology 96(3):3. <https://doi.org/10.5751/JFO-00691-960303>

Schnase, J. L., M. L. Carroll, P. M. Montesano, and V. A. Seamster. 2024. Complex changes in climatic suitability for Cassin's Sparrow (Peucaea cassinii) revealed by retrospective ecological niche modeling. Journal of Field Ornithology 95(1):9. <https://doi.org/10.5751/JFO-00432-950109>

Schnase, J.L., and M.L. Carroll. 2023. "The MMX Toolkit: High-Performance, Reanalysis-Based Climatic Suitability Modeling to Advance Avian Conservation." In Proceedings of the 2023 Conference on Big Data from Space (BiDS'23): 6-9 November 2023, edited by P. Soille, S. Lumnitz, and S. Albani, 299–303. Austrian Center, Vienna: Publications Office of the European. <https://doi.org/10.2760/46796>.

Schnase, J.L. and Carroll, M.L. 2022. Automatic variable selection in ecological niche modeling: a case study using Cassin's Sparrow (Peucaea cassinii). PLoS One. 2022 Jan 21;17(1):e0257502. <https://doi.org/10.1371/journal.pone.0257502>. PMID: 35061658; PMCID: PMC8782318.

Schnase, J.L., M.L. Carroll, R.L. Gill, G.S. Tamkin, J. Li, S.L. Strong, T.P. Maxwell, M.E. Aronne, and C.S. Spradlin. Toward a Monte Carlo approach to selecting climate variables in MaxEnt. PLoS One. 2021. Mar 3;16(3):e0237208. <https://doi.org/10.1371/journal.pone.0237208>. PMID: 33657125; PMCID: PMC7928495.

---

## License

MIT License

Copyright (c) 2021–2026 John L. Schnase and Collaborators

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

**Contact:** [rENM.Framework\@gmail.com](mailto:rENM.Framework@gmail.com){.email} \| **Issues:** <https://github.com/rENM-Framework/rENM/issues>

---
