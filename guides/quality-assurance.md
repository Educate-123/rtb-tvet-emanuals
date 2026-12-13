<!--
author:   RTB E-Manuals Programme
email:    emanuals@example.org
version:  0.1.0
language: en

comment:  Review, validation and monitoring process for RTB TVET e-manuals.
-->

# Quality Assurance & Validation

Quality is the main reason RTB chose expert-developed e-manuals. This guide
describes how every manual is **reviewed, validated and monitored** before and
after it reaches classrooms.

## 1. Roles

| Role | Who | Responsibility |
| ---- | --- | -------------- |
| Author | Consultancy team / designated RTB staff | Writes the manual from the templates |
| Subject-matter reviewer | Experienced trainer or industry expert in the trade | Checks technical accuracy and curriculum alignment |
| Instructional design reviewer | Consultancy / RTB digital learning staff | Checks interactivity, clarity, accessibility |
| Validation panel | RTB, TVET schools, industry, development partners | Approves the manual in a validation workshop |
| Platform maintainer | RTB ICT / e-learning unit | Merges approved changes, manages releases and LMS uploads |
| Steering structure (M&E) | RTB and development partners | Monitors progress and use across schools |

## 2. Workflow

```ascii
 Draft ──> Subject review ──> Design review ──> Validation workshop ──> Validated
   ^             |                  |                    |                   |
   └─────────────┴──── changes ─────┴──── requested ─────┘                   v
                                                         Classroom use + feedback
                                                                  |
                                                    issues on GitHub → next version
```

On GitHub, each stage is visible:

* **Draft** → pull request opened with label `draft`
* **In review** → reviewers added, label `in-review`
* **Validated** → merged into `main`, label `validated`, catalogue status updated in `README.md`

## 3. Review checklist

Copy this checklist into the pull request description and tick each item.

**Curriculum alignment**

- [[ ]] Module code, title, level and hours match the RTB curriculum
- [[ ]] Every learning outcome is covered — no more, no less
- [[ ]] Trainee and trainer manuals follow the same learning units

**Technical accuracy**

- [[ ]] Content checked by a subject-matter expert in the trade
- [[ ]] Safety information is correct and consistent with Rwandan regulations and standards
- [[ ]] Tools and materials are those available in Rwandan TVET workshops

**Learning design**

- [[ ]] Each unit has objectives, content, a practical activity and a self-check
- [[ ]] Every self-check has an answer key in the trainer manual
- [[ ]] Language is plain; terms are defined and listed in the glossary
- [[ ]] Interactive elements (quizzes, animations, media) work

**Accessibility & access**

- [[ ]] Opens and is readable on a smartphone
- [[ ]] Images have alt text and are compressed
- [[ ]] Works after reloading without a connection (offline test)

**Legal**

- [[ ]] All media and adapted content are licensed for reuse; sources credited
- [[ ]] References exist and have been checked

## 4. Validation workshop

**Suggested participants:** RTB curriculum and e-learning staff, 2–3 trainers
of the trade, 1–2 industry representatives, the author team, and where
possible trainees who will use the manual.

**Agenda (1 day per group of modules, adjust as needed)**

1. Presentation of the manual and of open review comments
2. Hands-on use on participants' own devices
3. Structured feedback against the checklist
4. Decision: **validated**, **validated with minor changes**, or **revise and resubmit**
5. Record the decision in the pull request

## 5. Monitoring after release

| What to monitor | How | Suggested indicator |
| --------------- | --- | ------------------- |
| Coverage | Catalogue in `README.md` | % of curricula with validated trainer and trainee manuals |
| Use | LMS reports from SCORM packages | Number of trainees/trainers opening each manual |
| Learning | Self-check scores in the LMS | Average score per learning unit |
| Satisfaction | Short survey to trainers and trainees | % rating the manual useful |
| Quality issues | GitHub issues | Open issues per manual; time to fix |

> The baseline for coverage comes from the business case: about 7 % of
> curricula had manuals at the start. Please confirm the current figure from
> the needs assessment before using it as an official baseline.

## 6. Reporting a problem

Anyone can report an error or suggest an improvement:

1. Go to the repository → **Issues → New issue**.
2. Name the manual, the chapter and what is wrong.
3. The platform maintainer assigns it to an author and links the fix.
