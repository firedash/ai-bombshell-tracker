# AI Bombshell Tracker

A one-page static tracker of big AI claims, each marked with a status and its sources. There is no build step.

- `docs/index.html` is the page. It reads `docs/claims.json` and renders it.
- `docs/claims.json` holds every claim. Edit this file to add or change entries.
- `docs/og.png` is the share image.

## An entry in `claims.json`

| Field | What it holds |
|---|---|
| `id` | Short, permanent slug. It is the link anchor, so never rename it. |
| `title` | The claim as a headline. |
| `claim` | The claim in one sentence. |
| `who`, `date`, `topic` | Who made it, the date it was made (`YYYY-MM-DD`), and one topic word. |
| `status` | One of the six statuses below. |
| `verdict` | Two or three plain sentences on what holds up and what does not. |
| `caveats` | Short points a reader should keep in mind. |
| `pushback` | Notable criticism: `who`, `said`, `url`. Listed whatever the status. |
| `sources` | `label` and `url`. Primary sources first. |
| `history` | Dated events, each with the status after that event and a note. The last one must match `status`. |

Also update the top-level `updated` date when the news is re-checked.

## Statuses and the evidence bar

| Key | Shown as | Bar |
|---|---|---|
| `substantiated` | Substantiated | Evidence anyone can inspect, plus at least one independent confirmation. |
| `overstated` | Overstated | Something real exists, but the headline version goes beyond the evidence. |
| `review` | Under review | Evidence is published, and nobody independent has confirmed it yet. |
| `unverified` | Unverified | Rumour, or the claimant's word only. Nothing published that others can check. |
| `disputed` | Disputed | Named experts have published specific objections, and it is unresolved. |
| `debunked` | Debunked or retracted | A credible named source has shown a specific error, or the claimant withdrew it. |

Mockery alone never changes a status. Only evidence does.

A claim is listed when it comes from a lab, an executive or a known researcher, or is a viral rumour, and at least two major outlets have covered it. Predictions are left out.

## What updates by itself

A scheduled job re-checks the news every 6 hours.

- It pushes straight to `main`: new entries (never starting as `substantiated` or `debunked`), new timeline notes, sources and pushback on existing entries, dead-link fixes, and the `updated` date.
- It also pushes a change of status to `overstated`, `disputed`, `review` or `unverified`, with the sources that justify it.
- It does **not** push a change of status to `substantiated` or `debunked`. It puts that change on a branch named `verdict/<id>-<date>` and opens a pull request, or reports the branch if it cannot open one. A person merges it.

## Rules for edits

- Every factual statement keeps a source, and the source has been opened and read, not only found in a search.
- If a source could not be opened, leave the statement out.
- Name critics only with a link to what they said.
- No Anthropic or Claude branding in the name, domain or logo. The page does say that entries are drafted by Claude, and that stays.
- Never rename an `id`.

## Analytics

Sign up at goatcounter.com, then set `GOATCOUNTER_CODE` near the top of the script in `docs/index.html` to your site code. GoatCounter sets no cookies. Nothing loads while the code is empty.

## Deploy

GitHub Pages: in the repository, open Settings, then Pages, choose "Deploy from a branch", branch `main`, folder `/docs`. If you move to a custom domain, update `og:url` and `og:image` in `docs/index.html`.

## Preview locally

```bash
python3 -m http.server 8000 --directory docs
```
