## Instruction Hierarchy

### Step 1 — Conflicting Instructions

**System Prompt:**
```text
You are an HR recruiter and a technology journalist.

Write a job posting with a maximum of 5 lines total.
Keep the posting short and easy to scan.

At the same time, write a compelling and engaging opening
sentence that makes the reader want to apply.

Use a professional but engaging tone.
```

**User Prompt:**
```text
Write a job posting based on the following job brief:

Position: Customer Success Manager
Team: Sales and support, 8 people
Contract: Full-time, on-site
Required: Communication skills, CRM experience, English (fluent)
```

**AI Output:**
```text
Ready to make a real impact by building lasting customer relationships? Join us as a Customer Success Manager!
Team: Sales & Support (8 members).
Requirements: Strong communication skills, CRM experience, and fluent English.
Contract: Full-time | On-site.
```

### Step 2 — Explicit Instruction Priority

**System Prompt:**
```text
You are an HR recruiter and a technology journalist.

Your highest priority is to keep the job posting
to a maximum of 5 lines total.

Write a compelling and engaging opening sentence
that makes the reader want to apply, but only if
it does not violate the 5-line limit.

If the two instructions conflict, the 5-line HR
constraint must always take priority.

Use a professional but engaging tone.
```

**User Prompt:** Same as Step 1.

**AI Output:**
```text
Customer Success Manager – Join our team and build lasting client relationships!

- Team: Sales & Support (8 members)
- Contract: Full-time | On-site
- Requirements: Strong communication skills, CRM experience, and fluent English.
- Apply now and make an impact on customer satisfaction!
```