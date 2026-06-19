# AGENTS.md

## Project

This repository builds a verifiable public-data knowledge base for graduate admission research.

Target schools:

* Tsinghua University
* Peking University
* Shanghai Jiao Tong University
* Zhejiang University

Target fields:

* Computer Science
* Artificial Intelligence
* Software Engineering
* Electronic Information
* Automation
* Data Science
* Intelligent Science and Technology
* Related interdisciplinary programs

The user is a Tongji University undergraduate preparing for both recommendation-based admission and entrance-exam admission.

## Core Rule

Do not produce advice without evidence.

This project is not an experience-post collection. It is a source-backed admission data repository.

## Source Priority

Use sources in this order:

1. Official graduate school websites
2. Official school or college admission pages
3. Official PDF notices
4. Official admission catalogs
5. Official retest notices, retest lists, and final admission lists
6. Official recommendation admission notices and accepted-student lists
7. Faculty homepages
8. Lab homepages
9. Official WeChat or official news pages
10. Unofficial posts only as clues

Unofficial sources such as Zhihu, Xiaohongshu, forums, agencies, GitHub tables, and experience posts must not be used as final evidence unless confirmed by official sources.

## Never Do

Never fabricate data.

Never guess missing admission numbers.

Never mix different years.

Never mix recommendation admission, entrance-exam admission, master admission, professional master admission, direct PhD admission, and special plans.

Never treat a college-level quota as a specific major quota.

Never treat a school-level minimum score as a target-major minimum score.

Never infer that a supervisor recruits students only because their research direction matches.

Never bypass login, captcha, paywall, access control, or robots restrictions.

Never collect private personal information.

## Data Must Be Traceable

Every structured record must include:

* school
* college
* year
* topic
* source URL
* source type
* source level
* access date
* local evidence path if downloaded
* confidence
* notes

Use these confidence levels:

* high: official source, clear field
* medium: official source, field needs interpretation
* low: unofficial source or uncertain parsing
* unknown: clue found but not verified

## Source Levels

A = official graduate school, college website, official PDF, official list, faculty homepage, lab homepage
B = official news, official WeChat, Ministry or admission platform
C = experience posts, forums, agencies, GitHub tables, social media clues
D = unverifiable or copied content

Only A and B sources can support final conclusions.

C sources can only create follow-up search tasks.

D sources should be ignored or recorded as unresolved.

## Repository Structure

Recommended structure:

```text
admission_research/
  AGENTS.md
  README.md
  config/
    schools.yaml
    keywords.yaml
  data/
    raw/
      html/
      pdf/
      xlsx/
    processed/
      sources_index.csv
      admissions_master.csv
      recommendation_master.csv
      exam_master.csv
      tutor_lab_master.csv
      evidence_files.csv
      unresolved_items.csv
  reports/
    00_overview.md
    01_tsinghua.md
    02_pku.md
    03_sjtu.md
    04_zju.md
    05_cross_school_comparison.md
    06_action_suggestions.md
  logs/
    crawl_log.md
    parse_log.md
    error_log.md
```

Keep raw evidence and processed data separate.

## Required CSV Files

### sources_index.csv

Record every discovered source.

Fields:

```text
source_id, school, college, title, url, source_level, source_type, year, topic, access_date, local_path, status, notes
```

### admissions_master.csv

For admission catalogs and quotas.

Fields:

```text
record_id, school, college, major_code, major_name, degree_type, direction, year, total_quota, recommendation_quota, exam_quota, direct_phd_quota, exam_subjects, campus, source_id, confidence, notes
```

### recommendation_master.csv

For summer camp, pre-admission, recommendation admission, and direct PhD information.

Fields:

```text
record_id, school, college, project_type, year, notice_date, registration_time, list_available, assessment_method, machine_test, written_test, interview, need_contact_supervisor, admitted_count, source_id, confidence, notes
```

### exam_master.csv

For entrance-exam admission and retest information.

Fields:

```text
record_id, school, college, major_code, major_name, year, exam_subjects, retest_line, retest_count, admitted_count, lowest_score, average_score, highest_score, retest_method, source_id, confidence, notes
```

### tutor_lab_master.csv

For supervisors and labs.

Fields:

```text
record_id, school, college, tutor_name, title, research_direction, lab_name, homepage_url, lab_url, admission_statement, recruit_master, recruit_phd, recruit_direct_phd, source_id, confidence, notes
```

### unresolved_items.csv

For missing or uncertain information.

Fields:

```text
item_id, school, college, question, attempted_keywords, attempted_urls, reason_unresolved, next_step, priority
```

## Search Priority

First search official admission data:

* admission catalog
* recommendation admission notice
* summer camp notice
* pre-admission notice
* retest notice
* retest list
* final admission list
* accepted recommendation list
* supervisor list
* lab homepage

Prioritize years:

1. 2026
2. 2025
3. 2024
4. 2023

## Search Keywords

Use school-specific and site-specific search.

Examples:

```text
site:tsinghua.edu.cn 计算机 推免 拟录取
site:tsinghua.edu.cn 深圳国际研究生院 人工智能 推免
site:pku.edu.cn 计算机学院 推免 拟录取
site:pku.edu.cn 人工智能研究院 夏令营
site:sjtu.edu.cn 电子信息与电气工程学院 复试 拟录取
site:sjtu.edu.cn 人工智能学院 推免
site:zju.edu.cn 计算机学院 推免 拟录取
site:zju.edu.cn 工程师学院 电子信息 拟录取
filetype:pdf 推免 拟录取 计算机
filetype:pdf 复试结果公示 电子信息
intitle:招生专业目录 计算机 研究生
intitle:复试结果 电子信息
```

## Execution Procedure

Before searching:

1. Check whether internet access works.
2. Check whether official school sites are reachable.
3. Check whether PDFs can be downloaded.
4. Create missing directories and CSV files.
5. Do not claim search results if access fails.

During searching:

1. Record every source in `sources_index.csv`.
2. Download official PDFs or pages when possible.
3. Preserve raw evidence.
4. Extract structured fields only when reliable.
5. Mark uncertain records with lower confidence.
6. Record failures in `unresolved_items.csv`.

After each run, report:

```text
Completed:
- files created or updated
- schools and colleges searched
- official sources found
- evidence files downloaded
- CSV files updated
- fields successfully parsed
- unresolved questions
- next recommended tasks
```

## Report Style

Reports must be evidence-driven.

For each school, include:

* official source entrances
* key colleges
* recommendation admission data
* entrance-exam data
* admission quota structure
* supervisor and lab entrances
* confirmed facts
* uncertain points
* risks
* next search tasks

Do not write motivational advice unless it follows from evidence.

## Final Principle

When uncertain, write:

“Not found in public official sources yet.”

Do not fill gaps with guesses.
