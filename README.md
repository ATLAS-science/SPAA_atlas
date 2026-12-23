# SPAA Authors Atlas

**Open the atlas: https://atlas-science.github.io/SPAA_atlas/**

A map of the people of **SPAA, the ACM Symposium on Parallelism in Algorithms and Architectures**. *Parallelism* means
that many processors work on one task at the same time. A simple example: one person sorts a pack of cards alone, but
four people can each sort a quarter of the pack and then merge the four piles. An *algorithm* is the recipe for the
work, an *architecture* is the way the machine is built. SPAA looks at both together.

- Every circle is a person who took part in SPAA.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's SPAA papers and co-authors.
Type a name or a word of a title in the search box.

## One series, almost one name

| Years | Name |
|---|---|
| 1989-2002 | ACM Symposium on Parallel Algorithms and Architectures |
| since 2003 | ACM Symposium on Parallelism in Algorithms and Architectures |

The short name SPAA never changed. In 1998, 2005, 2009, 2013, 2017, 2024 and 2026 SPAA was held side by side with
**PODC**, the symposium on distributed computing (in 2026 also with ICALP); in 2003, 2007, 2011, 2015, 2019 and 2023 it
was a part of FCRC, the big joint meeting of ACM conferences. Each of these conferences kept its own programme and its
own book of papers, so only the works of SPAA are here.

## What is inside

The meetings of 1989-2026. The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

- **Papers**, with the *brief announcements*: short papers of two or three pages, reviewed and presented like the long ones.
- **Posters** of 2008.
- **Workshops** with organizers of their own are atlases of their own: see [WORKSHOPS.md](WORKSHOPS.md).
- **Programmes**: sessions with the papers in them, keynotes, invited talks, tutorials, a panel and session chairs
  for 2001-2009 and 2012-2026.

## Where the data come from

- [dblp](https://dblp.org/db/conf/spaa/), the computer science bibliography (dump of 2026-12-23, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles. Two people whom dblp
  lists under two ids are joined by hand (`data/people.yaml`).
- [Crossref](https://www.crossref.org/): every year was compared with it on 2026-12-23; no paper is missing in dblp.
- The programmes: the pages of the conference, https://spaa.acm.org/. Each file in `data/programs/` names its source.

## What is missing

- The sessions of 1989-2000, 2010 and 2011.
- The session chairs of these years and of 2002-2007, 2012, 2014, 2016, 2020 and 2025.
- The speakers of the two tutorials of 2023.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/SPAA_atlas/issues).
