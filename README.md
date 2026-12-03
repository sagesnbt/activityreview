# Building Your AI Toolkit: Activity Review

Course directors and faculty use this form to rate the proposed activities for the course, comment on them, suggest improvements or replacements, and sign up to own or help develop an activity.

- Course: Building Your AI Toolkit, April 7, 2027, FIVE Labs, Las Vegas
- Responses go to Formspree: `https://formspree.io/f/mgaywygk`

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole form: page, styles and script in one file |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without running Jekyll |
| `README.md` | This file |

## Deploy on GitHub Pages

1. Create a new repository on GitHub, for example `ai-toolkit-activity-review`. It can be public or private, but Pages on a private repository needs a paid GitHub plan.
2. Upload the contents of this folder to the root of the repository:
   - **In the browser:** *Add file → Upload files*, drag in `index.html`, `README.md` and `.nojekyll`, then commit. (If your computer hides `.nojekyll`, the site still works without it.)
   - **From the command line:**
     ```bash
     cd ai-toolkit-activity-review
     git init
     git add .
     git commit -m "Activity review form"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/ai-toolkit-activity-review.git
     git push -u origin main
     ```
3. In the repository, open **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, then choose **main** and **/ (root)**, and click **Save**.
4. After a minute or two the site will be live at:
   `https://YOUR-USERNAME.github.io/ai-toolkit-activity-review/`

## Before sharing the link

1. **Send a test response** from the live GitHub Pages URL and confirm it shows up in your Formspree dashboard.
2. If the test fails, check your Formspree form settings:
   - **reCAPTCHA:** the form sends its data in the background (AJAX). If Formspree's reCAPTCHA is on, those submissions can be rejected, so turn it off for this form. The form has a hidden spam trap of its own (`_gotcha`).
   - **Restrict to domain:** if you use it, add `YOUR-USERNAME.github.io`.
3. Check your plan's monthly submission limit against the number of reviewers.

## Changing the form

Everything lives in `index.html`.

- **Endpoint:** change `const ENDPOINT = "https://formspree.io/f/mgaywygk";` near the top of the `<script>`.
- **Activities:** edit the `ACTS` array. Each entry has:
  - `id`: unique key, used in field names
  - `g`: section (`ap`, `bu`, `abank`, `joint`, `bbank`)
  - `sub`: optional subheading within a section
  - `ref`: the label shown and sent, such as `AP-1` or `#07`
  - `time`, `tag`, `title`, `meta` (optional) and `d` (description)
- **Sections:** edit the `GROUPS` array.
- **Rating labels:** edit `RLAB`.
- **Involvement options:** edit `INV`.
- **Draft key:** answers are saved in each reviewer's browser under the key in `STORE`. Change that key if you make big changes to the activity list after people have started, so old drafts aren't restored into the new form.

Committing a change to `main` redeploys the site automatically.

## What each submission contains

Only the activities a reviewer filled in are sent. Each submission includes:

- `name`, `email`, `role`, and the preferred schedule format with any comments
- For each activity the reviewer filled in, fields named `<ref> <title> | Rating`, `| Comments`, `| Involvement`, `| Improvement`, `| Optional expansion`, `| Replace with` and `| New replacement idea`
- `New activity N | …` fields for any new activities the reviewer proposed
- `Rating summary` and `Ownership and volunteering`: plain-text overviews
- `Structured data (JSON)`: every activity's answers in one JSON object, for combining reviews

To compile results, export a CSV from the Formspree dashboard and combine the `Structured data (JSON)` column across submissions.
