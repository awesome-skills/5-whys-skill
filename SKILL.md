---
name: 5-Whys Root Cause Analysis
description: This skill should be used when the user asks to "find the root cause", "找根因", "为什么会出现这个问题", "why did this happen", "debug this issue", "排查问题", "analyze this bug", "分析这个bug", "what's causing this", "问题出在哪", "dig deeper", "深挖原因", "root cause analysis", "RCA", "post-mortem", "contributing factors", or needs to systematically trace a problem back to its fundamental cause rather than just addressing symptoms.
version: 0.2.0
---

# 5-Whys Root Cause Analysis

A technique for moving from an observed symptom toward the cause that, if removed, would stop the problem from recurring. It works by repeatedly asking "why" and checking each answer against evidence.

The "5" is a heuristic, not a rule. Chains that reach an actionable cause often take 3 to 6 questions, sometimes more, and a single chain is rarely enough for a real incident. Stop when the stopping criteria in Phase 3 are met, not when you have counted to five.

## When to Use This Skill

- Bug investigation where the obvious fix did not work
- Production incidents and post-mortems
- Performance problems with unclear origins
- Recurring issues that keep coming back after "fixes"
- System failures where prevention matters, not just recovery
- Any situation where treating symptoms is not enough

**When it is the wrong (or only) tool:** see `references/general-rca-methods.md`. Use a timeline and change analysis first when the sequence of events is unclear. Use a fishbone (Ishikawa) diagram to brainstorm cause categories when you do not yet know where to look. Use fault tree analysis for complex systems with interacting failures. Use 5-whys inside any of these to dig into a specific branch.

## Core Principles

1. **The number is an observation, not a rule.** Most chains reach a process, design, or knowledge gap within a handful of questions, which is why five is a useful default. Stop on criteria, not count. Do not pad a chain to five, and do not stop at two because it feels finished.
2. **Chains branch.** One answer can have several causes, and several causes can share one root. Build a tree, not a line. Keep every branch that the evidence supports, and mark each branch as either ending at a root cause or ruled out.
3. **Separate root causes from contributing factors.** A root cause is a factor where removing it would prevent recurrence. A contributing factor made the problem more likely or more severe but would not prevent it on its own. Most real problems have one or more root causes plus several contributing factors.
4. **Every link is a claim that needs evidence.** Each "because" should be backed by a log, measurement, code, record, or confirmed observation. Mark unverified links as hypotheses, and say so in the output.
5. **Ask about the process, not the person.** "Why did the check not run?" is useful. "Why did Alice skip it?" is blame, and it stops the analysis. When a human action appears in the chain, ask what let that action happen without a check, warning, or guard.
6. **Ask questions that do not presume the answer.** Phrase "why" questions so they can come back with a different answer than the one you expected. Leading or accusatory questions close the investigation down.
7. **Test the chain in both directions.** Forward: "if this cause happened, would the next effect follow?" Backward: "if this root cause were removed, would the problem have been prevented?" Also ask the counterfactual for each link: "if this were not true, would the problem still have happened?"
8. **Guard against premature closure.** The first plausible answer is the one most likely to be accepted without testing. Actively look for disconfirming evidence and at least one alternative explanation before you settle on a root cause.

## Phase 1: Define the Problem Clearly

State the problem as a specific, observable fact.

**Good problem statements:**
- "The API response time increased from 50ms to 500ms"
- "Users are seeing 500 errors on the checkout page"
- "The nightly job failed at 3:00 AM"

**Poor problem statements:**
- "The system is slow" (too vague)
- "Something is broken" (not specific)
- "Users are unhappy" (a symptom, not a problem)

**Problem Statement Template:**
```
What:   [Specific observable behavior]
When:   [Time/conditions when it occurs]
Where:  [Component/system affected]
Impact: [Measurable consequence]
Normal: [What the system did before, and the baseline it is compared against]
```

**Build a timeline before asking why.** List what changed between the last normal state and the failure: deploys, config changes, load shifts, dependency updates, hardware or infrastructure events, and people or shift changes. Many root causes are the change that made a latent weakness visible. A timeline also protects against picking a cause that happened after the problem started.

## Phase 2: Ask "Why?" and Branch Where Needed

