# Current state

As of 2026-12-01.

## What this repo is

The AI Environmental Footprint Explorer: one self-contained page (`index.html`, HTML, CSS and
JavaScript inline, no libraries, no build step). It moved here from
[aquistbe/DSPH-Faculty-and-Staff-AI-Training](https://github.com/aquistbe/DSPH-Faculty-and-Staff-AI-Training)
on 2026-11-30, with its git history.

- Live site: https://aquistbe.github.io/ai-footprint-explorer/
- GitHub Pages: served from `main`, root folder. `.nojekyll` is present. A push to `main` publishes
  within about a minute.
- Local copy: `~/code/ai-footprint-explorer`

## Files

| File | Purpose |
|---|---|
| `index.html` | The Explorer |
| `CHANGELOG.md` | Every substantive figure change: old value, new value, source, why |
| `README.md` | Description, live link, "Figures last checked" date, full source list, how to cite |
| `CITATION.cff` | Citation metadata (type software, no DOI) |
| `LICENSE` | CC BY 4.0 |
| `CURRENT_STATE.md`, `NEXT_SESSION.md` | These handover notes |

## Figures

- Last checked: **2026-10-27**. Page "prepared" date: 2026-10-15.
- The last content changes were the 2026-10-27 entries in CHANGELOG.md (the laptop-on-both-sides
  correction, the full source check, and the "Data centers: how much of it is AI?" module).
- Open questions logged in CHANGELOG.md under "Not resolved" (2026-10-27): the OpenAI DevDay
  "1.2 billion weekly users" figure, the NBER w34255 daily-message figure, Google's 10.9 billion
  gallons (+34%), and the mismatch in Epoch's August snapshot.

## History

- 13 commits on `main` before these notes were added: the 11 Explorer commits from the DSPH repo (rewritten by git-filter-repo, so
  their IDs differ from the DSPH ones and they carry no signatures), the setup commit, and one
  commit pointing the colophon's changelog link here.
- Commits made here are SSH-signed and show as Verified on GitHub.

## Link to the DSPH workshop site

- The Explorer is used in the DSPH workshop's Environmental Sustainability track:
  https://aquistbe.github.io/DSPH-Faculty-and-Staff-AI-Training/tracks/environmental-sustainability.html
- DSPH PR #1 (merged): the old page `interactive/ai-footprint-explorer.html` is now a redirect stub
  to the live site here, all `.qmd` links use the new URL, and the DSPH CHANGELOG has a move entry
  saying later figure changes are logged here.
- DSPH PR #2 (**open**, awaiting review):
  https://github.com/aquistbe/DSPH-Faculty-and-Staff-AI-Training/pull/2 points the Resources page's
  "changelog" link to this repo's CHANGELOG.
- The DSPH CHANGELOG keeps the history up to the move and gets no further Explorer entries.

## Local setup

- Commits are signed with the SSH key in 1Password (`…NT0XdfrsdZi+`), registered on GitHub as a
  signing key. 1Password must be unlocked to commit or push.
- The remote is SSH (`git@github.com:aquistbe/ai-footprint-explorer.git`).
- No tooling is needed to build this repo. To preview, open `index.html` in a browser.
- Quarto (for the DSPH site only): 1.11.9 at `~/.local/bin/quarto`; Positron also bundles 1.10.18,
  the version the DSPH `docs/` was last rendered with.
