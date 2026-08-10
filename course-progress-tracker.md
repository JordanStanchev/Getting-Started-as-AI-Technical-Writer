# Getting Started with AI as a Technical Writer
### Your Course Roadmap and Progress Tracker

**JPDocu School of Technical Writing**  
Course duration: Self-paced | Format: Self-paced video

---

## How This Course Works

Each lesson follows the same rhythm:

| | What happens | Your time |
|---|---|---|
| **Theory** | Short explanation of one concept | Short segment |
| **Demo** | Instructor walks through a real example | Short segment |
| **Your Turn** | You practice the same skill yourself | Short segment |

Check off each item as you complete it. By the end, you will have produced a real documentation package — the same kind of deliverable you'd deliver at work.

---

## The Story

You are following **Alex**, a technical writer at a software company. It's Monday morning. Alex just worked overtime to finish the last release. A colleague arrives with news from a leadership meeting: AI is coming. LLMs. RAG systems. *"We'll do 20 times the work."*

Alex has no idea what any of that means — and neither do most people when they first hear it.

By Friday, Alex will have used AI to deliver a complete documentation package for a new feature. Not because AI did the work. Because Alex learned to direct it.

That's what you're here to learn.

---

## What You Will Produce

By the end of this course, you will have created:

- [ ] A plain-English summary of a complex technical document
- [ ] A step-by-step procedure for enabling 2FA on GitHub
- [ ] An edited, polished version of that procedure
- [ ] Release notes for the 2FA feature launch
- [ ] A FAQ for a support team

These are real technical writing deliverables. You can keep them as practice samples.

---

## Course Introduction

**"Meet Alex — and the problem with 20x"**

- [ ] Watch the introduction video
- [ ] Understand what this course covers and what it does not
- [ ] Know what you will produce by the end

---

## Unit 1 — Understanding the Machine

**Alex's situation:** The developer forwarded a 22-page security architecture document instead of scheduling a meeting. It's full of terms Alex has never seen. Reading it will take a full day.

**What you will learn:** What an LLM is, how to get started with your chosen AI tool for free, and how to prompt AI to summarise a complex document.

---

### Lesson 1.1 — What Is an LLM?

- [ ] **Theory:** Watch the explanation of what Large Language Models are and what they are good (and not good) at
- [ ] I can explain in my own words: an LLM is _______________
- [ ] I understand why LLMs can be wrong, and why I should always verify
- [ ] I can explain what hallucination is and why it happens

**Key terms learned:** LLM (Large Language Model) · Hallucination

---

### Lesson 1.2 — Meet Your AI Tool: Free Account, Upload a Document

- [ ] **Demo:** Watch the instructor create a free account and upload the architecture document
- [ ] I understand the difference between free and paid AI tool tiers
- [ ] I know what kinds of documents are safe to upload — and what to never upload

> ⚠️ **Safety reminder:** Never upload documents that contain real customer data, passwords, credentials, or confidential business information. Use only documents your organisation has approved for external sharing — or fictional/training documents like the one used in this course.

**Key terms learned:** Prompt · Grounding

---

### Lesson 1.3 — Your Turn: Summarise the Architecture Document