For each answer, ask "Why does that happen?" and record the evidence for it.

**The chain as a tree:**
```
Problem: [Statement]
    ↓
Why 1: [First-level cause]
    ├─→ Why 2a: [Deeper cause, branch A]
    │     └─→ Why 3a: [...] → root candidate A1 (verified)
    └─→ Why 2b: [Deeper cause, branch B]
          └─→ Why 3b: [...] → ruled out (evidence: ...)
```

**Quality checks for each "why":**
- Is this answer factual and verifiable?
- Does it actually explain the level above it?
- Is there evidence for it, and what would disprove it?
- Are there other causes at this level? Could something else produce the same symptom?
- Is this a cause, or a restatement of the symptom in different words?

**Common shapes of a weak answer:** "human error", "carelessness", "we need to be more careful", "bad luck", "it was a one-off", "the code was wrong" with no reason the code was wrong or why nothing caught it. Each of these is a place to keep asking.

## Phase 3: Decide When to Stop

Stop a branch when it meets one of these conditions:

- **Actionable:** the cause is a process, policy, design, or control that can be changed.
- **Missing control:** the answer is that no check, test, alarm, guard, or review existed where one was needed.
- **Knowledge or training gap:** people did not know something they needed to know, and the system did not provide it. (Training alone is the weakest fix; see Phase 5.)
- **Design flaw:** the system allows the failure, for example a single point of failure or an unsafe default.
- **Resource or capacity decision:** a deliberate trade-off (cost, time, staffing) that now has a consequence. Record the decision and who made it.
- **Out of your control, but you own the response:** the cause lies in something you cannot change, such as a vendor defect or external outage. Stop at the control point you do own: how you detect it, contain it, and limit its effect.
- **Evidence runs out:** asking further would require facts you cannot get. Stop and record the gap as an open question. Do not invent an answer to finish the chain.

**Do not stop** at a symptom, at a person's error without asking why the system allowed it, or at a corrective action that is only "be more careful" or "add training".

Each branch's stop reason should be written down. "Stopped because evidence ran out" is a valid and honest outcome.

**The characteristics of a true root cause:**

| Characteristic | Test |
|----------------|------|
| **Actionable** | Can we do something about it? |
| **Preventable** | Would fixing this prevent recurrence? |
| **Fundamental** | Asking "why" again yields nothing actionable within our control |
| **Verifiable** | Can we show, with evidence, that this is the cause? |

## Phase 4: Validate the Chain

Work backwards through each branch:

```
If [Root Cause] is fixed
→ Then [Why 2] would not happen
→ Then [Why 1] would not happen
→ Then [Problem] would not occur
```

If the chain breaks at any link, revisit that level. If the problem could have happened through a different path, the chain is incomplete.

**Reproduce or simulate where possible.** A root cause is strongest when you can trigger the failure with it present and avoid the failure with it absent (a test, a replay, a staged rollback, or a configuration change in a non-production environment).

## Phase 5: Define Countermeasures

For each root cause, define:

1. **Immediate fix:** stop the bleeding or restore service. This is not the root-cause fix.
2. **Preventive measure:** remove or reduce the cause so recurrence is unlikely.
3. **Detection mechanism:** catch it early if prevention fails (alarm, test, monitor, check).

**Prefer stronger controls over weaker ones.** Rank options roughly as:

1. Eliminate the hazard or the opportunity for the failure (remove the dependency, change the design).
2. Engineer a control that does not rely on memory or attention: automation, forced functions, interlocks, type checks, mistake-proofing (poka-yoke).
3. Standardize: checklists, templates, runbooks that are built into the workflow.
4. Warnings, documentation, and training.

Training and new administrative requirements are the weakest countermeasures on their own. They are often chosen because they are cheap, and they usually do not hold up over time. If the only action is training, say so, and look for a stronger control too.

Each countermeasure needs an owner, a date, and a way to check whether it worked (a metric, a test, or a re-run of the scenario). Without an effectiveness check, the countermeasure is only a plan.

## Output Format

