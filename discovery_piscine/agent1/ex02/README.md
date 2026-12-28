# Exercise 01 — Format as a Constraint

## Format Tests

### Candidate Profile

Name: Sophie Bernard
Experience: 3 years as customer support manager
Skills: conflict resolution, CRM tools, English (fluent)
Education: Bachelor in Business Administration

### Format A — Labeled Fields (ATS-friendly)

System Prompt:

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

AI Result:

PROFILE: Sophie Bernard is a Business Administration graduate with 3 years of experience as a Customer Support Manager.

STRENGTHS: Strong conflict resolution skills, CRM proficiency, and fluent English.

WATCH OUT: Specific CRM platforms, leadership achievements, and measurable performance results are not provided.

### Format B — Bullet List

System Prompt:

You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

AI Result:

- Sophie Bernard holds a Bachelor’s degree in Business Administration and has 3 years of experience as a Customer Support Manager.
- Strengths include conflict resolution, CRM proficiency, and fluent English communication.
- Specific CRM platforms, leadership achievements, and measurable performance results are not provided.

### Format C — One-line Verdict

System Prompt:

You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

AI Result:

SHORTLIST: Assuming the opening is in customer support or team leadership (no role was specified), Sophie's three years as a customer support manager, conflict resolution and CRM skills, fluent English and business degree make her worth interviewing.

### Recommendation

Format A — Labeled Fields is recommended because its consistent field names make candidate information easier for ATS systems to extract and process.

Format B is readable but less structured, while Format C is useful for quick screening but lacks important details.

## First Card in Code

Unlike the USER_PROMPT in article.py, which holds one fixed request, USER_PROMPT_TEMPLATE contains a {candidate_profile} placeholder that the script replaces with a candidate's profile before sending it. This lets one template be reused for many candidates, so each receives the same instructions and only the data changes.
