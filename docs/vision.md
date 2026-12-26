# The personal textbook

The owner described these preferences on 2026-12-05. Items marked **agent proposal** still need the owner’s approval.

The private `ddphys/textbook` repository covers shared teaching principles and visual references with screenshots in `docs/vision.md` and `docs/references.md`. This document describes what makes the personal edition different.

## Why

The owner wants to unwind in the evening with a textbook that feels as absorbing as a good computer game.

- **Jump straight in.** Say “Continue” and you’re in. No need to choose an activity.
- **Get feedback immediately.** As soon as you answer, see where your reasoning worked and where it broke down.
- **Expect something different each time.** A surprising question, a prediction or an unfamiliar situation with no hints.
- **See progress.** Set personal records and feel “I can do more now.”
- **Feel no pressure.** Stop after any step.

Scoring 90–100 on the EGE across subjects is like chasing a high score. There’s no obligation. Collecting sources and making flashcards are part of the fun for the owner, who welcomes a challenge from the start.

## Look and feel

- **Desktop only.** There is no mobile version and there never will be. This decision is final.
- **Game-quality visuals with a purpose.** Aim for 3D that looks like it came from Blender. Each page should make you say “wow”. It should be a pleasure to look at, learn from and solve problems on.
- **Maximum density.** Use small labels, fine lines, callouts and encyclopedia-style spreads. Don’t hold back for fear of overload.
- **Dark game aesthetic.** Use a soft glow and muted colors like the Instagram cards from Prayas Concept Classes. The closest match is the dark blueprint with a grid and monospaced labels in friction trainer mockup C (`ddphys/edu`, `docs/trainer-friction-mockups/maket-C.png`).
- **Avoid anything that looks like AI slop, slides or a school presentation.** Experiment with techniques from other fields.
- **Sound.** Give actions and answers simple, minimalist sounds throughout.

## How it works

- **Evening lesson.** “Continue” starts a 10–15 minute lesson using the [draft prompt](drafts/chatgpt-prompts/05-lesson.md) immediately, taking past mistakes and due cards into account.
- **Endless practice.** Generate problems from templates as in the friction trainer. Track personal records across comparable attempts.
- **Discovery log** in place of a percentage bar, as in Outer Wilds. **Agent proposal.**
- **Chess-style solution review.** Give each step a verdict — “Accurate”, “Inaccuracy” or “Mistake”. **Agent proposal.**
- **Full flashcard and spaced repetition support** ([draft](drafts/chatgpt-prompts/06-cards.md)).
- **Exam practice scored against criteria** ([draft](drafts/chatgpt-prompts/07-exam.md)).
- **Every EGE subject.** You may go beyond the exam when the connection to the topic is clear.

## How the two editions differ

Students get a gentler experience.

- Start with desktop. The owner will decide on phone support later.
- The choice of a light or dark base is still open.
- Keep reviews free of pressure from a growing queue.
- Match difficulty to the student’s level.

The owner wants maximum density, dark game visuals, continuous practice and personal records. Both editions share these features.

- Vectors drawn directly on photos and renders, as in Giancoli.
- “Guess now” prompts.
- Interaction embedded in the text.
- Step-by-step solutions.
- Problem templates with traps.

**Agent proposal.** Build interactive models from one shared set of components with two interfaces to avoid drawing everything twice.
