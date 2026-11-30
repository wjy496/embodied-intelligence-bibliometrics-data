# Figures and Data: Research Hotspots and Development Trends in Embodied Intelligence

This repository contains the figures, the derived node-level data tables and the raw bibliographic
exports underlying the manuscript:

> **Research Hotspots and Development Trends in Embodied Intelligence: A Bibliometric Analysis**

The study combines two independent corpora — the Web of Science Core Collection (WoSCC,
English-language literature, 1,243 records) and the China National Knowledge Infrastructure
(CNKI, Chinese-language literature, 413 records) — covering publications from 1 January 2015 to
31 December 2025. Science mapping was carried out with **VOSviewer** and **CiteSpace 6.4.R1**.

The two corpora were retrieved, normalised and analysed separately. Their citation records were
never merged into a single network, and absolute values of network indicators are not directly
comparable across the two databases.

---

## Repository structure

```
.
├── figures/
│   ├── woscc/          Figures derived from the WoSCC corpus (English labels)
│   ├── cnki/           Figures derived from the CNKI corpus (Chinese labels)
│   └── source/         Editable source files for Figures 1 and 10
├── data/
│   ├── woscc/          VOSviewer node tables, WoSCC corpus
│   └── cnki/           VOSviewer node tables, CNKI corpus
├── raw/                Raw bibliographic exports as downloaded
├── README.md
├── LICENSE
└── CITATION.cff
```

Total size is approximately 47 MB, dominated by the full-resolution figure files.

---

## 1. Data sources and retrieval strategy

| Database | Initial retrieval | Final sample | Export format |
|---|---|---|---|
| Web of Science Core Collection | 1,389 | 1,243 | Plain Text, Full Record + Cited References |
| CNKI | 495 | 413 | RefWorks |
| **Total** | **1,884** | **1,656** | |

**Timespan:** 1 January 2015 – 31 December 2025. **Search executed:** 15 July 2026.

**WoSCC query** (field: Topic)

```
TS=("embodied intelligence" OR "embodied AI" OR "embodied artificial intelligence"
    OR "embodied agent*" OR "embodied intelligent agent*" OR "embodied robot*"
    OR "vision-language-action" OR "vision language action"
    OR "vision-language-action model*" OR "robot foundation model*")
```

Limits: indexes SCI-EXPANDED, SSCI, ESCI, CPCI-S, CPCI-SSH; document types Article, Review
Article, Proceedings Paper; research areas Computer Science, Robotics, Artificial Intelligence,
Automation & Control Systems.

**CNKI query** (field: 主题 / Topic)

```
主题 = ("具身智能" OR "具身人工智能" OR "具身智能体" OR "具身机器人"
        OR "视觉语言动作" OR "视觉-语言-动作模型" OR "机器人基础模型")
```

Limits: academic journal articles and conference papers; subject areas computer software and
computer applications, automation technology, artificial intelligence, robotics; source
categories Peking University Core, CSSCI, CSCD.

### Screening

Two researchers screened every record by title, abstract and document type, removing duplicates,
news items, conference notices, book reviews and off-topic records, then cross-checked the result.
No cross-database de-duplication was performed, because the two samples were kept separate
throughout. Final sample: 1,243 WoSCC + 413 CNKI = 1,656 records.

### Note on the raw export files

| File | Contents |
|---|---|
| `raw/woscc_export_batch1.txt` | 1,000 WoSCC records (Plain Text) |
| `raw/woscc_export_batch2.txt` | 243 WoSCC records (Plain Text) |
| `raw/cnki_export.txt` | 431 CNKI records (RefWorks) |

The two WoSCC files contain 1,243 records in total, i.e. the complete analysis sample. The batch
split (1,000 + 243) differs from the split reported in the manuscript (1,100 + 289) because the
export was re-partitioned after download; the combined record set is identical.

The CNKI file contains the 431 records left after removal of duplicates returned by the retrieval,
of which 413 remained after the full manual screening described above.

---

## 2. Processing and analytical parameters

**Normalisation.** Author, affiliation and country names were unified, and keywords differing only
in case, singular/plural form, hyphenation, abbreviation or explicit synonymy were merged, producing
one consolidated mapping list per language (26 mapping groups for the Chinese records, 58 for the
English records). Merging was conservative: keywords that are merely correlated but semantically
distinct were not combined, and the sample size was unchanged by this step.

