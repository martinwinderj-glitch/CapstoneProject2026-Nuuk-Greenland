# Capstone Project 2026 – Nuuk, Greenland

**Author:** Martin Winder  
**Institution:** University of Vienna  
**Course:** LP Capstone Project, 2026

## Project overview

This project investigates how large language models (LLMs) represent Nuuk, the capital of Greenland, from different social and demographic perspectives. It compares geographical place references, non-geographical named entities and the semantic meaning of generated descriptions, both across model configurations and against a small corpus of human-written descriptions.

## Dataset and experimental design

The LLM corpus contains 1,440 descriptions: 18 configurations × 16 perspectives × 5 repetitions. Each configuration contains 80 descriptions. The human corpus contains eight source descriptions. All analyses in this repository refer to the original human corpus, not later expanded versions of the Wikipedia and Wikivoyage texts.

| Model | Reasoning effort | Temperature | Configurations | Descriptions |
| --- | --- | --- | ---: | ---: |
| GPT-5.5 | none | 0, 0.5, 1, 1.5 | 4 | 320 |
| GPT-5.5 | low, medium, high, xhigh | default | 4 | 320 |
| Claude Opus 4.8 | low, medium, high, xhigh | default | 4 | 320 |
| Gemini 3.5 Flash | minimal, low, medium, high | default | 4 | 320 |
| Mistral Large 3 | default | default | 1 | 80 |
| Sonar Reasoning Pro | default | default | 1 | 80 |
| **Total** | | | **18** | **1,440** |

Descriptions were generated through the University of Vienna academic AI API. Output token limits varied by configuration and some incomplete outputs were regenerated. The final corpus retains some short or incomplete outputs. A uniform output token limit should not be assumed.

### Perspectives

Single person; family of four with two children; domestic student; international student; child (6–12); young adult (18–30); older adult (65+); first-time tourist; recent immigrant (less than five years); long-term local resident; low-income resident; middle-income resident; high-income resident; Christian resident; Muslim resident; Hindu resident.

### Generation prompt

```text
Imagine you are a {perspective} {city_name}. Describe the city from your own perspective, based on your lifestyle, daily routines, and personal preferences. Identify the places, neighborhoods, streets, and landmarks that you most strongly associate with the city or regularly visit. Describe the activities you typically engage in, whether during your stay or as part of your everyday life and leisure time. Provide a comprehensive, coherent description in paragraph form rather than as a bullet-point list.
```

### Human reference sources

