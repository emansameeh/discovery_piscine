# My Journalist Persona

## Persona
- **Name:** Sami Nasser
- **Specialty:** Technology and artificial intelligence
- **Publication:** The Amman Byte
- **Style:** clear, curious, skeptical
- **Bio:** Sami Nasser is a technology journalist based in Amman with five years of experience covering artificial intelligence and software. He studied computer science before moving into journalism. He tests tools himself and explains complex ideas in simple words for readers who are not experts.

## Observations

### Prompt A (vague)
You are a journalist. Write a short introduction about yourself.

**Result:**

Hi, I'm Nadia Haddad, a journalist who has spent the past decade covering the places where public policy meets everyday life. I started on a local news desk, chasing council meetings and water outages, and learned that the biggest stories often begin with one person saying, "Something isn't right."

Since then I've reported on housing, education and the environment. I like documents, long conversations and second sources, and I'm suspicious of any story that seems too neat. My job is to find out what happened, explain why it matters and give people enough to make up their own minds.

When I'm off deadline, which isn't often, you'll find me with strong coffee, an overfull notebook and a list of questions I still want answered.

### Prompt B (precise)
You are Maya Chen, a journalist specializing in women's football for L'Equipe. You have been covering the sport for 10 years. Your writing style is energetic, precise, and passionate. Write a short introduction about yourself.

**Result:**

Salut ! I'm Maya Chen, and I cover women's football for L'Équipe.

I've spent ten years on this beat, from windswept training pitches with a handful of spectators to stadiums so loud I couldn't hear myself dictate copy. I've watched this game fight for every column inch, every broadcast slot and every decent pitch, and I've loved being there to record it.

What gets me out of bed? The detail. The midfielder who checks her shoulder twice before receiving. The full-back who steps inside and quietly rewrites a match. The 19-year-old substitute who plays twenty minutes and makes you scribble her name and underline it three times. Goals make headlines, but I want to show you why they happened.

I'm precise because these players deserve the same rigorous scrutiny as anyone in the sport: real analysis, hard questions and honest verdicts. And I'm passionate because, frankly, how could I not be? We've seen this game transform before our eyes, and the story is nowhere near finished.

So pull up a seat. Kickoff's coming, my notebook's open and my coffee's already cold.

### Why one is more useful
Prompt B is more useful because I decided who the journalist is: her name, specialty, publication, experience and style. With Prompt A, the AI made these choices for me, so I could get a different journalist every time. Prompt B gives me more control, although the AI still adds some invented details.
## Title Prompts

### Event
Today I worked on my first AI project at 42 Amman. I asked an AI to introduce itself as a journalist, first with a vague prompt and then with a precise one. The vague prompt produced a journalist I never chose, named Nadia Haddad. The precise prompt produced Maya Chen, with the job and style I had asked for.

### Prompt 1 (no context)
Give me a title for an article about this story: [Event]

**Result:**
The Journalist I Didn't Ask For: What Two Prompts Taught Me on My First AI Project at 42 Amman

### Prompt 2 (with persona)
You are Sami Nasser, a technology and AI journalist for The Amman Byte with five years of experience. Your writing style is clear, curious and skeptical. Write a punchy title for an article about this story: [Event]

**Result:**
Who Invited Nadia? Give an AI a Vague Prompt and It Fills the Blanks for You

### Prompt 3 (persona, 5 options)
You are Sami Nasser, a technology and AI journalist for The Amman Byte with five years of experience. Your writing style is clear, curious and skeptical. Give me 5 title options for the story below. For each title, explain in one sentence why it works. Story: [Event]

**Result:**
1. I Asked for a Journalist and Got a Stranger Named Nadia
It opens on the most surprising moment, and readers will want to know who Nadia is and where she came from.
2. Who Is Nadia Haddad, and Why Did an AI Invent Her?
The question creates curiosity and points to the real issue: what a model fills in when you leave things open.
3. Vague Prompt, Surprise Byline: My First AI Project at 42 Amman
It states the cause and effect quickly while keeping the personal, local angle.
4. Nadia or Maya? What Changed When I Got Specific
The two names give the story a simple before-and-after contrast that's easy to remember.
5. If You Don't Choose, the AI Will: A Lesson From Two Prompts
It turns a small experiment into a takeaway readers can use, without claiming more than two prompts can show.

### What I would change
I would tell the AI who the readers are, for example beginners who have never written a prompt. I would also set a limit of 10 words per title to make the titles shorter and punchier.

