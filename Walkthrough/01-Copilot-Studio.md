# Track A — Your first agent in Copilot Studio 🚪

> **The "front door."** A low-code, visual canvas — no developer required. In this track you'll build a **Team Support Assistant**, ground it on **real Microsoft docs** via the **Microsoft Learn MCP** server, give it a **tool** to read your **`cer_Ticket`** table via the **Dataverse MCP** server, test it, and publish it — all under your team tag.

**Time:** ~30–40 min · **Prereq:** you finished **[Step 0](./00-Team-Setup.md)**.

> 🏷️ Worked example uses **`CER`** / **`cer`** — swap in your tag.
> 🖼️ Screenshot placeholders look like **SCREENSHOT [CPS-x.y]** — drop your capture in [`images/`](./images/) and replace the line.

> ℹ️ **This is the *new* Copilot Studio experience.** Labels and layout are still shifting, so favour the *meaning* of each step over the exact button text — and screenshot what you actually see. If a control has moved, it's usually one click away under **Overview**, **Knowledge**, or **Tools**.

---

## 🗺️ What you'll do

```
Create agent  →  Give it instructions  →  Add Tools (Dataverse MCP, Doc Learn)  →  Test  →  Publish
```

Each arrow is a section below.

---

## 1. Open Copilot Studio in the shared environment