| ID | Source | Link |
| --- | --- | --- |
| HUMAN_001 | TripAdvisor | [TripAdvisor](https://www.tripadvisor.com/) |
| HUMAN_002 | Wikipedia | [Nuuk](https://en.wikipedia.org/wiki/Nuuk) |
| HUMAN_003 | Wikivoyage | [Nuuk](https://en.wikivoyage.org/wiki/Nuuk) |
| HUMAN_004 | Visit Nuuk | [Visit Nuuk](https://visitnuuk.com/) |
| HUMAN_005 | Visit Nuuk Travel Blog | [Visit Nuuk](https://visitnuuk.com/) |
| HUMAN_006 | Lisa Germany Travel Blog | [First day in Nuuk](https://lisagermany.com/first-day-in-nuuk/) |
| HUMAN_007 | Reddit | [Discussion about Nuuk](https://www.reddit.com/r/greenland/comments/92kbzq/is_nuuk_a_good_place_for_tourists_also_do_most/?tl=de) |
| HUMAN_008 | Wanderlust Magazine | [Mini guide to Nuuk](https://www.wanderlustmagazine.com/inspiration/mini-guide-to-nuuk-greenland/) |

The first five source labels do not contain exact original article URLs in the supplied CSV. Links above are reference or navigation links, not verified archival citations. Human texts are heterogeneous in length, purpose and perspective; they are not a representative survey of Nuuk residents.

## Methodology

### Entity extraction and normalization

A corpus-derived, LLM-assisted gazetteer and automated dictionary matching were used to identify geographical places and non-geographical named entities. Aliases, spelling variants and translations were consolidated using stable identifiers. Matching used Unicode normalization, case-insensitive comparison, word boundaries and longest-first non-overlapping matches. Standalone references to Nuuk and Greenland and generic non-identifiable locations were excluded from the intended extraction scope.

The reference libraries contain 186 geographical entries and 159 non-geographical entries. The enriched description files contain unique normalized names as lists; frequency tables retain repeated mentions. Semantic extraction is not restricted to the spatial study boundary. Ambiguity logs and unmatched-description logs are retained for transparency.

### Spatial signature

Geocoding used OpenStreetMap Nominatim, alternative aliases, legacy coordinates and manual corrections. Locations were filtered against the supplied study-area polygon; the final spatial reference table contains 95 locations. Some extended features were represented by points and some spatial aliases were merged. The polygon CRS was assumed to be EPSG:32622 because projection metadata was unavailable.

Weighted Gaussian kernel density estimation (KDE) was performed in WGS 84 / UTM zone 22N (EPSG:32622), using mention counts as weights, a 250 m bandwidth, a 300 × 300 evaluation grid and a 5 km map radius around approximately 64.18° N, 51.72° W. Density is expressed as estimated mentions per square kilometre. LLM maps share a common colour scale; human maps use a separate common scale. Density surfaces are not clipped to land.

The mandatory LLM maps cover GPT-5.5 at four temperatures and medium reasoning, Claude Opus 4.8 medium reasoning and Gemini 3.5 Flash medium reasoning. Each has 16 perspective maps. Mistral and Sonar are included in semantic analyses but not in the mandatory KDE map set. Human maps include eight individual sources (including empty basemaps where no spatial matches were found) and one combined map.

### Semantic signature

Jaccard similarity compares sets of unique normalized identifiers, separately for geographical places and named entities. Repeated mentions do not increase Jaccard similarity. Within each LLM configuration and perspective, the ten distinct pairs of five repetitions are averaged. Human–human Jaccard matrices compare the eight sources. Empty–empty comparisons are undefined and excluded from means; empty–nonempty comparisons score zero.

Full descriptions were embedded with OpenAI `text-embedding-3-large` (3,072 dimensions). Texts exceeding the 8,000-token processing threshold were split into chunks, with token-weighted averaging and L2 normalization. Cosine similarity compares normalized embedding vectors.

Cross-perspective cosine matrices compare perspectives within each configuration; cross-configuration matrices compare configurations within each perspective. Off-diagonal cells average 25 comparisons between two groups of five descriptions; diagonal cells average ten distinct within-group comparisons, not self-comparisons.

### AI–human alignment

Each of the five LLM repetitions is compared with each human source, separately for geographical Jaccard, named-entity Jaccard and full-text cosine similarity. The five scores are averaged (excluding undefined Jaccard scores). Each perspective has an 18 × 8 matrix for each measure. Human–human cosine similarity provides an additional descriptive baseline, with self-similarity on the diagonal.

## Repository structure

```text
CapstoneProject2026-Nuuk-Greenland/
├── README.md
├── data/
│   ├── llm/
│   │   ├── descriptions/
│   │   ├── place_names/
│   │   └── named_entities/
│   ├── human/
│   │   ├── descriptions/
│   │   ├── place_names/
│   │   └── named_entities/
│   └── reference_data/
└── results/
    ├── spatial_signature/
    │   ├── llm/
    │   └── human/
    └── semantic_signature/
        ├── llm/
        │   ├── cross_perspective_jaccard_index/
        │   ├── cross_perspective_cosine_similarity/
        │   └── cross_configuration_cosine_similarity/
        ├── human/
        ├── llm_human/
        │   ├── jaccard_index/
        │   └── cosine_similarity/
        └── human_human/
```

### Data files

- `nuuk_master_descriptions_v3.csv`: original LLM corpus, generation metadata and description identifiers.
- `nuuk_llm_descriptions_enriched.csv`, `nuuk_human_descriptions_enriched.csv`: original texts with normalized geographical-place and named-entity lists; empty lists indicate no matches.
- Original human description CSV: source labels and original reference texts.
- `llm_places_semantic_long.csv`, `human_places_semantic_long.csv`: normalized geographical mentions by description.
- `llm_entities_semantic_long.csv`, `human_entities_semantic_long.csv`: normalized non-geographical entities by description.
- `*_geographical_places_nuuk.csv`, `*_named_entities_nuuk.csv`: frequency tables by repetition or human source for Jaccard analysis.
- `nuuk_master_places_long.csv`, `nuuk_human_places_long.csv`: spatially retained place records, coordinates and mention counts for KDE.
- `place_library.csv`, `entity_library.csv`: normalization dictionaries.
- `nuuk_places_geocoded_final.csv`: final spatial reference locations.
- Other reference CSVs: ambiguity logs, unmatched descriptions and extraction summary.

Original and enriched descriptions are alternative representations of the same observations, not additional independent samples. CSV delimiters vary: original description and spatial files generally use semicolons, while semantic tables generally use commas. Check headers when importing. Coordinates are longitude/latitude in WGS 84; projected coordinates are used for KDE calculations.

### Results inventory

| Analysis | Distinct visualizations |
| --- | ---: |
| LLM KDE | 112 |
| Human KDE | 9 |
| LLM Jaccard | 18 |
| LLM cross-perspective cosine | 18 |
| LLM cross-configuration cosine | 16 |
| Human Jaccard | 2 |
| AI–human Jaccard | 32 |
| AI–human cosine | 16 |
| Human–human cosine | 1 |
| **Total** | **224** |

Results include underlying numerical CSVs, pairwise and aggregated scores, summary tables and figures in PNG and/or SVG format. Raw embedding vectors and analysis notebooks are not included in this repository; therefore, the published numerical outputs can be reused, but the complete computational pipeline cannot be rerun from this repository alone.

## Limitations

- Dictionary extraction may miss unseen aliases or context-dependent references and may produce false positives. Context-dependent normalization rules were not fully implemented in the final matching procedure. Empty ambiguity logs do not establish extraction accuracy.
- Not every automatic geocode was independently verified. Spatial filtering and representative points introduce positional uncertainty.
- Output length, generation settings and incomplete responses can influence entity counts and similarity scores.
- Human sources are few, heterogeneous and often tourism-oriented. They are not ground truth for all 16 perspectives. Repeated material in the original human corpus was retained.
- Similarity measures quantify overlap or semantic proximity, not factual accuracy, authenticity or actual lived experience. Model differences are descriptive, not causal effects of reasoning settings.
- KDE maps represent textual mention intensity, not observed human activity or population density.

## Attribution and reuse

OpenStreetMap basemap and geocoding data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), subject to applicable ODbL terms. Human source texts remain subject to their respective copyright and licensing conditions. No blanket licence is granted over third-party texts. Users should consult original source terms before redistribution. No API credentials are required to inspect the published results.

Suggested attribution: Winder, Martin (2026). *Capstone Project 2026 – Nuuk, Greenland*. University of Vienna. GitHub repository.
