# Common Gaps in AI-Generated Documentation
## Unit 2 Reference Card

**JPDocu School of Technical Writing | www.jpdocu.com**
*"Technical writing is easy, after all it's just plain docu."*

---

> AI tools produce first drafts, not finished documentation. Knowing where AI drafts typically fall short helps you review faster and catch problems before they reach your users.

---

## Where AI Drafts Typically Have Gaps

### Navigation instructions
AI tools often give vague navigation paths like "Go to Settings." In most software products, there are multiple Settings pages — account settings, repository settings, organisation settings, project settings. A user who is new to the platform will go to the wrong one.

**What to do:** Replace every vague navigation instruction with a precise path. Example: *"Click your profile picture in the top-right corner and select Settings."*

---

### Version sensitivity
AI models are trained on data up to a certain date. If the product interface has changed since then, the steps may be outdated — wrong button labels, missing steps, or a completely different workflow.

**What to do:** Always verify the procedure against the live product at the time of writing. Never assume the AI's version matches the current interface.

---

### Error handling and recovery
AI drafts almost never include what to do when something goes wrong. What happens if the QR code does not scan? What if the user gets an error message? What if they lose their phone? These are exactly the situations where users need documentation most.

**What to do:** After reviewing the happy path, ask "what could go wrong at each step?" Add a note or link for every realistic failure scenario.

---

### Safety-critical warnings
Information that must be acted on before it is too late is often missing or underemphasised. For example, in a two-factor authentication procedure, users must save their backup codes before completing setup — if they do not, and they lose their device, they are locked out of their account permanently.

**What to do:** Identify any step where missing information could cause irreversible harm or data loss. Add a prominent warning — not a footnote.

---

### Audience assumptions
AI drafts are written for an imaginary average reader. They may assume platform familiarity, technical vocabulary, or prior knowledge that your specific audience does not have.

**What to do:** Read the draft through the eyes of your least experienced reader. Anywhere they would be confused or stuck, add context.

---

### Terminology inconsistency
AI tools may use different terms for the same concept within the same draft — "two-factor authentication," "2FA," and "MFA" might all appear in different steps. This creates confusion and inconsistency with the rest of your documentation.

**What to do:** Decide on the correct term for your product and audience, then standardise it throughout the document.

---

## Quick Reference

| Gap type | What to look for | What to do |
|---|---|---|
| Navigation | Vague paths ("Go to Settings") | Add precise step-by-step navigation |
| Version | Interface may be outdated | Verify against the live product |
| Error handling | Missing failure scenarios | Add recovery steps for likely errors |
| Safety warnings | Critical info buried or missing | Add prominent warnings before it is too late |
| Audience | Assumes wrong knowledge level | Read as your least experienced user |
| Terminology | Inconsistent terms for same concept | Pick one term and standardise |

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*"Technical writing is easy, after all it's just plain docu."*
