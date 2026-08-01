# AI Terminology for Technical Writers
## A Plain-Language Glossary

**JPDocu School of Technical Writing**  
www.jpdocu.com  
*"Technical writing is easy, after all it's just plain docu."*

---

> This glossary was created as a companion resource for the course **Getting Started with AI as a Technical Writer**. You will encounter all of these terms on the job, in product documentation, and in conversations with developers and managers. You do not need to memorise them — you need to understand them well enough to have the conversation and ask the right questions.

---

## How to Use This Glossary

Terms are grouped by topic, not listed alphabetically. Start with **Part 1 — The Foundations** if AI is new to you. If you are already familiar with the basics and want to go deeper, jump to the section you need.

Each entry includes:
- A plain-language definition written for technical writers
- A **source** — so you know where the definition comes from and can read further
- A **"In your work"** note — what this term means specifically for your job

---

## Part 1 — Artificial Intelligence: The Foundations

---

### Artificial Intelligence (AI)

**Definition:** A broad field of computer science concerned with building systems that can perform tasks that typically require human intelligence — such as understanding language, recognising images, making decisions, or translating text.

> *"Artificial intelligence (AI) is technology that enables computers and machines to simulate human intelligence and problem-solving capabilities."*  
> — IBM, [What is Artificial Intelligence?](https://www.ibm.com/topics/artificial-intelligence), 2024

**In your work:** When your manager says "we are adopting AI," they usually mean one specific application of AI — most likely a large language model used for generating or processing text. AI is the umbrella; the tools you will use day-to-day are specific applications within it.

---

### Machine Learning (ML)

**Definition:** A subset of AI in which systems learn from data — improving their performance on a task without being explicitly programmed with rules. Instead of writing instructions for every possible case, you show the system many examples and it learns the pattern.

> *"Machine learning is a subfield of artificial intelligence, which is broadly defined as the capability of a machine to imitate intelligent human behavior."*  
> — MIT Sloan Management Review, [Machine Learning, Explained](https://mitsloan.mit.edu/ideas-made-to-matter/machine-learning-explained), 2021

**In your work:** You will rarely interact with ML models directly. But understanding that AI tools "learned" from data — rather than following hand-coded rules — explains why they can be wrong or produce unexpected output.

---

### Large Language Model (LLM)

**Definition:** A type of AI model trained on very large amounts of text data (books, websites, code, documentation) to understand and generate human language. LLMs can summarise documents, answer questions, write drafts, translate text, and much more. Examples include GPT-4 (OpenAI), Claude (Anthropic), and Gemini (Google).

> *"A large language model (LLM) is a type of AI model that can understand and generate human language by processing vast amounts of text data."*  
> — Google Cloud, [What are Large Language Models (LLMs)?](https://cloud.google.com/ai/llms), 2024

> *"LLMs are trained on billions of words, and their ability to generate coherent text makes them useful for a wide range of applications from writing assistants to code generators."*  
> — NVIDIA, [What is a Large Language Model?](https://www.nvidia.com/en-us/glossary/large-language-models/), 2024

**In your work:** The AI writing tools you will use in this course — and in your job — are powered by LLMs. When your manager says "use the AI to summarise this spec," they mean: copy this text into an LLM-powered tool and ask it to summarise.

**Important limitation:** LLMs do not know your company's specific product, your internal processes, or anything written after their training data was collected. This is called the *knowledge cutoff*. It is one of the key reasons why documentation work cannot be fully automated by a standard LLM.

---

### Neural Network

**Definition:** A computational architecture loosely inspired by the structure of the human brain. It consists of layers of interconnected nodes ("neurons") that process and transform data. LLMs are built on a specific type of neural network called a *transformer*.

> *"A neural network is a method in artificial intelligence that teaches computers to process data in a way that is inspired by the human brain."*  
> — AWS, [What is a Neural Network?](https://aws.amazon.com/what-is/neural-network/), 2024

**In your work:** You do not need to understand how neural networks work in order to use AI tools effectively. This term appears in technical documentation and developer conversations — knowing what it refers to prevents confusion.

---

### Transformer

**Definition:** The neural network architecture behind most modern LLMs. Introduced in the 2017 research paper *"Attention Is All You Need"* (Google Brain), the transformer architecture is what makes it possible for LLMs to process and understand long sequences of text efficiently.

> *"The transformer is a type of neural network architecture that has become dominant in natural language processing tasks. It uses a mechanism called self-attention to weigh the importance of different words in a sequence."*  
> — Vaswani et al., ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762), *Advances in Neural Information Processing Systems*, 2017

**In your work:** When someone says "transformer model" or "GPT" (Generative Pre-trained Transformer), this is the architecture they are referring to. You will see this word in product descriptions and AI documentation. It does not require deeper understanding for day-to-day TW work.

---

### Generative AI (Gen AI)

**Definition:** A category of AI that can generate new content — text, images, audio, video, or code — rather than simply classifying or analysing existing content. LLMs are the most widely used form of generative AI for text.

> *"Generative AI refers to AI techniques that learn a representation of artifacts from data, and use it to generate brand-new, unique artifacts that resemble but don't repeat the original data."*  
> — Gartner Glossary, [Generative AI](https://www.gartner.com/en/topics/generative-ai), 2024

**In your work:** Generative AI is the category of tools you will use in this course. When you ask Claude to write a draft or summarise a document, you are using generative AI. The output is *generated* — it is not copied from a source. This is why you must always review and verify it.

---

### Hallucination

**Plain English:** When the AI gives you a wrong answer that sounds completely right. No warning. No disclaimer. It just sounds right.

**Definition:** When an AI model produces output that is confidently stated but factually incorrect, invented, or not supported by the source material. The model does not "know" it is wrong — it generates text that fits the pattern of a correct answer without actually being one.

> *"In AI, a hallucination is a confident response by an AI that does not seem to be justified by its training data."*  
> — Wikipedia, [Hallucination (artificial intelligence)](https://en.wikipedia.org/wiki/Hallucination_(artificial_intelligence)), 2024

> *"LLMs can generate fluent, convincing text that is factually incorrect — a phenomenon known as hallucination."*  
> — Anthropic, [Claude's Model Specification](https://www.anthropic.com/research/model-spec), 2024

**In your work:** This is the single most important limitation to understand as a technical writer using AI. If you ask an AI to describe a software feature and it does not have accurate information about that feature, it may invent plausible-sounding steps, UI labels, or error messages. You must verify every factual claim in AI-generated documentation against the actual software.

**Practical rule:** Use AI to draft structure and language. Use your own knowledge and the actual software to verify facts.

---

### Knowledge Cutoff

**Definition:** The date after which an LLM has no knowledge of events, publications, or developments. An LLM trained on data up to a certain date does not know what happened after that date — including your company's latest product release.

**In your work:** This is why you cannot simply ask an LLM "how does feature X in our product work?" and trust the answer. The model may not know your product at all, or may know an outdated version. You must provide the relevant information in your prompt — or use a RAG system (see below).

---

## Part 2 — Working with AI: Prompts and Conversations

---

### Prompt

**Plain English:** The question or instruction you type into an AI tool. It is how you tell the model what you want.

**Definition:** The instruction or input you give to an AI model. A prompt is your primary tool for communicating with a large language model. The quality of the output depends directly on the quality of the prompt.

> *"A prompt is the input that a user gives to an AI model to generate a response. Prompts can be questions, instructions, examples, or a combination."*  
> — Google, [Introduction to Prompt Design](https://ai.google.dev/docs/prompt_intro), 2024

**In your work:** Writing a good prompt is a skill — and it is the most important practical skill you will develop in this course. A vague prompt produces vague output. A well-structured prompt produces usable output.

---

### Prompt Engineering

**Plain English:** The skill of writing instructions to an AI that get you useful results — structuring what you ask so the model understands exactly what you need.

**Definition:** The practice of designing and refining prompts to get better, more reliable output from an AI model. It involves techniques such as specifying a role, providing context, setting constraints, and asking the model to explain its reasoning.

> *"Prompt engineering is the process of structuring an instruction that can be interpreted and understood by a generative AI model."*  
> — IBM, [What is Prompt Engineering?](https://www.ibm.com/topics/prompt-engineering), 2024

**In your work:** You do not need to be an expert in prompt engineering. You need to know the basics: give the AI a role, give it context, give it a clear task, and set constraints. This course teaches you exactly that pattern.

---

### Prompt Chaining

**Plain English:** Breaking a complex task into a sequence of targeted prompts, where the output of each step feeds into the next — instead of asking the AI to fix everything at once.

**Definition:** A prompting technique in which a complex task is decomposed into smaller sequential steps, each handled by a separate focused prompt. The output of each prompt becomes the input for the next. This improves accuracy, verifiability, and control compared to a single complex prompt.

> *"Prompt chaining breaks complex tasks into smaller sequential steps. Each prompt handles one stage, and the output feeds into the next. Use it when a single prompt produces inconsistent results, or when intermediate validation adds value."*
> — Anthropic, [Best Practices for Prompt Engineering](https://claude.com/blog/best-practices-for-prompt-engineering), 2024

> *"For complex tasks that involve multiple sequential steps, make each step a prompt and chain the prompts together. The output of one prompt becomes the input of the next."*
> — Google, [Gemini Prompting Introduction](https://ai.google.dev/gemini-api/docs/prompting-intro), 2024

**In your work:** In Unit 3, you use prompt chaining to edit your procedure draft — one pass for terminology, one for step length, one for style. Each pass is narrow, each can be verified, and if the model makes a mistake, you can identify exactly which step introduced the problem.

---

### LAST Check

**Plain English:** A four-point checklist to run after every AI editing pass — Labels, Active voice, Steps, Terminology.

**Definition:** A mnemonic for the four most common errors introduced by AI during document editing. Use it after every prompt in a prompt chaining sequence to verify the output before moving to the next pass.

- **L — Labels:** Verify all user interface labels against the real product. The model may have substituted a plausible but incorrect label.
- **A — Active voice:** Check that passive constructions have not crept back in. The model may have missed instances.
- **S — Steps:** Confirm no steps were added that were not in the source material. The model sometimes invents plausible-sounding steps.
- **T — Terminology:** Verify that all terminology was standardised. The model may have missed buried instances.

**In your work:** Apply the LAST check after every editing prompt in Unit 3. It takes one careful read-through and catches the most common AI editing errors before they reach your users.

---

### System Prompt

**Definition:** A hidden instruction given to an AI model before the user's conversation begins. System prompts define the model's behaviour, tone, and constraints for a given application. When a company deploys an AI tool for their team, they typically configure a system prompt that sets the rules.

**In your work:** When you use a company-deployed AI writing tool — rather than a general-purpose tool like Claude — the tool's behaviour is partly shaped by a system prompt you may not be able to see. This is why the same LLM can behave differently in different applications.

---

### Context Window

**Definition:** The maximum amount of text (measured in *tokens*) that an LLM can process in a single conversation — both the input you provide and the output it generates. If a conversation exceeds the context window, the model loses access to earlier parts of the conversation.

> *"The context window is the amount of text a language model can process at once, including both input and output."*  
> — Anthropic, [Claude Documentation](https://docs.anthropic.com/), 2024

**In your work:** This is why you cannot paste an entire 200-page user guide into an AI tool and ask it to summarise everything at once. Large documents need to be broken into sections, or a RAG system (see below) needs to be used.

---

### Token

**Definition:** The basic unit of text that LLMs process. A token is roughly equivalent to a word, though it can be shorter (a punctuation mark) or longer (a common word). Models are priced and limited by token count.

> *"Tokens can be thought of as pieces of words. Before the API processes the prompts, the input is broken down into tokens."*  
> — OpenAI, [Tokenizer](https://platform.openai.com/tokenizer), 2024

**In your work:** You will see token limits mentioned in AI tool documentation. For practical purposes: 1,000 tokens ≈ 750 words. A typical documentation page is 300–500 tokens. This affects how much you can include in a single prompt.

---

### Temperature

**Definition:** A setting that controls how creative or predictable an LLM's output is. A low temperature (close to 0) produces consistent, focused, predictable output. A high temperature (close to 1 or above) produces more varied, creative, and sometimes unexpected output.

**In your work:** Most AI writing tools set this automatically. For documentation work, you generally want low-temperature output — consistent, precise, not creative. For brainstorming titles or writing a narrative intro, slightly higher temperature is useful. If the tool exposes this setting, lower it for procedural content.

---

## Part 3 — Retrieval-Augmented Generation (RAG)

---

### Retrieval-Augmented Generation (RAG)

**Definition:** A technique that combines an LLM with a searchable knowledge base. When you ask a question, the system first *retrieves* the most relevant documents from the knowledge base, then *augments* the LLM's prompt with that content, and finally *generates* an answer grounded in those documents — rather than relying on the LLM's training data alone.

> *"Retrieval-augmented generation (RAG) is an AI framework for retrieving facts from an external knowledge base to ground large language models (LLMs) on the most accurate, up-to-date information."*  
> — IBM Research, [What is Retrieval-Augmented Generation?](https://research.ibm.com/blog/retrieval-augmented-generation-RAG), 2023

> *"RAG allows language models to access and leverage external knowledge sources, enabling them to generate more accurate, reliable, and up-to-date responses."*  
> — AWS, [What is RAG?](https://aws.amazon.com/what-is/retrieval-augmented-generation/), 2024

**In your work:** RAG is why documentation quality matters more than ever. When a company builds a Q&A bot for their product, it is almost certainly RAG-based — the bot answers questions by searching the documentation and generating answers from what it finds. If the documentation is unclear, incomplete, or inconsistently structured, the bot gives bad answers. You are the person who controls the quality of that input.

**Analogy:** Think of a RAG system as an open-book exam. Without RAG, the LLM can only answer from memory (its training data). With RAG, it can look things up in the specific book you give it — your documentation — and answer from there.

---

### Vector Database / Vector Store

**Definition:** A specialised database that stores documents as *embeddings* (see below) — numerical representations that capture meaning. A vector database can find documents that are *semantically similar* to a query, even if they don't share the same exact words.

> *"A vector database stores data as high-dimensional vectors, which are mathematical representations of features or attributes. Each piece of data point is represented by a vector with a certain number of dimensions."*  
> — MongoDB, [What is a Vector Database?](https://www.mongodb.com/resources/basics/databases/vector-databases), 2024

**In your work:** This is the storage layer behind a RAG system. Your documentation gets converted into embeddings and stored here. When a user asks a question, the system searches this database for the most relevant chunks of your documentation. Knowing this exists helps you understand why *how* you structure and chunk your documentation affects the quality of AI-generated answers.

---

### Embedding

**Definition:** A numerical representation of text (a list of hundreds or thousands of numbers) that captures the *meaning* of the text in a way that a computer can compare and search. Two pieces of text with similar meanings will have embeddings that are mathematically close to each other.

> *"Word embeddings are a type of word representation that allows words with similar meaning to have a similar representation."*  
> — Jason Brownlee, [Machine Learning Mastery](https://machinelearningmastery.com/what-are-word-embeddings/), 2017

**In your work:** You will not create embeddings yourself. But understanding the concept explains why RAG systems can find the right documentation chunk even when the user's question uses different wording from the documentation. If your documentation says "reset your password" and the user asks "how do I recover my account," the embedding similarity is what connects the two.

---

### Chunking

**Definition:** The process of splitting a large document into smaller pieces (chunks) before storing them in a vector database. Each chunk is typically a few hundred words — small enough to be specific, large enough to contain meaningful context.

**In your work:** This is directly relevant to how you write. Documentation written in self-contained, focused sections — one topic per page, one task per procedure — chunks cleanly and retrieves accurately. Documentation that mixes multiple topics in one long page tends to produce poor retrieval results: the system may return a chunk that contains the right topic mixed with irrelevant content. Structured, topic-based writing is inherently more AI-friendly.

---

### Grounding

**Plain English:** Giving the AI a specific document to work from, so it answers based on that — not from its general training data.

**Definition:** The practice of connecting AI-generated output to a specific, verifiable source — rather than letting the model generate from its general training data alone. RAG is a grounding technique. Providing a document in your prompt is also a form of grounding.

> *"Grounding is the process of connecting the model's output to verifiable sources of information, reducing the risk of hallucination."*  
> — Google Cloud, [Grounding in Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/overview), 2024

**In your work:** Grounding is what separates reliable AI-assisted documentation from unreliable output. When you upload the architecture document and ask Claude to summarise *based on this document*, you are grounding the response. The model is constrained to the content you provided.

---

## Part 4 — AI Models and Tools

---

### Claude (Anthropic)

**Definition:** A family of large language models developed by Anthropic, a US AI safety company. Claude is designed with a focus on being helpful, harmless, and honest. The models are available via the web interface at claude.ai and via an API for developers. The course uses Claude as its primary AI tool.

> *"Claude is trained by Anthropic, and our mission is the responsible development and maintenance of advanced AI for the long-term benefit of humanity."*  
> — Anthropic, [Claude.ai](https://claude.ai/), 2024

**Free vs. paid plan:**
- **Free:** Access to Claude via claude.ai, with daily usage limits. Sufficient for the exercises in this course.
- **Claude Pro:** Paid subscription. More usage, longer context window, access to more powerful model versions, and priority access during peak times.

**In your work:** You will use the free plan for this course. If you find AI assistance valuable in your daily work — which you will — upgrading to a paid plan is a worthwhile investment. Many companies provide access to enterprise AI tools; ask your manager.

---

### ChatGPT (OpenAI)

**Definition:** A conversational AI product built on OpenAI's GPT family of models. ChatGPT was the product that brought LLMs to mainstream awareness when it launched in November 2022, reaching 100 million users in two months.

> *"ChatGPT is an AI-powered chatbot developed by OpenAI, based on the GPT (Generative Pre-trained Transformer) series of large language models."*  
> — OpenAI, [ChatGPT](https://openai.com/chatgpt), 2024

**In your work:** ChatGPT and Claude are the two most widely used general-purpose LLM tools. They are broadly similar in capability for documentation tasks. Your company may have a preference or a licensed deployment of one or the other.

---

### Gemini (Google)

**Definition:** Google's family of large language models, available as a standalone product (gemini.google.com) and integrated into Google Workspace products (Docs, Gmail, Slides). Formerly known as Bard.

> *"Gemini is Google's most capable and general AI model, built to be multimodal from the ground up — able to reason across text, images, audio, video, and code."*  
> — Google DeepMind, [Gemini](https://deepmind.google/technologies/gemini/), 2024

**In your work:** If your organisation uses Google Workspace, you may have access to Gemini integrated directly into Google Docs. The prompting skills you learn in this course apply equally to Gemini.

---

### Copilot (Microsoft)

**Definition:** Microsoft's AI assistant, built into Windows, Microsoft 365, and the Edge browser. Powered by OpenAI models. Available via web at copilot.microsoft.com and integrated into Word, Outlook, and Teams for enterprise users.

**In your work:** If your organisation uses Microsoft 365, Copilot may already be available inside the tools you use daily. The prompting skills from this course apply directly.

---

### Mistral (Mistral AI)

**Definition:** A family of open-source large language models developed by Mistral AI, a French company founded in 2023. Available via their chat interface (chat.mistral.ai) and as open-source models that can be run locally or self-hosted.

> *"Mistral AI is a French company developing open-source and commercial large language models, with a focus on efficiency and openness."*  
> — Mistral AI, [mistral.ai](https://mistral.ai/), 2024

**In your work:** A strong alternative for organisations in Europe or those preferring EU-based AI providers for data residency reasons. The open-source models can be run entirely on-premises — relevant for organisations with strict data policies.

---

### Kimi (Moonshot AI)

**Definition:** A large language model developed by Moonshot AI, a Chinese company. Kimi is particularly known for its very large context window — its ability to process and reason over extremely long documents in a single session.

**In your work:** If you regularly work with very long specifications, standards, or multi-chapter documents, Kimi's large context window is a practical advantage. Available at kimi.moonshot.cn with a free tier.

---

### API (Application Programming Interface)

**Definition:** A defined way for software systems to communicate with each other. AI companies expose their models via APIs so that developers can build products that use the AI without having to train a model themselves.

> *"An application programming interface (API) is a way for two or more computer programs or components to communicate with each other."*  
> — Wikipedia, [API](https://en.wikipedia.org/wiki/API), 2024

**In your work:** When a company builds an internal AI tool or a product Q&A bot, they are typically calling an LLM via API. You will not use APIs directly as a technical writer — but you may be asked to write documentation for products that expose APIs. Understanding the concept is essential.

---

## Part 5 — Structured Content and AI-Readiness

---

### Structured Writing

**Definition:** A writing approach in which content is organised according to predefined patterns and rules — such as separating concepts, tasks, and reference information into distinct topic types. DITA XML and topic-based authoring are examples of structured writing methodologies.

**In your work:** Structured writing produces documentation that is easier for both humans and AI to process. AI retrieval systems perform better on well-structured content because each chunk contains a focused, complete piece of information rather than a mixture of concepts and procedures.

---

### Topic-Based Authoring

**Definition:** A writing approach in which documentation is broken into independent, self-contained units called *topics*. Each topic covers one subject — one concept, one task, or one reference item — and can be read without requiring the reader to have read surrounding content.

> *"Topic-based authoring is a modular approach to content creation where information is organized into discrete, self-contained units (topics) that can be reused and assembled in different ways."*  
> — The Content Wrangler, [Topic-Based Authoring](https://thecontentwrangler.com/), 2020

**In your work:** Topic-based documentation is the ideal input for a RAG system. Each topic becomes a clean, focused chunk. A question about a specific task retrieves the task topic. A question about a concept retrieves the concept topic. Mixed, unstructured content retrieves noise.

---

### Metadata

**Definition:** Data that describes other data. In documentation, metadata is information added to a document or topic that describes its content, type, audience, version, or other properties — without being part of the visible content itself. In plain text files, YAML front matter is a common way to add metadata.

**Example:**
```yaml
---
title: Enable Two-Factor Authentication
topic_type: task
audience: developer
product: SecurePath Platform
version: 4.0
keywords: [2FA, authentication, security, GitHub]
---
```

**In your work:** Metadata helps both humans and AI systems find and filter the right content. A well-tagged knowledge base retrieves more accurately. Adding metadata to documentation topics is increasingly a core TW skill.

---

### Single-Sourcing

**Definition:** Writing content once and reusing it across multiple deliverables or output formats. For example, writing one procedure topic and publishing it in a user guide, a help centre, and a chatbot knowledge base — without maintaining three separate versions.

**In your work:** AI makes single-sourcing more powerful. Once you have a well-structured documentation topic, you can ask an AI to transform it into release notes, a FAQ, a tooltip, or an onboarding email — all from the same source. The cleaner your source, the better the transformations.

---

### Content Reuse

**Definition:** The practice of using the same piece of content in more than one place or for more than one purpose — either by reference (the content lives in one place and is pulled into multiple outputs) or by repurposing (adapting the content for a new audience or format).

**In your work:** This course teaches you to use AI as a repurposing engine. You write one procedure; you generate release notes, a FAQ, and microcopy from it using AI. Content reuse reduces time, reduces inconsistency, and scales your output without proportionally scaling your effort.

---

## Part 6 — Security and Authentication (Course Context Terms)

*These terms appear in the JPDocu SecurePath Platform 2FA Architecture document used in Unit 1. You do not need to understand the technical details — you need to know what to ask about them.*

---

### Two-Factor Authentication (2FA)

**Definition:** A security method that requires a user to provide two independent forms of verification before accessing an account or system. Typically: something you know (a password) plus something you have (a code from an app or a hardware key).

> *"Multi-factor authentication (MFA) is a layered approach to securing your online accounts and the data they contain. When you enable MFA, you must provide a combination of two or more authenticators to verify your identity."*  
> — CISA (US Cybersecurity and Infrastructure Security Agency), [More Than a Password](https://www.cisa.gov/MFA), 2024

**In your work:** 2FA is the feature Alex is documenting in this course. You are writing about it from the user's perspective — how to set it up on GitHub. You do not need to understand the cryptographic algorithms underneath.

---

### TOTP (Time-based One-Time Password)

**Definition:** A type of one-time password that is valid for a short window of time (typically 30 seconds), generated by an authenticator app using a shared secret and the current time. The code changes every 30 seconds. Google Authenticator, Authy, and 1Password all generate TOTP codes.

> *"TOTP is defined in RFC 6238 as an extension of the HMAC-based One-Time Password algorithm (HOTP) to support the time-based moving factor."*  
> — IETF, [RFC 6238 — TOTP: Time-Based One-Time Password Algorithm](https://datatracker.ietf.org/doc/html/rfc6238), 2011

**In your work:** When your user guide says "open your authenticator app and enter the 6-digit code," the code being entered is a TOTP code. Knowing this helps you write accurate documentation and answer questions like "why does the code expire?"

---

### Authenticator App

**Definition:** A mobile application that generates TOTP codes for 2FA. Common examples: Google Authenticator, Microsoft Authenticator, Authy, 1Password. The app generates a new code every 30 seconds based on a secret shared with the service during setup.

**In your work:** This is a key term for your end-user documentation. Users will ask "what is an authenticator app?" — your documentation should answer this clearly and recommend one or more options that your product supports.

---

### QR Code (in 2FA context)

**Definition:** During 2FA enrollment, a QR code is displayed on screen. Scanning it with an authenticator app registers the shared secret — the information the app needs to generate correct TOTP codes. The QR code is a one-time, secure way to transmit the setup information.

**In your work:** This is a step most users will encounter when setting up 2FA. Your procedure needs to clearly explain what the QR code is for, and what to do if the user cannot scan it (manual entry of a secret key).

---

## Quick-Reference Card

| Term | One-line plain English definition |
|---|---|
| AI | Technology that enables machines to perform tasks requiring human-like intelligence |
| Machine Learning | AI systems that learn from examples rather than explicit rules |
| LLM | AI model trained on vast text data to understand and generate language |
| Generative AI | AI that creates new content (text, images, code) rather than just analysing existing content |
| Hallucination | Confident but incorrect output from an AI model |
| Knowledge cutoff | The date after which an LLM has no information |
| Prompt | Your instruction to an AI model |
| Prompt engineering | The skill of writing prompts that produce reliable, useful output |
| Context window | The maximum amount of text an LLM can process at once |
| Token | The basic unit of text an LLM processes (~¾ of a word) |
| RAG | System that grounds LLM answers in a specific knowledge base (your documentation) |
| Embedding | A numerical representation of text that captures its meaning |
| Vector database | Storage for embeddings — enables semantic search |
| Chunking | Splitting documents into focused sections for RAG retrieval |
| Grounding | Connecting AI output to a specific, verifiable source |
| Structured writing | Organising content into predefined, reusable patterns |
| Topic-based authoring | Writing self-contained, single-purpose content units |
| Metadata | Data that describes a document's content, type, and properties |
| Single-sourcing | Write once, publish to many formats |
| Content reuse | Using the same content for multiple purposes or audiences |
| 2FA | Two-Factor Authentication — two forms of identity verification |
| TOTP | A 6-digit code from an authenticator app, valid for 30 seconds |

---

## Further Reading

- IBM, [AI and the Future of Work](https://www.ibm.com/thought-leadership/institute-business-value/report/augmented-workforce) — how AI changes professional roles
- NIST, [AI Risk Management Framework](https://www.nist.gov/artificial-intelligence) — the US government framework for responsible AI use
- Anthropic, [Claude Documentation](https://docs.anthropic.com/) — official documentation for the AI tool used in this course
- Google, [Prompt Engineering Guide](https://ai.google.dev/docs/prompt_intro) — Google's introduction to prompting
- Microsoft, [Responsible AI Principles](https://www.microsoft.com/en-us/ai/responsible-ai) — industry best practices for AI in the workplace
- STC (Society for Technical Communication), [AI and Technical Communication](https://www.stc.org/) — the TW profession's perspective on AI

---

*© JPDocu Services LTD | JPDocu School of Technical Writing | www.jpdocu.com*  
*"Technical writing is easy, after all it's just plain docu."*  
*Last updated: 2026-07-31 | Course: Getting Started with AI as a Technical Writer*
