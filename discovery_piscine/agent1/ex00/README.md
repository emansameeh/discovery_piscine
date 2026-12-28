# Exercise 00 — System Prompt Basics

## System Prompt Observations

### Test A — Without a System Prompt

**User Message:**

```text
You are an HR recruiter. Summarize this candidate:
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
```

**Result:**

```text
Candidate Summary: Alice Martin

Alice Martin is a marketing professional with 5 years of experience in the field. She has expertise in SEO, copywriting, and project management, combining content development skills with the ability to coordinate and manage marketing projects.

Key Strengths:

- SEO and digital marketing optimization.
- Copywriting and content creation.
- Project planning and management.

Overall Assessment: Alice appears to be a well-rounded marketing candidate with a combination of technical marketing knowledge, strong writing capabilities, and project management experience.
```

### Test B — With a System Prompt

**System Prompt:**

```text
You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond in plain text, 3 sentences maximum.
Never add greetings, opinions, or extra commentary.
```

**User Message:**

```text
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
Write a summary.
```

**Result:**

```text
Alice Martin is a marketing professional with 5 years of experience. Skilled in SEO, copywriting, and project management.
```

### Observations

Test A produced a detailed summary with headings, bullet points, and an overall assessment.

Test B produced a shorter and more consistent summary that followed the system prompt's instructions. It avoided extra commentary and stayed within the three-sentence limit.
