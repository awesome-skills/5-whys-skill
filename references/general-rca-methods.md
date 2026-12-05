# General Root Cause Analysis: Methods, Selection, and Sources

This file covers root cause analysis (RCA) more broadly than the 5-whys technique. Use it to pick a method, and to check that a 5-whys chain is not the only thing you have looked at.

## What RCA Is

RCA is a family of methods for identifying the causes of a fault or problem, with the aim of preventing it from recurring. A common working definition: a root cause is a factor whose removal would prevent the problem from recurring. A causal factor contributes to the problem but does not on its own guarantee non-recurrence.

A generic RCA process (as described in the Wikipedia article "Root cause analysis"):

1. Identify and describe the problem clearly.
2. Establish a timeline from the normal situation to the moment of the problem.
3. Distinguish root causes from other causal factors (for example by correlating events).
4. Build a causal graph linking the root cause to the problem.

Then define countermeasures, verify them, and check their effectiveness over time.

## Choosing a Method

| Method | What it is good for | Limits | Typical use |
|--------|--------------------|--------|-------------|
| **5-whys** | Following one causal path quickly from symptom to a controllable cause | Single-path bias; depth does not guarantee the right cause; results vary by investigator | Simple to moderate problems, or one branch of a bigger analysis |
| **Timeline / change analysis** | Establishing the sequence of events and what changed before the failure | Shows order, not cause; needs good records | Almost every incident; do it first |
| **Fishbone (Ishikawa) diagram** | Brainstorming across cause categories to avoid tunnel vision | Shows possibilities, not which ones are real; needs follow-up | Early exploration of an unknown problem |
| **Fault tree analysis (FTA)** | Logical AND/OR analysis of how failures combine in complex systems | Effort grows quickly; needs a system model | Safety-critical or complex engineered systems |
| **FMEA** (failure mode and effects analysis) | Anticipating how components fail and how each failure is detected or mitigated | Proactive; can be large | Design reviews; cross-checking defenses |
| **Barrier analysis** | Listing the defenses that should have stopped a chain and checking which were missing or weak | Depends on knowing which barriers exist | Post-incident review; checking controls |
| **Bowtie analysis** | One picture with threats and consequences on either side of an event, with barriers on each side | Needs a risk model | Risk management; proactive defense checks |
| **Pareto analysis** | Finding which causes account for most of the impact | Says what is frequent, not why | Prioritizing across many recurring problems |
| **Process mapping / control charts** | Spotting where a process drifts or deviates | Needs data | Recurring process or quality problems |
| **Case-based reasoning / comparative timeline** | Comparing with a similar past incident | Needs an archive of past cases | Teams with a history of incidents |

ISO/IEC 31010 (risk assessment techniques) lists several of these as RCA-relevant, including five whys, FMEA, fault tree analysis, Ishikawa diagrams, and Pareto analysis.

**Rule of thumb:** use a timeline first, a fishbone or similar breadth check second, and then go deep with 5-whys or FTA on the branches that the evidence supports.

## Practical Guidance Across Methods

**Interviews and questions**
- Ask open, neutral questions. Leading or accusatory questions close people down and produce the answer the questioner expected.
- Confirm facts against records, not only memory. Compare what people say with logs and data.
- Interview people who saw the problem from different positions (operators, developers, support, management) because each sees different causes.

**Evidence**
- Record the evidence for every causal claim. Mark claims as verified, probable, or hypothesis.
- Keep the disconfirming evidence. An RCA that only lists supporting evidence is a story.

**Causes and corrective actions**
- A root cause points to a system, process, or design. "Person X did it" is a fact about an event, not a cause.
- Prefer corrective actions higher in the hierarchy of controls: eliminate, then engineer (automation, forced functions, mistake-proofing), then standardize, then warn or train. Training-only fixes are the weakest.
- Avoid adding a new administrative requirement or training as the default response. Check whether it addresses the root cause.

**Verification and follow-up**
- Each countermeasure needs an owner, a date, and a measurable check.
- Revisit the RCA when the problem recurs. Recurrence is evidence that the root cause was wrong or incomplete.

## Common Failure Modes of RCA

- **Stopping at the first plausible cause** (premature closure).
- **Hindsight bias**: judging past decisions with information that was not available then.
- **Confirmation bias**: looking only for evidence that supports the favored explanation.
- **Blame**: stopping at human error without asking what allowed it.
- **Single-cause assumption** for failures that have several contributing causes.
- **Action without verification**: declaring success before the countermeasure has been tested.

