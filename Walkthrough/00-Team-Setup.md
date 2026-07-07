# Step 0 — Set up your team space 🏗️

> **Do this once, before you build anything.** You'll create a **solution** to hold your work — and, in the same dialog, a **Publisher** whose 3-letter tag becomes the prefix on everything — plus a tiny **Ticket table** the agent will use later. 15 minutes, and it keeps 15 teams from colliding in one shared environment.

**Time:** ~15 min · **You need:** access to the shared Power Platform environment.

> 🏷️ **Worked example uses `CER` / `cer`.** Replace with your team's tag everywhere.

---

## Why this matters (30-second version)

Everyone builds in **one shared environment**. Two things keep that from turning into chaos:

- **A Publisher with your tag as its prefix** → every table and column you create is automatically named `cer_…`, so it's obviously yours and can never clash with another team's.
- **Never edit the defaults.** `Account`, `Contact`, and the other out-of-the-box tables are shared by *all* teams. If two teams both need a "region" field on `Account`, each adds its **own** — `cer_region` and `pop_region` — plus its own forms and views. **Identical is fine; shared is not.**

That's the whole social contract. Keep it and everyone has a good day.

---

## 🏷️ Team glossary — find your tag first

Everything you create uses your team's **3-letter tag** as its prefix. Find yours here and use it everywhere the guides show `CER` / `cer`. *(Tags are provisional — confirm with the organisers so none clash.)*

| Tag | Team | Tag | Team |
|-----|------|-----|------|
| **CER** | Compila e Reza | **AGN** | The agentonauts |
| **POP** | Promptops | **BOT** | Botabaixo |
| **TNF** | Team Not Found | **AIN** | AI-Nsteins |
| **FBC** | 4 Brain Cells | **TLP** | The Last Prompt |
| **CAE** | CTRL ALT Elite | **FUN** | Functionally Functional |
| **JAG** | Jurassic Agent | **TRL** | Triage Lords |
| **SAG** | Secret Agents | **BYM** | Byte Me |
| **TTT** | Três Tristes Tigres | | |

> The worked example below is team **CER** (Compila e Reza). If you're **POP**, your prefix is `pop`, your publisher is `POP — Promptops`, your table columns are `pop_…`, and so on.

---

## 1. Open Power Apps in the shared environment

1. Go to **[make.powerapps.com](https://make.powerapps.com)**.
2. Top-right → the **environment picker** (**Select environment**) → choose the **shared hackathon environment** (an organiser will confirm its exact name — e.g. `Arquiconsult - DEV - Apps`).
3. Confirm the name shown matches — this is the single most common mistake. If you build in your personal default environment, nobody else can see it.

![Select environment picker in Power Apps, shared environment highlighted](./images/setup-1-2-environment-picker.png)

> ⚠️ **Wrong environment = invisible work.** Double-check the name before every session.

---

## 2. Create your solution — and your Publisher, in one go

A **solution** is the container that holds your tables, apps and agent together. Inside its **New solution** dialog you'll also create the **Publisher** — the thing that stamps your `cer_` tag onto everything. You do both here, in one flow.

### 2a. Start the new solution

1. Left nav → **Solutions** → **+ New solution**.
2. Fill in the top of the dialog:
   - **Display name:** `CER Hackathon`
   - **Name:** `cerHackathon` *(auto-fills from the display name)*
3. **Publisher** → click **+ New publisher** (just under the Publisher dropdown). Don't pick an existing one — you're making your own.

![New solution dialog — click + New publisher under the Publisher field](./images/setup-2-3-new-solution.png)

### 2b. Create the Publisher (this sets your tag prefix)

In the **New publisher** panel that opens:

- **Display name:** `CER — Compila e Reza`
- **Name:** `cerpublisher`
- **Prefix:** `cer`  ← **the important one.** Lowercase, your 3-letter tag. Watch **"Preview of new object name"** show `cer_Object`.
- **Choice value prefix:** leave the **auto-generated number** as-is (e.g. `76608`).

Then **Save**.

![New publisher panel — Prefix cer, preview shows cer_Object](./images/setup-2-3-new-publisher.png)

> 💡 **The prefix is forever-ish.** Everything you create under this publisher becomes `cer_something`. Get the 3 letters right now.

### 2c. Finish the solution

Back in **New solution**, your new **`CER — Compila e Reza`** publisher is now selected. Leave **Version** at `1.0.0.0` and click **Create**.

> ✅ From now on, **create everything from inside this solution** (open it first, then **+ New**). That keeps your work tagged and grouped.

---

## 3. Create your `Ticket` table (the data your agent will use)

Small table, on purpose. The agent will read and add rows to it later.

1. Open your **`CER Hackathon`** solution.
2. **+ New** → **Table** → **Table (blank / advanced options)**.
3. Properties:
   - **Display name:** `Ticket`  → schema name auto-becomes **`cer_Ticket`** (see the prefix working!).
   - Leave the primary column as **Name** (rename its display to `Title` if you like).
4. **Save**, then add a few columns (**+ New → Column** for each):

   | Display name | Data type | Notes |
   |---|---|---|
   | `Description` | Multiline text | What the ticket is about |
   | `Status` | Choice | Values: `New`, `In progress`, `Resolved` |
   | `Priority` | Choice | Values: `Low`, `Medium`, `High` |

5. **Save the table.** Note the schema names are all `cer_…` automatically.
6. Open the table → **Edit** (data view) → add **2–3 sample rows** so the agent has something real to read.

> 💡 **Need a field on a *default* table instead?** Same rule: add `cer_region` to `Account`, never rename or delete anything already there.

---

## ✅ Step 0 recap

You now have:

- [x] A **Publisher** with prefix **`cer`** — auto-tags everything.
- [x] A **solution** (`CER Hackathon`) to hold your work.
- [x] A **`cer_Ticket` table** with sample rows — real data for your agent to touch.
- [x] The golden rule internalised: **your tag on everything, never edit the shared defaults.**

**Vocabulary unlocked:** *Knowledge* (your table is data the agent can ground on) · *Governance* (tag + solution = tidy, traceable, inside the perimeter).

---

## → Next: build the agent

Pick your track:

- **[Track A → Copilot Studio](./01-Copilot-Studio.md)** — low-code, fastest to something live. *(Recommended first.)*
- **[Track B → Azure Foundry](./02-Azure-Foundry.md)** — code & full control.