```markdown
## 5-Whys Analysis: [Problem Title]

### Problem Statement
**What:** [Specific behavior]
**When:** [Time/conditions]
**Where:** [Component]
**Impact:** [Consequence]
**Normal:** [Baseline]

### Timeline (what changed)
- [Time] [Event] [Source]

### Why Chain
| Branch | Level | Question | Answer | Evidence | Status |
|--------|-------|----------|--------|----------|--------|
| A | Why 1 | Why did [problem] occur? | [Answer] | [Evidence] | verified / hypothesis |
| A | Why 2 | Why did [Why 1 answer]? | [Answer] | [Evidence] | ... |
| B | Why 2 | Why did [Why 1 answer]? | [Answer] | [Evidence] | ruled out: [reason] |

### Root Causes
**Root cause 1:** [Statement]
**Type:** [Process / Design / Knowledge / Missing control / Resource decision]
**Stop reason:** [Why the chain stops here]
**Confidence:** [High / Medium / Low], and what would raise it

**Contributing factors:** [List, each with its link to the root cause]

### Alternatives Considered
- [Other explanation] → [Evidence for or against]

### Validation
- [Root cause fixed] → [Why 2 prevented] ✓
- [Why 2 prevented] → [Why 1 prevented] ✓
- Counterfactual: [What would have happened without the cause]

### Countermeasures
| Type | Action | Strength (eliminate / engineer / standardize / train) | Owner | Timeline | Effectiveness check |
|------|--------|-----------------------------------------------------|-------|----------|---------------------|
| Immediate | [Action] | n/a | [Who] | [When] | [Metric] |
| Preventive | [Action] | [Strength] | [Who] | [When] | [Metric] |
| Detection | [Action] | [Strength] | [Who] | [When] | [Metric] |

### Open Questions
- [What is still unknown, and how to find out]
```

## Common Pitfalls

### Pitfall 1: Stopping Too Early

**Symptom:** the root cause is still a symptom.
```
Problem: Server crashed
Why 1: Out of memory
→ "Fix: Add more memory"  ❌ (treating symptom)

Continue:
Why 2: Memory leak in service X
Why 3: Connection pool not releasing connections
Why 4: Exception handler not closing connections
Why 5: No finally block in database code
→ Fix: Add proper resource cleanup ✓
```
Note that this chain happened to need five levels. A different problem might need three, or seven. What matters is the stop reason.

### Pitfall 2: Blame Instead of Cause

**Wrong:** "Why? → Developer made a mistake"
**Right:** "Why? → No code review caught the issue"
**Better:** "Why? → No automated test covered this case"

**Rule:** focus on process and systems. A person's error is the start of the question about what allowed it, not the answer.

### Pitfall 3: Single Thread When Multiple Causes Exist

```
Problem: Deployment failed
    ↓
Why 1: Database migration timed out
    ├─→ Branch A: Why did migration take so long?
    │   └─→ Table lock held too long
    │       └─→ Long-running query
    │           └─→ Missing index
    │
    └─→ Branch B: Why is timeout so short?
        └─→ Default timeout used
            └─→ No deployment-specific config
```
Both branches can be root causes, or one can be a contributing factor. Say which.

### Pitfall 4: Unverified Assumptions

Each "why" should be supported by evidence:

| Level | Answer | Evidence Required |
|-------|--------|------------------|
| Why 1 | "Service crashed" | Logs showing crash |
| Why 2 | "OOM killed" | dmesg/system logs |
| Why 3 | "Memory leak" | Heap dump analysis |
| Why 4 | "Unclosed streams" | Code inspection |
| Why 5 | "Missing finally" | Git blame |

### Pitfall 5: One Chain Mistaken for the Whole Picture

A single chain is a narrative, and the first one you build is often the most familiar. Before accepting it, check the other categories of cause (people, process, tools, materials or inputs, environment, measurement) for branches you did not pursue. A fishbone pass is a cheap way to do this.

### Pitfall 6: Hindsight and Outcome Bias

Judging decisions by how things turned out makes the failure look obvious. Reconstruct what was known at each decision point, and ask why the reasonable choice at that time led to the outcome.

### Pitfall 7: Leading or Presumptive Questions

If the investigator already believes the answer, the questions tend to confirm it. Ask the same question in a neutral form, and check whether a different answer comes back. Ask people who did not design the system.

### Pitfall 8: Stopping at an Uncontrollable Cause

