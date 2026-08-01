# Prompt Engineering — What the AI Makers Say
## Reference Card for Technical Writers

**JPDocu School of Technical Writing | www.jpdocu.com**
*"Technical writing is easy, after all it's just plain docu."*

---

## Where This Comes From

Three competing AI companies — Anthropic (Claude), OpenAI (ChatGPT), and Google (Gemini) — have each published official guidance on how to write effective prompts. Despite being competitors, their recommendations converge on the same core principles.

This is as close to a de-facto standard as the AI field currently has.

---

## What They All Agree On

### 1. Be clear about role and identity

**Anthropic:** *"Tell the model exactly what you want to see. Use direct action verbs."*

**OpenAI:** *"Describe the assistant's purpose and communication style."*

**Google:** *"Place essential behavioral constraints and role definitions at the beginning."*

**In practice:** Start your prompt by telling the model who it is for this task. *"You are a technical writer at a software company."*

---

### 2. Provide context

**Anthropic:** *"Explain why something matters to help the model understand your goals. Describe how your output will be used."*

**OpenAI:** *"Include relevant proprietary or specialized data the model wasn't trained on."*

**Google:** *"Include necessary background details rather than assuming the model has all required information."*

**In practice:** Tell the model who the audience is, what they already know, and what the situation is. *"You are writing for software developers who are new to GitHub and have never set up two-factor authentication before."*

---

### 3. Define the task specifically

**Anthropic:** *"Be specific. Include clear constraints about format, timeline, and structure."*

**OpenAI:** *"Provide guidance on rules, requirements, and constraints."*

**Google:** *"Provide clear and specific instructions."*

**In practice:** State exactly what you want produced. *"Write a step-by-step procedure for enabling two-factor authentication on a GitHub account."*

---

### 4. Specify the format and constraints

**Anthropic:** *"Tell the model what TO do rather than what NOT to do. Match your prompt's formatting style to desired output."*

**OpenAI:** *"Use Markdown headers and lists to mark distinct sections."*

**Google:** *"Explicitly explain ambiguous terms and define output requirements."*

**In practice:** Define format, structure, and limits. *"Use numbered steps, active voice, and imperative mood. Maximum 12 steps."*

---

## The TW Four-Part Structure

These four principles map directly into the framework used in this course:

- **Role** — who the model is writing as (covers identity and style)
- **Context** — the situation and the audience (covers background and purpose)
- **Task** — what to produce (covers the specific objective)
- **Constraints** — format and limits (covers output requirements)

---

## A Complete Example

Here is the prompt used in the Unit 2 demo, with each part labelled:

> **[Role]** You are a technical writer at a software company.
> **[Context]** You are writing for software developers who are new to GitHub and have never set up two-factor authentication before.
> **[Task]** Write a step-by-step procedure for enabling two-factor authentication on a GitHub account.
> **[Constraints]** Use numbered steps, active voice, and imperative mood. Maximum 12 steps.

In practice, you write it as a single natural instruction — the labels are just to help you build the habit:

*"You are a technical writer at a software company. You are writing for software developers who are new to GitHub and have never set up two-factor authentication before. Write a step-by-step procedure for enabling two-factor authentication on a GitHub account. Use numbered steps, active voice, and imperative mood. Maximum 12 steps."*

---

## The Official Sources

Read the original guidance from each provider:

- **Anthropic** — [Best Practices for Prompt Engineering](https://claude.com/blog/best-practices-for-prompt-engineering)
- **Anthropic** — [Claude Prompting Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- **OpenAI** — [Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- **Google** — [Gemini Prompting Introduction](https://ai.google.dev/gemini-api/docs/prompting-intro)

---

## Why This Matters for Technical Writers

Technical writers already practice every one of these principles — just not for AI prompts:

- You define your audience before you write
- You gather context from subject matter experts
- You work from a clear task or work order
- You follow style guide constraints on format, tone, and structure

Prompt engineering is not a new skill. It is applying the skills you already have to a new tool.

---

## Going Further — Prompt Chaining

Once you are comfortable writing structured prompts, the next step is **prompt chaining** — breaking a complex task into a sequence of targeted prompts, where the output of each step feeds into the next.

In Unit 3 of this course, you use prompt chaining to edit your procedure draft — one pass for terminology, one for step length, one for style. Each pass is narrow, each can be verified, and errors are isolated to the step where they happen.

All three major AI providers recommend this approach:

**Anthropic:** *"Prompt chaining breaks complex tasks into smaller sequential steps. Each prompt handles one stage, and the output feeds into the next. Use it when a single prompt produces inconsistent results, or when intermediate validation adds value."*
[Anthropic — Best Practices for Prompt Engineering](https://claude.com/blog/best-practices-for-prompt-engineering)

**Google:** *"For complex tasks that involve multiple sequential steps, make each step a prompt and chain the prompts together. The output of one prompt becomes the input of the next."*
[Google — Gemini Prompting Introduction](https://ai.google.dev/gemini-api/docs/prompting-intro)

**OpenAI:** Recommends decomposing complex requests into sub-tasks and confirming each is completed before moving to the next.
[OpenAI — Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*
*"Technical writing is easy, after all it's just plain docu."*
*Sources verified July 2026*
