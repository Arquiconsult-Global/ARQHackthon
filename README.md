# ARQ Hackathon — Build Your First AI Agent 🤖

Self-serve walkthroughs for the Arquiconsult AI-Agents hackathon. Follow them on your own and you'll have a **working agent** — grounded in real data, using a real tool (an MCP server), inside the shared environment, all under **your team's tag** — in under an hour.

No prior agent experience needed. Pick a track, take a screenshot at each step, and go.

---

## 🚀 Start here

Everything lives in **[`Walkthrough/`](./Walkthrough/)**. Read the guides in this order:

| Step | Guide | Platform | What you do |
|------|-------|----------|-------------|
| **▶️ Start** | [Mission Control](./Walkthrough/README.md) | — | Overview, team tags, how you'll be judged. |
| **0** | [Team Setup](./Walkthrough/00-Team-Setup.md) | Power Platform | Create your Publisher + solution + a sample table, all under your tag. **Everyone does this first.** |
| **A** | [Copilot Studio](./Walkthrough/01-Copilot-Studio.md) | Copilot Studio | Low-code, visual. Fastest path to something live. *(Recommended first.)* |
| **B** | [Azure Foundry](./Walkthrough/02-Azure-Foundry.md) | Microsoft / Azure Foundry | Code & full control — build the same agent, drive it from Python (or C#, Business Central, F&O…). |

---

## 🎯 What you'll build

A **Team Support Assistant** — a small helpdesk-style agent that:

1. **Answers questions from real Microsoft docs** — grounded via the **Microsoft Learn MCP** server.
2. **Reads and writes your team's data** — a simple `Ticket` table in Dataverse, reached through the **Dataverse MCP** server.

Small on purpose. It ticks every judging box and is the seed you grow into your real hackathon project.

---

## 🏷️ The two rules for the shared environment

Everyone builds in **one shared Power Platform environment**. That only works if nobody steps on anybody else's work:

1. **Everything you make carries your team's 3-letter tag** — tables, columns, apps, agents. Your Dataverse **Publisher prefix** enforces it automatically.
2. **Never edit the default/shared stuff.** Need a field on `Account`? Add *your own* (`cer_region`), never touch someone else's. **Identical is fine; shared is not.**

Full detail (and the team-tag roster) is in [Team Setup](./Walkthrough/00-Team-Setup.md).

---

## 📸 Screenshots

The guides use step-by-step screenshots stored in [`Walkthrough/images/`](./Walkthrough/images/). Step 0 and the Copilot Studio track are already captured; the Azure Foundry track has placeholders you can fill as you go — see [`Walkthrough/images/README.md`](./Walkthrough/images/README.md) for the filename map.

---

*Built for the Arquiconsult AI-Agents MasterClass hackathon.*
