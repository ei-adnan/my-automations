# ⚙️ My Automation Gallery

A collection of real-world automations I build with **[n8n](https://n8n.io)**, from simple data pipelines to **AI agents**.

I'm **Adnan**, a data analyst in Berlin (MSc Data Science) with a background in SQL, Python and marketing analytics. 
This repo documents how I learn and apply workflow automation and AI agents to practical problems.

---

## 📂 Workflows

| Workflow | What it does | Key concepts | Status |
|----------|--------------|--------------|--------|
| [🤖 LinkedIn Post Agent](linkedin-post-agent/) | Researches a topic on the web, writes 3 LinkedIn drafts in my voice, emails them for approval and revisions, then publishes the approved one. | AI Agent, tool use (Tavily), human-in-the-loop, refine loop, OAuth APIs | ✅ Live |
| *More coming soon* | | | 🚧 |

---

## 🛠️ Stack

- **n8n**, self-hosted on a VPS
- **AI:** OpenAI models, Tavily (web search + extraction)
- **Integrations:** Google Sheets, Gmail, LinkedIn API

---

## 📥 Using a workflow

1. Open a workflow folder and download its `workflow.json`.
2. In n8n: **⋯ → Import from File**.
3. Follow the setup section in that folder's README (credentials + placeholders marked `YOUR_...`).

> No API keys or personal data are included in these files. You'll connect your own credentials.

---

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/YOUR_PROFILE) · Open to data analyst / analytics engineering / growth roles
