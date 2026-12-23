# Changelog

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
