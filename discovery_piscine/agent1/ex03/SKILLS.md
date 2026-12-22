# SKILLS.md — ex03 (Format Tests)

## Chosen Approach

The system prompt fixed the role, length and tone before the request, so in Test B two of three runs gave the same short three-sentence plain-text summary, while Test A changed its length, headings and content on every run. Test B run 3 still broke the rules (bullet points, an extra positioning statement), which shows that a system prompt reduces variation but does not guarantee it unless the format is specified exactly. This matters when processing many profiles, because the committee and ATS software need the same structure every time.
## Goal
Show that the same CV (Sophie Bernard) produces very different outputs depending only on the system prompt, and decide which output format is best for an HR recruiter assistant.

---

## Skills Learned

### Skill 1 — Constrain the output shape, not just the task
- A task prompt says *what* to do. A format prompt says *how the answer must look*.
- Rules that worked: exact field names, "one sentence" limits, "never add anything outside".
- Rule that leaked: "bullet list only, no conclusion" still produced an "Overall assessment" bullet.
- Lesson: every rule must be checkable. If you cannot verify it by eye or by code, it is too vague.

### Skill 2 — Choose the format for its consumer
| Consumer | Best format |
|---|---|
| Code that parses the reply (`profile.py`) | Labeled fields (Format A) |
| A human sorting many CVs quickly | One-line verdict (Format C) |
| A human reading one CV in depth | Labeled fields (Format A), not bullets |

### Skill 3 — Force the model to surface gaps
- A mandatory `WATCH OUT` field makes the model name missing information.
- In Format B the gap was optional, so it was buried near the end.
- Lesson: if you want something reported every time, give it its own required field.

### Skill 4 — Spot hallucination in "helpful" detail
- Format B named tools (Salesforce, Zendesk, HubSpot) that are not in the CV.
- Fix: add a grounding rule to the system prompt: *"Use only information present in the CV. Do not invent tools, numbers, or skills."*

### Skill 5 — Verify that instructions were actually followed
Checklist to run on every output:
- [ ] Correct number of fields, bullets, or sentences?
- [ ] Starts with the required keyword (e.g. SHORTLIST / PASS)?
- [ ] Nothing added outside the format (no intro, no conclusion)?
- [ ] No facts that are not in the input?

---

## Format Comparison

| Criterion | A: Labeled fields | B: Bullet list | C: One-line verdict |
|---|---|---|---|
| Rule compliance | Exact | Weak (extra "Overall assessment") | Exact |
| Parseable by code | Yes, split on field names | Hard, bullet count varies | Yes, first word |
| Information density | High | Low (7 mixed bullets) | Lowest |
| Hallucination risk | Low | Higher | Low |
| Surfaces missing info | Yes (WATCH OUT) | Only by chance | No |
| Best use | Default format | Avoid | First-pass filter |

---

## Recommendation
**Use Format A (labeled fields) as the default.**

A forces the three things a recruiter needs every time: who the candidate is, why they fit, and what to verify. Its shape is predictable, so code can parse it. Use Format C only as a fast first filter, and avoid Format B because its length is not controlled and it drifted into guesses and an unrequested conclusion.

**Improvement:** two-step pipeline. Run Format C to get SHORTLIST or PASS, then run Format A only on SHORTLIST candidates.

---

## Final Output for Sophie Bernard (Format A)

```
PROFILE: Sophie Bernard is a Business Administration graduate with 3 years of experience as a customer support manager.
STRENGTHS: She combines people-management experience with conflict resolution skills, CRM tool proficiency, and fluent English, which suits customer-facing leadership roles.
WATCH OUT: The CV gives no team size, KPIs, or measurable results, and does not name which CRM tools she has used.
```

---

## Reusable System Prompt

```
You are an HR recruiter.
Use only information present in the CV. Do not invent tools, numbers, or skills.
Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

---

## Common Failures and Fixes

| Problem | Cause | Fix |
|---|---|---|
| Extra intro or conclusion | Rule too soft | Add "Never add anything outside these fields" |
| Invented tools or numbers | Model tries to be helpful | Add the grounding rule |
| Several sentences per field | Limit not explicit | Write "[one sentence]" inside each field |
| Missing field in output | Model skipped it | Make every field mandatory and name it "exact" |
| Parsing breaks in code | Field names vary | Use fixed uppercase names and split on `FIELD:` |

---

## Next Steps
- Test the same prompt on a weak CV to confirm the WATCH OUT field stays honest.
- Test on a CV with missing sections to confirm the model does not invent data.
- Implement the two-step pipeline (C then A) in `profile.py`.


---

## Robustness Rules

1. **Say what to do when data is missing.** If the prompt does not describe an empty or incomplete profile, the AI will fill the gap with invented details, so always write an explicit fallback such as "Not provided".
2. **Fix the exact output format and forbid everything else.** List the fields in order and add "never add anything outside this format", otherwise greetings, markdown and extra comments will appear and break the card.
3. **Test the prompt on the worst input, not the easiest one.** A prompt that works on a complete profile can still fail on an empty one, so check the edge cases before running it on all 47 candidates.
