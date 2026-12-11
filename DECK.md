# Deck: ADU Pre-check, a conversational agent concept

**Live demo:** https://rachanavaja22.github.io/adu-precheck-concept/
**Code and findings:** https://github.com/rachanavaja22/adu-precheck-concept

---

## Prompt to give Grok (or any slide tool)

> Build a simple, minimal 10-slide pitch deck from the slide content below. Style: white background, near-black text (#1A202C), one deep teal accent (#2F615D), light grey dividers, lots of white space. Headings in a clean grotesk sans (Instrument Sans, Geist or Inter). No stock photos, no gradients, no icons beyond simple line icons. At most one idea per slide, short lines, and large type. Where a slide says [Screenshot], leave a clearly labeled placeholder box for me to drop a screenshot in. Use the exact wording given. Don't add claims or statistics.

---

## Slide 1: Title
**ADU Pre-check**
A conversational agent that helps residents prepare a complete, cited permit case, so staff can decide faster.
Rachana Vaja · Senior Product Designer · Design concept for Onetera
[Screenshot: resident chat with the jurisdiction card]

## Slide 2: The problem
- Residents don't know which rules apply, or who governs their address.
- Incomplete applications go back and forth with staff for weeks.
- Staff are overloaded and accountable for every decision, and they're rightly skeptical of AI.

**Success measure:** the share of cases that reach staff complete and with citations.

## Slide 3: Three users (hypotheses)
- **First-time homeowner:** stressed, unfamiliar with the jargon, sometimes rebuilding after a fire. Needs one clear next step.
- **Architect or contractor:** knows the codes. Needs speed, precision and one form instead of a chat.
- **City staff reviewer:** needs complete cases, honest flags and an audit trail. Makes every decision.

## Slide 4: The flow, end to end
1. Address and jurisdiction
2. 4–5 adaptive questions
3. Site plan upload
4. Check what I read
5. Rule check with sources
6. Confirmation card
7. Staff case, with "Review first"
8. Staff decision

The resident's side ends in a confirmed case. Staff own the decision.
[Screenshot: progress bar and staff queue]

## Slide 5: Design principles I applied
- **People decide:** the agent never approves anything. Every state-changing step gets a confirmation card that says what can be undone.
- **Grounded, not guessed:** every rule has a source. Unknown values are marked "Can't check yet", never assumed to pass.
- **Progressive disclosure:** one question per turn for residents, one form for professionals, and questions that don't apply are skipped.
- **Error prevention:** buttons stay disabled until their requirements are met, with a line saying exactly what's missing.
- **Visible agent work:** named tool steps with real elapsed time.

## Slide 6: Conversation design
- **Intent mapping:** typed answers, chips and several answers in one message all land in the same place.
- **Memory:** "From what you told me…" means nothing is asked twice.
- **Context-aware suggestions:** chips change with each step and only offer what makes sense right now.
- **Fallback ladder:** rephrase, then offer choices, then offer a person. Earlier answers are kept.
- **Safety override:** emergency words show a fixed 911 message before anything else runs.
- **Tone:** calm, plain and brief. No humor with distressed users.
[Screenshot: adaptive question with chips]

## Slide 7: Trust, by design
- Each value shows where it came from: read from plan, measured, the resident's answer, or edited by the resident.
- Mismatches are surfaced, never silently resolved: "Your plan shows 500 sq ft, but you said 900."
- An outage never shows as submitted: the case is "Queued, not submitted".
- Undo: withdraw until staff open the case, then ask for a correction.
[Screenshot: editable measurements card]

## Slide 8: The staff side
- **Review first:** what isn't allowed, what needs judgment and what couldn't be verified.
- **Each item needs a status:** Resolved, Not needed or Ask the resident. Accept stays disabled until every item has one, which counters automation bias.
- **Drafted request:** "Ask the resident" items turn into a message staff can edit. The resident can reply or upload a revised plan.
- **Audit trail** of every action by the agent, the resident and staff.
[Screenshot: staff case view]

## Slide 9: What I learned from testing
I ran an AI persona red-team review and logged 34 findings.
- **Agents must remember:** re-asking things the person already said breaks trust fastest.
- **Suggestions must follow context:** static chips felt irrelevant after the first step.
- **Closing the loop matters more than the happy path:** "request more info" was a dead end until I added reply and re-upload.

Next step: test with 2–3 real residents on a phone, including a Spanish speaker.

## Slide 10: Limitations and next steps
**Limitations, honestly:**
- No API or AI model connected yet. It's a scripted agent with simulated lookups and plan reading.
- Rule text is plain-language demo data and needs a planner to confirm it.
- The conversation is in English only; Spanish is partly supported.

**With real integrations:** county GIS and parcel APIs, a document model that reads plans, an LLM with tool calls, and the city's own rule library.

**Try it:** https://rachanavaja22.github.io/adu-precheck-concept/
