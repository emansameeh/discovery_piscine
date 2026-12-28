# Exercise 03 — Three Profiles, One Format

## Format Robustness

**Which candidate broke the format:** In the final run, none of the three broke it. Candidate 3 (all fields unknown) was the main risk, because there was nothing to summarize and the AI could have invented details or dropped fields.

**How I handled the incomplete profile:** I told the AI to keep every field, write "Not provided" for missing data, never invent it, and ask for a complete profile in the verdict.

**How I adapted the prompt for the prose version:** Removing the labels was not enough, so I defined exactly 5 sentences in a fixed order (name, role, strengths, gap, recommendation) and banned labels and bullets. One limit I noticed: the prose cards left out languages, and Dr. Osei's gap differs from the labeled card, so "same information" should still be checked by a human.