## Sources

Primary sources the 5-whys literature relies on:

- Ohno, Taiichi (1988). *Toyota Production System: Beyond Large-Scale Production.* Productivity Press. ISBN 0-915299-14-3. (The origin of the "ask why five times" practice in Toyota's production system; see also `toyota-origins.md`.)
- Serrat, Olivier (2009). "The Five Whys Technique." Asian Development Bank. Reissued as Serrat, Olivier (2017). "The Five Whys Technique." In *Knowledge Solutions*, pp. 307–310, Springer. doi:10.1007/978-981-10-0983-9_32. (Source of the "too basic to reach root-cause depth on its own" caveat, the advice to verify each answer on the spot, and the note that more or fewer than five whys may be needed.)
- Card, Alan J. (2017). "The problem with '5 whys'." *BMJ Quality & Safety* 26(8): 671–677. doi:10.1136/bmjqs-2016-005849. (Critique that the fixed depth of five does not correlate with the root cause, and a recommendation to use other RCA tools.)
- ISO/IEC 31010:2019, *Risk management – Risk assessment techniques.* (Lists the RCA-relevant techniques above.)

Further sources cited by the Wikipedia "Root cause analysis" article (read in full; the article is a secondary source, so cite the originals where you can):

- Wilson, Paul F.; Dell, Larry D.; Anderson, Gaylord F. (1993). *Root Cause Analysis: A Tool for Total Quality Management.* Milwaukee: ASQ Quality Press. ISBN 0-87389-163-5.
- Landsittel, Douglas; Srivastava, Avantika; Kropf, Kristin (2020). "A Narrative Review of Methods for Causal Inference and Associated Educational Resources." *Quality Management in Health Care* 29(4): 260–269. doi:10.1097/QMH.0000000000000276.
- IATA (2016). "Root Cause Analysis for Civil Aviation Authorities and Air Navigation Service Providers." (Archived copy; no DOI.)
- OSHA/EPA. "FactSheet: The Importance of Root Cause Analysis During Incident Investigation." (PDF.)
- Manna, Zohar; Pnueli, Amir (1995). *Temporal Verification of Reactive Systems: Safety.* Springer. ISBN 978-0387944593. (Cited in the article for reactive-systems methods; not needed for general RCA.)
- Toyota Motor Corporation (2003). "The 'Thinking' Production System" (PDF). Background on the practice.

The ISO/IEC 31010 edition year (2019) was not stated by the article and is still to be verified against the standard itself.

When quoting, cite the primary source where one is listed here, and do not rely on the summary alone.

## Points the Wikipedia RCA Article Makes (verbatim paraphrases)

- **Definition of root cause:** a factor is the root cause "if removing it prevents the problem from recurring." A causal factor "does not prevent its recurrence with certainty."
- **Five whys, Ishikawa, and rigor:** Ishikawa and 5-whys "are not rigorous enough for conducting a root-cause analysis"; the article suggests methods developed in the year 2000 or later, for modern sociotechnical environments.
- **Four challenges in practice:**
  1. Important information is often missing, because not everything can be monitored and stored for long.
  2. Distributed monitoring can produce very large event volumes, which makes it hard to find the relevant events.
  3. There may be more than one root cause, and this "can make the causal graph very difficult to establish."
  4. Analysis can stop at a level that is "'root' to the eyes of the investigator." The article's example is a lubricant vendor switch, whose "root cause" would not have prevented other, more severe failures.
- **Verifying corrective actions:** the article calls the extent-of-cause review "an Achilles heel" for most organizations, and says that an RCA must be reopened if the desired results are not achieved.
- **Corrective-action guidance:** the Hierarchy of Hazard Controls and Lean Mistake Proofing are the suggested guides, because they "have a much higher likelihood of preventing recurrence."
- **Bowtie:** the event sits in the centre, hazards and defenses on the left, and consequences on the right; it is used to "proactively evaluate the effectiveness of those defenses."
- **Barrier analysis:** list the defenses, then look for gaps where requirements or barriers were bypassed.
- **IT caveat:** RCA in IT "cannot always be compared" with its use in safety-critical industries, and "there is no root cause" has become a common saying in IT.
- **Socratic questioning:** follow-up questions aim to reach "the deepest-seated root causes."

On the number of whys, the article gives an observation: "it commonly takes around 5 times asking 'why'" for the investigating team, and it does not treat five as a fixed rule.
