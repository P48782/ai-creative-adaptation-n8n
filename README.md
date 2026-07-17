# AI Agent Workflow: Creative Format Adaptation (n8n)

Automating the "one master creative → many format deliverables" problem that shows up constantly in creative production — a single campaign asset needing to become a newspaper half-page, a quarter-page, a standee, and more, each with its own crop and layout requirements.

## The problem

In agency creative production (campaign ops, branded merchandise, multi-market activations), a single master creative routinely needs to be manually re-adapted into 5-10+ size and format variants — each with different crop focus, aspect ratio, and safe zones. This is repetitive, error-prone, and doesn't scale with campaign volume.

## The approach

Rather than a simple resize script, this workflow uses an LLM as the decision layer: it reads the target format list and returns a structured adaptation plan (crop focus per format, which render template to use) *before* any image is generated. Rendering itself is handled by a purpose-built creative API, and every output set gets a human approval checkpoint before delivery — automation removes the manual handoffs, not the judgment.

## Architecture

![Workflow screenshot](./workflow-screenshot.png)

| Step | Node | Role |
|---|---|---|
| 1 | **New Master Creative** | Google Drive trigger — fires when a new master asset lands in a watched folder |
| 2 | **Extract File Metadata** | Normalizes file id, name, and URL for downstream steps |
| 3 | **AI Agent – Format Plan** | Calls Claude with the brand rules and target format list; returns a structured JSON plan (crop focus + template per size) |
| 4 | **Parse Format Plan** | Converts the LLM's JSON response into one item per output format |
| 5 | **Split By Target Format** | Fans out so every downstream step runs once per required size |
| 6 | **Bannerbear – Create Image** | Triggers the actual resize/crop render via the Bannerbear API |
| 7 | **Wait For Render** | Short delay for the async render job |
| 8 | **Bannerbear – Get Image Status** | Polls for the finished, rendered asset |
| 9 | **Combine Rendered Assets** | Merges every rendered size back into a single list |
| 10 | **Post For Approval** | Posts all rendered variants to Slack for human sign-off before delivery |

## Why an agent, not just a script

The AI Agent step is the difference between hard-coded resize rules and something that adapts. Instead of a static mapping of "format X always crops from the top," the model reads the brand guidelines and the specific master creative's context and decides crop focus and template per format — the same judgment call a production designer would make.

## What this doesn't do (yet)

- The render-status check (steps 7–8) is a single poll, not a retry loop. Production version would loop Wait → Get Status → IF (not ready → back to Wait) until `status == "completed"`.
- No video branch in this file — a parallel path using Creatomate/Shotstack for aspect-ratio reframing (16:9 → 9:16 → 1:1) follows the same pattern.
- Credentials (Anthropic, Bannerbear, Slack, Google Drive) are not included in the JSON — they're configured locally in n8n's credential manager, as they should be.

## Files

- `creative-adaptation-static-bannerbear.json` — importable n8n workflow (Workflows → Import from File)
- `workflow-screenshot.png` — canvas view of the connected workflow

## Stack

n8n · Anthropic Claude API · Bannerbear API · Slack API · Google Drive API

---

*Built as part of a broader AI/automation portfolio spanning marketing mix modeling, generative-AI search auditing, and LLM-powered operations tooling.*
