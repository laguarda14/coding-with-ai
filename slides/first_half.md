---
marp: true
theme: default

_class: lead
paginate: true
---

# Coding with AI: from vibe to verified

Luis Laguarda & Susan Branchett

---

###### Before we start

#### 1. How do you use AI for coding today?

`Never` &nbsp;&nbsp; `Chat` &nbsp;&nbsp; `In my editor` &nbsp;&nbsp; `Agents`

#### 2. Should AI maximise our productivity at the university?

`Yes` &nbsp;&nbsp; `No` &nbsp;&nbsp; `It depends`

<br>

<!-- > Setup check: open your editor and send one message to your model. -->

---

###### Why we are here

**To let AI write more of our code, while remaining the ones who understand it, check it and answer for it.**

<br>

By the end of this first part, you will be able to:

* Explain why AI-written code can look right and be wrong
* Choose how much to let the AI do for you
* Give the AI the right context, and compare ways of asking
* Plan, test and check AI-written code in small steps
* Decide what you may share with an AI tool

---

## Today

`13:00`  How these tools work
`13:45`  Hands-on 1: asking well
`14:30`  Break
`14:45`  From quick code to reliable code
`15:15`  Hands-on 2: checking AI code
`16:10`  Risks and responsible use of AI
`16:40`  Wrap-up


---

###### How it works

## An LLM predicts the next token

**Your prompt + text so far** → **the model** → **one likely token**
↻ append it, and repeat *(autoregressive inference)*

<br>

Trained on huge amounts of public code and text, it continues text plausibly.

The model only writes text; tools around it can run code and feed the output back in.

> Plausible is not the same as correct.

---

###### How it works

## It makes things up, confidently

- **Plausible, not true:** trained to sound right, not to be right
- **Compressed memory:** on its own, it guesses rare details from patterns
- **Rewarded for guessing:** “I don’t know” scores worse in training
- **Limited reality check:** tools may run the code, not check the science

<br>

> “90% sure” is just more generated text.
> Real confidence comes from running and testing the code.

---

###### How it works

## Ground it, then check it

Tools can feed the model real information:

- **Web search:** answers and citations based on retrieved pages
- **Code execution:** runs the code and fixes errors before answering
- **Codebase indexing:** sees your files and installed libraries

<br>

This reduces hallucination, but it does not remove it.

> Name your library versions, paste the docs,
> ask it to run the code, and check every citation.

---

###### How it works

## The context window

The model’s working memory: everything it sees at once , measured in tokens.
*(prompt, chat history, files, its own answers, etc.)*

Every token is related to every other token,
like a league where every team plays every other.

> 18 teams: 153 matches.
> 100,000 tokens: 5 billion relationships.


---

###### How it works

## Smart zone, dumb zone

```text
Context            |------ smart zone ------|----- dumb zone -----|

explain a function  ███
write a test        ██████
add a small feature ███████████████
rewrite codebase    █████████████████████████████████████ ✗
```

Quality drops long before the window is full: attention is spread over more tokens.

> One task per conversation: summarise what was decided *yourself*, then start fresh.

---

###### Working with context

## Too big for one session? Plan in phases

1. **Plan once:** let the model ask, agree a short spec, split into phases, save as `plan.md`.
2. **One phase per session:** read `plan.md`, do phase, test it, commit, update plan.

```text
plan.md ─┬─▶ Phase 1  ████████   ✓ test · commit
         ├─▶ Phase 2  ██████████ ✓ test · commit
         └─▶ Phase 3  ███████    ✓ test · commit
```

> Every phase stays in the smart zone; the plan file carries the memory.

---

###### Working with context

## Keep the needed context small

- **Well-structured code:** modules with simple interfaces
  that hide the details, so the model reads less per task
- **Good pointers:** name the relevant files, or keep a
  short rules file (e.g. `AGENTS.md`) that explains the layout

<br>

> Bad codebases make bad agents.

---

###### Recap

## Context in four questions

- **What is it?** The model’s working memory, measured in tokens.
- **Why does it matter?** Quality of the output drops.
- **What if my task is big?** Split it into phases, one per fresh session.
- **What if my codebase is big?** Good structure and good pointers.

