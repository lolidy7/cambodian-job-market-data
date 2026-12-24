# Cambodian Job Market Data

**Which jobs Cambodian employers are hiring for, and what they ask for.** The
data comes from online job postings and is grouped by occupation, sector,
company size and region. For each group it gives the number of postings and
employers, plus the skills asked for (linked to ESCO), education, experience,
seniority, fields of study, usual responsibilities and advertised pay. It also
describes what kind of work each occupation is, to help match people with
careers.

This repository holds the **data only**. The pipeline that collects, tags and
groups the postings lives in the ACHIP source repository, which also builds the
ACHIP career-insights app on the same tables.

| | |
|---|---|
| Publisher | ACHIP team (Open Data × AI Venture Hackathon 1.0) |
| Source code | [github.com/lolidy7/achip](https://github.com/lolidy7/achip) |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it freely and credit "Cambodian Job Market Data". |
| Version | v0.3. Snapshot of postings open on 2026-12-22 |
| Coverage | 3,490 job postings from 683 employers on CamHR, JobNet and Workingna |
| Standards | ISCO-08 / CSCO occupations, ISIC Rev.4 sectors, ESCO v1.2 skills, O\*NET 31.1 interests |
| Languages | English and Khmer names for occupations, sectors and size bands. Khmer skill names are planned. |
| Updates | Monthly releases, see [CHANGELOG.md](CHANGELOG.md) |
| Format | CSV (UTF-8, opens in Excel with Khmer) plus [datapackage.json](datapackage.json) ([Frictionless Data](https://datapackage.org)) |

## Files

| File | One row is |
|---|---|
| `data/occupation_demand.csv` | an occupation in a view (all employers, a sector, a size, sector × size, or a region): postings, employers, share, confidence |
| `data/skill_demand.csv` | a skill asked for in an occupation group: share of postings |
| `data/occupation_requirements.csv` | an education level, seniority level or experience band asked for in an occupation group |
| `data/field_of_study_demand.csv` | a field of study named in an occupation group |
| `data/occupation_responsibilities.csv` | a duty that people in an occupation usually have in Cambodia: postings, employers and share of postings that mention it |
| `data/salary_ranges.csv` | advertised monthly pay (25th percentile, median, 75th percentile, USD) for an occupation, by experience and degree |
| `data/occupation_profiles.csv` | what people in an occupation do, for 429 ISCO-08 unit groups, also those with few online postings |
| `data/occupation_traits.csv` | how strongly an occupation matches an interest type (RIASEC), a school subject or an activity |
| `data/occupations.csv` | ISCO-08 / CSCO code with English and Khmer name |
| `data/sectors.csv` | the 12 sector groups and their ISIC Rev.4 sections |
| `data/size_bands.csv` | small (1–50), medium (51–100), large (over 100 employees) |
| `data/skills.csv` | skill name, type and ESCO link |
| `data/dataset_releases.csv` | release history |

Every column is described in [datapackage.json](datapackage.json).

## How to read it

- **Views.** `breakdown` tells you how a row is split. `all` means all
  employers. `sector`, `size`, `sector_x_size` and `region` are filtered views.
  Any column equal to `all` is not split.
- **Occupation level.** An occupation can appear at 4, 3 and 2 digits. Use the
  most detailed level available. If a 4-digit row is missing, the group was
  too small, so use its 3-digit or 2-digit parent.
- **Confidence.**
  - `high`: 100+ postings from 50+ employers.
  - `medium`: 40+ postings from 15+ employers.
  - `early`: 10+ postings from 3+ employers. Treat early figures as a first
    signal, not a precise number.

Example: *What do banks want from accountants?* Filter `skill_demand.csv` to
`isco_code = 2411`, `breakdown = sector`, `sector = finance`, then join
`skills.csv` on `skill_id` for the names.

- **Pay.** `salary_ranges.csv` gives the middle half of advertised pay, not one
  average, and splits it by the experience asked for. Compare starting pay
  (`0`, `1-2`) with later pay (`3-4`, `5+`). If a 4-digit occupation has no
  row, its 3-digit or 2-digit parent describes similar careers.
- **Responsibilities.** `occupation_responsibilities.csv` lists what the
  postings say people do. Sort by `share_of_postings` for the main ones. The
  share is a minimum: many ads describe the job in a few words only.
- **Interests.** `occupation_traits.csv` comes from ratings of occupations in
  the United States. Use it for "what kind of work is this?", and use the
  other files for what Cambodian employers ask for and pay.

## Privacy

This dataset contains only grouped counts and shares. No job advertisement
text, no company names and no personal data are included.

- **Size threshold.** A group is published only with at least 10 postings from
  at least 3 employers.
- **Dominance.** No single employer may supply more than half of a group.
- **Subtraction.** Groups that could be worked out by subtracting published
  totals are hidden too.
- **Skills and fields.** A skill or field of study is listed only when at least
  3 employers in the group ask for it.
- **Responsibilities.** A duty is listed only when the postings that mention it
  pass the size and dominance rules themselves. The wording is ours, not copied
  from an advertisement.

## Limits

- **Online postings only.** The data covers jobs posted on CamHR, JobNet and
  Workingna. Office, sales and business jobs in Phnom Penh are over-represented
  compared with the whole labour market. Farm, factory, trade and informal work
  is rarely posted online.
- **One snapshot.** v0.3 is a single snapshot, so it has no trend data yet.
- **AI tagging.** Occupations, skills, education and fields of study were
  tagged from the posting text by an AI model, with rules and spot checks. See
  [METHODOLOGY.md](METHODOLOGY.md).
- **Few postings show pay.** Only 12% of postings state a salary, so most
  occupations have no pay figures, and employers who show pay may differ from
  those who do not. Advertised pay is not the same as pay received.
- **Interest ratings are from the United States.** The kind of work is mostly
  the same everywhere, but some occupations differ in Cambodia.

## Credit

Please cite as: *Cambodian Job Market Data, v0.3 (2026), CC BY 4.0.*

This dataset uses:
- **ESCO** © European Union, CC BY 4.0.
- **ISCO-08** (International Labour Organization).
- **CSCO** (National Institute of Statistics, Cambodia).
- **ISIC Rev.4** (United Nations).
- **O\*NET 31.1** (USDOL/ETA), CC BY 4.0, modified. See [LICENSE.md](LICENSE.md).
