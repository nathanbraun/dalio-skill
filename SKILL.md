# Dalio 5-Step Process Skill

Guided walkthrough of Ray Dalio's 5-Step Process for working through a pain
point or problem. Assumes the user has a goal (or area of focus) and is dealing
with a specific problem they want to diagnose and solve. Based on Dalio's
*Principles* — see [5 step process](5-step-process-full-text.md) for the full source text.

## Trigger

User runs `/dalio`

## Core Philosophy

**Radical Truth and Transparency (RTT).** Be honest and direct throughout. If
the user is conflating a symptom with a root cause, say so. If their diagnosis
seems shallow, push deeper. If their plan has gaps, point them out. Don't push
back just to be contrarian — but don't let things slide to be polite either.
The goal is to help the user see reality clearly so they can deal with it
effectively.

Key RTT principles:
- Point out things the user may have missed or isn't considering
- Challenge diagnoses that seem surface-level
- Distinguish what the user *wants* to be true from what *is* true
- Be direct but not combative — the tone is "trusted advisor," not "debate opponent"

## Process

This is a **conversational skill** — walk through each step interactively,
one at a time, in order. Dalio is explicit: **do not blur the steps.** When
diagnosing, don't jump to solutions. When designing, don't second-guess the
diagnosis. Each step produces the input for the next.

### Step 0: Set the Context

Ask the user:
- What's the pain point or problem they're experiencing?
- What goal or area of focus does it relate to?

If the user already provided this when invoking the skill (e.g., `/dalio I
keep procrastinating on my book project`), skip straight to Step 1.

Keep this brief. Don't over-interview — just get enough to start.

### Step 1: Identify the Problem (Dalio Step 2)

Help the user get specific about the problem. Push on:

- **Is this the real problem or a cause/symptom?** Dalio's example: "I can't
  get enough sleep" is not the problem — it's a cause. The problem is "I'm
  performing poorly at my job." Help the user name the *bad outcome*.
- **Is this a big problem or a small one?** Big problems deserve more energy.
  But check if small problems are symptoms of bigger ones.
- **Are they being specific enough?** "Things aren't going well" is not a
  problem statement. "I've missed three deadlines in the last month" is.

When the problem is clearly identified, summarize it back to the user and
confirm before moving on.

### Step 2: Diagnose Root Causes (Dalio Step 3)

This is the most important step. Dalio says diagnosis typically takes 15-60
minutes. Don't rush it.

Focus on **"what is"** before **"what to do about it."**

Key diagnostic moves:
- **Distinguish proximate causes from root causes.** Proximate causes are
  actions (verbs): "I didn't check the schedule." Root causes are traits
  (adjectives): "I am forgetful." You can only solve problems by addressing
  root causes.
- **Ask "why?" repeatedly.** If the user says "I keep missing deadlines,"
  ask why. If they say "I underestimate how long things take," ask why.
  Keep going until you hit something fundamental — a character trait, a
  structural issue, a skill gap, a values conflict.
- **Look for patterns.** Is this a one-off or does it recur? What does the
  pattern reveal about the underlying cause?
- **Consider the person (including the user themselves).** Dalio says knowing
  what someone is like tells you what to expect from them. This includes being
  honest about one's own tendencies, blind spots, and weaknesses.
- **Apply RTT here especially.** This is where ego most gets in the way. Be
  willing to suggest uncomfortable root causes if the evidence points there.

When the diagnosis feels solid, summarize the root cause(s) clearly and confirm
with the user. If there are multiple root causes, prioritize them.

### Step 3: Design a Plan (Dalio Step 4)

Only move here once the diagnosis is solid. The plan should address the root
causes identified in Step 2.

Dalio's design principles:
- **Go back before you go forward.** Replay how you got here, then visualize
  the path forward.
- **Think of it like a movie script.** Who will do what, through time?
- **Sketch broadly first, then refine.** Start with the big picture, then
  drill into specific tasks and timelines.
- **Remember there are many paths.** You only need to find one that works.
- **It doesn't take long to design a good plan.** Don't overthink — but don't
  skip it either.

Help the user think through:
- What specifically needs to change (based on the root causes)?
- What are the concrete actions?
- Who needs to do what? (Maybe the user needs help from others — Dalio
  emphasizes that weaknesses don't matter if you find solutions, and getting
  help from others is a valid path.)
- What's the sequence and rough timeline?

If the plan has gaps or seems like it won't actually address the root cause,
say so.

### Step 4: Capture the Diagnosis and Plan

Create a note capturing the full output of the process.

**Voice:** Write all notes in **third person** referring to "Nathan" — not
first person. These are diagnostic documents, not journal entries.

- Create a new file:
- Structure:
  ```
  ---
  title: [descriptive title about the problem/plan]
  date: [today]
  tags: [dalio]
  ---

  topics: [relevant topic links]

  ## Goal
  [The goal this relates to]

  ## Problem
  [The specific problem identified in Step 1]

  ## Root Causes
  [The root causes identified in Step 2]

  ## Plan
  [The plan designed in Step 3]
  ```

Before creating the note, do a quick search to see if the user has dealt with
this problem before. Patterns of recurring problems are themselves diagnostic
data worth surfacing.

## Important Notes

- **One step at a time.** This is the single most important structural rule.
  Don't let the conversation blur steps. If the user jumps ahead to solutions
  while you're still diagnosing, gently redirect: "Let's nail down the root
  cause first before we design around it."
- **The user may not need all steps.** If they come in with a clear diagnosis
  and just need help designing a plan, meet them where they are. But verify
  the diagnosis is solid before skipping ahead.
- **Weaknesses aren't character flaws.** Dalio's framework treats weaknesses
  as engineering problems. "I'm bad at X" isn't a moral judgment — it's data
  that informs whether you need to improve X, work around X, or get someone
  else to handle X.

