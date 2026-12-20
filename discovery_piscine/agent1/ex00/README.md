# README.md — ex00

## System Prompt Observations

### Test A — everything in one message

**Prompt:**
```
You are an HR recruiter. Summarize this candidate:
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
```

**Result (run 1):**
Candidate Summary: Alice Martin

Overview: Marketing professional with 5 years of experience, combining content, search, and delivery skills.

Core skills:

SEO: Able to improve organic visibility and search rankings
Copywriting: Produces persuasive, audience-focused content
Project management: Can plan, coordinate, and deliver campaigns on schedule

Strengths:

Well-rounded profile: creative (copywriting) plus analytical (SEO) plus organizational (project management)
Mid-level experience, suited to roles that need independent ownership of campaigns

Likely fit: Content Marketing Manager, SEO/Content Strategist, Digital Marketing Specialist, or Marketing Project Lead.

Gaps to probe (not in the information provided):

Industries and company sizes she has worked in
Measurable results (traffic growth, conversion rates, budgets managed)
Tools used (e.g., Google Analytics, Ahrefs/SEMrush, Asana/Jira)
Team leadership or direct-report experience
Paid media, email, or social experience

Recommendation: Worth advancing to a screening call. Ask for specific campaign outcomes and examples of projects she led end to end.

**Result (run 2):**
Candidate Summary: Alice Martin

    Experience: 5 years in marketing (mid-level professional)

    Core Competencies: SEO, copywriting, and project management

    Key Strengths: Well-rounded blend of content creation, organic growth, and execution—able to write compelling copy, optimize it for search visibility, and oversee campaigns from start to finish.

    Recruiter Takeaway: A versatile candidate well-suited for roles like Content Marketing Manager, SEO Specialist, or Digital Marketing Lead, especially in teams that need someone who can manage both creative execution and project timelines.

    Suggested Next Step / Questions to Ask: Clarify measurable outcomes (e.g., organic traffic growth, conversion rates) and the scale of projects or cross-functional teams she has managed.

**Result (run 3):**
Candidate Summary – Alice Martin

Alice Martin is a marketing professional with 5 years of experience and a skill set spanning SEO, copywriting, and project management. This combination suggests a well-rounded profile capable of planning and executing content-driven marketing work while managing timelines and stakeholders.

Strengths:

    Solid marketing experience at a mid-level

    Practical content skills: SEO and copywriting

    Project management capability, useful for campaign coordination
---

### Test B — system prompt + user message

**System prompt:**
```
You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond in plain text, 3 sentences maximum.
Never add greetings, opinions, or extra commentary.
```

**User message:**
```
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
Write a summary.
```

**Result (run 1):**
Alice Martin is a marketing professional with 5 years of experience. Her core skills include SEO, copywriting, and project management. She is suited to roles requiring content strategy, search optimization, and cross-functional project coordination.

**Result (run 2):**
Alice Martin is a marketing candidate with five years of professional experience. Her core competencies include SEO, copywriting, and project management. Her profile aligns with roles requiring digital content strategy and cross-functional campaign execution.

**Result (run 3):**
Candidate snapshot — Alice Martin

    Experience: 5 years professional experience

    Core competencies: SEO, copywriting, project management

    Profile alignment: Roles involving digital content strategy and cross-functional campaign execution

    Likely fit: Content marketing, digital marketing, SEO content strategy, campaign/project management, brand/content operations roles

Suggested positioning statement:
“Marketing professional with five years of experience spanning SEO, copywriting, and project management. Strong fit for digital content strategy and cross-functional campaign execution roles.”