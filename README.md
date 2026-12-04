# Building Your AI Toolkit: Activity Review

Course directors and faculty use this form to:

- rate the core activities for the course and suggest replacements or modifications
- set a priority for the optional "going deeper" exercises
- say which platforms and tools are needed on the day
- sign up to own, co-develop or help with an activity

- Course: Building Your AI Toolkit, April 7, 2027, FIVE Labs, Las Vegas
- Responses go to Formspree: `https://formspree.io/f/mgaywygk`

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole form: page, styles and script in one file |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without running Jekyll |
| `README.md` | This file |

## How reviewers answer

**Core activities** (every activity not listed in `EXTRA_IDS`) use a 1–3 rating:

| Rating | Meaning | What appears below the rating |
|---|---|---|
| 1 | Remove / replace | **Suggested replacement**: an activity-bank item, or "A new activity" with a description box |
| 2 | Include with modification | **Describe the modification** |
| 3 | Definitely include | Nothing extra |

If a reviewer switches ratings, text already typed in the hidden box is kept, but only the fields that match the final rating are sent. If an activity is rated 1 with no replacement, or 2 with no modification, the first press of Submit lists those activities with links to each one. A second press sends the form anyway.

**Going deeper extras** are optional exercises for faster participants during the course, or for independent work afterwards. They aren't rated 1–3. Instead they get a priority:

- Not needed
- Keep as an optional extra
- Give more importance (feature the exercise in the course materials or give it dedicated time)

Each extra also asks which skill from the course it builds on.

**Every activity**, core or extra, also has a comment box, a "My involvement" dropdown (owner / lead developer, co-developer, volunteer to assist) and an optional-expansion field.

**Platforms and tools needed on the day.** For each platform, reviewers choose:

- **Need:** Must have, Nice to have, Not needed or Not sure
- **Track:** Applied AI, AI for Builders or Both
- **Notes:** one line

Reviewers can add other platforms with **+ Add another platform**.

## Deploy on GitHub Pages

1. Upload `index.html`, `README.md` and `.nojekyll` to the root of the repository. If you're updating the existing repository, replace the old files.
2. **Settings → Pages → Deploy from a branch → main → / (root) → Save.** You only need to do this once.
3. The site is served at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`. Each commit to `main` redeploys it within a minute or two.

## Before sharing the link

1. **Send a test response** from the live URL and confirm it shows up in Formspree.
2. If the test fails, check your Formspree form settings:
   - **reCAPTCHA:** turn it off for this form, because it can reject the background (AJAX) submissions this form sends. The form has its own hidden spam trap (`_gotcha`).
   - **Restrict to domain:** if you use it, add `YOUR-USERNAME.github.io`.
3. Check your plan's monthly submission limit against the number of reviewers.

## Changing the form

Everything lives in the `<script>` at the bottom of `index.html`.

| Constant | What it controls |
|---|---|
| `ENDPOINT` | The Formspree URL |
| `ACTS` | The activities. Fields: `id` (unique key), `g` (section: `ap`, `bu`, `abank`, `joint`, `bbank`), `sub` (optional subheading), `ref` (label shown and sent, e.g. `AP-1`, `#07`), `time`, `tag`, `title`, `meta` (optional), `d` (description) |
| `EXTRA_IDS` | Which activity `id`s are going-deeper extras. Currently `AP1A`, `BU2A`, `05`, `14`, `15`. Move an `id` in or out of this list to switch an activity between the two scales |
| `PLATFORMS` | The starting list of platforms |
| `NEED`, `TRACKS` | The choices offered for each platform |
| `GROUPS` | Section titles and notes |
| `RLAB` | Labels for the 1–3 rating |
| `GDLAB` | Labels and symbols for the going-deeper scale |
| `INV` | Involvement options |
| `STORE` | The browser key used for saved drafts. Currently `aitoolkit-activity-review-v3`. Change it after big edits to the activities or scales, so old drafts aren't loaded into the new form |

Saved drafts depend on field names, so changing an activity's `id` or a platform's position in `PLATFORMS` means saved answers for that item won't come back.

## What each submission contains

Only the items a reviewer filled in are sent.

- **About the reviewer:** `name`, `email`, `role`, `Preferred schedule format`, `Schedule format comments`
- **Platforms:** `Platform | <name> | Need`, `| Track` and `| Notes`, plus `Platforms summary`, which lists the platforms under each level of need
- **Core activities:** `<ref> <title> | Rating`, `| Replacement` (rating 1), `| New replacement idea` (rating 1 with "A new activity"), `| Modification` (rating 2)
- **Extras:** `<ref> <title> | Going deeper priority` and `| Builds on skill`
- **Any activity:** `| Comments`, `| Involvement`, `| Optional expansion`
- **New activities:** `New activity N | Title`, `| Track`, `| Length`, `| Description`, `| Replaces`, `| Involvement`
- **Overviews:**
  - `Activities rated` and `Extras prioritized`: counts
  - `Rating summary` and `Going deeper summary`
  - `Ownership and volunteering`
  - `Overall comments`
- **`Structured data (JSON)`:** `{activities, new_activities, platforms}`. Every activity has `type` set to `"core"` or `"extra"`. Core activities have `rating`, `replacement`, `new_replacement` and `modification`; extras have `priority` and `builds_on`; all have `comment`, `involvement` and `expansion`.

To compile results, export a CSV from the Formspree dashboard and combine the `Structured data (JSON)` column across submissions.
