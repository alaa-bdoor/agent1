# Exercise 01 — Format as a Constraint

## Format Tests

### Format A — Labeled fields
System prompt:
```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```
Result (sample by Claude):
```text
PROFILE: Sophie Bernard is a customer support manager with 3 years of experience and a Bachelor in Business Administration.
STRENGTHS: She brings conflict resolution skills, CRM tool knowledge and fluent English.
WATCH OUT: Team size and measurable achievements are not mentioned.
```

### Format B — Bullet list
System prompt:
```text
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.
```
Result (sample by Claude):
```text
- Sophie Bernard has 3 years of experience as a customer support manager.
- She is skilled in conflict resolution and CRM tools.
- She is fluent in English.
- She holds a Bachelor in Business Administration.
```

### Format C — One-line verdict
System prompt:
```text
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.
```
Result (sample by Claude):
```text
SHORTLIST: Sophie Bernard has relevant management experience, conflict resolution and CRM skills, and a business degree.
```

### Recommendation
I recommend Format A because its fixed field names are the most reliable for an ATS to parse. It also shows gaps clearly, while Format B can change length and Format C loses detail.

