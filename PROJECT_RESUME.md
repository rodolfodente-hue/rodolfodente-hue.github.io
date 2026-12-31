# Project resume

Next action: None pending; change content in the mock and rebuild.

Last update: 2026-12-31, Claude Code (six toolpath simulation videos in one style, home reel rebuilt from them).

## Status

- 2026-12-31 (Claude Code): the other five toolpath videos (Face and Turn, Simple Cylinder, OD & ID Taper, C-Clamp End, Reamed Cube) and the home reel replaced by new recordings in the same style as the Milled Step Bar. Built from the mock and published.
- 2026-12-31 (Claude Code): Milled Step Bar panel has its toolpath simulation video (`img/cam-step-bar.mp4`). Built from the mock and published.
- 2026-12-31 (Claude Code): General Manager title on Experience is the same size as the other jobs. Built from the mock and published.
- 2026-12-30 (Claude Code): Air Traffic Controller and Mechanical Engineer Intern removed from Experience; Skills page links to projects only (all "Jobs" lines removed, intro reworded). Built from the mock and published (f520eac).
- 2026-12-21 (Claude Code): OSHA 10-Hour General Industry (Manufacturing) certificate added (`cert/osha-10-general-industry.pdf`, CareerSafe, Dec 21, 2026); the Education OSHA row now links to it. Subtitle "CareerSafe" (Rodolfo). Built from the mock.
- 2026-12-20 (Claude Code): Simple Cylinder panel has the new Haas program (`prog/simple-cylinder.nc`) and simulation video; drawings RS-2002, RS-2003 and RS-2006 replaced after a layout fix (no overlapping dimensions or datums). Built from the mock and published (5e6c8e8).
- 2026-12-18, evening (Claude Code): 13th work sample "Plastic Pump Cover Redesign" (`#p-pump`) built from the mock and published (site aae9967); details in the work-samples repo's CHANGELOG.
- 2026-12-18 (Claude Code): all 12 work sample pages rebuilt to the page standard (bold capability intro, three-item fact list, no story/KPI/pills, Results with plain Type column, four Engineering takeaways, " | " footer); work cards show picture, category box, title, skill boxes; badges removed site-wide; Work Samples header "Engineering work samples"; course/school/training labels removed from pages, Skills page and part popups; home video caption rewritten. Last site commit 1358755.
- Live at https://rodolfosilva.engineer (custom domain, HTTPS enforced). The old
  `rodolfodente-hue.github.io` addresses redirect to it.
- The portfolio at the site root is built from the private mock (v15 plus later
  edits) by a build script kept with the private work-samples project. Do not
  edit `index.html`, `img/`, `pdf/` or `prog/` here by hand: change the mock and
  rebuild, or the next build overwrites the edit.
- 2026-11-15: C-Clamp End added as the sixth CAM-programmed part (program,
  toolpath video, details panel), built from the mock.
- 2026-11-16: OD & ID Taper (RS-2003) updated from the mock: revised 10-operation
  program, new drawing (circular runout to ASME Y14.5-2018), toolpath video as
  Video 5 and in its panel, rewritten panel with a program review. The panel
  says the part was machined on a manual lathe and the CNC program is programmed and
  simulated in SolidWorks CAM; no measured values are shown. The video grid centers a fifth video under
  the 2x2.
- 2026-11-16: Face and Turn (RS-2001) and Simple Cylinder (RS-2002) drawings
  updated from the mock: new Rev A sheets and PDFs to ASME Y14.5-2018 and new
  drawing captions in their panels.
- 2026-11-16: C-Clamp End drawing RS-2004 Rev B: counterbore callout with position
  tolerance, hole limits .195/.189 with datum A, hidden-line profile; panel text
  and caption updated, built from the mock.
- 2026-11-17: milling drawings RS-2005..2009 replaced by the ASME Y14.5-2018
  versions (PDFs and drawing images); Milled Step Bar text now says two reamed
  holes and the T-Slot Nut panel says profile of a surface .005, built from the mock.
  The drawing image and PDF links carry `?v=2` so browsers fetch the new files
  instead of cached copies (commit `8904d2b`).
- 2026-11-17: toolpath videos moved into each part's details panel, under the
  drawing; the separate video grid on the machining page is removed (commit
  `c236646`). Part counts ("9 parts, 6 programmed" and similar) removed from the
  site on Rodolfo's instruction (commit `5ab6b30`). Both built from the mock.
- 2026-11-17: site review published (built from the work-samples branch
  `site-review-2026-11`): headline "Mechanical Engineer | Manufacturing & Quality
  Engineering", role tags on the Work cards, a KPI row and a "Skills and tools"
  footer on all 11 case studies, the unsupported Defect Tracking "Every case" result
  removed, Production Line Flow stations numbered S1-S13 and the defect reason cards
  lettered A-H (no shop names). `.gitattributes` marks PDFs binary.
- 2026-11-21: machining wording fixed from the mock: CAM programs are
  modeled and simulated only (not run on a machine); on the Haas Rodolfo does the
  setups and runs the school's programs.