1. Go to **[copilotstudio.microsoft.com](https://copilotstudio.microsoft.com)**.
2. Top-right **environment picker** → select the **shared hackathon environment** (same one as Step 0).
3. Confirm the name. (Wrong environment = your agent is invisible to everyone else.)

![Copilot Studio home, environment picker showing the shared environment](./images/cps-1-2.png)

---

## 2. Create the agent (inside your solution, with your tag)

1. Left nav → **Agents** → **+ New agent** (or **Create**).
2. You'll land in the **conversational builder** ("Describe your agent"). You can **Skip to configure** to go straight to the form — either is fine. If you describe it, paste something like:

   > *"A support assistant for the CER team. It answers how-to questions using official Microsoft documentation, and it can look up support tickets from our team's Ticket table."*

3. Set the core fields:
   - **Name:** `CER Support Assistant`  ← **tag first**, like `CER-support-bot` on the deck.

![Agent builder, name field showing CER Support Assistant](./images/cps-2-2-new-agent.png)

> 💡 **Keep it in your solution.** After creating, open **Solutions → CER Hackathon** and confirm the agent is listed there. If it isn't, use **Add existing → Agent** to pull it in, so your work stays grouped and tagged.

---

## 3. Give it instructions (its personality + rules)

Instructions are the agent's standing brief — read on every turn.

1. Open your agent → **Build**.
2. Paste something like:

   ```text
   You are the CER Team Support Assistant.

   - Answer product and how-to questions using the Microsoft Learn
     documentation tool. Always prefer official docs over guessing.
   - When a user asks about a support ticket, use the Dataverse tool to
     look it up in the Ticket table. Show Title, Status and Priority.
   - Be concise. If you're unsure or the docs don't cover it, say so and
     point to where they could look next.
   - Never invent ticket data. Only report what the tool returns.
   ```

3. **Save.**

![Agent name and instructions box with the CER assistant brief](./images/cps-3-2-name-instructions.png)

> 💡 **This is the deck's *Instruction* concept in the wild.** Clear instructions do more for quality than any single setting.

---

## 4. Add Knowledge as a tool — the Microsoft Learn MCP server 📚

This is what makes answers **grounded in real data** instead of made up. The Microsoft Learn MCP server is a **live, public** tool that searches official Microsoft docs.

1. In your agent's right-hand panel → **Tools** → **+ Add a tool** (this is where MCP servers attach; MCP tools can serve both knowledge *and* actions).
2. In **Add a tool**, click the **Model Context Protocol (MCP)** filter, then type `Microsoft Learn Docs` in the search box.
3. Click **Microsoft Learn Docs MCP Server**, create the connection if prompted, and press **Add**.

![Add a tool dialog, MCP filter, selecting Microsoft Learn Docs MCP Server](./images/cps-4-3-doclearnmcp.png)

> ✅ **You just added an MCP server — one of the judging boxes, done.** This is the exact "consume an MCP server" building block from the deck.

> 💡 **Prefer the no-MCP route?** You can also add docs as plain **Knowledge → Public website** (e.g. `learn.microsoft.com`). The MCP way is cleaner and demos better — but if MCP is being fussy in your tenant, this is a fine fallback.

---

## 5. Add a Tool — the Dataverse MCP server (read your tickets) 🎫

Now let the agent **DO something with your data**: read the `cer_Ticket` table you made in Step 0.
Add it like you added the Learn Docs MCP Server.

1. Agent → **Tools** → **+ Add a tool** → **Model Context Protocol (MCP)** filter → search `Dataverse`.
2. Pick **Microsoft Dataverse MCP Server** — the plain one. **Avoid** the **(Preview)** and **(Deprecated)** variants next to it.
3. Create the connection (sign in with your work account) and press **Add**. It exposes tools like *read_query*, *create_record*, *create_table*, etc.

![Add a tool dialog, Dataverse searched, Microsoft Dataverse MCP Server selected](./images/cps-5-2-dataverse-mcp-tool.png)

> 💡 **"Skill" in the deck's words = this.** A packaged capability the agent can call. Here it's an MCP tool; in Cowork it might be a `SKILL.md`. Same idea: give the agent a new power without changing the agent itself. *(The new Copilot Studio also has a dedicated **Skills** section right above **Tools** — same concept, "define behaviors through structured instructions.")*

4. **⚠️ Lock down the permissions.** The Dataverse MCP server ships with **every** tool enabled — including ones that can drop tables. Click the **Microsoft Dataverse MCP Server** you just added → the **Tools** tab, and leave **only** these ON:
   - ✅ **read_query** (read rows)
   - ✅ **create_record** (add a ticket)
   - ✅ **update_record** (update a ticket)

   Turn **OFF** **create_table**, **update_table**, **delete_table**, etc (and use the master toggle at the top to switch everything off first, then flip on just the two above). Keep **Authentication mode = User** so it runs as the signed-in person — that's what keeps it governed. Click **Confirm**.

![Edit Dataverse MCP Server — only read_query and create_record enabled, Authentication mode User](./images/cps-5-3-tool-allowance.png)

> ⚠️ **Only your table.** You're in the shared environment — query **`cer_Ticket`**, never another team's `xxx_` tables, and never touch default tables.

---

## 6. Test it 🧪

The **Test** pane (usually right-hand side) talks to the *draft* — no publish needed.

Try, one at a time:

1. **Grounded doc answer (Learn MCP):**
   > *"How do I create a choice column in Dataverse?"*
   → Expect a concise answer that reflects official docs. Watch the activity/trace show the **Learn tool** firing.

2. **Data lookup (Dataverse MCP):**
   > *"What tickets do we have and what's their status?"*
   → Expect it to list rows from **`cer_Ticket`** with Title / Status / Priority.

3. **Honesty check:**
   > *"What's the capital of the ticket table?"* (nonsense)
   → Expect a graceful "I don't know / that's not something I can look up."

> 💡 **Tool didn't fire?** Make the instruction more explicit about *when* to use each tool ("For how-to questions use Microsoft Learn; for tickets use Dataverse"). The model chooses tools from their names + descriptions — good descriptions = good routing.

---

## 7. Publish 🚀

1. Top bar → **Publish**. Confirm.
2. (Optional, if time) **Channels / Publish** → add **Microsoft Teams** or **demo website** so a teammate can try it in the real client.

> ✅ Published agents run inside **Entra SSO, DLP and audit** — the governance the deck promised, for free.

---

## 🎉 Recap — what you built

- [x] An **agent** created **inside your solution**, named with your tag.
- [x] **Instructions** that set its job and its guardrails.
- [x] **Knowledge grounded in real docs** via the **Microsoft Learn MCP** server.
- [x] A **tool** that reads your **`cer_Ticket`** data via the **Dataverse MCP** server.
- [x] **Tested** live and **published**.

**Judging scorecard:** Works ✅ · Grounded in real data ✅ · Uses a tool/MCP ✅✅ · Governed ✅ · Creativity ⭐ (your move).

**Vocabulary you just used for real:** *Agent · Instruction · Knowledge · Tool · MCP · Governance.*

---

## 🧩 Where to take it next (hackathon fuel)

- **Let it write, not just read** — add a Dataverse action to *create* a ticket from the chat ("log this as a new ticket"). Now it's an assistant that *acts*.
- **Add a second knowledge source** — your team's SharePoint site, so it answers from your content too.
- **Go multi-agent** — a triage agent that routes to your support agent (the deck's *Orchestration*).
- **Add memory** — carry context across turns for a smoother conversation.

---

## 🆘 Troubleshooting

| Symptom | Likely fix |
|---|---|
| Agent not in my solution | **Solutions → CER Hackathon → Add existing → Agent.** |
| MCP tool won't add | Make sure the **connection** finished (sign-in prompt). For Dataverse, pick the plain **Microsoft Dataverse MCP Server**, not the **(Preview)** or **(Deprecated)** one. |
| Dataverse tool can delete data | Open the tool → **Tools** tab and switch **off** everything except **read_query** and **create_record**. |
| Learn tool never fires | Sharpen the instruction: *"For how-to questions, always use the Microsoft Learn tool."* |
| Sees no tickets | Confirm you added **sample rows** in Step 0, and that the tool targets **`cer_Ticket`** (right prefix, right environment). |
| "Someone changed my thing" | You may be in the **wrong environment**. Check the picker. |

---

← [Step 0](./00-Team-Setup.md) · [Mission Control](./README.md) · [Track B → Azure Foundry](./02-Azure-Foundry.md) →
