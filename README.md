<div align="center">

<a href="https://github.com/Navesz/mootrics">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/abduction-phone-light.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/abduction-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/abduction-light.svg">
    <img src="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/abduction-dark.svg" width="100%" alt="Navesz's contribution graph as a pasture, visited by a UFO that beams up the cows">
  </picture>
</a>

<sub>My contribution graph has a UFO problem. <a href="https://navesz.github.io/mootrics/"><b>See what yours looks like</b></a></sub>

</div>

I build software that removes friction — usually a browser tab that replaces a spreadsheet, a
manual process, or a "we've always done it by hand" workflow. Most of it lives in TypeScript and
Next.js, with Node and Python doing the work underneath.

Nothing on this page is a widget. No badge services, no vendor cards, no trackers: a small
dependency-free tool I wrote, [mootrics](https://github.com/Navesz/mootrics), reads the GitHub
GraphQL API and draws every pixel you see here.

<!-- gen:snapshot -->
> **Live snapshot** · 1363 contributions in the last 365 days · 457 commits · 221 pull requests · 9 repositories touched in the last 90 days · current streak 1 days.
>
> Rendered 2026-12-23 22:51 UTC by [`tools/render`](tools/render) — every number and every pixel above comes from the GitHub GraphQL API, not from a third-party badge service.
<!-- /gen:snapshot -->

## Selected work

<!-- gen:work -->
**[mootrics](https://github.com/Navesz/mootrics)** — `JavaScript` · updated today  
Turns a GitHub contribution graph into a pasture where a UFO steals the cows. Animated SVGs for profile READMEs, drawn by a GitHub Action in your own repository. Zero runtime dependencies.

**[rebar](https://github.com/Navesz/rebar)** — `JavaScript` · 2 ★ · updated 3mo ago  
Repository checker and merge gate for projects written with AI agents. Audits any repository, scans versioned files for known prompt-injection signatures, and blocks the commit when a rule is ignored. Zero runtime dependencies.

**[OpenKartline](https://github.com/Navesz/openkartline)** — `TypeScript` · updated 7d ago  
Racing-line planner and lap-time estimator that runs in the browser. Draw or import a kart track, pick a class, and get a baseline line, braking points and an estimated lap time — a planning estimate, not a validated one.

**[OpenParts](https://github.com/Navesz/openparts)** — `Svelte` · updated 3mo ago  
Local-first parts interchange lab. Cross-reference automotive part numbers entirely in the browser, with no backend to depend on.

**[Constellation](https://github.com/Navesz/constellation)** — `TypeScript` · updated 3mo ago  
An observatory for public GitHub signals — profiles, achievements and activity, measured honestly instead of gamified.

**[Galegos](https://github.com/Navesz/Galegos)** — `TypeScript` · updated 4mo ago  
Digital menu that hands the finished order off to WhatsApp. Built for a real kitchen, so it had to survive real customers.
<!-- /gen:work -->

## Rhythm

<div align="center">

<a href="https://github.com/Navesz/mootrics">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/rhythm-phone-light.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/rhythm-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/rhythm-light.svg">
    <img src="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/rhythm-dark.svg" width="100%" alt="Weekly contribution activity across the last 52 weeks">
  </picture>
</a>

</div>

The same year in weekly totals. Consistency has a shape, and it is much easier to read as a
skyline than as a field of tiny squares.

## Stack

<div align="center">

<a href="https://github.com/Navesz/mootrics">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/herd-phone-light.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/herd-phone-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/herd-light.svg">
    <img src="https://raw.githubusercontent.com/Navesz/Navesz/mootrics/herd-dark.svg" width="100%" alt="Languages across public repositories as a herd of cows, one head for every 5% of the code">
  </picture>
</a>

</div>

Measured in bytes of code across public repositories — what I actually write, not a wall of logos
for things I once installed.

## Readable by machines, too

Profiles are increasingly consumed by software rather than people: agents summarising a candidate,
bots routing an issue, a model answering "who maintains this?". So this repository ships a
machine-readable layer alongside the human one.

- **[`llms.txt`](llms.txt)** — a plain-text brief following the [llms.txt](https://llmstxt.org)
  convention: who I am, what I build, what I am good at.
- **[`profile.json`](profile.json)** — the same information as structured data: stack shares,
  project summaries, live activity counters.

Both are regenerated every six hours, so an agent reading them never gets a stale answer.

<details>
<summary><b>How this profile renders itself</b></summary>

<br />

Two scheduled GitHub Actions run in this repository:

1. [mootrics](https://github.com/Navesz/mootrics) reads the contribution calendar and the language
   byte counts once a day and draws the three panels, each in dark, light and phone versions. They
   live on their own branch as a single commit, so they never clutter this history.
2. [`tools/render`](tools/render) runs every six hours and rewrites `llms.txt`, `profile.json` and
   the generated blocks in this README.
3. A fingerprint of the underlying data decides whether the text gets committed, so a quiet week
   costs next to nothing instead of four commits a day of timestamp churn.

No runtime dependencies and no external image services. If GitHub is up, this page is accurate.

```bash
GITHUB_TOKEN=$(gh auth token) node tools/render/render.mjs
```

</details>

---

<div align="center">

<sub>Open to conversations about front-end architecture, developer tooling and open source.<br />
Best first contact: open an issue or a discussion on any repository above.</sub>

</div>
