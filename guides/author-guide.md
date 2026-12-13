<!--
author:   RTB E-Manuals Programme
email:    emanuals@example.org
version:  0.1.0
language: en
narrator: UK English Female

comment:  How to write, preview and submit an RTB TVET e-manual with LiaScript and GitHub.
-->

# Author Guide

This guide is for **consultants, instructional designers and TVET teachers**
who write trainer and trainee e-manuals for the platform.

**You will learn to:**

1. Set up the tools (free, ~20 minutes)
2. Write a manual in LiaScript Markdown
3. Add interactivity: quizzes, animations, narration, media
4. Submit your manual for review through GitHub

## 1. Tools

| Tool | What it is for | Where |
| ---- | -------------- | ----- |
| **LiaScript LiveEditor** | Write and preview in the browser — nothing to install | https://liascript.github.io/LiveEditor/ |
| **VS Code** | Offline editor for larger manuals | https://code.visualstudio.com/Download |
| **LiaScript-Preview** (VS Code extension) | Live preview inside VS Code | https://marketplace.visualstudio.com/items?itemName=LiaScript.liascript-preview |
| **LiaScript-Snippets** (VS Code extension) | Shortcuts for quizzes, tables, etc. | https://marketplace.visualstudio.com/items?itemName=LiaScript.liascript-snippets |
| **GitHub account** | To submit and version your work | https://github.com |
| **LiaScript documentation** | Full reference | https://liascript.github.io/course/?https://raw.githubusercontent.com/liaScript/docs/master/README.md |

> 💡 New to Git? Start with the LiveEditor and upload your file through the
> GitHub website (**Add file → Upload files**). You can learn Git later.

## 2. Start from a template

1. Open `templates/trainee-manual-template.md` and `templates/trainer-manual-template.md`.
2. Copy them into a new folder:

   ``` text
   manuals/<trade>/<module-short-name>/trainee.md
   manuals/<trade>/<module-short-name>/trainer.md
   manuals/<trade>/<module-short-name>/media/
   ```

3. Use **lowercase names with hyphens**, e.g. `manuals/plumbing/pipe-joining/`.
4. Fill in the header (between `<!--` and `-->`): author, version, module code.

**Structure rules**

* `#` = manual title (only one per file)
* `##` = learning unit (becomes a chapter in the menu)
* `###` = topic, activity or self-check inside a unit
* Follow the learning units and outcomes **exactly as in the RTB curriculum**.

## 3. LiaScript essentials

Everything below is normal Markdown plus a few LiaScript additions.
Each example shows the **code** and then the **result**.

### Text, tables, boxes

``` markdown
**bold**, *italic*, `code`

> ⚠️ **Safety:** Always switch off the supply before work.

| Tool        | Use            |
| ----------- | -------------- |
| Multimeter  | Measure voltage |
```

**bold**, *italic*, `code`

> ⚠️ **Safety:** Always switch off the supply before work.

| Tool        | Use            |
| ----------- | -------------- |
| Multimeter  | Measure voltage |

### Quizzes

``` markdown
Which tool measures voltage?

- [( )] Hammer
- [(X)] Multimeter
- [( )] Spirit level

Select all personal protective equipment:

- [[X]] Safety glasses
- [[ ]] Mobile phone
- [[X]] Insulated gloves

What is the unit of electric current?

[[ampere]]
```

Which tool measures voltage?

- [( )] Hammer
- [(X)] Multimeter
- [( )] Spirit level

Select all personal protective equipment:

- [[X]] Safety glasses
- [[ ]] Mobile phone
- [[X]] Insulated gloves

What is the unit of electric current?

[[ampere]]

> Add an explanation after a quiz by putting it between two lines of `*` (see
> the templates). Text answers are case-insensitive by default, but check the
> LiaScript documentation if you need several accepted answers.

### Step-by-step reveal (animations)

``` markdown
{{1}}
First, switch off the supply.

{{2}}
Then, lock and tag the isolator.
```

