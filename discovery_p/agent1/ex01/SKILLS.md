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
I chose labeled fields because consistent field names are easy to compare and to extract with software.

