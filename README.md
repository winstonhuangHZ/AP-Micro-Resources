# AP Microeconomics Resources

[中文说明 / Chinese README](README.zh-CN.md)

A structured repository for AP Microeconomics study, teaching, practice, and course planning. It brings together public FRQ materials, legally accessible practice resources, Unit 1–6 homework, open economics textbooks, MIT OpenCourseWare materials, and a printable LaTeX lesson plan.

## Quick start

- Start with the [master index](INDEX.md).
- Use the [FRQ archive](APMICRO-FRQ-Archive/) for historical questions, scoring guidelines, sample responses, and reader materials.
- Use [MCQ practice](APMICRO-MCQ-Practice/) for locally saved practice files and the external-resource catalog.
- Use the [Unit 1–6 HW collection](APMICRO-Unit-HW/) for organized homework.
- Use [official course documents](APMICRO-Official-Docs/) for College Board course materials.
- Use [open textbooks and university materials](APMICRO-Open-Resources/) for additional explanations, problem sets, and solutions.
- Use the [teaching materials area](APMICRO-Teaching/) for lesson plans, handouts, slide decks, and the 36-session visual plan.
- Use the [lesson plan package](APMICRO-Teaching/Lesson-Plans/) for the 36-session course design, official CED objective map, and bilingual printable PDFs.
- Use the [visual plan](APMICRO-Teaching/Visual-Plan/) to design two to five charts, diagrams, or contextual images for every session before asset production.

## Repository contents

| Area | Contents | Entry point |
|---|---|---|
| FRQ archive | 251 PDFs covering public AP Microeconomics FRQ materials from 2003–2026, with a 2020 coverage gap | [FRQ archive](APMICRO-FRQ-Archive/) |
| MCQ practice | College Board CED, independent practice, external catalog, and mirror notes | [MCQ practice](APMICRO-MCQ-Practice/) |
| Unit homework | Organized Unit 1–6 homework, custom practice, and per-file manifest | [Unit HW](APMICRO-Unit-HW/) |
| Official documents | College Board course overview, course-at-a-glance files, and CED clarifications | [Official docs](APMICRO-Official-Docs/) |
| Open resources | OpenStax, CORE Econ EPUB/PDF, and MIT OCW 14.01 lecture and problem-set materials | [Open resources](APMICRO-Open-Resources/) |
| Lesson planning | Framework, 36-session schedule, CED objective map, lesson template, materials map, bilingual LaTeX sources and PDFs | [Lesson plan](APMICRO-Teaching/Lesson-Plans/) |
| Teaching production | Handouts, PPT/PPTX decks, visual plan, data sources, and future asset folders | [Teaching materials](APMICRO-Teaching/) |
| Research sources | Official links, open resources, forums, and follow-up research leads | [Research sources](AP-Microeconomics-Research-Sources.md) |

## Lesson plan and LaTeX edition

The lesson-plan package uses an 18-week model with two 90-minute classes per week. It includes:

- course goals and teaching principles;
- a repeatable 90-minute lesson structure;
- a 36-session Unit 1–6 schedule;
- MCQ, FRQ, graphing, calculation, and error-analysis routines;
- assessment checkpoints and review sessions;
- official College Board CED objective IDs and page references for all 36 sessions;
- isolated English and Chinese XeLaTeX source files and printable PDFs.

The LaTeX project has its own [README](APMICRO-Teaching/Lesson-Plans/latex/README.md) and [compile memo](APMICRO-Teaching/Lesson-Plans/LATEX-MEMO.md).

The teaching area also reserves separate folders for [handouts](APMICRO-Teaching/Handouts/), [slides](APMICRO-Teaching/Slides/), and [visual assets](APMICRO-Teaching/Visual-Plan/). The visual plan currently covers all 36 sessions and records the intended classroom use, production method, and source trail for each planned visual.

The first visual-data batch is available under [`APMICRO-Teaching/Visual-Plan/assets/data/`](APMICRO-Teaching/Visual-Plan/assets/data/). It contains official FRED snapshots, locally derived indicator tables, illustrative model tables, and a SHA-256 manifest. Kaggle is optional for future specialized datasets and is not required for the current AP Micro visual plan.

## Index and verification

Each material area maintains a manifest with local path, source URL, file size, and SHA-256 where applicable. The MCQ area also has `resources.csv` for online resources that are indexed but not mirrored.

Regenerate the indexes from the repository root:

```bash
python3 scripts/update_indexes.py
```

The LaTeX lesson plan is compiled with XeLaTeX. See [the LaTeX README](APMICRO-Teaching/Lesson-Plans/latex/README.md) for the exact command.

## Resource and licensing policy

This repository prioritizes official and clearly licensed material.

- Publicly available does not automatically mean freely redistributable.
- College Board materials with explicit electronic-redistribution restrictions are indexed by official link and access note rather than mirrored.
- Paid question banks are cataloged only as external resources; payment or access controls are not bypassed.
- Files with unclear provenance or unclear redistribution permission are kept as leads only.
- OpenStax, CORE Econ, and MIT OpenCourseWare materials retain their attribution and license notes in the open-resource README and manifest.
- Verify the current source terms before publishing a derivative collection or using materials commercially.

## Suggested workflow

1. Read the current College Board course documents.
2. Study one Unit using the Unit HW and an open textbook chapter.
3. Practice with graphs and calculations before doing a timed FRQ.
4. Compare FRQ work with the official scoring guidelines.
5. Record MCQ and FRQ errors by concept, graph, calculation, reading, or explanation.
6. Re-run the index script after adding or replacing files.

## Project language

English is the primary project README and navigation language. The Chinese version is maintained as a companion translation and links back here for the canonical project structure and update workflow.


## Support my work

If you find this collection useful, you can support my work on organizing and creating these materials with Bitcoin.

![Bitcoin donation QR code](assets/bitcoin-support.png)

Bitcoin address: `bc1qefmn3yq5gyyjq38yxhln34adcv46wmsx4ervvs`

[Donate with a Bitcoin wallet](bitcoin:bc1qefmn3yq5gyyjq38yxhln34adcv46wmsx4ervvs)

### Lightning donations

Lightning address: `differentash6562@cake.cash`

![Lightning donation QR code](assets/lightning-support.png)

[Donate with a Lightning wallet](lightning:lnurl1dp68gurn8ghj7cmpddjjucmpwd5z7tnhv4kxctttdehhwm30d3h82unvwqhkg6txvejhyetww3shx6pkx5mrysx58r5)
