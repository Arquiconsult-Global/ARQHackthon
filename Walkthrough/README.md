# 🛠️ Hackathon Walkthroughs — Build Your First Agent

> **Mission Control.** Start here. By the end of these guides you'll have your **own solution**, your **own agent**, and that agent will actually **do something** — grounded in real data, using a real tool (an MCP server), inside the shared environment, all under **your team's tag**.

These are self-serve. You don't need a mentor standing over your shoulder — follow the steps, take a screenshot at each one, and you'll have a working agent in under an hour.

---

## 🎯 What you'll build

A **Team Support Assistant** — a small helpdesk-style agent that:

1. **Answers questions from real Microsoft docs** — grounded via the **Microsoft Learn MCP** server (a live, public knowledge tool).
2. **Reads and writes your team's data** — a simple `Ticket` table you create in Dataverse, reached through the **Dataverse MCP** server.

That's it. Small on purpose. It hits every box the judges care about (see below), and it's the seed you'll grow into your real hackathon project.

> This is the same idea as the deck's *IT Helpdesk* example and the `CER-support-bot` on the "Before you build" slide — just built end-to-end, by you.

---

## 🧭 Pick your track

You'll do **Step 0 once**, then pick **one** track (or do both if you're fast).

| Step | Guide | Platform | Who it's for |
|------|-------|----------|--------------|
| **0** | [`00-Team-Setup.md`](./00-Team-Setup.md) | Power Platform | **Everyone — do this first.** Create your Publisher + solution under your tag. |
| **A** | [`01-Copilot-Studio.md`](./01-Copilot-Studio.md) | **Copilot Studio** (the "front door") | Makers & power users. Low-code, visual, fast. |
| **B** | [`02-Azure-Foundry.md`](./02-Azure-Foundry.md) | **Microsoft / Azure Foundry** (the "engine room") | Pro-devs. Code, SDKs, full control. |

**Not sure which?** Do **Track A (Copilot Studio)** first. It's the default for most enterprise agents and you'll have something running fastest. Reach for Foundry when you want your own model, a custom app surface, or logic in code.

---

## ✅ Prerequisites

- A signed-in Microsoft 365 / Azure work account for the hackathon tenant.
- Access to the **one shared Power Platform environment** (an organiser will confirm the name).
- For **Track B**: access to the **Azure / Foundry portal** with permission to create a project.
- A browser. That's genuinely it for Track A.

---

## 🏷️ The two rules that matter (read before you touch anything)

Everyone shares **one environment**. That only works if nobody steps on anybody else's stuff.

1. **Everything you make carries your team's 3-letter tag.** Tables, columns, apps, agents — all prefixed. Your Dataverse **Publisher prefix** enforces this automatically for tables and columns.
2. **Never edit the default/shared stuff.** Default tables (`Account`, `Contact`, …) are shared by all teams. Need a field on `Account`? Add *your own* (`cer_region`), never touch someone else's. Identical is fine; **shared is not.**

Full detail and the *why* is in [`00-Team-Setup.md`](./00-Team-Setup.md).

### Your team tag

Throughout these guides the worked example uses **`CER`** / **`cer`** (Compila e Reza). **Swap it for your own tag everywhere you see it.**

| Tag | Team | Tag | Team | Tag | Team |
|-----|------|-----|------|-----|------|
| CER | Compila e Reza | JAG | Jurassic Agent | FUN | Functionally Functional |
| POP | Promptops | SAG | Secret Agents | TRL | Triage Lords |
| TNF | Team Not Found | TTT | Três Tristes Tigres | BYM | Byte Me |
| FBC | 4 Brain Cells | AGN | The agentonauts | | |
| CAE | CTRL ALT Elite | BOT | Botabaixo | | |
| | | AIN | AI-Nsteins | | |
| | | TLP | The Last Prompt | | |

> Tags are **provisional** — confirm yours with the organisers so no two teams clash.

---

## 📸 About the screenshots

Every guide has **screenshot placeholders** that look like this:

> 🖼️ **SCREENSHOT [CPS-3.2]** — _New agent dialog, name field showing `CER Support Assistant`._

**Step 0 and the Copilot Studio track already have real captures embedded.** The **Azure Foundry** track still has text placeholders — as you walk through it, drop your screenshots into the [`images/`](./images/) folder and swap the placeholder line for a real image link:

```markdown
![New agent dialog](./images/fdy-1-2-create-project.png)
```

See [`images/README.md`](./images/README.md) for the filename map and what's still needed. This turns your run-through into the reference copy the next person uses. 🙌

---

## 🏁 How you'll be judged (keep this in view)

The demo agent in these guides is designed to tick every box on the **"Your turn"** slide:

- ✅ **Does it work?** — you'll test it live before you finish.
- ✅ **Grounded in real data?** — Microsoft Learn docs + your Dataverse table.
- ✅ **Uses a tool / MCP?** — two MCP servers, in fact.
- ✅ **Is it governed?** — it lives in the shared environment, under your tag, inside the perimeter IT controls.
- ⭐ **Creativity & impact** — that part's on you. This is just the launchpad.

**Vocabulary you'll actually use:** Instruction · Tool · MCP · Skill · Knowledge · Memory · Agent · Governance.

---

Ready? → **[Step 0: Set up your team space](./00-Team-Setup.md)**
