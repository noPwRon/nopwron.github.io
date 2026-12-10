# Claude brief — nopwron.github.io: retire Forge, add TouchDesigner
Date: Dec 9, 2026. From: Muse (coordinator) for Jeremy. Status: DRAFT ONLY. Do not publish. Do not merge to main. Do not deploy.

> Separate from F560. This is Jeremy's personal site repo only (noPwRon/nopwron.github.io). Do not touch the f560-project repo, Notion, or any F560 work.

## Repo
noPwRon/nopwron.github.io, branch main, last commit Oct 11, 2026 (274b124).
Live site is GitHub Pages from main. Any work goes on a draft branch, e.g. `draft/touchdesigner-dec2026`, and is shown to Jeremy for review before any merge.

## What Jeremy asked
- Review the live site and critique it.
- Start showing TouchDesigner work and his general foray into that area.
- Retire the Forge page; he is not making movement on it.
- Do not publish the page.

Full review: docs/website-review-2026-12-09.md (not in this branch; see review summary in this brief if needed)
Draft hub page (unpublished, for review): touchdesigner/touchdesigner.html (in this branch)

## Research applied Dec 9 — draft v2
Research into how TouchDesigner artists display work (report page: How TouchDesigner Artists Display Their Work) changed the draft hub to v2. Apply v2 as the base, do not revert to v1.
- Motion first: a Showreel section at the top, placeholder for a 34–60 s vertical cut, strongest 3 seconds first, no logo intro, music credited, honestly labelled screen recordings / rehearsals. No reel exists yet; leave the placeholder.
- All five project cards now use the same Helios format: eyebrow / title / 1–2 sentences / Type · Date · Tool · Format strip.
- Order changed: imageToPOP first, Hellportal second (most bookable), then Symmetric Chaos, Control panel, pixelCloud research.
- Control panel card now treats the panel screenshot as the project itself, with a driving video.
- pixelCloud card now uses the Okamirufu ORIGINS #01 model: one-paragraph network explanation, labelled Research.
- New Appearances log (Foundation 560 2026–present; Hellportal projector test Oct 2026, Alix Goolden Hall, labelled test). Do not invent more gigs.
- New Book Live Visuals block: "Got a show, a night or a launch in Victoria? Send the date, the venue, and a link to the music." Based in Victoria, BC, Victoria / Vancouver / PNW. No rates published.
- Skipped, per research: interactive web demo, rates page, Patreon / Skool, ArtStation.
- Instagram is the feed, the site is the home. That is strategy, not page content; do not add an Instagram feed to the page.

## Scope — do this, nothing else
1. You are already on draft branch `draft/touchdesigner-dec2026`, created from main (274b124, Oct 11, 2026). Work on this branch only.
2. `touchdesigner/touchdesigner.html` is already in this branch as a v2 draft. Refine it in place, in the shared site template: tokens.css + base.css + page-discipline.css, stars.js, HUD bar, scanlines, same footer-nav pattern as engineering.html. No new CSS file unless the shared template cannot do it. No inline <style> block. No new JS unless needed.
3. Home page index.html: replace the Forge card with a Live Visuals / TouchDesigner card in the same 4-card layout. Copy: "Live visuals and projection in TouchDesigner. Image-to-particle clouds, parametric chaos, fire projection." Link to ./touchdesigner/touchdesigner.html. Keep Engineering, Hospitality, Lab cards unchanged.
4. Retire Forge: delete forge/forge.html. Remove Forge links from index.html, engineering/engineering.html footer, hospitality/hospitality.html footer, lab/lab.html footer. Leave assets/css/page-forge.css in place on the draft branch unless it is provably unused elsewhere; note it in the handoff if you remove it. Git history keeps the Forge page.
5. Engineering page: under the Foundation 560 role (first timeline item), add one line linking to the new hub: "TouchDesigner work: ../touchdesigner/touchdesigner.html". No other Engineering changes. Do not touch the resume PDF.
6. Do NOT add images, video, or screenshots. Every project in the draft has a `<!-- VISUAL NEEDED -->` comment. Leave those comments in place. Do not substitute stock images, source photos, or renders that do not exist.
7. Do NOT merge, do NOT deploy, do NOT touch main. Report back with the branch name, the files changed, and a link to view the draft branch files.

## Content — use exactly what is in the draft
Projects, in order, with the statuses as written:
- imageToPOP — script built, .toe not yet built. 130-line Text DAT script, image to POP particle cloud over background plate. Hubble/Webb sources.
- Symmetric Chaos + Lorenz — Nov 2026, script built, untested in live TD. Math verified offline.
- Hellportal — Oct 2026, footage ready. Full-frame fire loop, 1920x1080, 44s.
- Control panel + output window — Nov 2026, method. Two windows, one source of truth, one action path.
- pixelCloud + timeline visualisation — Sep 2026, research only.
- In the works: Interactive Tarot (proposal), Experience Dusk Feb 2027 (research), epiDraw (Python Fourier epicycles, github.com/noPwRon/epiDraw).

Do not invent project dates, venues, clients, or results. Do not upgrade a status (e.g. do not call imageToPOP "complete" or symchaos "tested"). Do not present a source photo as a render. If a fact in the draft conflicts with the repo, stop and say so in the handoff instead of guessing.

## How Claude should hand back
- Branch name and commit list.
- Files changed, one line each.
- Anything that did not fit the shared template, and why.
- Confirmation that main was not touched and nothing was deployed.
- Open questions for Jeremy, especially: which visuals to supply first (imageToPOP still, symchaos recording, hellportal projector-test still).