"The vendor's firmware had a bug" is a fact, not a countermeasure. Keep going to the control you own: vendor qualification, input validation, monitoring, or a fallback path.

## Limitations of the Method

Know these before relying on a single chain:

- **Depth is not a measure of quality.** Card (2017, *BMJ Quality & Safety*) argues that the arbitrary depth of the fifth "why" is unlikely to correlate with the true root cause, and argues that the method should be replaced with other RCA tools.
- **Results depend on the people doing it.** Serrat (ADB, 2009; Springer, 2017) notes that different teams can reach different causes for the same problem, and that the technique is too basic to reach root-cause depth on its own. Serrat's remedy is to verify each answer on the spot, rather than deducing the chain from the desk.
- **It tends to stop at symptoms and isolate one cause.** Critics (Minoura, cited in the Wikipedia article on the Five whys) list stopping at symptoms, being unable to find causes the investigator does not already know, and producing a single root cause for a multi-cause failure.
- **It is a learning tool, not a rigorous standalone method.** Wikipedia's Root cause analysis article cautions that Ishikawa diagrams and 5-whys are "not rigorous enough" for a root cause analysis on their own, and it points to methods such as fault tree analysis and FMEA.
- **Stopping point is the investigator's choice.** The same article says analysis can stop at a level that is "'root' to the eyes of the investigator," and that the apparent root cause may not prevent other, more severe failures. Ask what else the chosen cause would fail to prevent.
- **Multiple root causes are common.** The article notes that more than one root cause can make the causal graph "very difficult to establish." Keep branches open rather than forcing one answer.
- **Corrective actions often fail to stick.** The article calls the extent-of-cause review "an Achilles heel" and says an RCA must be reopened if results are not achieved. Build the effectiveness check in from the start.

**Practical response:** use 5-whys to build a hypothesis, then test it with evidence, a counterfactual, and at least one other method from `references/general-rca-methods.md`.

## Integration with Other Tools

| Tool | When to Combine |
|------|-----------------|
| **Timeline / change analysis** | Before Phase 2, to establish what changed |
| **Fishbone (Ishikawa)** | To check the other cause categories and avoid one-chain tunnel vision |
| **Fault tree analysis** | For complex systems where failures combine through AND/OR logic |
| **FMEA / barrier analysis** | To find which defenses should have stopped the chain and whether they existed |
| **First Principles** | When questioning whether the problem definition itself is right |
| **Hypothesis Testing** | When evidence for a "why" is uncertain |
| **Pre-mortem** | After fixing, to find similar failures before they happen |
| **Trade-off Analysis** | When choosing between countermeasures of different strength |

## Boundaries

**Will:**
- Trace problems to root causes, and keep multiple branches when the evidence supports them
- Separate root causes from contributing factors
- Require evidence for each level, and mark what is still a hypothesis
- Rank countermeasures by strength and require an effectiveness check

**Will Not:**
- Stop at blame ("human error")
- Accept vague answers without evidence
- Guarantee a particular number of levels (may be 2, may be 8)
- Replace detailed debugging when code inspection, logs, or measurement are needed
- Invent an answer to finish a chain when the evidence has run out

## Quick Reference

**The 5-Whys Checklist:**
- [ ] Problem stated specifically and measurably, with a normal baseline
- [ ] Timeline of changes before the failure built
- [ ] Each "why" is factual and backed by evidence, or marked as a hypothesis
- [ ] Branches followed where more than one cause is plausible
- [ ] Alternative explanations checked, not only the first one found
- [ ] Each branch has a stop reason
- [ ] Root cause separated from contributing factors
- [ ] Chain validated backwards, with a counterfactual
- [ ] Countermeasures address root causes, ranked by strength, with an effectiveness check
- [ ] Process/system focus, not blame

## Additional Resources

### Reference Files
- **`references/general-rca-methods.md`** - Other RCA methods, how to choose between them, and the sources behind this skill
- **`references/toyota-origins.md`** - History and principles from Toyota Production System
- **`references/software-patterns.md`** - Common root cause patterns in software

### Example Files
- **`examples/production-incident.md`** - Complete analysis of a production outage
- **`examples/performance-regression.md`** - Tracing a performance degradation
