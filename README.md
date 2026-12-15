# ECLIPSE

![ECLIPSE banner](images/eclipse_banner.png)

**E. coli Library for Integrated Pathogen Surveillance and Epidemiology**

[![Live site](https://img.shields.io/badge/live-argus--db.org%2Feclipse-7c3aed?style=flat-square)](https://argus-db.org/eclipse/)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25247809-0a1628?style=flat-square)](https://doi.org/10.5281/zenodo.25247809)
[![Version](https://img.shields.io/badge/version-0.4.0-d4af37?style=flat-square)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-d4af37?style=flat-square)](LICENSE)
[![Part of ARGUS](https://img.shields.io/badge/part%20of-ARGUS-0a1628?style=flat-square)](#the-argus-family)

> An interactive, accession-first genomic resource for *Escherichia coli* surveillance.
> Filter by sequence type, phylogroup, serotype, CH type, or gene content, and export a
> clean accession list in seconds. No login. No install. No account.

**🌑 Live site:** <https://argus-db.org/eclipse/>

If the ARGUS domain is unreachable, the GitHub Pages mirror is at
<https://bbeckley-hub.github.io/eclipse/>.

---

## What is ECLIPSE?

ECLIPSE integrates typing, lineage, and epidemiological metadata for publicly
available *E. coli* genomes into a single queryable resource. It exists because
the surveillance data is already public, but almost unusable without weeks of
setup. ECLIPSE closes that gap.

Every page in ECLIPSE ends with the same one-click deliverable:
**a plain-text accession list** ready for

```bash
datasets download genome accession --inputfile list.txt
```

## Quick start

1. **Browse a module** — [MLST](https://argus-db.org/eclipse/pages/mlst.html),
   [Phylogroups](https://argus-db.org/eclipse/pages/phylogroups.html),
   [Serotypes](https://argus-db.org/eclipse/pages/serotypes.html),
   [CHTyper](https://argus-db.org/eclipse/pages/chtyper.html),
   [AMR](https://argus-db.org/eclipse/pages/amr.html),
   [Virulence](https://argus-db.org/eclipse/pages/vfdb.html),
   [Plasmid](https://argus-db.org/eclipse/pages/plasmid.html), or
   the combined [Master Table](https://argus-db.org/eclipse/master.html).
2. **Stack filters** — e.g. ST131 + B2 + blood + Ghana + 2015–2020.
3. **Click 🧬 Accessions** — download a text file with one accession per line.
4. **Download the genomes** — feed the list to the `datasets` CLI.

The site runs entirely in your browser. Works on a phone. Works offline after first load.

## Current release (v0.4.0)

| Metric | Value |
|---|---|
| Genomes indexed | **431,592** |
| Genomes MLST-typed | **52,949 (12.3%)** |
| Unique sequence types | **2,704** |
| Countries | **173** |
| Top clone | **ST131 — 4,657 genomes (9.2% of typed)** |
| AMR records / genes | **53,278 / 6,143** |
| AMR point mutations | **524,338** |
| VFDB virulence hits / genes | **137,848 / 541** |
| Plasmid hits / replicons | **6,016 / 81** |
| Data bundle | **v1.1.0 — 13 files, 15.8 MB** |

The full dataset is **citable on Zenodo**:
[doi:10.5281/zenodo.25247809](https://doi.org/10.5281/zenodo.25247809) —
so you can cite ECLIPSE before the peer-reviewed paper lands.

## Data & modules

| Module | What it shows |
|---|---|
| **[Master Table](https://argus-db.org/eclipse/master.html)** | All typings side-by-side with metadata and a coverage indicator |
| **[MLST](https://argus-db.org/eclipse/pages/mlst.html)** | Achtman 7-gene sequence types |
| **[Phylogroups](https://argus-db.org/eclipse/pages/phylogroups.html)** | Clermont classification with ecological bins (Commensal / Non-commensal) |
| **[Serotypes](https://argus-db.org/eclipse/pages/serotypes.html)** | O:H serotyping (SerotypeFinder) with honest partial rendering |
| **[CHTyper](https://argus-db.org/eclipse/pages/chtyper.html)** | fumC + fimH allele typing for rapid ST131 detection |
| **[AMR](https://argus-db.org/eclipse/pages/amr.html)** | AMR genes and point mutations |
| **[Virulence](https://argus-db.org/eclipse/pages/vfdb.html)** | VFDB gene catalogue |
| **[Plasmid](https://argus-db.org/eclipse/pages/plasmid.html)** | PlasmidFinder replicon catalogue |
| **[Statistics](https://argus-db.org/eclipse/statistics.html)** | Interactive dashboard with crosstab explorer |
| **[Geography](https://argus-db.org/eclipse/geography.html)** | Country · source · host · year, with an interactive world map |
| **[Lineages](https://argus-db.org/eclipse/lineages.html)** | Literature-curated ST catalogue with live counts |
| **[Downloads](https://argus-db.org/eclipse/downloads.html)** | Every file as gzipped TSV + the bulk ZIP |
| **[CLI manual](https://argus-db.org/eclipse/cli.html)** | The `eclipse` command-line tool (v0.1.0, under development) |

## The `eclipse` CLI

The same dataset, in your terminal. The CLI is **v0.1.0, under development** —
the manual is already live at
[docs/cli.html](https://argus-db.org/eclipse/cli.html), and pip / conda / Docker
distribution is planned. See the [About page](https://argus-db.org/eclipse/about.html)
for the roadmap (v0.5: full-collection typing; v1.0: frozen, fully typed release).

## Methods

Typing annotations are produced by **[EcoliTyper](https://github.com/bbeckley-hub/EcoliTyper)**,
a species-optimized computational pipeline for comprehensive genotyping and
surveillance of *Escherichia coli*. EcoliTyper wraps community-standard tools:

| Analysis | Tool | Reference database |
|---|---|---|
| MLST (Achtman 7-gene) | `mlst` (Seemann) | PubMLST |
| Phylogroup | EzClermont | Clermont scheme |
| Serotype (O:H) | SerotypeFinder (CGE, DTU) | CGE reference |
| CHTyper | CHTyper | Roer et al. 2017 |
| AMR genes | AMRFinderPlus | NCBI Reference Gene Catalog |
| Virulence factors | ABRicate | VFDB |
| Plasmid replicons | ABRicate | PlasmidFinder |

Epidemiological metadata (country, isolation source, host, collection year) is
extracted from **NCBI BioSample** records attached to each genome assembly.

### Data sources

- **NCBI Assembly** — genome accessions and assembly-level metadata
- **NCBI BioSample** — country, source, host, year, strain
- **EcoliTyper** — typing annotations generated for this resource

### Deduplication

Where both a GenBank (`GCA_`) and RefSeq (`GCF_`) version of the same assembly
exist, ECLIPSE prefers the RefSeq version. The GCA↔GCF mapping is preserved so
that metadata retrievable by either accession is joined transparently.

## Building the site

Every page on the site is generated from merged TSVs by a Python generator in
`merged/`. Rebuild the entire site with one command:

```bash
cd merged
python3 build_all.py          # runs all 15 generators in order
python3 build_all.py --list   # see every step
```

`build_all.py` stops at the first failure, supports `--only` / `--skip` /
`--keep-going`, and prints per-step timings plus a `docs/` inventory at the end.

## The ARGUS family

ECLIPSE is one resource in **ARGUS** — *Antimicrobial Resistance Genomic
Unified Surveillance* — a family of independent, open genomic surveillance
sites, each dedicated to one of the WHO priority ESKAPE pathogens. Every
resource shares the same architecture: accession-first, metadata-integrated,
no login, no install, MIT-licensed.

Named for **Argus Panoptes** — the hundred-eyed giant of Greek myth who never
slept — the umbrella is a bet that AMR surveillance has to be *unified* to be
useful.

| Resource | Pathogen | Status |
|---|---|---|
| 🦖 **SAURUS** | *Staphylococcus aureus* | [Live](https://saurus-db.org) |
| 🌑 **ECLIPSE** | *Escherichia coli* | **This repo** |
| 🌊 **ABYSS** | *Acinetobacter baumannii* | [Live](https://github.com/bbeckley-hub/acinetoscope) |
| 🏆 **KLEOS** | *Klebsiella pneumoniae* | Planned |
| 💧 **PSEUDA** | *Pseudomonas aeruginosa* | Planned |
| 👑 **EMPIRE** | *Enterococcus faecium* | Planned |
| 🌀 **ENTROPY** | *Enterobacter* spp. | Planned |

## Repository structure

```
eclipse/
├── docs/              → GitHub Pages root (the live site)
│   ├── index.html
│   ├── about.html
│   ├── cli.html       → eclipse CLI manual
│   ├── master.html
│   ├── statistics.html
│   ├── geography.html
│   ├── lineages.html
│   ├── downloads.html
│   ├── pages/         → typing + gene module pages
│   ├── data/          → gzipped TSVs + JSON indexes + bulk ZIP
│   └── assets/        → chart.min.js
├── images/            → banner, logo, screenshots
├── CHANGELOG.md       → full release history
├── LICENSE            → MIT
└── README.md
```

Only `docs/`, `images/`, `CHANGELOG.md`, `LICENSE`, and this README are tracked.
The generators that build the site (`merged/`) and the raw typing batches live
outside the repo — see the maintainer for access.

## Citation

If you use ECLIPSE in your research, please cite the data bundle:

> Beckley, B. (2026). ECLIPSE data bundle: typing, gene annotation, and metadata
> tables for 431,592 *Escherichia coli* genomes (Version 0.4.0) [Dataset]. Zenodo.
> [doi:10.5281/zenodo.25247809](https://doi.org/10.5281/zenodo.25247809)

And the pipeline that produced its annotations:

> Beckley B, Amarh V. **EcoliTyper: a species-optimized computational pipeline
> for comprehensive genotyping and surveillance of *Escherichia coli*.**
> *BMC Bioinformatics*. 2026.
> [doi:10.1186/s12859-026-06529-6](https://doi.org/10.1186/s12859-026-06529-6)

Please also cite the specific downstream tools you used — the full list is in
the [EcoliTyper repository](https://github.com/bbeckley-hub/EcoliTyper).

For metadata provenance, cite **NCBI BioSample** and **NCBI Assembly**.

## Versioning

ECLIPSE follows [Semantic Versioning](https://semver.org/). The full release
history lives in [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE). You are free to use, modify, and redistribute.
Attribution appreciated.

## Contact

**Brown Beckley**
Department of Medical Biochemistry, University of Ghana Medical School
✉️ [brownbeckley94@gmail.com](mailto:brownbeckley94@gmail.com)
🐙 [github.com/bbeckley-hub](https://github.com/bbeckley-hub)

---

*If you find ECLIPSE useful, please star the repository — it helps other
researchers find it.*
