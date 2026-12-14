# Hi, I'm Srivar 👋

**Product Manager at [Sarvam AI](https://www.sarvam.ai), working on edge AI and voice-first devices.**

I build products where AI has to work in the real world: on-device, in Indian languages, on hardware you wear or drive. My day job is the Kaze AI glasses and other edge AI applications. Outside it, I build my own tools, because I think the best way to have good product instincts about AI is to ship things with it every week.

Most of what's here started as a small annoyance in my own workflow, got a one-page product spec, and then got built with an AI coding agent as my pair. I write the spec, make the calls on scope and trade-offs, review every change, and keep a build log of what broke and why.

---

## 🛠️ Things I've built

### Voice AI

| Project | What it is |
| --- | --- |
| **[Vaani Mk1](https://github.com/Srivar-Burla/Vaani-Mk1)** | A hands-free, multilingual voice assistant for Indian languages. Tap your earbud, speak in any of 22 languages (switching mid-conversation is fine), and hear the answer back. Uses live web search when needed and can take actions through function calling, like logging an expense by voice. Built on Sarvam's speech and translation stack with an LLM reasoning layer. Comes with a [product doc](https://github.com/Srivar-Burla/Vaani-Mk1/blob/main/PRODUCT.md) and a [build log](https://github.com/Srivar-Burla/Vaani-Mk1/blob/main/BUILDLOG.md) of every bug and decision. |
| **[Vaani Auto prototype](https://github.com/Srivar-Burla/Vaani_Auto_Prototype)** | An offline voice assistant for motorcycle riders that runs entirely on an Android phone: on-device Whisper speech recognition, retrieval over the bike's owner's manual, and Gemma reasoning via LiteRT-LM, with no cloud calls at all. Built to answer one question: does a good voice assistant have to depend on the cloud? |
| **[Vaani Auto design](https://srivar-burla.github.io/Vaani-Auto/)** | A product and architecture design for an in-car version: about 90% of requests handled on the car's own chip, about one-second responses, and the LLM kept strictly outside the safety-critical loop. A design exercise in edge vs cloud routing, latency budgets and trust. |

### Tools for working with AI

| Project | What it is |
| --- | --- |
| **[Switchboard](https://github.com/Srivar-Burla/Switchboard)** | An MCP connector that gives Claude your work *and* personal GitHub, Google Drive, Gmail, Calendar and Notion accounts side by side. A native desktop app for Mac and Windows; tokens stay in the OS keychain. |
| **[Clearflow](https://github.com/Srivar-Burla/Clearflow)** | Readable diagrams from Mermaid, fully offline. A desktop editor with drag-and-drop drawing that stays in sync with the code, a CLI that lints diagrams for readability, and a Claude skill so AI agents hand you a clean rendered diagram instead of raw Mermaid. |
| **[SnapNote](https://github.com/Srivar-Burla/SnapNote)** | A screenshot tool built for talking to AI chats. Snap part of the screen, add numbered highlights and arrows with comments, and paste the image plus a structured prompt into any chat in one go. Native on Windows (C#) and Mac (Swift), with one-click self-updates. |
| **[DeckDrop](https://github.com/Srivar-Burla/DeckDrop)** | HTML in, PowerPoint out. Turns AI-generated HTML slide decks into editable .pptx files, keeping transitions, progress indicators and speaker notes. |
| **[File Scout](https://github.com/Srivar-Burla/FileScout)** | A file browser built around a speed budget: first rows on screen in under 100 ms, even in a 100,000-item folder. Every build runs a benchmark that fails if any budget is missed. |

### Foundations

| Project | What it is |
| --- | --- |
| **[Personal Expense Tracker](https://github.com/Srivar-Burla/personal-expense-tracker)** | The first thing I built from scratch to learn backend development properly: a FastAPI and PostgreSQL REST API, written line by line. Vaani now logs expenses into it by voice. |
| **[Net Worth Tracker](https://github.com/Srivar-Burla/personal-networth-tracker)** | A local dashboard that pulls stocks, mutual funds, gold and cash from several brokers into one live net-worth view, with CSV imports and a one-key privacy blur for screen sharing. |

---

## 🧭 How I work

- **Problem first.** Every project starts with a short product doc: who it's for, what it won't do, and how I'll know it works.
- **Measurable quality bars.** Latency budgets, readability checks and test suites that fail the build, so "it feels fast" becomes a number.
- **AI as a pair, not autopilot.** I use coding agents with a written working agreement, and I review and understand what ships.
- **Write down what broke.** Build logs capture the bugs, the wrong first fixes, and what each one taught me about the system.

## 🔭 What I'm thinking about

On-device and hybrid edge-cloud AI · voice interfaces for the next billion users · Indic language AI · AI wearables · agent tooling and MCP · what PM looks like when everyone can build

## 🧰 Stack I reach for

Python · FastAPI · PostgreSQL · JavaScript · Kotlin · Swift · C# · on-device LLMs (Gemma, LiteRT-LM) · LLM APIs, function calling and MCP · Sarvam speech and translation models · Claude Code

---

**Background:** five years of product work across consumer mobile apps, payments and API platforms before moving into AI. Aerospace Engineering at IIT Kanpur, where I also founded the archery club. Former national-level archer. Based in Bangalore.

📫 [LinkedIn](https://www.linkedin.com/in/burla-srivar)
