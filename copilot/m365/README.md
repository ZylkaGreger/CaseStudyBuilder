# CaseStudyBuilder for Microsoft 365 Copilot

A **declarative agent** version of CaseStudyBuilder for Microsoft 365 Copilot (Teams / Office / Copilot
chat). Unlike the Claude plugin and the VS Code Copilot port, M365 Copilot has no multi-agent handoffs,
so this is **one agent** whose instructions cover all three modes (design a case, evaluate a candidate,
debrief the round), with a conversation starter for each.

## What's here
| File | What it is |
|---|---|
| `declarativeAgent.json` | The agent manifest (schema v1.5): name, description, the combined instructions, conversation starters, disclaimer |
| `manifest.json` | The Teams app manifest that references the declarative agent |
| `color.png` / `outline.png` | Placeholder app icons (192x192 and 32x32) — replace with your own branding |

## Before you package (fill these in)
In `manifest.json`:
- `id` — a GUID you generate (e.g. `uuidgen` on macOS/Linux, or any GUID tool).
- `developer.name` and the three URLs — your name/org and a real website + privacy + terms URL
  (Microsoft requires these; you can point them at your own page).

Optionally swap `color.png` / `outline.png` for real branding (same dimensions).

## Package and sideload (two options)

**Option A — by hand (quickest for a test):**
1. Fill in `manifest.json` as above.
2. Zip the three files **at the root of the zip** (not inside a folder):
   ```bash
   cd copilot/m365
   zip casestudybuilder-m365.zip declarativeAgent.json manifest.json color.png outline.png
   ```
3. In Microsoft Teams: **Apps → Manage your apps → Upload an app → Upload a custom app**, and pick the
   zip. (Your tenant must allow custom app uploads / sideloading — an admin setting.)
4. Open **Microsoft 365 Copilot**; the agent appears in the agents list. Start with one of the
   conversation starters.

**Option B — Microsoft Agents Toolkit (recommended, validates for you):**
Install the **Microsoft 365 Agents Toolkit** VS Code extension, create/point it at a declarative-agent
project using these two manifests, and use its **Provision / Package / Preview** commands. The toolkit
validates the schema, packages the zip, and sideloads to your tenant. This is the reliable path if the
hand-authored manifest versions drift from Microsoft's current schema.

## Grounding it in the full practice library (optional but recommended)
The instructions embed a **summary** of the assessment-practices catalog (enough to cite by slug). For
the full depth, add the library as a knowledge source:
1. Upload the repo's `skills/assessment-practices/practices/*.md` and `templates/*.md` to a SharePoint
   or OneDrive folder.
2. Add a `OneDriveAndSharePoint` capability to `declarativeAgent.json` pointing at that folder, e.g.:
   ```json
   "capabilities": [
     { "name": "OneDriveAndSharePoint",
       "items_by_url": [ { "url": "https://YOURTENANT.sharepoint.com/sites/HR/CaseStudyBuilder" } ] }
   ]
   ```
   Then the agent can read the full practice and template detail, not just the summaries.

## Important notes
- **Real candidate data:** anything you paste into M365 Copilot is processed under your Microsoft 365
  tenant's data terms. Keep candidate PII handling consistent with your HR/data policy.
- **Keep it in sync:** this is a third packaging of the same toolkit. The source of truth is the Claude
  plugin (`agents/`, `skills/`). If you change the assessment logic, update the Claude agents, the VS
  Code port (`.github/agents/`), and this agent's `instructions` so they don't drift.
- **Schema version:** built against declarative agent schema **v1.5** and Teams manifest **1.19**.
  Microsoft ships newer schema versions periodically; the Agents Toolkit will flag if you should bump.
