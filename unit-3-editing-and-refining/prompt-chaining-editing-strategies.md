# Prompt Chaining — Editing Your Documentation with AI
## Unit 3 Reference Card

**JPDocu School of Technical Writing | www.jpdocu.com**
*"Technical writing is easy, after all it's just plain docu."*

---

## What Is Prompt Chaining?

Prompt chaining is the practice of breaking a complex task into a sequence of targeted prompts — where the output of each step feeds into the next. Instead of asking the AI to fix everything at once, you send one focused instruction, review the result, then send the next.

This gives you control and verifiability at every step. If something goes wrong, you know exactly which prompt introduced the problem.

---

## What the AI Industry Says

Three competing companies independently recommend the same approach:

**Anthropic (Claude)**
*"Prompt chaining breaks complex tasks into smaller sequential steps. Each prompt handles one stage, and the output feeds into the next. Use it when a single prompt produces inconsistent results, or when intermediate validation adds value."*
[Anthropic — Best Practices for Prompt Engineering](https://claude.com/blog/best-practices-for-prompt-engineering)

**Google (Gemini)**
*"For complex tasks that involve multiple sequential steps, make each step a prompt and chain the prompts together. The output of one prompt becomes the input of the next."*
[Google — Gemini Prompting Introduction](https://ai.google.dev/gemini-api/docs/prompting-intro)

**OpenAI (ChatGPT)**
Recommends decomposing complex requests into sub-tasks and confirming each is completed before moving to the next.
[OpenAI — Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)

---

## Why It Matters for Technical Writers

When you ask AI to fix multiple problems in one prompt, you cannot reliably verify the output. You do not know which change introduced which result. You lose control.

Prompt chaining restores that control. Each pass is narrow. Each pass is reviewable. And you make the final decision on every change.

---

## The Three Editing Strategies in This Course

These are three forms of prompt chaining you can use to edit a documentation draft:

### Strategy 1 — Fix in the same conversation
Stay in the conversation. Give the model one specific instruction. Review the result. Then give the next instruction.

**Example prompts:**
- *"Standardise all references to two-factor authentication — use only this term throughout."*
- *"Rewrite any steps that describe more than one action. Each step should describe a single action only."*
- *"Review this document for active voice, second-person address, and imperative mood. List any sentences that violate these and suggest corrections."*

---

### Strategy 2 — Give the model a style target
Instead of telling the model what to fix, show it the standard you want it to meet. Upload a style guide or sample of approved documentation and ask it to align the draft to that standard.

**Example prompt:**
- *"I have attached a style guide. Review the procedure below against the rules in this style guide. List any violations, state which rule is violated, and suggest a correction for each one."*

This is grounding applied to editing — the same principle as uploading a source document earlier in the course, now applied to editorial standards.

---

### Strategy 3 — Change one thing at a time
When you know exactly what needs to change, quote the specific sentence and give a precise instruction. The rest of the document stays unchanged.

**Example prompt:**
- *"Step 3 contains an incorrect UI label. The correct label on the GitHub interface is 'Password and authentication', not 'Security settings'. Please correct step 3 only."*

---

## The LAST Check — What to Verify After Every AI Edit

After each prompt in the chain, apply the LAST check:

- **L — Labels** — Did the model rename a user interface element? Always verify labels against the live product.
- **A — Active voice** — Has passive voice crept back in? Check the whole document, not just the sections you targeted.
- **S — Steps** — Did the model add a step that was not in your source? Read every step after an AI edit.
- **T — Terminology** — Did the model miss a buried instance? AI editing is not a search-and-replace. Check the full document.

**LAST. Labels, Active voice, Steps, Terminology. Check them every time.**

---

## Further Resources

- **[Prompt Engineering Frameworks](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-2-writing-the-first-draft/prompt-engineering-frameworks.md)** — The four-part prompt structure (Role, Context, Task, Constraints) with evidence from Anthropic, OpenAI, and Google
- **[AI Review Checklist](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-2-writing-the-first-draft/ai-review-checklist.md)** — The four review questions with concrete actions
- **[Common AI Draft Gaps](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-2-writing-the-first-draft/common-ai-draft-gaps.md)** — What AI typically misses and what to do about it
- **[JPDocu Style Guide](https://github.com/JordanStanchev/Getting-Started-as-User-Assistance-Developer/blob/master/Sample%20Style%20Guide.pdf)** — The style guide used in the Unit 3 exercise

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*"Technical writing is easy, after all it's just plain docu."*
*Sources verified July 2026*
