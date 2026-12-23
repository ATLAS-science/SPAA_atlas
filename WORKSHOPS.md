# The workshops

These meetings were held together with SPAA and have organizers of their own, so each has an atlas of its own.
Their papers and talks are not counted as SPAA works.

| Workshop | Full name | With SPAA | Where it is |
|---|---|---|---|
| [EMERALD](https://atlas-science.github.io/SPAA_atlas/emerald/) | Workshop on Distributed Computing with Emerging Hardware Technology | 2024 | folder `emerald/` here |
| [Filters](https://atlas-science.github.io/SPAA_atlas/filters/) | Workshop on Filters: From Bloom to Quotient and Everything in Between | 2023 | folder `filters/` here |
| [HOPC](https://atlas-science.github.io/SPAA_atlas/hopc/) | Workshop on Highlights of Parallel Computing | 2023, 2024, 2025 | folder `hopc/` here |
| [Large-Scale Graph Processing](https://atlas-science.github.io/SPAA_atlas/graphs/) | Workshop on Large-Scale Parallel Graph Processing | 2022 | folder `graphs/` here |
| [Parallel and Concurrent Data Structures](https://atlas-science.github.io/SPAA_atlas/datastr/) | Workshop on Recent Advances in Parallel and Concurrent Data Structures | 2024 | folder `datastr/` here |
| [Principles of Parallel Computation](https://atlas-science.github.io/SPAA_atlas/nsf/) | NSF Workshop on Research Directions in the Principles of Parallel Computation | 2012 | folder `nsf/` here |
| [Student Spotlight](https://atlas-science.github.io/SPAA_atlas/ssw/) | Student Spotlight Workshop | 2026 | folder `ssw/` here |

EMERALD and the Student Spotlight Workshop belonged to two conferences at once, SPAA and
[PODC](https://www.podc.org/), the symposium on distributed computing. The workshops that only PODC arranged
in the common years are not here.

The data of a workshop are two tables, `<workshop>/data/sources/editions.tsv` and `items.tsv`. To rebuild one:
`ATLAS_SUB=hopc python3 tools/import_items.py`, then `sh tools/build_workshops.sh`.
Tutorials are talks of SPAA itself.
