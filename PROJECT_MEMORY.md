# Language Learning Studio — Project Memory

Updated: 2026-12-01

## Purpose and pedagogical compass
Develop coherent, accessible language-learning experiences, initially English A1. Technology serves language learning, not the reverse. Start with communicative objectives and select linguistic content, input, scaffolding, practice and assessment accordingly. Avoid disconnected features (the pedagogical Frankenstein problem).
- Progress from supported exploration and meaningful input to focused practice, independent comprehension and communicative use.
- Integrate form, meaning and use; connect toolkits to the communicative unit.
- Investigate SLA, multimedia learning, cognitive psychology, accessibility and assessment. Verify claims against published scholarship and record sources, limitations and classroom evidence. These are design principles and a research agenda, not demonstrated learning outcomes.
- Develop incrementally, preserve working versions, and distinguish observations from hypotheses.

## Learning design
Unit 01: Nice to meet you! Goal: exchange personal information and introduce a classmate. Introductory cooking-class dialogue (Ana and Daniel), Alphabet and Cardinal Numbers toolkits, integrated final practice. Alphabet v0.6 is online and desktop-tested; the introductory dialogue is pending online integration; ordinal numbers (1st–31st, primarily dates) and months are confirmed supporting resources. Earlier sequence recovered: supported Ana/Daniel dialogue → four toolkits → independent Camila/Valentina listening → classmate interview and introduction. Corrective listening feedback should replay the relevant exchange, invite retry, and reveal the written answer only in later review.
Cardinal Numbers v0.2: 0–100; Explore, Recognize, Build, Discover, Listen and complete. Includes teen/ty sound contrasts, three contextual conversations, playback speed and teacher audio timing tools. Original audio and activities preserved during navigation change.

## Technical architecture
Repository: https://github.com/fernandoeng491-lab/language-learning-studio (public)
Live portal: https://language-learning-studio.onrender.com/
Cardinal module: https://language-learning-studio.onrender.com/cardinal-numbers.html
Alphabet module: https://language-learning-studio.onrender.com/alphabet.html
Static HTML on Render, main branch, publish path repository root. Large self-contained cardinal HTML embeds audio and illustrations. GitHub connector returns empty source for this large file; preserve original and use verified local copies and browser upload if needed. Never commit API keys, credentials or private data; verify media licensing before public distribution.

## Verified release history (2026-12-01)
- 1199026977c01c2e35d4926a3a6637a3c784a303: publish Cardinal Numbers v0.2.
- 13ac382f4f4c7a4309859f3bf9ccb40006dfe03a: separate portal from cardinal module; Render manually deployed at 15:06:52 Colombia time.
- 99516176f139672663fd10161f4c004f1ae2f6e8: add return navigation to portal. Diff inspected: link above header and CSS for matching style, 44px minimum height and visible keyboard focus. Render deployment dep-dc7iqsgn74is73bc4a50 confirmed live at 15:26:36 Colombia time.
- Teacher confirmed portal and independent module open on desktop, audio and activities functioned before return-link update, updated local link worked, and repeated online navigation in both directions succeeded after deployment. Cardinal audio/functionality rechecked during Alphabet integration; Android testing pending.
- 7ad310ddbfc85b729cc9b852b7a0c6062d265ca2: publish Alphabet v0.6 with return navigation; Render deployment dep-dc7j13bl550s73fsd91g live at 15:39:51 Colombia time. Teacher confirmed all five online integration tests: portal access, letter audio, contextual conversation audio, return link, and Cardinal Numbers still functioning.

## Reusable decisions
Every online module should offer a visible return link to the portal. Preserve working content when changing navigation. Use the existing color/style conventions and accessible touch targets and keyboard focus.
Release workflow: preserve baseline; make isolated change; inspect diff; commit to GitHub; verify correct Render commit is live; test functionality; record results. Automatic deployment is enabled but repeatedly did not pick up a commit; manual deploy worked. Root cause remains unknown. Investigate separately rather than changing working application code.

## Audio distribution checkpoint
ElevenLabs documentation checked 2026-12-01: https://elevenlabs.io/docs/es/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform . Free-tier output is limited to noncommercial use and requires specified attribution when published; paid-tier generation can carry commercial rights subject to terms, excluding beta services and other restrictions. Upgrading does not retroactively license earlier free-tier generations. Confirm generation-time license, voice/model restrictions and intended use; review already published toolkits as well as the introductory dialogue. Teacher confirmed no paid subscription had been activated at the time of the original recordings. Treat these as free-plan outputs unless generation records establish otherwise. Attribution does not itself authorize commercial/professional use; confirm the intended use with ElevenLabs if unclear. Do not regenerate or publish new audio merely on assumption.

Attribution convention: include elevenlabs.io in the title and visible heading of each free-plan audio resource, and a linked credit and noncommercial-use notice in its footer. The three attribution-updated HTML files (alphabet.html, cardinal-numbers.html, nice-to-meet-you.html) were locally tested successfully by the teacher on 2026-12-01; Both revised toolkits are now committed at their canonical filenames: correction 152b68506250873f36c2afa842f38491266009b9 reuses verified Git blob identifiers, removes the duplicate (1) filenames, and removes the prematurely uploaded introductory lesson from the current tree (not from public commit history). Render deployment dep-dc7je297lnhs73bulu90 (commit bdce3328d3cc4eb211e3383beb748752679b456f) confirmed live at 16:07:32 Colombia time. Teacher confirmed all five attribution release tests passed: portal footer, both toolkit credits, audio, navigation. The introductory lesson remains locally tested and is not intended for live publication until intended use is confirmed. Portal footer acknowledgment committed in 9e1992819b9b137c4958c1ef9f1940abeb1f778b; Render publication verified as above. Keep the introductory lesson unpublished until intended use is confirmed; preserve recordings and activity code.

## Next checkpoint
1. Physical Android testing when available (layout, touch targets, audio and navigation).
2. Recovered introductory lesson Nice to meet you! v0.2 (Ana and Daniel). Prepared local nice-to-meet-you.html by adding only return navigation and matching CSS. Existing audio, illustrations, question logic and timing data unchanged. Source explicitly marks timing estimates as preliminary and distribution as private testing pending licensing verification. Teacher confirmed all six local tests passed (rendering/illustrations, full dialogue, sentence playback, transcript toggle, comprehension/feedback, return link). Timing alignment remains preliminary pending detailed review. Introductory lesson is not yet online; portal acknowledgment added, lesson link still pending.
3. Next design checkpoint: Ordinal Numbers Toolkit 03, first–thirty-first, dates as communicative purpose. Plan morphological regularities and exceptions, pronunciation, recognition and construction before independent date listening and communicative application. No audio generation or new module publication yet. Continue research and pedagogical documentation; evaluate actual learner outcomes.
4. Recover historical conversation export if available; reconcile past decisions with this document.

## Collaboration and continuity
Discuss observations and their significance before implementation, explain the intended action, then execute agreed changes. Keep this living document updated at meaningful milestones. Record rationale, evidence, status and next step. In a new conversation read this file and inspect current commits before modifying code. This reconstructed summary is not a full transcript or independent backup of assets. The original conversation export and full research bibliography remain pending.