**VOSviewer** — country, institution and author collaboration networks; keyword co-occurrence,
clustering, overlay and density maps.

| Parameter | WoSCC | CNKI |
|---|---|---|
| Counting method | Full counting | Full counting |
| Keyword minimum occurrences | 5 (98 keywords) | 2 (87 keywords) |
| Institution minimum documents | 5 (131 institutions) | 2 (73 institutions) |
| Country minimum documents | 2 (43 countries/regions) | not applicable |
| Clustering resolution | 1.00 | 1.00 |
| Minimum cluster size | 5 | 5 |

**CiteSpace 6.4.R1** — document co-citation, keyword time-zone and keyword burst analyses.

Time span 2015–2025, slice length 1 year; node selection g-index (k = 20); Pathfinder pruning;
LRF = 2.5, L/N = 10, LBY = 5, e = 1.0.

Co-citation network reported in the manuscript: 705 nodes, 988 links, density 0.004,
modularity Q = 0.8885, mean silhouette S = 0.974, 10 clusters.

---

## 3. Figure index

Paths are relative to the repository root.

| File | Content | Manuscript | Tool |
|---|---|---|---|
| `figures/woscc/publication_trends.png` | Annual output of the WoSCC and CNKI corpora, 2015–2025 | Fig. 2 | — |
| `figures/cnki/publication_trends.png` | Same chart, CNKI corpus, Chinese labels | Fig. 2 (zh version) | — |
| `figures/woscc/country_collaboration_network_min2.png` | Country/region collaboration network, threshold ≥ 2 documents, 43 countries | Fig. 3 | VOSviewer |
| `figures/woscc/institution_collaboration_network_min5.png` | Institutional collaboration network, WoSCC, threshold ≥ 5, 131 institutions | Fig. 4 | VOSviewer |
| `figures/cnki/institution_collaboration_network_min2.png` | Institutional collaboration network, CNKI, threshold ≥ 2, 73 institutions | Fig. 5 | VOSviewer |
| `figures/woscc/document_co_citation_clustering.png` | Document co-citation clustering network, WoSCC | Fig. 6 | CiteSpace |
| `figures/woscc/keyword_cooccurrence_clustering_min5.png` | Keyword co-occurrence and clustering map, WoSCC | Fig. 7 | VOSviewer |
| `figures/woscc/keyword_timezone_map.png` | Keyword time-zone map, WoSCC, 2015–2025 | Fig. 8 | CiteSpace |
| `figures/woscc/keyword_burst_detection.html` | Top 25 keywords with the strongest citation bursts, WoSCC | Fig. 9 | CiteSpace |
| `figures/source/fig01_research_flowchart.vsdx` | Flowchart of the bibliometric procedure (editable source) | Fig. 1 | Visio |
| `figures/source/fig10_bpca_framework.vsdx` | BPCA four-dimensional collaborative ring (editable source) | Fig. 10 | Visio |

### Supplementary figures

Generated during the analysis but not reproduced as numbered figures in the manuscript. They
document the intermediate views from which the numbered figures were selected.

| File | Content | Tool |
|---|---|---|
| `figures/woscc/author_collaboration_network_min5.png` | Author collaboration network, WoSCC, threshold ≥ 5 | VOSviewer |
| `figures/woscc/keyword_temporal_overlay_min5.png` | Keyword overlay visualisation, WoSCC | VOSviewer |
| `figures/woscc/keyword_density_map_min5.png` | Keyword density map, WoSCC | VOSviewer |
| `figures/cnki/author_collaboration_network_min2.png` | Author collaboration network, CNKI, threshold ≥ 2 | VOSviewer |
| `figures/cnki/keyword_cooccurrence_clustering_min2.png` | Keyword co-occurrence and clustering map, CNKI | VOSviewer |
| `figures/cnki/keyword_temporal_overlay_min2.png` | Keyword overlay visualisation, CNKI | VOSviewer |
| `figures/cnki/keyword_density_map_min2.png` | Keyword density map, CNKI | VOSviewer |
| `figures/cnki/keyword_timezone_map.png` | Keyword time-zone map, CNKI | CiteSpace |
| `figures/cnki/keyword_burst_detection.html` | Keyword burst detection output, CNKI | CiteSpace |

The `.html` files are the unmodified burst-detection pages exported by CiteSpace; open them in any
browser. All `.png` files are full-resolution exports suitable for print.

