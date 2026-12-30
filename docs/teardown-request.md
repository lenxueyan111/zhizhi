# Teardown request: our Episode 1 vs. the reference format

We are asking the community to tear down our finished Episode 1 against the
reference format we studied, and to propose concrete optimizations.

## Our finished product (included in this repo)

- **File:** [`media/ep1-why-ai-makes-things-up-180s.mp4`](../media/ep1-why-ai-makes-things-up-180s.mp4)
- **Title:** "Why does AI confidently make things up?" (《AI为什么会一本正经地胡说八道？》)
- **Specs:** 180.125s, 26 shots, landscape, single-layer black-bar white subtitles,
  source label top-right on the real-page shot. Visual review and a human
  listen-through passed. This is the subtitle-corrected candidate publish version.
- **Status:** publish-ready but **held** — account name / avatar / platform /
  AI-generated-content declaration are still undecided. It has not been uploaded
  to any video platform. Sharing it here is for teardown feedback only.

## The reference creator (link/description only — no re-upload)

Our format reference is **咔哒阿柠 (Kada Aning)**, an AI-explainer creator on
Douyin. We studied her pinned video and episodes 14 and 28 frame by frame.

- We do **not** include her videos, copy, images, or voice in this repo — that
  material is hers. Please watch her originals on Douyin (search: 咔哒阿柠)
  to compare.
- What we copied is **structure only**: 1024×576 landscape, host occupying
  15–35% of frame width, diagram-led chapters, top segmented chapter bar,
  bottom black-bar subtitles, all hard cuts, differential stills + expression
  swaps + element pop-ins, 8–10s pain-point opening, core chapter mid-video,
  a visual change every 2–3s.

## What we want torn down — three priorities

**Priority order: (1) logic, (2) animation, (3) production workflow.**
Everything else (voice, lip sync, aesthetics, retention) is secondary.
Please compare our Episode 1 against that reference structure and tell us,
with timestamps where possible:

### 1. Logic structure （逻辑） — the main ask

- Does the argument chain hold? Pain-point opening → mechanism → evidence →
  verification steps a viewer can repeat → callback. Where does a step not
  follow from the previous one, where is a claim asserted without evidence,
  where do we explain the same thing twice?
- Chapter order and core-payoff placement: is the core chapter where it
  should be, or does the payoff land too late / too early?
- Information density per shot: which shots carry two ideas that should be
  split, which carry none and should be cut or merged?
- Compared with the reference format's logic (hook in 8–10s, diagram-led
  chapters, core mid-video): what structural moves are we missing?
- Concrete proposal: how would you re-outline this exact topic in 26 shots
  or fewer?

### 2. Animation effects （动画效果） — the second ask

- Differential stills + expression swaps + element pop-ins: where does motion
  feel like a slideshow, where do pop-ins land on the wrong beat vs. the
  narration, where is a visual change missing for >3s?
- Host animation: expression/gaze/gesture vs. content, wooden/paper-doll
  moments, lip-sync mouth shapes and visible teeth. Audio-driven
  regeneration vs. side-profile narration — which route, and why?
- Diagram animation: build-up order, highlighting, transitions (all hard
  cuts now — should any be animated?), chapter bar and subtitle motion.
- What animation techniques (rigging, layered parts, easing, camera moves)
  would give the biggest quality jump for the least production cost?
  Reference examples / tools welcome.

### 3. Production workflow （制作流） — the third ask

Our current pipeline: topic scoring (five dimensions) → primary-source
evidence → script → storyboard → sample shots → voice lock → synthesis →
full-watch review → owner confirmation + AI declaration before publish.
Five linked workbench spaces (production control, material radar, topic &
script, character styling, experience & experiments) with ID-relayed
handover; spaces cannot read local PC files.

- Where is this pipeline over-built or under-built for one episode a week?
- Sample-first vs. full-render-first, voice-lock timing, review gates:
  which step should move, merge, or be automated?
- Character consistency (ghosting in outfit trials; fix = base image + one
  change at a time): better asset-management approach?
- Material registration blocking advancement (unmapped IDs): is the gate
  worth it, or is there a lighter provenance scheme?
- Tooling suggestions for script→storyboard→animation→voice→subtitle
  automation that keep a human approval gate before publish.

### Secondary

Pacing/retention (where would a viewer swipe away?), voice quality
(interim clone below expectation), aesthetics ("hard AI taste" tells),
and the single highest-leverage fix for Episode 2.

## Known problems we already see (confirm or refute)

- Interim cloned voice below expectation; final voice must run locally and
  pass a blind listen test.
- Lip-sync sample was segment-level only, teeth showing.
- Middle section is diagram-heavy and can feel like slides.
- Character outfit trials showed ghosting; fix is base-image + one change
  at a time.

Suggestions, forks, and annotated timestamps are all welcome. Please do not
re-upload the reference creator's material in issues or PRs.
