# Unit 1.1.3 — Hands-On Exercise
## Lesson 1.1: What Is an LLM? — Your Turn
### Student exercise

---

> **JPDocu School of Technical Writing | www.jpdocu.com**  
> *Getting Started with AI as a Technical Writer*  
> *Unit 1 — Understanding the Machine | Exercise 1.1*

---

## Learning Objectives

By the time you complete this exercise, you will be able to:

1. Identify hallucination in AI output and explain why it occurs
2. Apply grounding to limit AI responses to a specific source document
3. Construct a prompt that produces a focused, relevant result
4. Use a generative AI tool to summarise a technical document
5. Evaluate an AI-generated summary for accuracy and completeness

---

## What You Are Going to Do

In this exercise you will:

1. Sign up for a free Claude account
2. Download the course handout — a fictional security architecture document
3. Run a prompt **without** the document and observe the result
4. Upload the document and apply grounding
5. Modify and run a prompt to get a focused summary
6. Evaluate the output for accuracy and completeness

By the end, you will have seen hallucination in action, applied grounding to prevent it, and evaluated the difference — hands-on.

Take your time. There is no wrong result here — only learning.

---

## What You Need

- [ ] A free Claude account at [claude.ai](https://claude.ai)  
  *(If you do not have one yet: go to claude.ai → click Sign up → use your email or Google/Apple account. It takes two minutes.)*
- [ ] The course handout: **JPDocu SecurePath 2FA Architecture Document**  
  *(Download instructions below.)*

> **Note on tool availability:** Claude is not accessible in all countries. If claude.ai is unavailable in your location, you can complete all exercises in this course using any of these alternatives — all prompts work the same way across tools:
> - **ChatGPT** — [chatgpt.com](https://chatgpt.com)
> - **Gemini** — [gemini.google.com](https://gemini.google.com)
> - **Mistral** — [chat.mistral.ai](https://chat.mistral.ai)
> - **Kimi, Doubao, or DeepSeek** — recommended alternatives if you are based in China

---

## Download the Course Handout

The architecture document you need for this exercise is available in the course GitHub repository. It is publicly available — you do not need a GitHub account to download it.

**[1]** Open your browser and go to the course repository:  
👉 **[github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer)**

**[2]** Click on the folder **`unit-1-understanding-the-machine`**

**[3]** Click on the file **`JPDocu-SecurePath-2FA-Architecture.md`**

**[4]** On the file page, click the **Download raw file** button — it looks like a small download icon in the top-right corner of the file view.

**[5]** Save the file somewhere easy to find on your computer — your Desktop or Downloads folder works fine.

> **Alternative:** If you prefer, you can use the direct raw file URL in Claude instead of downloading. Copy this link and paste it into Claude's message field:  
> `https://raw.githubusercontent.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/main/unit-1-understanding-the-machine/JPDocu-SecurePath-2FA-Architecture.md`  
> Note: URL fetching works on Claude's free plan but may not always be available. If it does not work, use the downloaded file instead.

---

## Step 1 — See Hallucination in Action

Before uploading any document, let's see what happens when the model has no source to work from.

**[1]** Go to [claude.ai](https://claude.ai) and log in.

**[2]** Click **New Chat** to start a fresh conversation.

**[3]** Type the following prompt and send it:

> I am a technical writer. Summarise how two-factor authentication works on the JPDocu SecurePath Platform from a user's perspective. Use plain language.

**[4]** Read the response carefully.

It will look professional. It may even be partly correct. But Claude has never seen the JPDocu SecurePath Platform — we invented it for this course. Everything in that response came from the model's general training data, not from your product.

This is hallucination: the model generated a plausible-sounding answer with no real source behind it.

Write down one specific detail from the response that you cannot verify — something the model stated as fact that you have no way to confirm is true for this product. Keep it — you will compare it to the grounded response in Step 4.

---

## Step 2 — Apply Grounding

Now let's fix the problem. We are going to give Claude the actual source document and instruct it to work from that only.

**[5]** Click **New Chat** to start a fresh conversation. Do not continue in the same chat.

**[6]** Find the upload button in the message area — it looks like a paperclip icon or a **+** button.

**[7]** Upload the file: **JPDocu-SecurePath-2FA-Architecture.md**

You should see the filename appear above the message input to confirm the upload was successful.

> ⚠️ **Safety reminder — read this once and remember it:**  
> The document you are uploading is a fictional training document created specifically for this course. It is safe to upload.  
>
> In your real job, before uploading any document to an external AI tool, ask yourself: does this document contain personal data, customer data, passwords, API keys, or information my company has not approved for external sharing?  
>
> If the answer is yes — or if you are not sure — **do not upload it.** Use only approved or fictional documents with external AI tools. Many companies have policies about this. Check with your manager or IT team.

---

## Step 3 — Construct and Run Your Prompt

The prompt below is a starting point. Before you send it, read it carefully and make **one change** that makes it more specific to your situation — adjust the audience, the focus, or the format.

> I am a technical writer and I need to document a new two-factor authentication feature for end users. I have been given this internal security architecture document. Based only on this document, summarise what two-factor authentication is, how it works from a user's perspective, and list any terms I will need to explain in the documentation. Use plain language.

**[8]** Make your change, then send the prompt.

**[9]** Wait for Claude to respond.

Notice how this response differs from Step 1. The model is now constrained to the document you provided — this is grounding in action.

---

## Step 4 — Evaluate the Output

**[10]** Compare the response from Step 3 to the one from Step 1.

Find the detail you wrote down in Step 1 — the unverifiable claim. Does the grounded response mention the same thing? Is it different? More specific? Missing entirely?

**[11]** Now read the grounded response critically. Ask yourself:

- Is there anything in the response that is **not** in the source document? *(If yes — that is still a hallucination, even with grounding. It happens.)*
- Is there anything **missing** that a user would need to know?
- Is the language genuinely plain, or does technical jargon still appear?

Write down at least **one thing you would verify or improve** before using this as a starting point for real documentation.

---

## Step 5 — Go Deeper (Optional)

In the same conversation, send one follow-up question of your own. Here are some ideas:

- *"What should a user do if they lose access to their authenticator app?"*
- *"Explain backup codes in one sentence, as if explaining it to a non-technical user."*
- *"What is the difference between two-factor authentication and multi-factor authentication?"*

Notice how the model continues to draw from the uploaded document. You are having a conversation, not just running a single prompt.

---

## Reflect

Before you move on, think about these questions:

1. **What was in the hallucinated response (Step 1) that turned out to be wrong or unverifiable when you compared it to the grounded response?**
2. **What change did you make to the prompt in Step 3, and did it affect the output?**
3. **How long would it have taken you to read and understand this document without AI assistance?**

---

## Key Terms from This Lesson

All terms below are defined in the [AI Terminology Glossary](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-1-understanding-the-machine/AI-Terminology-Glossary.md) — available for download in the Unit 1 course resources.

| Term | What it means |
|---|---|
| [Large Language Model (LLM)](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-1-understanding-the-machine/AI-Terminology-Glossary.md#large-language-model-llm) | An AI system trained on vast amounts of text to understand and generate language |
| [Generative AI](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-1-understanding-the-machine/AI-Terminology-Glossary.md#generative-ai-gen-ai) | AI that creates new content, rather than just classifying or searching |
| [Prompt](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-1-understanding-the-machine/AI-Terminology-Glossary.md#prompt) | The instruction you give to an AI model |
| [Hallucination](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-1-understanding-the-machine/AI-Terminology-Glossary.md#hallucination) | When an AI produces output that sounds correct but has no real source behind it |
| [Grounding](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-1-understanding-the-machine/AI-Terminology-Glossary.md#grounding) | Providing the AI with a specific source document so its responses are based on that, not on general training data |

---

## Further Resources

| Resource | What it contains |
|---|---|
| [AI Terminology Glossary](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-1-understanding-the-machine/AI-Terminology-Glossary.md) | Plain-language definitions of all key AI terms used in this course |
| [Generative AI Tools Reference Card](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer/blob/main/unit-1-understanding-the-machine/generative-ai-tools.md) | Overview of available AI tools, free plans, and country availability |
| [Course Repository](https://github.com/JordanStanchev/Getting-Started-as-AI-Technical-Writer) | All downloadable course materials |

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*  
*"Technical writing is easy, after all it's just plain docu."*
