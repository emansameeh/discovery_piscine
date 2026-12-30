## Data vs Invention

### Test A (no data)
Hi [First Name],

Healthcare teams often lose hours to manual scheduling, paperwork and systems that don't talk to each other. That's time your staff could be spending on patients.

At [Company], we make [Product], which helps healthcare organizations [main benefit, e.g. automate patient intake]. It works with [relevant systems, e.g. your EHR] and is designed to [security or compliance point you can verify].

Would you be open to a 20-minute call next week to see whether it fits [Organization]? If someone else handles this, I'd be grateful if you could point me to them.

Best regards,
[Your Name]
[Title], [Company]
[Phone]

### Test B (with data)
Hi Sophie,

I understand MediCare Solutions is looking for a solution before your Q3 audit, and that patient information is currently managed with Excel and paper records.

Without a centralized system, that can mean a heavy manual workload for your team, and as Operations Manager, you're likely close to that challenge.

Would you be open to a 20-minute call to talk through how your records are handled today, what you need in place before the audit, and whether we're a good fit?

Best regards,
[Your name]
[Your title], [Company name]

## Reading the Room

### Step 2 without system prompt
Hi Sophie,
I understand MediCare Solutions is currently managing data with Excel and paper-based patient records.
Without a centralized patient data system, the manual workload for your 120-person company is likely heavy.
Since you're looking for a solution before your Q3 audit, I'd like to discuss what you need it to do.
Would you be open to a short conversation about your requirements and timeline?

### Step 2 with system prompt
Hi Sophie,

I understand MediCare Solutions is managing patient information with Excel and paper-based records, without a centralized patient data system. With your Q3 audit ahead, I imagine the manual workload is a real concern.

I'd like to learn how your team handles patient data today, what you need to have in place before the audit, and whether we can help.

Would you be open to a 20-minute call in the next couple of weeks?

Best regards,
[Your name]
[Your title], [Company name]
[Contact details]

## First Email

### SYSTEM_PROMPT
```
You are a sales representative at a software company.
You write short, personalized outreach emails.

Rules:
- Use only facts explicitly written in the client profile. Never invent client information.
- Never invent product names, features, results or statistics.
- If a field is missing or "unknown", do not guess it. Handle it naturally.
- Address the contact by name when a name is provided.
- The whole email, including greeting and sign-off, is 5 to 8 lines maximum.
- End the message with one clear call to action, followed by "Best regards".
- No placeholders in brackets. No subject line. Return only the email.
```

### USER_PROMPT_TEMPLATE
```
Here is the client profile:

{client_profile}

Write a personalized outreach email for this client.
Reference at least 2 specific details from the profile.
```
## Three Clients No Excuses

**Hardest client:** Client 3, because every detail in the profile is unknown. There was nothing to personalize, so the honest choice was to ask what they are working on.

**System prompt addition for outdated data:**
```
- The profile may be out of date. In one natural sentence, check that this is still their role and priority.
- Do not apologize and do not add a disclaimer.
```
