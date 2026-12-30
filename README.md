# Scholarly Article Title Dataset, 2018–2026

A longitudinal dataset of **89,993 English-language scholarly article titles** sampled from [OpenAlex](https://openalex.org/) for research on structural standardization and lexical diversity in academic publishing.

This repository contains the frozen research dataset associated with the study:

> Altintas, B. (2026). *Structural Standardization and Lexical Diversity in Scholarly Article Titles in the LLM Era*

The dataset is independent of presumed AI authorship. Its records were not selected using AI-related keywords, and it does not contain AI-generated or human-written authorship labels.

## Dataset Overview

| Attribute | Description |
|---|---|
| Data source | OpenAlex Works API |
| Coverage | 2018–2026 (inclusive) |
| Retrieval date | December 29, 2026 |
| Document type | Article (OpenAlex classification) |
| Language | English (OpenAlex language label) |
| Sampling method | Independent seeded random samples by publication year |
| Sampling seed | 42 |
| Requested records | 90,000 (10,000 per year) |
| Retained records | 89,993 |
| Disciplinary coverage | All fields, without discipline-specific quotas |
| OpenAlex corpus | Core and expansion records |

## Sampling and Data Preparation

A separate random sample of up to 10,000 English-language article records was requested from OpenAlex for each publication year. Seven records with empty titles were excluded without replacement; no missing or duplicate work identifiers were recorded.

The OpenAlex work identifier was used as the unique record key. Distinct records sharing identical title text were retained, as title repetition is relevant to the research question. Whitespace was normalized in the analysis title, while the original retrieved title was preserved. Primary disciplinary assignments and available additional topics were retained. Missing classifications were not inferred from the title.

| Publication year | Requested | Retained |
|---:|---:|---:|
| 2018 | 10,000 | 10,000 |
| 2019 | 10,000 | 9,997 |
| 2020 | 10,000 | 9,998 |
| 2021 | 10,000 | 10,000 |
| 2022 | 10,000 | 9,999 |
| 2023 | 10,000 | 10,000 |
| 2024 | 10,000 | 9,999 |
| 2025 | 10,000 | 10,000 |
| 2026 | 10,000 | 10,000 |
| **Total** | **90,000** | **89,993** |

Of the retained records, 83,539 belong to the core corpus and 6,454 belong to the expansion corpus. Primary-domain information is available for 88,317 records; 1,676 lack that classification.

## Files

| File | Description |
|---|---|
| `all_en_titles_2018_2026.csv.gz` | Primary frozen dataset, compressed CSV |
| `all_en_titles_2018_2026.csv.gz.manifest.json` | Query parameters, sampling seed, annual audit counts, retrieval metadata and SHA-256 checksum |
| `all_en_field_lookup.csv.gz` | Classification lookup keyed by OpenAlex work ID (if included separately) |

The main dataset contains the classification variables directly, so the separate field lookup is supplementary. If original LLM-assisted validation annotations are deposited separately, they should be archived as a distinct research artifact and never interpreted as independently verified AI-authorship labels.

## Data Dictionary

| Column | Description |
|---|---|
| `id` | Unique OpenAlex work identifier |
| `group` | Study cohort label (`all_en`) |
| `year` | Publication year |
| `title` | Title with normalized whitespace, used for analysis |
| `title_raw` | Original title text retrieved from OpenAlex |
| `domain_id`, `domain_name` | Primary scientific domain |
| `field_id`, `field_name` | Primary field identifier and label |
| `subfield_id`, `subfield_name` | Primary subfield identifier and label |
| `topic_id`, `topic_name` | Primary OpenAlex topic identifier and label |
| `topic_score` | OpenAlex primary topic score, when available |
| `topics_json` | Additional OpenAlex topic assignments stored as JSON text |
| `doi` | DOI when supplied by OpenAlex |
| `language` | OpenAlex language label (`en`) |
| `type` | OpenAlex work type (`article`) |
| `publication_date` | Publication date when supplied by OpenAlex |
| `is_xpac` | Expansion-corpus flag: `true` for expansion, `false` for core |

Missing metadata may be represented by empty values. Disciplinary classifications and topic scores are OpenAlex metadata rather than independently validated annotations.

## Usage

The primary dataset is a UTF-8, gzip-compressed CSV. It can be read directly without decompression.

```python
import pandas as pd

df = pd.read_csv("all_en_titles_2018_2026.csv.gz")

print(df.shape)
print(df.groupby("year").size())
print(df[["year", "title", "field_name"]].head())
```

For example, the annual proportion of titles containing a literal ASCII colon can be calculated as follows:

```python
df["has_colon"] = df["title"].str.contains(":", regex=False, na=False)
colon_rate = df.groupby("year")["has_colon"].mean()

print(colon_rate)
```

The associated Title Analysis Research Pipeline supports more extensive title segmentation, rhetorical-template analysis, opening n-gram diversity, disciplinary comparisons, sensitivity analysis and LLM-assisted feature validation. The reusable pipeline is maintained separately from this frozen dataset.

## Data Integrity

The original dataset SHA-256 checksum recorded in the sampling manifest is:

```text
b4ba5b713186484a78d24bb04029590600c1b48c7dc3fb0a8cf3536b444c42e4
```

Verify the downloaded compressed file on Linux or macOS:

```bash
sha256sum all_en_titles_2018_2026.csv.gz
```

Compare the result with the value above and the accompanying manifest. The checksum applies to the original compressed file; recompressing or editing the CSV may change it.

## Intended Uses

- Longitudinal studies of scholarly title conventions
- Colon and subtitle-structure analysis
- Rhetorical opening-template frequency
- Lexical diversity and opening-sequence concentration
- Comparisons across scientific domains, fields and subfields
- Sensitivity analyses of coverage changes in bibliographic databases

## Limitations

- The sample is not a census of academic publications. It is limited to records indexed and labeled as English-language articles by OpenAlex.
- Bibliographic coverage and classification may change over time. The live OpenAlex index is not frozen, so repeating a seeded query later need not recover the same records.
- The 2026 sample reflects indexing available at retrieval time; subsequent additions and corrections may alter its composition.
- Titles are not independently verified as AI-assisted or human-authored. Publication year and title wording cannot establish individual LLM use or causal effects.
- Domain, field, subfield, language and work-type labels are database metadata and may contain classification errors.
- Although the dataset supports analysis of title conventions, increases in selected linguistic constructions do not necessarily imply uniform semantic or lexical homogenization.

## Citation

If you use this dataset, please cite the dataset archive and the associated research manuscript. Add the persistent DOI to citations once the archive has been published.

<!-- Replace this comment with the verified Zenodo DOI and links to the associated code repository and manuscript after publication. -->

## Source and Rights

OpenAlex is the source of the bibliographic metadata. Review the applicable OpenAlex data-use terms and any rights associated with individual source materials before redistribution. Refer to the repository's data license, if provided, for the terms applicable to the deposited compilation.

This repository contains bibliographic title metadata, not article full texts.

## Contact

Bahadir Altintas  
Bolu Abant Izzet Baysal University
