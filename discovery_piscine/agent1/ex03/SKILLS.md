## Chosen Approach

Using a system prompt allows the AI to follow fixed instructions and produce consistent output instead of choosing its own format every time. This is important when processing multiple candidate profiles because it reduces unnecessary variations and makes the results more predictable and easier to process.

## Chosen Format

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

I chose this format because consistent labeled fields make candidate information easier to extract and process by ATS systems.

## First Card Prompts

**System prompt:**

```
You are an HR recruiter at a technology company that uses ATS software.

Always follow this exact output format, with each item on its own line:

NAME: candidate name
ROLE: current or last role
STRENGTHS:
- short skill summary
- short skill summary
- short skill summary
WATCH OUT: one sentence on a gap or missing information
VERDICT: one sentence with your recommendation

Rules:
- Use only information provided in the candidate profile.
- Give 3 strength bullets at most.
- If information is missing, write "Not provided". Never invent it.
- Plain text only: no Markdown headings, bold or HTML.
- No introductions or conclusions.
```

**User prompt template:**

```
Evaluate the following candidate profile:

{candidate_profile}

Summarize the candidate using the exact output format specified in your system instructions.
```

Without the system prompt, the AI would choose its own structure, length and headings, so cards could differ from one run to the next. It might also add opinions or extra text that would not fit the card and would be harder for an ATS to parse.

## Robustness Rules

1. Define the exact structure: say which fields or sentences to write, in what order, and how many. Without this, the AI chooses its own layout.
2. Say what to do when data is missing: tell it to write "Not provided" and never guess, because real profiles are often incomplete.
3. Say what is forbidden: no Markdown, introductions or extra comments, so the output stays clean on the page.