{{1}}
First, switch off the supply.

{{2}}
Then, lock and tag the isolator.

### Narration (read aloud)

Put a narrator comment under a block. In presentation mode it is read aloud.

``` markdown
    --{{1}}--
Now we isolate the circuit before touching any conductor.
```

    --{{1}}--
Now we isolate the circuit before touching any conductor.

> I'm not certain a Kinyarwanda text-to-speech voice is available in
> LiaScript's narrator — please test it. Until then, keep narration in English
> or French and provide Kinyarwanda through the glossary and translations.

### Media

``` markdown
![Alt text describing the image](media/photo.jpg)

!?[Video title](https://www.youtube.com/watch?v=VIDEO-ID)

?[Audio title](media/audio.mp3)
```

### Diagrams without image files

ASCII diagrams are tiny, work on slow connections and are easy to edit:

```` markdown
```ascii
  Supply ---> [ Isolator ] ---> [ Breaker ] ---> Load
```
````

```ascii
  Supply ---> [ Isolator ] ---> [ Breaker ] ---> Load
```

## 4. Writing standards

**Content**

* Align every section to a **learning outcome** of the curriculum.
* Use **plain language**: short sentences, one idea per paragraph.
* Define each technical term the first time and add it to the **glossary**,
  with the Kinyarwanda term where one exists.
* Include **Rwandan workplace examples**, tools and materials trainees will
  actually find in local workshops and companies.
* Every learning unit ends with a **self-check**; every self-check answer
  appears in the trainer manual's **answer key**.

**Low bandwidth and low-end devices**

* Compress images (aim for well under 200 KB each; use `.jpg` for photos).
* Prefer ASCII diagrams and tables over heavy images where possible.
* Link videos instead of uploading video files to the repository.
* Test the manual on a **smartphone** before submitting.

**Accessibility**

* Every image needs meaningful alt text: `![Trainee wearing safety glasses](…)`.
* Do not use colour alone to carry meaning.

**Sources and copyright**

* Use only material you have the right to publish under the platform licence
  (CC BY-SA 4.0, subject to RTB confirmation).
* Only list references that exist and that you have checked yourself.
* When adapting an existing manual from another country (localisation), get
  written permission first and credit the source.

## 5. Submitting your manual

```ascii
 1. Fork / branch      2. Write & preview      3. Pull request      4. Review          5. Merge
 +-------------+      +----------------+      +--------------+     +-------------+    +-----------+
 | copy of the | ---> | edit .md files | ---> | "please      | --> | RTB + expert| -> | published |
 | repository  |      | LiveEditor/VS  |      |  review"     |     | checklist   |    | + SCORM   |
 +-------------+      +----------------+      +--------------+     +-------------+    +-----------+
```

**On the GitHub website**

1. Open the repository → **Fork** (or create a branch if you are a team member).
2. Navigate to your module folder → **Add file → Upload files** (or edit online).
3. Write a short description, e.g. *“Trainee manual LU1–LU2, plumbing pipe joining”*.
4. Click **Propose changes → Create pull request**.
5. Reviewers comment line by line; update the same pull request until approved.

**Version numbers** (in the header)

| Change | Example |
| ------ | ------- |
| Correction of typos | 1.0.0 → 1.0.1 |
| New section or activity | 1.0.1 → 1.1.0 |
| Re-validated after curriculum revision | 1.1.0 → 2.0.0 |

## Self-check

Where do you put a new trainee manual for the module “Pipe joining” in the trade “Plumbing”?

- [( )] `templates/pipe-joining.md`
- [(X)] `manuals/plumbing/pipe-joining/trainee.md`
- [( )] `README.md`

Which heading level creates a learning unit (a chapter in the menu)?

- [( )] `#`
- [(X)] `##`
- [( )] `###`

What must every self-check in the trainee manual have in the trainer manual?

- [( )] A video
- [(X)] An answer key
- [( )] A narration
