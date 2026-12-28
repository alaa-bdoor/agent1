# Exercise 03 — Three Profiles, One Format

## Format Robustness

**Which candidate broke the format:** Mainly the second candidate, Dr. Amina Osei. In several runs her response was cut off: the VERDICT line was missing or the prose stopped mid-sentence. In one run the first candidate's prose was also cut. After raising MAX_TOKENS from 400 to 2000, all six cards were complete.

**How I handled the incomplete profile:** The system prompt says to write "Not provided", never to invent information, and to mark the verdict as INCOMPLETE.

**How I adapted the prose version:** I removed all field names and bullets, asked for one paragraph in a fixed order, and gave fixed sentences for an empty profile.