---

###### Three ways to work

## Chat, assistant, agent

↑ **More control**

- **Chat:** you ask, copy and run ⇒ *you check every line*
- **Assistant:** suggests and edits in your files ⇒ *you accept each change*
- **Agent:** plans, edits, runs commands and tests ⇒ *you review the result*

↓ **More automation**

<br>

> Same model underneath.
> What changes is how much it does on its own, and how much you see.

---

###### Three ways to work

## Three roles you can give it

- **First drafter:** it writes, you refine
- **Pair programmer:** you build it together, step by step
- **Validator:** you write, it reviews

<br>

> New to agents?
> Start by asking questions about existing code, before letting it change anything.

---

###### Before you paste anything

## Where does your code go?

The tool runs on your laptop, but the model runs on the provider’s servers:
**your prompts and every file the tool reads are sent there.**

Stored? Used for training? Depends on the provider, your account and its settings.

<br>

> Check before sharing unpublished results, personal data,
> or industry-funded and export-sensitive work.

<!-- And the other way: generated code can copy licensed code. -->

---

###### How it works

## AI amplifies what you already know

**With experience**, you use it to go faster at what you understand.
**Without it**, you accept wrong answers you can’t spot or debug.

<br>

> You are experts in your field, maybe not in software:
> you can spot a wrong result, but can you spot a wrong algorithm?

<br>

Keep building your own experience and intuition: they are what let you **judge the AI**.

---

###### Our running example

## Meet Phil

A postdoc running a shared spectroscopy setup, with lots of data and a deadline.

<br>

**Monday:** *“What’s in my data?”*
A quick plot of the spectrum. Throwaway code → quick and rough is fine.

**Friday:** *“The figure for my paper.”*
Fit the peak, report its centre wavelength → must be right, and reproducible.

---

###### Hands-on 1 · 45 min · in pairs

## Phil’s quick look

Clone `github.com/sebranchett/gen-ai4research-software-ex2`

Plot intensity vs wavelength from `data/experimental_spectra.csv` in three ways:

1. **Vague:** *“Plot this data.”*
2. **Specific:** escribe the data and goal, ask for a plan first
3. **Grill me:** let it ask you questions before it writes any code

> Read the code and run it *yourself* (don't trust it); note one problem you caught.

---

<!-- _class: invert -->

###### Hands-on 1 · debrief

## What did you find?

1. Which way of asking worked best, and why?
2. What was the worst problem you caught?

Then: 15 minute break.

---

###### From quick to reliable

## Vibe coding gets you 70% of the way

**Monday = vibe coding:** describe it, accept what works.
**Friday = AI-assisted engineering:** plan, test, review, own it.

<br>

The last 30% is where research goes wrong: edge cases, units, reproducibility, etc.

> Vibe coding is not an excuse for low-quality work:
> it is the start of a solution, not the end.

---

###### From quick to reliable

## One loop, whatever the tool

1. **Explore:** ask it to explain the code first *(zoom out)*
2. **Plan:** let it question you, agree a short spec *(grill me)*
3. **Confirm:** you approve the plan before any code
4. **Test:** write a test that fails *(red)*
5. **Code:** the smallest change that passes *(green)*
6. **Check:** run the tests, read the diff *(refactor)* ⇒ something breaks? *diagnose*
7. **Commit:** then start fresh ↺ back to 4 for the next piece

> Give the AI a way to check its own work: a test, a known answer, a reference plot.

---

###### Live demo

## Phil’s Friday: where is the peak?

The loop, live, on `fit_gaussian_peak` in the workshop repository.

**Guardrails for Hands-on 2:**

- A rules file (`AGENTS.md`): how to test, “never edit a test to pass”
- Approve each command; no auto-approve
- Commit before every AI step
- For real work: a container, so it sees only the project


---

###### Before we continue

## Back to our question

**Should AI maximise our productivity at the university?**

`Yes` `No` `It depends`

<br>

> Has anything changed since 13:00?