**What you need:**
- A free account with your chosen AI tool — the course uses Claude ([claude.ai](https://claude.ai)), but any equivalent tool works
- The JPDocu SecurePath 2FA Architecture document (download from Unit 1 course resources)

**Steps:**
1. [ ] Sign up for a free account at your chosen AI tool (or log in)
2. [ ] Start a new conversation — no document upload yet
3. [ ] Send this prompt and read the response carefully:

> *I am a technical writer. Summarise how two-factor authentication works on the JPDocu SecurePath Platform from a user's perspective. Use plain language.*

   Notice: the output sounds professional but has no real source behind it. This is hallucination.

4. [ ] Open a **new conversation** and upload the JPDocu SecurePath 2FA Architecture document
5. [ ] Use this prompt:

> *I am a technical writer and I need to document a new two-factor authentication feature for end users. Based only on this document, summarise what two-factor authentication is, how it works from a user's perspective, and list any terms I will need to explain in the documentation. Use plain language.*

6. [ ] Compare the two responses. What changed when you grounded the prompt?
7. [ ] Ask one follow-up question in the same conversation. Suggested example:

> *Can you explain what TOTP is in one paragraph, using an analogy a non-technical person would understand?*

- [ ] Exercise complete

**Reflect:** What was in the first response that turned out to be wrong or unverifiable when compared to the grounded response?

---

## Unit 2 — Writing the First Draft

**Alex's situation:** Alex understands 2FA well enough to write about it. But staring at a blank document is the hardest part. What if AI could give a rough draft to react to?

**What you will learn:** What a prompt is, how to structure one that works, and how to use AI to draft a technical procedure.

---

### Lesson 2.1 — What Is a Prompt?

- [ ] **Theory:** Watch the explanation of prompt anatomy: Role + Context + Task + Constraints
- [ ] I can identify what makes a bad prompt and what makes a good one
- [ ] I can write a prompt using the Role + Context + Task + Constraints structure

**Key term learned:** Prompt engineering

---

### Lesson 2.2 — Drafting a Procedure with AI

- [ ] **Demo:** Watch the instructor draft a step-by-step procedure using a structured prompt
- [ ] I see how the output changes between a vague prompt and a specific one
- [ ] I understand that AI output is a starting point — not a finished document

---

### Lesson 2.3 — Your Turn: Write a Procedure Draft

**What you need:**
- Your account with your chosen AI tool
- A new conversation (no document upload needed)

**Steps:**
1. [ ] Open a new conversation in your chosen AI tool
2. [ ] Write a prompt using the Role + Context + Task + Constraints structure. Use this as your starting point:

> *You are a technical writer at a software company. You are writing for software developers who are new to GitHub and have never set up two-factor authentication before. Write a step-by-step procedure for enabling two-factor authentication on a GitHub account. Use numbered steps, active voice, and imperative mood. Maximum 10 steps, otherwise separate the procedure into different topics.*

3. [ ] Read the output and note: what's good? what needs work?
4. [ ] Optional: change the audience to "non-technical end users" and run the prompt again. Compare the two outputs.

- [ ] Exercise complete

**Reflect:** What did you adjust in the prompt? How did that change the output?

---

## Unit 3 — Editing and Refining

**Alex's situation:** The draft from Tuesday has problems. Inconsistent terminology. Sentences that read like engineering notes. Steps that contain two actions each. Normally this editing pass takes an hour.

**What you will learn:** How to use AI to edit and improve a document through a series of targeted instructions.

---

### Lesson 3.1 — Iterating with AI

- [ ] **Theory:** Watch the explanation of three editing strategies: fix in context, give a style target, make surgical changes
- [ ] I understand that AI conversations within a session are stateful — I can build on previous responses
- [ ] I know what to watch for when reviewing AI-edited output

---

### Lesson 3.2 — Refining a Document Live

- [ ] **Demo:** Watch the instructor apply three refinement prompts to the procedure draft
- [ ] I see how each prompt improves a specific problem in the document
- [ ] I see the instructor catch and correct a mistake the AI made

---

### Lesson 3.3 — Your Turn: Edit Your Draft

**What you need:**
- Your procedure draft from Unit 2
- Your chosen AI tool (you can continue in the same conversation, or paste your draft into a new one)

**Steps:**
1. [ ] Paste your draft into your chosen AI tool and apply at least two of these refinement prompts:

**Prompt A — Terminology consistency:**
> *The document uses inconsistent terminology. Standardise all references to "two-factor authentication" — use only the term "2FA" throughout.*

**Prompt B — Step length:**
> *Rewrite any steps that contain more than one action. Each step should describe a single action only.*

**Prompt C — Style review:**
> *Review this document for active voice, second-person ("you"), and imperative mood in all steps. List any sentences that violate these guidelines and suggest corrections.*

2. [ ] Optional — peer review prompt:
> *Review this procedure as an experienced technical writer. List up to five specific improvements, ranked by importance.*

3. [ ] Apply the suggestions you agree with. Reject or modify those you don't.

- [ ] Exercise complete

**Reflect:** Did the AI change anything that was actually wrong? What would you not have caught if you had accepted the output without reading it?

---

## Unit 4 — More Deliverables, Less Time

**Alex's situation:** Thursday, 30 minutes before a meeting. The PM needs release notes and a support FAQ — both by end of day. Alex has one finished document and not much time.

**What you will learn:** How to repurpose one document into multiple deliverables using AI.

---

### Lesson 4.1 — Repurposing Content with AI

- [ ] **Theory:** Watch the explanation of the repurposing pattern: Source + New Format + New Audience = New Deliverable
- [ ] I can name at least three deliverables I could generate from a single procedure document
- [ ] I understand that output accuracy depends on input accuracy — review is always required

**Key terms learned:** Content reuse, Single-sourcing

---

### Lesson 4.2 — Generating Release Notes and a FAQ

- [ ] **Demo:** Watch the instructor generate release notes and a support FAQ from the finished procedure
- [ ] I see how adjusting the audience and format in the prompt changes the output
- [ ] I see what the instructor corrects manually before the deliverables are ready to send

---

### Lesson 4.3 — Your Turn: Generate Two Deliverables

**What you need:**
- Your refined procedure from Unit 3
- Your chosen AI tool (new conversation, paste your procedure in)

**Steps:**
1. [ ] Generate release notes using this prompt:

> *You are a technical writer at a SaaS company. Using the procedure below as your source, write release notes for the launch of the 2FA feature. Audience: existing customers receiving a product update email. Tone: professional but friendly. Format: one-paragraph summary followed by a bullet list of key changes. Maximum 150 words.*
> 
> *[paste your procedure here]*

2. [ ] Generate a support FAQ using this prompt:

> *Using the same procedure as your source, write a FAQ for the internal support team. Include 5 questions a user might ask when setting up 2FA for the first time. Format each as Q: / A:. Keep each answer under 50 words.*

3. [ ] Review both outputs. Correct anything that is inaccurate or unclear.
4. [ ] Optional — choose a third deliverable:
   - A "What's New" bullet for a slide deck
   - A tooltip for the 2FA settings page
   - A one-paragraph explanation for an onboarding email

- [ ] Exercise complete

**Reflect:** How long did this take compared to writing both documents from scratch?

---

## Course Conclusion

**"Alex's Friday — and what comes next"**

- [ ] Watch the conclusion video
- [ ] Review the full list of deliverables you produced (check the list at the top of this document)

---

## Your Deliverables Checklist

Review what you created during this course:

- [ ] Plain-English summary of the SecurePath 2FA Architecture document
- [ ] Step-by-step procedure: enabling 2FA on GitHub
- [ ] Edited and polished version of the procedure
- [ ] Release notes for the 2FA feature launch
- [ ] Support FAQ (5 Q&A pairs)

If all five are checked — you've completed the course.

---

## Key Terms You Learned

| Term | What it means |
|---|---|
| LLM | Large Language Model — an AI system trained on large amounts of text to understand and generate language |
| Hallucination | When an AI produces output that sounds correct but has no real source behind it |
| Grounding | Providing the AI with a specific source document so its responses are based on that, not on general training data |
| Prompt | The instruction you give an AI — your primary tool for getting useful output |
| Prompt engineering | The practice of writing clear, structured prompts to get better AI output |
| Content reuse | Using one source document to produce multiple deliverables for different audiences |
| Single-sourcing | Writing content once and repurposing it across formats and channels |


*© JPDocu Services LTD | JPDocu School of Technical Writing*
