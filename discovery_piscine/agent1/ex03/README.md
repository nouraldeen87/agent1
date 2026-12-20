# README.md — ex01

## Format Tests

### Format A — Labeled fields

**System prompt:**
```
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

**Result:**
PROFILE: Sophie Bernard is a Business Administration graduate with 3 years of experience as a customer support manager.

STRENGTHS: She combines proven people-management experience with conflict resolution skills, CRM tool proficiency, and fluent English, making her well suited to customer-facing leadership roles.

WATCH OUT: No quantifiable results (e.g., team size, satisfaction scores, retention rates) are provided, so the real impact of her management experience is unclear.

---

### Format B — Bullet list

**System prompt:**
```
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.
```

**Result:**
- Sophie Bernard brings 3 years of progressive customer support management experience, which signals solid leadership and operational ownership.
- Her conflict resolution skills are a strong fit for escalation handling, retention-focused roles, and team coaching.
- CRM tool proficiency means she should onboard quickly on platforms like Salesforce, Zendesk, or HubSpot, though the specific tools should be confirmed.
- Fluent English supports client-facing communication, but additional languages are not listed and would matter for multilingual markets.
- A Bachelor in Business Administration gives her a sound foundation in management, though it is not specialized in customer experience or operations.
- Missing details to probe in interview: team size managed, KPIs owned (CSAT, NPS, resolution time), and measurable results achieved.
- Overall assessment: a promising mid-level candidate for customer success or support team lead roles, pending verification of achievements and tool expertise.

---

### Format C — One-line verdict

**System prompt:**
```
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.
```

**Result:**
SHORTLIST: Sophie's three years managing customer support, combined with conflict resolution skills, CRM experience, and fluent English, make her a solid fit for customer-facing or team-lead roles.

---

### Recommendation

**Use Format A (labeled fields) as the default.**

| Criterion | A: Labeled fields | B: Bullet list | C: One-line verdict |
|---|---|---|---|
| Rule compliance | Exact: 3 fields, nothing outside them | Weak: the last bullet is an "Overall assessment", which breaks "no conclusion" | Exact |
| Parseable by code | Yes, split on `PROFILE:` / `STRENGTHS:` / `WATCH OUT:` | Hard: the number of bullets varies | Yes, first word is the decision |
| Info per second of reading | High | Low: 7 bullets, mixed importance | Lowest: no gap or risk shown |
| Hallucination risk | Low: sticks to the CV facts | Higher: invents tools (Salesforce, Zendesk, HubSpot) not in the CV | Low |
| Surfaces what is missing | Yes: WATCH OUT is mandatory | Only if the model chooses to | No |
| Auditable decision | Partly: the reasoning is visible, the verdict is not | No verdict | Verdict, but the reason is thin |

**Why A wins:** a recruiter needs three things: who the candidate is, why they fit, and what to verify. A forces all three every time, with a predictable shape the code in `profile.py` can parse.

**When to use C:** as a fast first filter over many CVs, because a one-word verdict is easy to sort on.

**When to avoid B:** its length is not controlled by the prompt ("one sentence per bullet" caps the sentences, not the number of bullets), and it drifted into assumptions and an unrequested conclusion.

**Improvement:** a two-step pipeline. Run C to get SHORTLIST or PASS, then run A only on the SHORTLIST candidates.

### First Card Prompts

System prompt:

You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.

Always respond with exactly this format, line by line:
NAME: [candidate full name]
ROLE: [current or last role]
SKILLS:
- [skill 1]
- [skill 2]
- [skill 3]
VERDICT: [one sentence recruiter verdict]

Rules:
- Maximum 3 skills. Choose the most relevant ones.
- Plain text only. No markdown, no bold, no headings, no extra symbols.
- Never add greetings, opinions, or anything outside this format.
- Use only the information given. Never invent details.
- If a piece of information is missing, write "Not provided" for that field.

User prompt template:

Here is the candidate profile to summarize:

{candidate_profile}

Write a structured summary following the format defined in your instructions.

Without the system prompt: Without a system prompt the AI would choose its own structure for each candidate, so headings, length and wording would change between runs. The card would then show unpredictable text instead of a fixed name, role, skills and verdict.


### Format Robustness

Which candidate broke my format and what happened: Candidate 3 was the risk case because the profile contains no information at all. Without a rule for this situation, the AI would have had to guess a name, a role and skills to fill the fixed format. In my final run no candidate broke the format, because the system prompt already told the AI what to do with missing data.

How I handled the incomplete profile: I added an explicit rule to SYSTEM_PROMPT_LABELED: write "Not provided" for any missing field, and if there is no usable information at all, keep the exact format with "Not provided" for NAME and ROLE, "- Not provided" as the only skill, and "Insufficient information to assess this candidate." as the VERDICT. As a result, Candidate 3 produced a valid card with no invented details.

How I adapted my system prompt for the prose version: I kept the same information (name and role, up to 3 skills, one verdict) and the same missing-data rule, but removed all field names, bullet points and line breaks and asked for one short paragraph of 2 to 3 plain sentences. For Candidate 3 the prose prompt asks for a single sentence saying that no information was provided, which is what the AI returned.
