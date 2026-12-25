# 🤖 LinkedIn Post Agent: AI research → drafts → human approval → publish

An **n8n** workflow that turns a topic into a researched LinkedIn post written in my own voice, and publishes it **only after I approve it**.

An AI agent searches the web for this week's news, reads the full articles, and writes three draft posts based on my past writing. I get them by email, pick one, ask for changes as often as I like, and the approved version goes live on LinkedIn through the official API.

![Workflow overview](assets/workflow.png)

---

## ✨ Features

- **🔎 Live research.** The AI agent uses Tavily to search for recent news and **reads the full articles**, not just headlines, so posts are built on real facts.
- **✍️ Writes in my voice.** It learns tone and structure from my own past posts, stored in Google Sheets.
- **🗳️ Three angles per topic.** Each draft focuses on one story, so unrelated news isn't mashed together.
- **👤 Human-in-the-loop.** The workflow **pauses** and emails me the drafts. Nothing is published without my approval.
- **🔁 Refine loop.** I reply with feedback ("shorter", "stronger hook") and get a rewritten version, as many rounds as needed.
- **🚫 Anti-"AI slop" rules.** Short hooks, no invented numbers, no clichés ("pivotal", "journey", "game-changer"), max 3 hashtags.
- **✅ Official LinkedIn API.** Uses *Share on LinkedIn* (OAuth 2.0): no scraping, no browser bots, no account risk.

---

## 🧭 How it works

```mermaid
flowchart LR
    A[📝 Topic form] --> B[📊 Load my past posts<br/>Google Sheets + Aggregate]
    B --> C[🤖 AI Agent<br/>OpenAI]
    C <--> T1[🔎 Tavily Search]
    C <--> T2[📄 Tavily Extract]
    C --> D[📧 Email 3 drafts<br/>Gmail Send & Wait]
    D -->|Reject all| X[⛔ Stop]
    D -->|Pick draft + feedback| E{Needs changes?}
    E -->|yes| F[✍️ AI rewrite]
    F --> G[📧 Review email<br/>Approve / Revise]
    G --> E
    E -->|no| H[🚀 Publish to LinkedIn]
```

| # | Stage | Nodes | What happens |
|---|-------|-------|--------------|
| 1 | **Input** | On form submission | I enter a topic. |
| 2 | **Style** | Google Sheets → Aggregate | My example posts are merged into one list for the agent. |
| 3 | **Research + write** | AI Agent + OpenAI + Tavily Search/Extract | The agent finds this week's news, reads the best articles, and writes 3 drafts separated by `---`. |
| 4 | **Choose** | Gmail (Send & Wait) → IF → Current Draft | I pick Draft 1/2/3 or reject. The chosen draft is split out and cleaned. |
| 5 | **Refine** | Needs changes? → Rewrite → Gmail Review → Revised Draft ↩ | If I gave feedback, it rewrites and asks again, looping until I approve. |
| 6 | **Publish** | Final Post → LinkedIn | The approved post goes live on my profile. |

---

## 🧠 Design decisions

- **Agent instead of a fixed chain.** My first version summarised 10 Google News headlines. The AI only saw one sentence per story, so it **invented details**. Giving an agent search and read tools fixed this: it decides what to search and which sources to read.
- **Human approval is non-negotiable.** Posting under my own name needs a human check. n8n's *Send & Wait* pauses the execution and resumes it from a link in the email.
- **One data shape for the loop.** Both the first choice and every revision output `{ post, feedback }`, so a single IF node handles every round, and approval clears `feedback` to exit the loop.
- **Defensive parsing.** LLM output isn't always formatted perfectly, so drafts are split with a tolerant regex and stray labels like "Draft 1:" are removed.
- **Cost and safety limits.** The agent's max iterations cap tool calls, and a small "mini" model keeps each run at a few cents.

---

## 🛠️ Tech stack

| Tool | Role |
|------|------|
| [n8n](https://n8n.io) (self-hosted on a VPS) | Workflow orchestration |
| OpenAI (chat model) | Drafting and rewriting |
| [Tavily](https://tavily.com) | Web search and article extraction (agent tools) |
| Google Sheets | My example posts (style reference) |
| Gmail | Approval and feedback loop |
| LinkedIn API | Publishing (*Share on LinkedIn*) |

---

## 🚀 Set it up yourself

### 1. Requirements
- n8n (self-hosted or Cloud). For approval links to work on your phone, n8n must be reachable over HTTPS with `WEBHOOK_URL` set.
- Community node: **Settings → Community nodes → Install** → `@tavily/n8n-nodes-tavily`

### 2. Import
Download [`workflow.json`](workflow.json), then in n8n go to **⋯ → Import from File**.

### 3. Credentials
| Credential | Where to get it |
|------------|-----------------|
| OpenAI API | platform.openai.com → API keys (add billing credit) |
| Tavily API | tavily.com dashboard (free tier available) |
| Google OAuth2 (Sheets + Gmail) | Google Cloud Console → OAuth client (*Web application*), enable the Sheets and Gmail APIs |
| LinkedIn OAuth2 | linkedin.com/developers → create an app (linked to a Company Page) → add **Share on LinkedIn** and **Sign In with LinkedIn using OpenID Connect** → add n8n's redirect URL |

### 4. Replace placeholders
Search the workflow for `YOUR_` and fill in:
- `YOUR_EMAIL`: where drafts are sent
- `YOUR_SHEET_ID`: a Google Sheet with a `post` column containing 3–5 of your own LinkedIn posts
- In the LinkedIn node, select **Post As: Person** and pick your profile

### 5. Run
Activate the workflow, open the form URL, enter a topic, and check your inbox. 📬

---

## 🔭 Roadmap

- [ ] Daily schedule: pull the next unused topic from a Sheet, mark it `posted`, and alert me when topics run low
- [ ] A "style guide" step: the AI first summarises my writing patterns, then writes with them
- [ ] Approval via Telegram
- [ ] Log every published post (topic, date, link) for later analysis

---

## 👋 About

Built by **Adnan**, a data analyst in Berlin, as my first n8n project, exploring AI agents and human-in-the-loop automation.
Feedback and ideas welcome: [LinkedIn](https://www.linkedin.com/in/YOUR_PROFILE)
