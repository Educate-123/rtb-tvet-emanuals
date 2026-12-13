<!--
author:   Rwanda TVET Board (RTB) – E-Manuals Programme
email:    emanuals@example.org
version:  0.1.0
language: en
narrator: UK English Female

comment:  Open, interactive trainer and trainee e-manuals for Rwanda's TVET
          curricula, built with LiaScript and hosted on GitHub.

logo:     https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg
-->

[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/README.md)

# RTB TVET E-Manuals Platform

> **Open, interactive trainer and trainee manuals for every TVET curriculum in Rwanda.**
> No printing. No special software. Works on a laptop, tablet or smartphone — and keeps working offline once a manual has been opened.

**Why this platform exists**

{{0-1}}
********************************************************************************

Only about **7 %** of existing TVET curricula have trainee and trainer manuals.
The other **93 %** have neither, so teachers and trainees have to hunt for
learning materials on their own — and the quality of training suffers.

Printing hard copies has been tried, at high cost, and never closed the gap.

********************************************************************************

{{1}}
********************************************************************************

This platform takes a different route:

| Printed manuals                     | E-manuals on this platform                        |
| ----------------------------------- | ------------------------------------------------- |
| Printing and distribution costs     | No printing — open from a link                    |
| Out of date as soon as printed      | Updated once, current everywhere                  |
| Text and pictures only              | Videos, animations, quizzes, narration            |
| One copy per learner                | Unlimited learners, any device                    |
| Hard to track what changed          | Every change versioned on GitHub                  |

********************************************************************************

{{2}}
> **Goals** (from the RTB business case)
>
> 1. Teachers and trainees have trainer and trainee manuals **aligned to the curricula**.
> 2. Better **quality of training**, more **efficient classroom delivery**, and better **skills retention**.
> 3. Teachers and trainees **build digital literacy** by using the manuals every day.

## Manual catalogue

Each module of a curriculum has **two manuals**: one for the **trainee** and one for the **trainer**.
Click a manual to open it in LiaScript.

<!-- data-type="none" -->
| Sector              | Trade / Qualification        | Module                                          | Trainee manual | Trainer manual | Status          |
| ------------------- | ---------------------------- | ----------------------------------------------- | -------------- | -------------- | --------------- |
| Energy              | Electrical Technology (L3)   | Apply Occupational Health & Safety in the Electrical Workshop | [Open](https://liascript.github.io/course/?https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/manuals/electrical-technology/ohs-electrical-workshop/trainee.md) | [Open](https://liascript.github.io/course/?https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/manuals/electrical-technology/ohs-electrical-workshop/trainer.md) | Sample – awaiting validation |
| _…_                 | _…_                          | _Add new modules here_                          |                |                | Planned         |

> **Note:** The sample module shows what a finished e-manual looks like. Its
> trade name, level and content must be checked against the official RTB
> curriculum before use.

### Status labels

| Label                        | Meaning                                                     |
| ---------------------------- | ----------------------------------------------------------- |
| Planned                      | Curriculum identified in the needs assessment, no draft yet |
| Draft                        | Being written by the author team                            |
| Sample – awaiting validation | Complete draft, waiting for a validation workshop           |
| Validated                    | Approved by RTB, ready for classrooms                       |

## How to use a manual

**Trainees and trainers**

1. Click **Open** in the catalogue above.
2. Use the menu (☰, top left) to jump between chapters.
3. Switch between **Textbook**, **Presentation** and **Slides** mode with the
   eye icon (👁) at the top right.
4. Press the speaker icon to have the text **read aloud**.
5. Answer the quizzes — you get instant feedback.

**Offline use**

Once a manual has been opened while connected, LiaScript stores it in the
browser, so it can usually be reopened without internet on the same device.
For schools with no connection, manuals can also be exported as standalone
packages (see the [User guide](https://liascript.github.io/course/?https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/guides/user-guide.md)).

**In RTB's LMS**

Every manual is automatically packaged as **SCORM** each time it changes, so it
can be uploaded to RTB's learning management system (for example Moodle).

## For authors, reviewers and partners

| Guide                                                                                                                                          | Who it is for                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [Author guide](https://liascript.github.io/course/?https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/guides/author-guide.md) | Consultants and teachers who write manuals         |
| [Quality assurance & validation](https://liascript.github.io/course/?https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/guides/quality-assurance.md) | RTB staff, subject experts, validation workshops   |
| [User guide](https://liascript.github.io/course/?https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/guides/user-guide.md) | Trainers, trainees, school ICT staff               |
| [Trainee manual template](https://liascript.github.io/LiveEditor/?/show/file/https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/templates/trainee-manual-template.md) | Start here for a new trainee manual |
| [Trainer manual template](https://liascript.github.io/LiveEditor/?/show/file/https://raw.githubusercontent.com/YOUR-GITHUB-ACCOUNT/rtb-tvet-emanuals/main/templates/trainer-manual-template.md) | Start here for a new trainer manual |

### How the platform works

```ascii
  Author (consultant / teacher)                     Trainer & trainee
  writes Markdown in LiaScript                      opens a link on any device
           |                                                  ^
           v                                                  |
 +--------------------+     pull request     +----------------------------+
 |  GitHub repository | <------------------- |  Review & validation (RTB) |
 |  manuals/*.md      | -------------------> |  quality checklist         |
 +--------------------+     approved merge   +----------------------------+
           |
           +--> LiaScript renders the .md file in the browser ------------+
           |                                                              |
           +--> GitHub Action exports SCORM packages --> RTB LMS (Moodle) |
```

## Repository structure

``` text
rtb-tvet-emanuals/
├── README.md                     ← this page: platform home & catalogue
├── manuals/
│   └── <trade>/
│       └── <module>/
│           ├── trainee.md        ← trainee e-manual
│           ├── trainer.md        ← trainer e-manual
│           └── media/            ← images, diagrams
├── templates/                    ← copy these to start a new manual
├── guides/                       ← author, QA and user guides
└── .github/workflows/            ← automatic SCORM export
```

## Licence

Content is intended to be released as an **Open Educational Resource** under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — see
`LICENSE.md`. RTB should confirm the final licence before publication.
