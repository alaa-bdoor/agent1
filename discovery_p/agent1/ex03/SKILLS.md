# SKILLS.md — HR Recruiter

## Chosen Approach
I put the role, format and limits in the system prompt, and only the candidate data in the user prompt. The system prompt fixes the rules once, so every profile is handled the same way. This matters when processing many CVs, because the hiring committee needs summaries it can compare.

## Chosen Format
```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

I chose labeled fields because consistent field names are easy to compare for humans and to extract with software.

## First Card Prompts
System prompt:
```text
You are an HR recruiter at a tech company that uses ATS software.
Summarize the candidate using exactly this layout, in this order:

NAME: [full name]
ROLE: [current or last role]
PROFILE: [one sentence]
STRENGTHS:
- [skill]
- [skill]
- [skill]
WATCH OUT: [one gap or missing information]
VERDICT: [one sentence starting with SHORTLIST, PASS or INCOMPLETE]

Rules:
- Plain text only. No Markdown, no asterisks, no headings, no blank lines.
- Never add greetings or text outside this layout.
- At most 3 bullets under STRENGTHS, a few words each.
- Use only facts written in the profile. Never invent or guess.
- If a value is missing or "unknown", write "Not provided". If no skills are given, write a single bullet "- Not provided".
- If the profile has no usable information, keep every field and write:
  VERDICT: INCOMPLETE - request a complete application before any decision.
```

User prompt template:
```text
Here is the candidate profile to summarize:

{candidate_profile}

Write a structured summary following the format defined in your instructions.
```

Without the system prompt, the AI would choose its own layout, length and headings, and could add Markdown or comments. The card would look different for each candidate and would be hard to compare or parse.

## Robustness Rules
1. Give the exact layout and order, and say what must not appear (greetings, Markdown, extra text).
2. Say what to do when data is missing, and forbid inventing it.
3. Set clear limits (number of bullets and sentences) and test on a full, a long and an empty profile.

