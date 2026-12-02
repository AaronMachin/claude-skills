---
name: writing-adrs
description: Use when writing, drafting or rewriting an architecture decision record (ADR) for an organisation's decision process, such as an ADR ticket with a details page in a wiki, or when the user says an ADR you wrote is unclear, has no context or sounds like AI.
---

# Writing ADRs

An ADR is read by people who weren't in the conversation that produced it: the approver, the advisors, and whoever finds it in a year. Each of them reads it once, probably between meetings. If they have to work out what the system is, look up a ticket number or decode a term, the ADR has failed, however correct it is.

So the job is not to record everything you know. It's to give a stranger enough to agree or disagree, in words they'd use themselves.

## Before you write

Read two or three ADRs the organisation has already approved, in the same space or project, and copy their headings and length. Don't bring your own template if it differs.

If the decision is tracked as a ticket (status, tier, approver, dates), the details page doesn't repeat any of that, even if older pages do. Two copies drift, and the ticket is the one people update. The page carries only what the ticket can't: the context, options and reasoning, plus a one-line list of related pages.

Find out where the need actually comes from. If you can't name who is asking, or what happens if nobody decides, say that plainly ("we expect customers to ask; nobody has yet") rather than inventing a driver.

## The shape

Most good ADRs come out like this. Use the organisation's heading names where they differ.

**Context.** Start from nothing. What the system is, who uses it, and what they can do with it, in a sentence or two each. Then what happens today, as plain bullets a non-specialist could check ("a console left open never signs itself out"). Then why it needs deciding now. This is usually the section that's missing or too thin.

**Decision drivers.** Three to five things that matter, each a short bold phrase and one sentence. They're what the options get judged on, so every con below should trace back to one.

**Options.** Two to four, each with a one-paragraph description and **Pros** / **Cons** as short bullets. Include "do nothing" if it's a real choice. Every option gets both lists, not a one-line "set aside". If an option names a standard, product or technique, explain it in plain words the first time ("NIST, the US government's standards body, publishes guidelines for signing in").

**Decision.** "We recommend Option N: <name>", then a short paragraph on why, in terms of the drivers. Where the decision sets values, a table with what each value means for someone using the system ("Back from lunch, their next click asks them to sign in again").

**Consequences.** What changes for people, what this doesn't do yet and why, what work follows, and anything still to check. Plain bullets.

**Revisit triggers.** What would make us look at this again.

**Questions for advisors.** Only the ones you need answered, as checkboxes, addressed to a role.

## Writing it

- Describe the work, not its ticket. "Making their company's sign-in ask for a password needs our identity service's paid tier" says something; "fixed by PROJ-412" doesn't. A link is fine; a ticket number standing in for a noun in a sentence is not.
- No code names in prose. Say "the time they last actually signed in", not `auth_time`; "the console", not the class that enforces it.
- Don't cite what you're deciding. In an ADR that chooses which standard to follow, don't quote that standard's section numbers as the reason a problem exists. The problem is what happens today; the standard is an option.
- Plain words, not avoided words. Name the proper term once with a plain explanation ("their company's identity provider (IdP), such as Microsoft Entra"), then use the term. Swapping every technical word for a paraphrase reads as dodging, and an architect ends up guessing what you mean.
- Every number from a standard gets its section reference, and every claim like "the level most systems use" gets a source or goes.
- Don't say something works in one section and that it's "still to check" in another. Say it once, with the check.
- If it's already built, say so and say why approval still matters (nothing is released until it's approved, and what changing it would cost).
- Concrete over abstract. "Sign in at 9am, asked to sign in again at 9pm" beats "absolute session lifetime of 12 hours".
- Short, plain sentences. If a sentence needs a second read, split it.
- One decision. If you find yourself writing "Decision 1" and "Decision 2", either the second follows from the first (put it in the Decision table) or it's another ADR.
- No glossary table, micro-decisions section or ticket glossary unless the organisation's own ADRs have them. If a term needs a glossary, explain it where it's used instead.
- Mark it as an AI-assisted draft once, if the organisation asks for that, and nowhere else.

## Phrasing that gives it away

These read as machine-written to a human reviewer. Rewrite them.

| Written | Better |
| --- | --- |
| "A security questionnaire asks for both, and 'the IdP decides' won't pass on its own (NIST 800-63C 4.7, ASVS 7.3.2)" | "We sell to enterprise and government organisations, who expect to be told how long a session lasts and to see that it's deliberate" |
| "Two deviations are written down until PROJ-412 lands" | "Until their company's sign-in can be made to ask for a password, the console can't tell a fresh sign-in from being let straight back in" |
| "Set aside: fails criterion 1" | Pros and cons, each a full short sentence |
| "Inside AAL2's outer limits" | "NIST allows 24 hours; we'd set 12" |
| "The honest answer is..." | Just give the answer |

## Before you hand it over

Have a subagent with no context read the page cold as the approver would, and report every place it had to guess, look something up or reread. Fix those. Then check every factual claim (numbers, what the system does today) against the code or the source.
