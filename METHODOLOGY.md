# Methodology (v0.3)

## 1. Collection

The pipeline collects open job postings from three Cambodian job sites:
- **CamHR**: 1,107 postings
- **JobNet**: 2,679 postings
- **Workingna**: 277 postings

Collection follows each site's public pages. No logins are used, and no hidden
data such as salaries behind a login is collected.

Recruiter names, phone numbers and e-mail addresses are removed as soon as a
posting is collected.

## 2. Cleaning

- **Duplicates.** A posting that appears on several sites, or is re-posted, is
  kept once. Duplicates are matched on the normalised title plus the start of
  the requirements and description.
- **Empty postings.** Postings with almost no text are left out (39 postings),
  because their skills would be guessed from the title alone.
- **Employers.** The same company listed under different spellings on
  different sites is counted as one employer. The name matches were reviewed
  by hand.
- **Hidden employers.** Postings from employers shown only as, for example,
  "Industry Leading Company" are never merged with each other.

## 3. Tagging

Each posting was read in full by an AI model (Claude for the postings collected
until 2026-12-23, DeepSeek for later ones), following the same written rules, and
tagged with:
- an **occupation** (ISCO-08 4-digit code, which is the same as CSCO)
- **seniority**: entry, junior, mid, senior, manager or executive
- **minimum education** and **minimum years of experience**
- **fields of study** named
- **skills**, each with a type: hard, soft, tool, language or certification

Then:
- **Codes are validated.** Codes outside CSCO or outside the allowed values are
  rejected.
- **Seniority is corrected.** A posting titled "Senior" that asks for 2 years
  or less is set to mid.
- **Skill names are merged.** About 3,600 raw skill names were merged into
  2,671 standard names, for example "MS Excel" and "Excel" become
  "microsoft excel".
- **Skills are linked to ESCO** when ESCO has the same competence:
  1,007 skills, which cover 82% of skill mentions. Exact matches on the ESCO
  preferred label are linked automatically. All other matches were reviewed
  against an ESCO shortlist. Cambodia-specific skills, such as Khmer, NSSF
  procedures and CIFRS, have no ESCO link.

Nearly all skills in postings were tagged as "required". For that reason, this
release gives only the share of postings that ask for a skill, and does not
split skills into required and preferred.

## 4. Employer size and sector

- **Size** comes from the employer's own profile on CamHR or JobNet. It is
  mapped to Cambodia's SME bands:
  - micro: 1–10 employees
  - small: 11–50
  - medium: 51–100
  - large: over 100

  Micro and small are published together as "small". When two sites disagree,
  the larger band is used. Employers with no size on any site (including all
  Workingna employers) appear only in the views that are not split by size.
- **Sector** is the ISIC Rev.4 section of the employer's main business. It was
  judged from the employer's name, its site industry labels and its job
  titles, and then grouped into 12 sectors (see `sectors.csv`).
- **Recruitment agencies** post jobs for unnamed clients, so their sector
  would describe the agency rather than the employer. This affects 7 employers,
  including the National Employment Agency. Their postings count in the "all"
  and "region" views only.

## 5. Grouping and privacy

Counts are made for each occupation at ISCO 4, 3 and 2 digits, in each view:
- all employers
- by sector
- by size
- by sector × size
- by region (Phnom Penh or other provinces)

A group is published when it passes all of these rules:
1. at least 10 postings;
2. postings from at least 3 different employers;
3. no single employer supplies more than half of the group's postings;
4. **secondary suppression**: if subtracting the published parts from a
   published total would reveal one specific hidden group from fewer than 3
   employers, another group is hidden as well;
5. inside a group, a skill or field of study is listed only when at least 3
   employers ask for it.

An independent check recomputes every published row from the source data
before each export. It also confirms that no employer name appears anywhere in
the files.

## 6. Advertised pay

- Only postings that show a monthly salary in USD are used (12%). Amounts in
  riel are not read. A posting that gives a range counts once, at the middle
  of its range.
- Published figures are the 25th percentile, the median and the 75th
  percentile, rounded to $10.
- Groups follow the same privacy rules as above, counted only on the postings
  that show a salary, for ISCO 4, 3 and 2 digits, and for all occupations
  together. They are split by the minimum experience asked for and by whether
  a degree is asked for.

## 7. Responsibilities

These are counted for 4-digit occupations, over all employers together.

- **List.** For each occupation, an AI model (DeepSeek) reads up to 40 postings
  from different employers and names 8 to 12 common duties in short, new
  wording. The list is then kept, so counts can be compared between releases.
- **Reading.** The model reads every posting and marks which of these duties it
  mentions, with the words that show it. A mark counts only when a program
  finds those words in the posting.
- **Publishing.** A duty is listed when at least 10 postings from at least 3
  employers mention it, and no employer supplies more than half of them. The
  quoted words are never published.
- **Accuracy.** 100 marks drawn from 19 occupations were compared with the
  words that show them; about 9 in 10 were right. This check was done with an
  AI model, not by a person. Most errors were related duties, such as filing
  documents counted as reviewing invoices.
- Occupations with few postings have few duties or none.

## 8. Interests, subjects and activities

These two tables describe the occupation itself and do not come from postings.

- O\*NET 31.1 rates about 900 occupations in the United States. The official
  ESCO–O\*NET crosswalk links them to ESCO occupations, and ESCO gives each one
  an ISCO-08 code.
- For each ISCO-08 unit group, the linked ratings are averaged. Exact links
  count 4, close and narrow links 2, and broad links 1.
- Unit groups without a direct link take the average of related occupations.
  The `basis` column says which method was used and `based_on` lists the codes.
- School subjects are O\*NET knowledge areas. "Khmer" is O\*NET's knowledge of
  the workers' own language, and "English" is its foreign language.
- The ratings suggest careers to explore. They are not a validated test for
  Cambodia.

## 9. Confidence levels

The thresholds come from a stability test. For each occupation, the employers
were split into two random halves 30 times, and the top 10 skills of each half
were compared.

| Level | Rule | Top-10 skills that agree between halves |
|---|---|---|
| high | 100+ postings, 50+ employers | about 8 of 10 |
| medium | 40+ postings, 15+ employers | about 7 of 10 |
| early | 10+ postings, 3+ employers | about 5–6 of 10 |

## 10. Known limits

- **Online postings are not the whole labour market.**
  - The data over-represents office, sales, finance and marketing jobs and
    Phnom Penh, which has 88% of postings.
  - It under-represents farm, factory, trade, informal and public-sector work.
  - Compare with the Labour Force Survey 2025 (NIS) for the whole picture.
- **AI tagging errors.** AI tagging makes some mistakes. Known issues:
  - Supervisors are sometimes coded as managers and sometimes as the staff
    they supervise.
  - Experience of "6 months" is counted as 0 years.
- **One snapshot.** One snapshot shows what is being advertised now. It is not
  a trend.
- **Khmer names.**
  - Occupations: Khmer names are from CSCO, with these corrections:
    - Sub-major group 24 is missing in the CSCO file, so its Khmer name was
      written in the CSCO style.
    - Minor group 112 takes the name of 1120, because CSCO's 112 row carries
      another group's name.
    - Two spelling fixes: 2411 (គណនេយ្យករ) and 2149 (ដទៃទៀត).
  - Sectors and size bands: the Khmer names were written by the ACHIP team.
  - Skills: Khmer names are not filled in yet.
