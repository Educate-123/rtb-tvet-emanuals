<!--
author:   RTB E-Manuals Programme
email:    emanuals@example.org
version:  0.1.0
language: en
narrator: UK English Female

comment:  How trainers, trainees and school ICT staff open and use RTB TVET e-manuals, online, offline and in the LMS.
-->

# User Guide

For **trainees**, **trainers** and **school ICT focal persons**.

## 1. Opening a manual

1. Go to the platform home page (the catalogue).
2. Find your **trade** and **module**.
3. Click **Open** next to *Trainee manual* or *Trainer manual*.

Any modern browser works: Chrome, Firefox, Edge or Safari, on a laptop, tablet
or smartphone. Nothing needs to be installed.

## 2. Finding your way

| Button | What it does |
| ------ | ------------ |
| ☰ (top left) | Table of contents — jump to any learning unit |
| 👁 (top right) | Change mode: **Textbook** (read), **Presentation** (step by step with narration), **Slides** (for projecting in class) |
| 🔊 | Read the text aloud |
| ⚙ | Font size, colour theme, language settings |
| ← → | Previous / next section |

> 💡 **Trainers:** use **Slides** mode on a projector during lessons, and
> **Presentation** mode to reveal one step at a time.

## 3. Quizzes and self-checks

* Choose your answer and press **Check**.
* You can try again, or reveal the solution with the solution button.
* Your answers are stored **in your browser on this device only**. Clearing
  browser data deletes them.
* To have results recorded for your trainer, use the manual **inside the LMS**
  (see section 5).

## 4. Using manuals without internet

**Option A – open once, use offline (simplest)**

Open the manual once while connected. LiaScript keeps a copy in the browser,
so it can usually be reopened later on the same device without a connection.
Videos from YouTube and other external links still need internet.

> Please test this on the devices your school uses — offline behaviour can
> vary between browsers and settings.

**Option B – offline package (for schools with no connection)**

Each time a manual changes, the platform automatically builds offline
packages. To get them:

1. Open the repository on GitHub → **Actions** → latest **Export e-manuals** run.
2. Download the artifact **emanuals-web-offline**.
3. Copy the folder to a USB stick or the school's local server and open
   `index.html` in a browser.

## 5. Using manuals in RTB's LMS (Moodle)

Every manual is also exported as a **SCORM 1.2** package, which Moodle and
most other learning management systems can import. Quiz results then appear
in the LMS gradebook.

**For the LMS administrator**

1. Download the artifact **emanuals-scorm** from the latest **Export e-manuals** run on GitHub.
2. In the Moodle course: **Add an activity or resource → SCORM package**.
3. Upload the `.zip` file of the manual.
4. Save and test with a trainee account.

> These steps are for Moodle 4.x. Menu names may differ in other versions —
> check your LMS documentation.

## 6. Reporting a mistake

Found an error or something unclear? Tell your trainer, or report it directly:
repository → **Issues → New issue**. Name the manual, the chapter and the problem.

## Self-check

Your answers in a quiz are saved…

- [( )] on a central RTB server
- [(X)] in the browser on your own device (unless you use the LMS)
- [( )] in your email

Which mode is best for projecting a lesson on a screen?

- [( )] Textbook
- [(X)] Slides
- [( )] Settings
