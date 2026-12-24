# Changelog

## v0.3 (snapshot 2026-12-22): responsibilities

- Same postings as v0.2. The earlier tables have not changed.
- New table:
  - occupation_responsibilities: what people in an occupation usually do in
    Cambodia, counted in the postings

## v0.2 (snapshot 2026-12-22): pay and career profiles

- Same postings as v0.1. The v0.1 tables have not changed.
- New tables:
  - salary_ranges: advertised monthly pay by occupation, experience and degree
  - occupation_profiles: what people do in each of 429 occupations
  - occupation_traits: interests (RIASEC), school subjects and activities, from
    O\*NET 31.1

## v0.1 (snapshot 2026-12-22): first release of Cambodian Job Market Data

- 3,490 postings from 683 employers, collected from CamHR, JobNet and Workingna.
- Tables:
  - occupation_demand
  - skill_demand
  - occupation_requirements
  - field_of_study_demand
- Code lists:
  - occupations
  - sectors
  - size_bands
  - skills
- Views:
  - all employers
  - sector
  - company size
  - sector × size
  - region (Phnom Penh / other provinces)
- Occupations at ISCO 4, 3 and 2 digits, each with a confidence level.
- Not yet included:
  - salary (too few postings state it)
  - trends over time (needs more snapshots)
  - Khmer skill names
