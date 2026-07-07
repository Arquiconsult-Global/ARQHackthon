# Track B — Your first agent in Azure Foundry ⚙️

> **The "engine room."** Microsoft's factory for building AI agents on Azure — when you want your own model, code, and full control. In this track you'll create a **Foundry project**, create a **`CER-support-bot`** agent (its model is **auto-deployed** for you), give it a **tool** (the **Microsoft Learn MCP** server) so it's **grounded in real docs**, test it in the playground, and drive it from a **few lines of Python**.

**Time:** ~30–45 min · **Prereq:** [Step 0](./00-Team-Setup.md) done, access to the **Azure / Foundry portal**, and — for the code part in Section 5 — the [Requirements](#-requirements) below (Python, pip, Azure CLI).

> 🏷️ Worked example uses **`CER`** / **`cer`** — swap in your tag.

> ℹ️ **Portal labels move.** "Azure AI Foundry" / "Microsoft Foundry", "Agents" / "Agent Service" — favour the *meaning* of each step and screenshot what you see. When in doubt, everything agent-related lives under your **project → Agents**.

---

## 🧰 Requirements

Sections 1–4 are **portal-only** (just a browser). You only need the tooling below for **Section 5** (driving the agent from code).

| Need it for | What to install | Where |
|---|---|---|
| Section 5 (code) | **Python 3.9+** | [python.org/downloads](https://www.python.org/downloads/) — on Windows, tick **"Add python.exe to PATH"** in the installer. |
| Section 5 (packages) | **pip** | Ships with Python. Upgrade with `python -m pip install --upgrade pip`. |
| Section 5 (`az login`) | **Azure CLI** | [aka.ms/installazurecli](https://aka.ms/installazurecli) — gives you the `az` command. |
| Editing/running comfortably | **VS Code** (optional) | [code.visualstudio.com](https://code.visualstudio.com) + the Python extension. |

Verify Python and pip are on your PATH before Section 5:

```bash
python --version      # e.g. Python 3.12.x   (try 'py --version' on Windows if 'python' isn't found)
pip --version
```

> 🐍 **Why Python here?** It's the shortest path to a working demo. **The agent itself is language-agnostic** — under the hood it's just **HTTPS calls with Entra ID auth**. So the *same* `CER-support-bot` can be driven from:
> - **C# / .NET** — e.g. an **Azure Function** (`Azure.AI.Projects` / `Azure.AI.Agents` SDK),
> - **TypeScript / Node.js**,
> - **AL in Business Central** or **X++ in Dynamics 365 F&O** — via plain **HTTP requests** to the same endpoint,
> - **any tool that can make an authenticated HTTPS request.**
>
> Pick Python for the hackathon; ship it later from wherever your solution already lives.

---

## 🗺️ What you'll do

```
Create project  →  Create the agent (CER-support-bot, model auto-deployed)
      →  Add a Tool (Learn MCP)  →  Test in playground  →  Drive it from Python
```

---

## 1. Open the hackathon Foundry workspace & create a project

1. Open the **[hackathon Foundry workspace](https://ai.azure.com/nextgen/r/CKENmSYqTl6ptvfHOVEXng,hackathon,,hackthon-foundry,DONTUSE/home)** and sign in with your hackathon Azure account. *(Bookmark it — that link drops you straight into the shared hackathon workspace. A short link may be provided on the day.)*
2. Start a **new project**.

![Navigate to create a new project](./images/fdy-1-1-navigate-create-project.png)

3. Name it with your tag: **`CER-foundry`** ← **tag first.** Open **Advanced options** and set **Region = `spain-central`**, then **Create**.

![Create project dialog — name CER-foundry, region spain-central under Advanced options](./images/fdy-1-2-create-project.png)

> 💡 **Governance = the tag + the shared workspace.** Same social contract as Power Platform: your name prefix on everything, don't touch other teams' resources.

---

## 2. Create the agent (a model is deployed for you)

You don't deploy a model separately — when you create a new agent, Foundry **auto-deploys a default model** and attaches it. Create the agent first, then swap the model if you want.

1. Left nav → **Agents** → **+ New agent** with name "CER-support-bot"
2. Foundry spins up the agent and **auto-deploys a default model** for it (e.g. `gpt-4o`). No separate deployment step needed.
3. Configure the agent:
   - **Name:** `CER-support-bot`  ← exactly the example from the deck.
   - **Instructions:**

     ```text
     You are CER-support-bot, a support assistant for the CER team.
     Answer product and how-to questions using the Microsoft Learn
     documentation tool — always prefer official docs over guessing.
     Be concise. If the docs don't cover it, say so plainly.
     ```
4. **Save.**

![New agent CER-support-bot, with its auto-deployed model shown](./images/fdy-2-2-show-agent-created.png)

### 2b. (Optional) Change the model

Prefer a different or cheaper model? Change it right on the agent — no need to leave the page.

1. On the agent, open the **model picker** (top of the agent setup, next to the deployment name).
2. Pick another **already-deployed** model, or **Deploy a new model** from the catalog (e.g. `gpt-4o-mini` for cheaper/faster) and select it.

![Agent model picker, choosing or deploying a different model](./images/fdy-2-3-show-change-model.png)

> 💡 **This is the deck's "bring your own / catalog model" superpower.** In Copilot Studio the model is chosen for you; here *you* pick it — per agent.

---

## 3. Add a Tool — the Microsoft Learn MCP server 📚

This grounds the agent in **real Microsoft docs** — a live, public MCP server, no data prep required.

1. On the agent, find **Tools** press **+ Add** → **Browse Tools** → **Catalog** *(may be shown as "Custom / MCP tool")*.
2. Select **Microsoft Learn MCP Server**
3. **Save.** Foundry discovers the server's tools (`microsoft_docs_search`, `microsoft_docs_fetch`).

![Adding the Microsoft Learn MCP Server from the tool catalog](./images/fdy-3.2-adding-mcp-server.png)

> ✅ **MCP tool attached — a judging box, done.** This is the "one managed endpoint for every tool type" idea from the deck's Foundry capabilities slide.

> 💡 **Want it to touch your Dataverse `cer_Ticket` data too?** Add the **Dataverse MCP** server as a second tool the same way (endpoint from an organiser; sign in with your work account). Keep it read-only and scoped to **`cer_Ticket`** — you're in the shared environment. Start with just Learn MCP to get something working fast.

---

## 4. Test in the playground 🧪

1. Open the agent's **Playground / Try it**.
2. Ask:
   > *"How do I create a choice column in Dataverse?"*
   → Approve tools requests
   → Expect a concise, docs-grounded answer. Open the **run details / thread logs** and watch the **`microsoft_learn`** tool fire.
3. Ask a nonsense question and confirm it declines gracefully.

![Playground prompts you to approve the tool call](./images/fdy-4-2-showing-playground-accept-tools.png)

![Playground answer, grounded via the Microsoft Learn tool](./images/fdy-4-3-showing-playground-answer.png)

> 💡 **"See inside the agent."** Foundry's tracing/run logs are its superpower — use them to prove *why* an answer happened. Great for the demo.

---

## 5. Drive it from code (the pro-dev bit) 💻

Same agent, now from Python. This is what Foundry gives you that the front door doesn't.

> 🧰 **First time here?** Make sure the [Requirements](#-requirements) are installed — **Python + pip + Azure CLI**. Python is just the demo language; the same calls work from C#/.NET, Node, or plain HTTP from Business Central / F&O (see the note in Requirements).

### 5.1 Get your code

Playground → **Call Agent** → copy the **Python Code** and save it to a file (e.g. `cer_support_bot.py`). It already has your endpoint and agent filled in — no editing needed.

![Where to get the Python code — Playground, Call Agent, Python](./images/fdy-5-1-get-python-code.png)

### 5.2 Install & sign in

```bash
# 'python -m pip' works even when the bare 'pip' command isn't on PATH
python -m pip install azure-ai-projects azure-identity

az login                                                        # sign in with your hackathon account — no secrets in code
az account set --subscription "08a10d99-262a-4e5e-a9b6-f7c73951179e"   # the hackathon subscription
```

### 5.3 Run it

Run the file you saved from the Playground:

```bash
python cer_support_bot.py
```

You should see the same docs-grounded answer you got in the Playground — now coming from your own code.

> ℹ️ **Import/method errors?** The Foundry-generated code targets a recent SDK. If something doesn't resolve, upgrade the packages: `python -m pip install --upgrade azure-ai-projects azure-identity`.

---

## 🎉 Recap — what you built

- [x] A **Foundry project** and an agent, **`CER-support-bot`** (tag-first per the deck), with its model **auto-deployed**.
- [x] A **tool grounded in real docs** via the **Microsoft Learn MCP** server.
- [x] **Tested in the playground** with full tracing, then **driven from Python**.

**Judging scorecard:** Works ✅ · Grounded in real data ✅ · Uses a tool/MCP ✅ · Governed ✅ (Entra auth, your resource group, your tag) · Creativity ⭐.

**Vocabulary you just used for real:** *Agent · Instruction · Model · Tool · MCP · Governance.*

---

## 🧩 Where to take it next (hackathon fuel)

- **Add Dataverse MCP** — read/write your `cer_Ticket` table from the same agent (see the note in Section 3).
- **Add Foundry IQ / Azure AI Search** — RAG over your own documents.
- **Add memory** — the managed long-term memory Foundry ships with, so it remembers across sessions.
- **Wrap a UI** — a tiny web app or Teams surface over the SDK calls above.
- **Evaluate it** — Foundry's evaluations to score answer quality before you demo.

---

## 🆘 Troubleshooting

| Symptom | Likely fix |
|---|---|
| `python` not recognised | Reinstall Python with **"Add to PATH"** ticked, or use **`py`** on Windows. Reopen the terminal after installing. |
| `pip` not recognised | Use `python -m pip …` instead of bare `pip`. |
| `az` not recognised | Install the **Azure CLI** ([aka.ms/installazurecli](https://aka.ms/installazurecli)) and reopen the terminal. |
| `az login` / auth errors | Re-run `az login`, then set the hackathon subscription: `az account set --subscription "08a10d99-262a-4e5e-a9b6-f7c73951179e"`. |
| Wrong subscription / `403` | You're logged in but on another subscription — run the `az account set …` line above. |
| Model deploy blocked / quota | Try `gpt-4o-mini`, or ask an organiser about region/quota. |
| MCP tool never fires | Sharpen instructions: *"Always use the Microsoft Learn tool for how-to questions."* |
| Code can't reach the agent | Re-copy the code from **Playground → Call Agent** (it embeds the right endpoint + agent name). |

---

← [Track A · Copilot Studio](./01-Copilot-Studio.md) · [Mission Control](./README.md) · [Step 0](./00-Team-Setup.md)
