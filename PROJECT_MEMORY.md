# Language Learning Studio — Project Memory

Updated: 2026-12-01

## Purpose and pedagogical compass
Develop coherent, accessible language-learning experiences, initially English A1. Technology serves language learning, not the reverse. Start with communicative objectives and select linguistic content, input, scaffolding, practice and assessment accordingly. Avoid disconnected features (the pedagogical Frankenstein problem).
- Progress from supported exploration and meaningful input to focused practice, independent comprehension and communicative use.
- Integrate form, meaning and use; connect toolkits to the communicative unit.
- Investigate SLA, multimedia learning, cognitive psychology, accessibility and assessment. Verify claims against published scholarship and record sources, limitations and classroom evidence. These are design principles and a research agenda, not demonstrated learning outcomes.
- Develop incrementally, preserve working versions, and distinguish observations from hypotheses.

## Learning design
Unit 01: Nice to meet you! Goal: exchange personal information and introduce a classmate. Introductory cooking-class dialogue (Ana and Daniel), Alphabet and Cardinal Numbers toolkits, integrated final practice. Alphabet and introductory dialogue are pending online integration; ordinal numbers and months are potential supporting resources to verify against earlier decisions.
Cardinal Numbers v0.2: 0–100; Explore, Recognize, Build, Discover, Listen and complete. Includes teen/ty sound contrasts, three contextual conversations, playback speed and teacher audio timing tools. Original audio and activities preserved during navigation change.

## Technical architecture
Repository: https://github.com/fernandoeng491-lab/language-learning-studio (public)
Live portal: https://language-learning-studio.onrender.com/
Cardinal module: https://language-learning-studio.onrender.com/cardinal-numbers.html
Static HTML on Render, main branch, publish path repository root. Large self-contained cardinal HTML embeds audio and illustrations. GitHub connector returns empty source for this large file; preserve original and use verified local copies and browser upload if needed. Never commit API keys, credentials or private data; verify media licensing before public distribution.

## Verified release history (2026-12-01)
- 1199026977c01c2e35d4926a3a6637a3c784a303: publish Cardinal Numbers v0.2.
- 13ac382f4f4c7a4309859f3bf9ccb40006dfe03a: separate portal from cardinal module; Render manually deployed at 15:06:52 Colombia time.
- 99516176f139672663fd10161f4c004f1ae2f6e8: add return navigation to portal. Diff inspected: link above header and CSS for matching style, 44px minimum height and visible keyboard focus. Render deployment dep-dc7iqsgn74is73bc4a50 confirmed live at 15:26:36 Colombia time.
- Teacher confirmed portal and independent module open on desktop, audio and activities functioned before return-link update, updated local link worked, and repeated online navigation in both directions succeeded after deployment. Audio smoke test after final release not separately confirmed; Android testing pending.

## Reusable decisions
Every online module should offer a visible return link to the portal. Preserve working content when changing navigation. Use the existing color/style conventions and accessible touch targets and keyboard focus.
Release workflow: preserve baseline; make isolated change; inspect diff; commit to GitHub; verify correct Render commit is live; test functionality; record results. Automatic deployment is enabled but twice did not pick up a commit; manual deploy worked. Root cause remains unknown. Investigate separately rather than changing working application code.

## Next checkpoint
1. Brief post-release audio/activity smoke test, then physical Android testing when available (layout, touch targets, audio and navigation).
2. Recover and inspect existing Alphabet and introductory dialogue prototypes before rebuilding or publishing them. Determine next module sequence from prior decisions and communicative goals.
3. Continue research and pedagogical documentation; evaluate actual learner outcomes.
4. Recover historical conversation export if available; reconcile past decisions with this document.

## Collaboration and continuity
Discuss observations and their significance before implementation, explain the intended action, then execute agreed changes. Keep this living document updated at meaningful milestones. Record rationale, evidence, status and next step. In a new conversation read this file and inspect current commits before modifying code. This reconstructed summary is not a full transcript or independent backup of assets. The original conversation export and full research bibliography remain pending.
