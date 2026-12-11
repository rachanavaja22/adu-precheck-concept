# ADU Pre-check: a conversational agent concept

This is a concept prototype of an agentic, conversational ADU (accessory dwelling unit) pre-check. An agent guides a resident from their address to a complete, cited case. City staff then review the case and make every decision.

I built it as a design exploration for Onetera's problem space. **It is not an official Onetera or government product.**

> All lookups are scripted. Parcel IDs are fictional. Rule text is a plain-language demo modeled on California ADU standards, not official code text.

## Try it

**Live demo:** https://rachanavaja22.github.io/adu-precheck-concept/ (or open `index.html` in a browser). The **Demo scenarios** menu under the chat triggers edge cases: an address with no city, an address outside the area, an emergency, a prompt injection, and the city system going down.

## The flow

| Step | Resident or staff | What happens |
|---|---|---|
| 1. Address and jurisdiction | Resident | The agent resolves the city or county. It never decides from a ZIP code. It asks which city when the street is ambiguous, and says when an address is out of area. |
| 2. Adaptive questions | Resident | 4–5 questions that branch on who's asking, the ADU type and the location. Professionals get a single form. Several answers in one message skip ahead. |
| 3. Site plan upload | Resident | Checks file type, size and resolution, gives a specific fix for blurry plans or a missing scale, and lets the resident continue without a plan as a draft. |
| 4. Check what I read | Resident | Measurements appear as editable fields, each labeled with its source and confidence. Mismatches with earlier answers must be resolved, and Continue stays disabled until the form is complete. |
| 5. Rule check | Resident | Each rule shows the resident's value, the limit and a source drawer. Results are Meets, Not allowed, Staff will check, or Can't check yet. Nothing is guessed. |
| 6. Confirmation card | Resident | Shows what is sent and to whom, what can be undone, and what isn't allowed. Send needs an explicit acknowledgement. A city system outage queues the case and never claims it was submitted. |
| 7. Staff case | Staff | "Unable to verify" comes first, then the agent summary, confidence for each section, values the resident edited next to the original reading, and an audit trail. |
| 8. Staff decision | Staff | Accept stays disabled until each flagged item is ticked as reviewed. Request more info comes with a drafted message. Not eligible needs a reason. The resident is notified. |

The success measure is the share of cases that reach staff complete and with citations. The staff queue shows it.

## Design principles used

- **Trust through grounding:** every rule has a source, unknown values are marked as unknown rather than guessed, and the agent never approves anything.
- **People decide:** state-changing actions get a confirmation card, and staff make the final call.
- **Structured UI inside the conversation:** chips, cards, forms and an upload area, instead of walls of text.
- **Visible agent work:** named tool steps with real elapsed time.
- **Graceful recovery:** a three-step fallback (rephrase, offer choices, offer a person) and specific error messages.
- **Error prevention:** actions stay disabled until their requirements are met, with a line saying what's missing.
- **Accessibility:** WCAG 2.1 AA contrast, 44px targets, keyboard support, aria-live messages, no meaning carried by color alone, reduced motion respected, and voice input (Web Speech API, with a typed fallback).

See [FINDINGS.md](FINDINGS.md) for the testing log, [REVIEW.md](REVIEW.md) for the persona red-team review, and [PRODUCT.md](PRODUCT.md) for users and scope.

## Limitations

- **No live data or AI model connected.** The agent is a scripted state machine. Address lookups, parcel matches and plan reading are simulated. In production these would be API calls to the county's GIS and parcel systems, a document model and an LLM with tool calls.
- **Rule text is demo data.** It's a plain-language version modeled on California ADU law. A planner needs to confirm it.
- **The conversation is in English only.** It understands some Spanish words and lets the resident choose a language for updates.
- **Nothing is saved.** Reloading the page starts over.

## Architecture

The whole app is one static `index.html` with no build step and no backend:

- **Scripted agent:** a small state machine (address → questions → upload → review → rules → confirm → staff) with keyword-based intent matching. In production this would be an LLM agent with tool calls.
- **Demo data:** jurisdiction tables, sample parcels and plain-language rules, all inline.
- **Components:** hand-built cards, chips, forms, a citation drawer, a tracker and a staff decision bar. No framework.

## Design linkage

| Component | Where it lives in `index.html` |
|---|---|
| Jurisdiction card | `respond()` → `check_jurisdiction` |
| Question chips and the professional form | `askQ()`, `proForm()` |
| Upload card | `uploadCard()`, `takeUpload()` |
| Editable measurement fields | `reviewCard()`, `fieldRow()`, `rvGate()` |
| Rule row and citation drawer | `ruleRow()` |
| Confirmation card | `confirmCard()` |
| Receipt and tracker | `drawReceipt()`, `trackerHTML()` |
| Staff case and decision bar | `renderStaff()`, `drawDbar()` |

The design tokens are the CSS custom properties at the top of the stylesheet (`--ink`, `--pri`, `--acc`, `--line` and others), in light and dark versions. The type pairing is Instrument Sans for display and Geist for body text. Figma link: *add one when the screens exist.* Components are named functions, so Figma Code Connect could map to them later.

## Deploy

It's a static site, so no configuration is needed.

- **Vercel:** import the GitHub repo, set Framework Preset to *Other*, leave the build command empty, and set the output directory to `/`.
- **Netlify:** connect the repo, leave the build command empty, and set the publish directory to `/`.
