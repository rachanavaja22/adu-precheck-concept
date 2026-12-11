# ADU permit pre-check (concept prototype for Onetera)

Inferred from `~/onetera_agentic_ai_design_brief.md`. No interview was run, so the items below are assumptions taken from the brief.

## What it is
A conversational agent that guides a resident through an ADU (accessory dwelling unit) permit pre-check. It ends with a complete, cited case that city staff review and decide on. The agent never approves anything.

## Users (hypotheses from the brief)
- **First-time homeowner:** stressed and short on time. Needs plain language, one question at a time and a clear next step.
- **Architect or contractor:** knows the domain. Wants speed, precise citations and shortcuts.
- **City staff reviewer:** overloaded and skeptical of AI. Needs complete cases with "unable to verify" shown first.

## Success measure
The share of cases that reach staff complete and with citations.

## Build order
1. Address and jurisdiction check **(built)**
2. Adaptive questions
3. Site plan upload
4. Extracted fields, editable
5. Rule checks with citations
6. Confirmation card with flags
7. Staff case with "unable to verify" first
8. Staff decision

## Voice
A calm, plain-spoken public servant. Short sentences, one question per turn, no exclamation marks, no humor. The agent never claims to be human.

## Design
Mode: Operate. White ground, deep ink, one civic-blue accent and Public Sans type. Minimal and conversational, WCAG 2.1 AA, 44px targets.

## Data
All lookups are scripted demo data. Jurisdiction mappings use real public facts (Altadena and East Los Angeles are unincorporated LA County). Parcel IDs are fictional.
