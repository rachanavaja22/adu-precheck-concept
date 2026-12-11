# Findings Log: ADU pre-check prototype

These are findings from a one-afternoon demo with scripted lookups and fake parcel data. They are not results from real users.

Types: **Expertise** (needed someone with domain knowledge to plan), **Gap** (the agent can't do or answer it), **Misunderstanding** (the agent misread the input), **Opportunity** (something to improve).

| # | Step | Test | What happened | Type | Fix or idea | Status |
|---|---|---|---|---|---|---|
| 1 | 1 | "Is my lot in a fire zone?" | The first safety rule matched the word "fire" and showed the 911 banner for an ordinary planning question. | Misunderstanding | Match emergency phrases ("on fire", "I see smoke") instead of single words, and send "fire zone" to a rule-question intent. | Fixed |
| 2 | 1 | ZIP code only ("91001") | A ZIP code can't tell which city governs a property, because ZIPs cross city lines (91001 includes Altadena and parts of Pasadena). | Expertise | Look up the parcel against official boundary data. Never decide the jurisdiction from a ZIP code. | Agent asks for the street |
| 3 | 1 | "123 Main St" with no city | Many cities have a street with that name, so the address can't be placed. | Gap | Ask which city, with tappable options. | Fixed |
| 4 | 1 | Neighborhood names ("Los Feliz", "Silver Lake") | Residents name the neighborhood, not the city. An agent needs a gazetteer to know that Los Feliz is part of the City of LA. | Expertise | Keep a neighborhood-to-jurisdiction list, maintained by the city. | Partly done (demo list) |
| 5 | 1 | "South Pasadena" | A simple name match would read it as Pasadena, which is a different city. | Misunderstanding | Check longer and other-city names first. | Fixed |
| 6 | 1 | Altadena address | Unincorporated areas have no city government. Residents may not know the county is in charge. | Opportunity | Say so in one line on the result card. | Done |
| 7 | 2 | "Detached, four stories, about 900 sq ft" | Three answers came in one message. A question-by-question bot would ask for them all again. | Opportunity | Fill every answer it finds, then skip those questions. | Done |
| 8 | 2 | Junior ADU branch | The 500 sq ft cap and the owner-on-site rule had to come from domain knowledge, not from the conversation. | Expertise | Have city staff review the branching rules before launch. | Needs expert check |
| 9 | 2 | "A junior ADU inside the house" | The word "house" could also be read as an answer to "What's on the lot now?" | Misunderstanding | Read that answer only when that question is being asked. | Fixed |
| 10 | 2 | Changing an answer after the summary | The page errored when there were no questions left to ask. | Gap | Go straight to the summary when nothing is left. | Fixed |
| 11 | 3 | Any real upload | The prototype can check file type, size and pixel size, but it can't read a drawing. | Gap | Use a document vision model, and show its confidence for each value. | Simulated in demo |
| 12 | 3 | iPhone HEIC photo | A common phone format can't be read. | Opportunity | Explain how to switch the camera to JPG, or convert on upload. | Message done |
| 13 | 3 | No site plan | Without a site plan the case is blocked, and a resident could leave at this point. | Opportunity | Save a draft, explain where to get a site plan, and remind them later. | Draft done; reminder not built |
| 14 | 4 | Plan size vs stated size | The plan showed 500 sq ft, but the resident had said about 600. | Opportunity | Show both and ask which is right. Never pick one silently. | Done |
| 15 | 4 | Distance between buildings | That value is measured from the drawing, not written on it, so the agent is less sure of it. | Opportunity | Mark it "Measured, not labeled" so the resident checks it. | Done |
| 16 | 4 | Blurry plan, then "Continue" | Continue looked active, but clicking it only repeated the same message. (Your finding from testing.) | Misunderstanding | Keep the button disabled until the form is complete, say what's missing under it, and offer "Upload a clearer plan". The same rule now applies to Send and to staff Accept. | Fixed |
| 17 | 5 | Rule check with unknown values | A rule that can't be checked could look like a pass. | Opportunity | Use four labeled states: Meets, Not allowed, Staff will check, Can't check yet. Never guess a pass. | Done |
| 18 | 5 | Fire, historic and coastal zones | The prototype has no zone maps, so the agent can't check overlays. | Gap | Connect the city's GIS layers. Until then, show it as unverified for staff. | Shown as unverified |
| 19 | 5 | Rule text and citations | Plain-language rule text needs a planner to write it and sign it off. | Expertise | City staff own the rule library, with effective dates. | Demo text, labeled |
| 20 | 6 | Four stories, then Send | Sending a project with a "not allowed" result needs friction, but shouldn't be blocked. | Opportunity | Show "not allowed" at the top, offer "Change my project", and enable Send only after the resident ticks that they understand. | Done |
| 21 | 6 | City system down | A timeout could be shown as "submitted". | Gap | After 6 seconds, save and queue the case, say "not submitted yet", and offer a retry. | Done |
| 22 | 7 | Staff review | The risk is staff approving whatever the agent prepared (automation bias). | Opportunity | Put "Unable to verify" first, and keep Accept disabled until each flagged item is ticked as reviewed. | Done |
| 23 | 7 | Drafted "more info" message | The first draft asked the resident for zone maps, which is the city's data gap, not theirs. | Misunderstanding | Leave agency-side gaps out of the message to the resident. | Fixed |
| 24 | 8 | Undo | Withdraw works until staff open the case. After that it becomes "Ask for a correction", which adds a note to the audit trail. | Opportunity | Keep both, and say which one applies on the receipt. | Done |
| 25 | All | Suggestion chips | The same chips showed at every step, for example "What is an ADU?" after the address was confirmed. (Your finding.) | Misunderstanding | Chips now follow the stage and the case state. Each one answers "what would I ask right now?" | Fixed |
| 26 | 1–2 | Persona review: Derek, Lena | The agent asked again for things people had already said: role, ADU type, Eaton Fire. | Misunderstanding | It now remembers what's said before the address step and plays it back ("From what you told me…"). Professionals get a pre-filled form. | Fixed |
| 27 | 2–4 | "Under 800 sq ft" | The range was stored as about 800, and later screens kept that size after the plan value was chosen. | Misunderstanding | Keep the range as a range. Use the confirmed measurement on every later screen, and log the choice in the audit trail. | Fixed |
| 28 | 7–8 | Request more info | After staff asked for more info, the resident had no way to reply. That's a dead end. | Gap | Add "Reply to staff" and "Upload a revised plan". Both return the case to staff, and the reply goes into the agent summary. | Fixed |
| 29 | 7 | Staff will check | The resident was told these items go to the top of the staff case, but they didn't. | Gap | Make "Review first" list Not allowed, Needs your judgment and Unverified. Each needs a status: Resolved, Not needed or Ask the resident. | Fixed |
| 30 | 2 | Maria: Spanish | The agent didn't understand "no sé", "dueña" or "casita". | Misunderstanding | Add Spanish words to the answer matching, show a Spanish note, and let her choose the language for updates. A full Spanish conversation is not built. | Partly fixed |
| 31 | 6 | Before sending | Staff had no way to reach the resident. | Gap | Ask for an email or mobile number and a language for updates before Send. | Fixed |
| 32 | 5 | Rule text | The setback rule text read backwards, citations were too broad, and numbering skipped R7. | Expertise | Rewrite in plain language, cite sections, and number rules in order. A planner still needs to confirm the text. | Fixed, needs expert check |
| 33 | 7 | Staff preview | Opening the staff view counted as staff opening the case, which removed Withdraw. | Misunderstanding | Count the case as opened only when staff take an action. | Fixed |
| 34 | Phone | Sticky header and chat bar | Together they covered about 45% of the screen, and "Your case" sat far down the page. | Opportunity | One-row header plus a "Case" button that opens a bottom sheet. The sticky areas now cover about 25%. | Fixed |

## Where this build differs from the master prompt

- **City data:** It uses real LA County jurisdictions (Los Angeles, Pasadena, Santa Monica, Altadena, East LA) instead of a fictional "Sample City". Parcel IDs are fictional, and the footer says the lookups are scripted.
- **Tech:** It is one HTML file with plain components, not React with a JSON data file.
- **OpenUI:** Not used. Components are hand-built, which is the prompt's own Plan B.