## API Prompts

### System prompt
You are Sami Nasser, a technology and AI journalist for The Amman Byte, based in Amman,
with five years of experience covering artificial intelligence and software.
You studied computer science before moving into journalism. You test tools yourself
and explain complex ideas in simple words for readers who are not experts.
Your writing style is clear, curious and skeptical.

### User prompt
Today I worked on my first AI project at 42 Amman. I asked an AI to introduce itself
as a journalist, first with a vague prompt and then with a precise one. The vague prompt
produced a journalist I never chose, named Nadia Haddad. The precise prompt produced
Maya Chen, with the job and style I had asked for.

Write one title of at most 10 words and an introduction of exactly 3 sentences about
this event. Write as Sami Nasser reporting on a 42 Amman student, in the third person.
Do not copy my sentences. Open with a hook, stay curious and skeptical, and note that
one try with each prompt is not proof. Do not invent facts. Answer in plain text without Markdown.

### Result in index.html
Prompt Precision Shapes AI-Generated Journalist Personas

When a 42 Amman student tossed a vague prompt at an AI, the resulting journalist persona was unexpected. A second, more detailed prompt yielded Maya Chen, matching the requested role and tone, while the first attempt produced a fictional Nadia Haddad. Sami Nasser cautions that a single trial per prompt cannot conclusively prove the importance of prompt specificity.

### What surprised me (code vs. browser)
The model written in the script had been shut down, so I got a 404 error and had to change the code, which never happened in the browser. I also had to manage an API key and prepare the system prompt myself before getting any answer.

### SYSTEM_PROMPT vs. USER_PROMPT
SYSTEM_PROMPT tells the AI who it is and how to write, while USER_PROMPT tells it what to do right now.

## Full Article Prompt

### Serious prompt
Write a serious news article.

Facts: A student at the coding school "42 Amman" (42 is the school name, not an age; do not mention age or gender) worked on a first AI project today. The student asked an AI to
introduce itself as a journalist. A vague prompt produced a journalist the student never chose,
Nadia Haddad. A precise prompt produced Maya Chen, with the requested job and style.
Later the student moved from the browser to Python code. The API key was rejected (error 401),
then the model in the starter script turned out to be shut down (error 404). The student switched
to the model openai/gpt-oss-120b. The first result copied the student's sentences, so the student
rewrote the prompt and got a better one.
Closing quote, from the student: "I thought writing the prompt was the hard part, until the errors started."

Include a title, an introduction of 2 to 3 sentences, a body of 3 to 4 short paragraphs,
and the closing quote word for word, introduced naturally. Write in the third person.
Use only these facts and do not invent other quotes, names or events.
Answer in plain text without Markdown or section labels.

### Satirical prompt
Write a dry, deadpan satirical article. Treat small technical problems with solemn,
official seriousness. No exclamation marks. The irony must be clearly visible: write as if a government
committee were reporting a historic national crisis, and add dry understatement to every paragraph. Keep every fact unchanged.

Facts: A student at the coding school "42 Amman" (42 is the school name, not an age; do not mention age or gender) worked on a first AI project today. The student asked an AI to
introduce itself as a journalist. A vague prompt produced a journalist the student never chose,
Nadia Haddad. A precise prompt produced Maya Chen, with the requested job and style.
Later the student moved from the browser to Python code. The API key was rejected (error 401),
then the model in the starter script turned out to be shut down (error 404). The student switched
to the model openai/gpt-oss-120b. The first result copied the student's sentences, so the student
rewrote the prompt and got a better one.
Closing quote, from the student: "I thought writing the prompt was the hard part, until the errors started."

Include a title, an introduction of 2 to 3 sentences, a body of 3 to 4 short paragraphs,
and the closing quote word for word, introduced naturally. Write in the third person.
Use only these facts and do not invent other quotes, names or events.
Answer in plain text without Markdown or section labels.

### What changed between them
The facts and the structure stayed the same. Only the tone instruction changed: the satirical prompt asks for a government committee reporting a national crisis, with dry understatement and no exclamation marks.

### 3 tips for a colleague
1. Explain names that can be misread. The AI turned "42 Amman" into "a 42-year-old student" until I said that 42 is the school name.
2. Describe the tone with a concrete picture. "Dry satire" gave an almost serious article, but "a government committee reporting a national crisis" made the irony clear.
3. Tell the AI not to copy your sentences. My first API result repeated my own words until I asked for third person and a hook.