- 2026-11-21: "Break-Time Standardization" renamed "Production Interruption Loss
  Analysis" (method first: interruption log, Pareto, team choice; Pareto is its
  Fig. 1). The loss-by-cause chart removed from Production Line Flow, whose figures
  are now Fig. 2-5. Built from the mock (commit `7ee196f`); checked live.
- 2026-11-18: `AGENTS.md` points agents to the private work-samples project for
  page sources (commit `60b09d3`). Repo cleanup: `.gitattributes` keeps `.nc`
  programs at LF so they no longer show as modified, and `.gitignore` keeps
  private copies out of the public site.
- 2026-11-18: Experience page: job entries no longer link to case studies (so no
  employer is tied to a published sample there), and two bullets under the first
  job are reworded (interruption Pareto; visual management standard). Built from
  the mock.
- 2026-12-01: "Résumé" spelled "Resume" site-wide; the Resume page has a
  "Recommended books" row (three Amazon affiliate covers, hotlinked from Amazon,
  with the Associates disclosure). Built from the mock.
- 2026-12-02: Education page certificate renamed "Machinist Foundational Program"
  (certificate of participation; no date, on Rodolfo's request), as on the certificate. It had
  been edited here by hand; the edit was moved into the mock and the site rebuilt.
  Local certificate copies that sat untracked in this folder were moved out of
  the repo.
- 2026-12-05: SolidWorks CAM programs updated from the reviewed CAM files, built from
  the mock: six `prog/*.nc` replaced (Face and Turn, OD & ID Taper, C-Clamp End,
  Reamed Cube Setup 1, Milled Step Bar Setups 1 and 2; Reamed Cube Setup 2 was
  unchanged). Panels updated: Haas posts (HAAS_ST20 lathe, HAAS_VF3 mill), fixed RPM
  on Face and Turn and C-Clamp End, C-Clamp End program zero on the front face,
  Reamed Cube offsets G54/G56/G57 and G83 peck drilling, Milled Step Bar setups
  corrected and a program review added. Programs remain programmed and simulated only.
  Face and Turn toolpath video and poster replaced by the new recording (`?v=2`).
- 2026-12-05: the 9 machining part cards re-rendered from the SolidWorks models (same view
  and framing, realistic metal, 960x720; `img/mfg-*.jpg?v=2`); Simple Cylinder card uses its
  model render; Milled Step Bar card tagged "simulated". Built from the mock.
- 2026-12-05: Work Samples cards rewritten in STAR form (Situation, Task, Action, Result)
  and their sketches redrawn in 3D (isometric SVG, white background); the home page's
  featured cards use the same text and sketches. Built from the mock.
- 2026-12-05: the "Professional" and "Academic" filter buttons removed from the Work
  Samples page; card badges unchanged. Built from the mock.
- 2026-12-05: home Machined Parts card uses the Work Samples sketch; Face and Turn video cut
  at 7 s (`?v=3`); new home hero video `img/home-reel.mp4` (five CAM clips, then the GD&T
  Handbook cover); new work sample "The Machinist GD&T Handbook" (`#p-book`, case study 12
  of 12, also a fourth home card), told as an engineering story with no Amazon link. Built
  from the mock.
- 2026-12-07: Reamed Cube panel and card moved to the one-program code (three setups, M00 between
  them, G54/G55/G56); `prog/reamed-cube.nc` replaces the two setup programs. Milled Step Bar moved to its
  one-program code the same evening (two setups, M00 before Setup 2, G54/G55, seven tools, CAM machine
  time 10:37) after its Fix Sheet cleared the MUST FIX; `prog/milled-step-bar.nc` replaces its two
  setup programs. Both built from the mock, tested locally.
- 2026-12-09: Reamed Cube toolpath video replaced by the new one-program recording (all three setups,
  `?v=2`, new caption); the home reel's cube clip rebuilt from it. Built from the mock.
- 2026-12-18: Education page trimmed on Rodolfo's request: M.S. title now "M.S. Engineering
  Management, Design & Manufacturing Concentration" (home list too), "in progress" dropped; card
  subtitles cut to the school name (UCAM, UNILESTE, North Shore Community College, Essex North Shore
  Agricultural & Technical School; "Danvers, MA", hours and topic lists removed); D&M certificate card
  titled "Design and Manufacturing"; Six Sigma Black Belt shows Kennesaw State University and
  Construction Management shows Columbia University. Built from the mock (commits `4235d7b`, `43b6528`).
- `cert/` holds the certificate and diploma copies linked from the Education page.
- `job-bot/` holds the two pages required by Google's app settings.

## Open tasks

- The domain renews at a high price; decide before it expires whether to keep it,
  move it to another registrar, or change domain. Auto-renew is off. Rodolfo
  deferred this on 2026-11-15; a one-time Claude Code routine emails him a
  reminder on 2027-09-15.

## Done

- 2026-11-15: the résumé request email (domain address, forwarded to Rodolfo's
  inbox) was tested and works.