---

## 4. Data dictionary

All tables in `data/` are tab-separated values encoded in UTF-8 with BOM, exported directly from
VOSviewer's `Create a map based on bibliographic data` workflow. Column names are those assigned by
VOSviewer. Rows are unordered; sort by the column of interest.

| Column | Meaning |
|---|---|
| `id` | Internal VOSviewer node identifier. Not meaningful outside a single map. |
| `author` / `keyword` / `country` / `organization` | Node label after normalisation. WoSCC labels are lowercase English; CNKI labels are Chinese. |
| `documents` | Number of documents in which the node appears (authors, countries, institutions). |
| `occurrences` | Number of keyword occurrences. |
| `citations` | Total citations of the node's documents, as recorded in the source database. |
| `total link strength` | Sum of the link strengths between the node and all its neighbours in the corresponding co-authorship or co-occurrence network. |

Node counts, which match the values reported in the manuscript:

| Table | Nodes | Threshold |
|---|---|---|
| `data/woscc/node_keywords_metrics.tsv` | 98 | ≥ 5 occurrences |
| `data/woscc/node_countries_metrics.tsv` | 43 | ≥ 2 documents |
| `data/woscc/node_institutions_metrics.tsv` | 131 | ≥ 5 documents |
| `data/woscc/node_authors_metrics.tsv` | 70 | ≥ 5 documents |
| `data/cnki/node_keywords_metrics.tsv` | 87 | ≥ 2 occurrences |
| `data/cnki/node_institutions_metrics.tsv` | 73 | ≥ 2 documents |
| `data/cnki/node_authors_metrics.tsv` | 93 | ≥ 2 documents |

Notes:

- The CNKI export does not include citation counts, so `data/cnki/node_authors_metrics.tsv` has no
  `citations` column, and citation values for CNKI institutions are zero throughout.
- `total link strength` values are computed within each corpus separately and must not be compared
  across the WoSCC and CNKI tables.
- Keyword labels reflect the normalised mapping described in Section 2, so a label may differ
  slightly in wording from the corresponding raw keyword in the exports under `raw/`.

---

## 5. Reproducing the analysis

1. Import `raw/woscc_export_batch1.txt` and `raw/woscc_export_batch2.txt` into VOSviewer or
   CiteSpace as Web of Science Plain Text, and `raw/cnki_export.txt` as RefWorks.
2. Apply the normalisations described in Section 2 (the 26 Chinese and 58 English mapping groups
   are listed in supplementary Tables S1 and S2 of the manuscript).
3. Set the thresholds and algorithm parameters listed in Section 2.
4. Compare the resulting node counts against the table in Section 4; a mismatch indicates a
   different threshold or a different normalisation list rather than a data problem.

The figure files in `figures/` were exported from VOSviewer and CiteSpace at the settings above, so
step 4 is the quickest way to confirm that a re-run reproduces the published maps.

---

## 6. Scope and limitations of these files

- **Node position, size and colour** in the maps encode association structure, weight and cluster
  membership respectively. They are not evidence of technological level, causal relations or
  theoretical categories.
- **Keyword bursts** indicate a concentrated rise in academic attention within the sample window.
  They say nothing about technical performance, research quality or industrial adoption.
- **The BPCA framework** is an interpretive classification proposed by the authors on the basis of
  the mapping results, not an output of the software. Assignments of individual topics to the four
  dimensions involve manual judgement; see the manuscript for the classification criteria.
- **Database coverage** shapes the actor composition of the networks, particularly the low
  visibility of corporate organisations in the CNKI sample. This reflects indexing and publication
  practice rather than the actual extent of industrial participation.
- The two corpora are presented side by side throughout. No claim in the manuscript rests on
  pooling them.

---

## 7. License and citation

Figures and data are released under the **Creative Commons Attribution 4.0 International
(CC BY 4.0)** licence — see [`LICENSE`](LICENSE). You may reuse and redistribute them, including
commercially, provided appropriate credit is given.

The raw bibliographic records in `raw/` are exports from Web of Science and CNKI and remain subject
to the terms of use of those platforms; they are provided here for verification and replication of
the published analysis.

If you use these files, please cite the manuscript (see [`CITATION.cff`](CITATION.cff)).

---

## Contact

Correspondence regarding the data should be addressed to the corresponding author of the
manuscript.
