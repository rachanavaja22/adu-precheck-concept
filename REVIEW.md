# ADU Pre-check: red-team UX review

Reviewer: senior UX research / red team. Method: I walked through the full journey once per persona, each on a fresh copy of `index.html`. Maria and Lena were on a 375×812 phone viewport, and Derek and Sam on a 1280 desktop. I typed in each persona's own words (Spanish-English mix, typos, shorthand, off-topic questions), tapped chips and read the DOM at every step. Demo data was used as scripted. I did not edit `index.html`.

---

> **Status (Dec 11):** All 15 top fixes have been applied except the full Spanish conversation (partly fixed: Spanish word matching, a Spanish note, and a language choice for updates). See FINDINGS.md #25–34.

## 1. Verdict

The bones are unusually good. "Staff make every decision" is said early and often. Disabled-until-complete gates work. The blurry-plan recovery is specific and kind, the outage path never claims a submission that didn't happen, and the staff case puts "Unable to verify" first. What fails is the agent's *listening*, and with it the claim that cases arrive complete. Across all three resident journeys, things the person said in their own words were dropped or misfiled:

- Maria's "casita para mi mamá" and "yo soy la dueña" ended up as "Helping a family member".
- Maria tapped "Under 800 sq ft" and was recorded as "About 800 sq ft".
- Derek's full one-line brief was ignored, and he was asked his role again.
- Lena said "Eaton Fire" twice and was then asked whether she was rebuilding after the Eaton Fire.
- Off-topic questions such as cost, setback and the fire-rebuild path got canned or wrong answers.

Two integrity bugs also put wrong data in front of staff:

- **Size never updates:** the confirmation card and staff "Project" section keep the stated size after the resident accepts the plan's number.
- **"Staff will check" items are missing from the top of the staff case,** even though the resident is told "Both go to the top."

The flow also has a dead end. When staff choose "Request more info", the resident gets no way to reply or re-upload. That breaks the business goal at the exact moment it matters.

The suggestion chips are stale at almost every stage. The designer's hunch is right, and it's worse than noticed. On a phone, the sticky header plus the dock cover 45% of the screen.

The prototype is not ready to show a founder as "trustworthy and accessible to everyone" until the 6 Blockers below are fixed. All of them are fixable in the scripted layer.

---

## 2. Persona walkthroughs

### 2.1 Maria, 58, East LA, phone, Spanish first

| Stage | What she thinks / expects | What happened | Issue | Severity | Specific fix |
|---|---|---|---|---|---|
| Start | "Can I talk to it in Spanish? Will it judge my English?" | Everything is English and `lang="en"`. There is no language choice. | No Spanish entry point, in a county where most East LA residents speak Spanish at home. | Blocker | Add a header toggle, **"English / Español"**. Auto-detect Spanish on the first message and reply: "Puedo seguir en español. ¿Prefiere español o inglés?" with chips **"Español"** and **"English"**. |
| Start | Wants to know what an ADU is and what it costs | Chips: What is an ADU? / How much does it cost? / How long does it take? / Talk to a person | These fit here, but the first chip is clipped on a phone and the row scrolls sideways with no cue. | Minor | Keep these chips at start. Add a fade on the right edge or wrap to two lines on phones. |
| First message | "hola, quiero construir una casita para mi mama en el patio" | Agent: "I can help you check… What's the street address?" | It understood *casita*, which is nice. But it throws away "for my mother" and "in the backyard", and it never acknowledges the mother. | Major | Store the entities and reuse them later. Reply: "A small house in the backyard for your mother. I can help with that. First, what's the address?" |
| Address | Types "mi casa es 4521 Whitier blvd east LA" | Resolves to "Unincorporated Los Angeles County", City match only. The typo "Whitier" is kept. | "Unincorporated", "jurisdiction" and "Zoning: LA County Regional Planning" are jargon, and "Zoning" is the wrong label for an agency. The typo goes to staff. | Major | Headline: **"Los Angeles County handles permits for your address."** Sub-line: "East LA isn't part of a city, so the county reviews it." Rename "Zoning" to **"Planning office"**. Suggest a correction: "Did you mean Whittier Blvd?" |
| Address result | "Is this right? What if I click wrong?" | Button: **"Yes, that's my property"** with "Parcel: Not matched yet" right above it | She is asked to confirm something the card says isn't matched, and there's no reassurance. | Minor | Label it **"Yes, this is the address"**. Under the parcel line add: "That's okay. Staff will match it." |
| After address | — | Dock chips still say What is an ADU? / How much does it cost? | Stale (the designer's finding). | Major | Use **"Why do you need my address?"**, **"What does 'unincorporated' mean?"** and **"Talk to a person"**. |
| Role question | "Who am I helping? Me, it's my house" | Typed "yo soy la dueña, is for my mom" and it was recorded as **Helping a family member** | Wrong. She's the owner. The parser hit "mom" before it reached "dueña". | Blocker | Owner words should win over "for my mom". Add Spanish owner terms (dueño/dueña, mi casa). Confirm what you heard back: "Got it, you own the home and it's for your mother." |
| Role question | — | Dock chips: **Not sure / How tall can it be? / Talk to a person** | "Not sure" makes no sense for "who are you", and "How tall" has nothing to do with this question. | Major | For the role question, use **"Why do you ask?"** and **"Talk to a person"**. |
| ADU type | Doesn't know what a "junior ADU" is | Options include "A junior ADU inside the house" | Jargon. | Minor | **"A small unit inside the house (junior ADU)"** |
| Size | "no se, maybe 2 bedrooms? cuanto cuesta?" | "I didn't catch that. Tap one of these, or say 'Not sure'." | "no se" isn't read as Not sure, "2 bedrooms" isn't mapped to a size, and the cost question is ignored. | Major | Map "no sé / no se" to unsure. Map bedrooms to a typical size ("2 bedrooms is usually 600–800 sq ft. Use that?"). Answer the cost question briefly, then return to size. |
| Size | Taps **Under 800 sq ft** | Recorded as **"About 800 sq ft"** | Parse bug: the `\d+ sq` regex runs before the "under 800" check. This later creates a fake mismatch (500 vs 800). | Blocker | Check chip labels before the free-number regex, or give chips explicit values (`data-val`). |
| Size | — | The inline chips and the dock both show "Not sure" | Duplicate. | Polish | Never repeat an inline option in the dock. |
| Lot | "solo mi casa" | "I didn't catch that" | "casa" isn't read as a house. | Major | Add Spanish synonyms for every option (casa, casita, garaje, patio, cuarto). |
| Summary | "Is this what I said?" | Who's asking: Helping a family member. Size: About 800 sq ft. | Both values are wrong, and she must spot errors in someone else's vocabulary. | Major | Fixing the parse bugs fixes this. Also phrase each row in her words, for example "You: the owner · For: your mother". |
| Upload | "What is a site plan? I have papers from buying the house." | Typed the question and got "You can upload your site plan with the button above…". The question wasn't answered. Tapping the chip did answer it. | Typed questions fail while the same question as a chip works. | Major | Route "que es / what is + site plan" to the same answer. Respond to "papers from when we bought": "A survey from your purchase often works. Take a photo of the page with the drawing." |
| Upload | On a phone | "Choose a file **or drag it here**". The demo link "a blurry photo" has no underline, while "use a sample plan" does. | Drag-and-drop doesn't exist on phones. There's no camera path, and link styling is inconsistent. | Minor | Phone copy: **"Take a photo or choose a file"**. Add `capture="environment"`. Underline both demo links. |
| After upload | — | Dock still: I don't have a site plan yet / What is a site plan? | Stale. She just uploaded one. | Major | Use **"Is my photo clear enough?"**, **"Replace file"** and **"Talk to a person"**. |
| Check what I read | Doesn't know "setback" | Placeholder: *"tell me, like 'the side setback is 4 ft'"*. The rows say "ADU to side property line". | The placeholder uses the jargon the rows were written to avoid. A plan image appears again, a second time. | Minor | Placeholder: **"Or tell me, like 'it's 5 feet from the fence'"**. Show the plan once, with the measured lines highlighted per row. |
| Check what I read | "Plan says 500, I said 800… which one?" | Mismatch prompt. She picks "500, from the plan". | Fine in itself, but the 800 was our bug. | — | — |
| Rule check | "Did I pass?" | Every row says "Meets the rule" in green. The fire/historic/coast row says "Zone maps aren't connected **in this prototype**". | "Meets the rule" reads as approval. Prototype language leaks to a resident. | Major | Rename to **"Looks OK"**, with "Staff confirm every result" under the summary line. Resident copy: **"I can't check this yet. Staff will look it up."** |
| Rule check | "What does setback mean? How much is the permit?" | She got the canned "Staff will check means…" answer. | Wrong answer to a direct question. | Major | Add a glossary intent: "A setback is how far the building must be from your property line. Yours is 5 ft from the side; the rule is at least 4 ft." Add a cost intent with a range and a source. |
| Rule check | — | Dock: **Why isn't it allowed?** / What does "Staff will check" mean? | Nothing was not allowed and nothing was "Staff will check". The first chip can frighten her. | Major | Show these chips only when those results exist. Use **"What is a setback?"**, **"What happens next?"** and **"Talk to a person"**. |
| Rule check | Opens the R2 source | "A new detached ADU can be required to sit **no more than 4 feet** from side and rear property lines." | Reads backwards: it sounds like it must be within 4 ft. It contradicts "At least 4 ft" in the row. | Blocker (trust) | **"Cities can't require more than 4 ft from side and rear property lines. So 4 ft or more always meets this rule."** Cite the section (Gov. Code §66314(d)(7)), not "§66310 and following". |
| Confirm | "What am I sending? How will they reach me?" | Project: "Detached backyard unit · **About 800 sq ft** · One". "Unverified: 2 items" without listing them. No contact details are collected. | The stale size goes to staff. "· One" is meaningless without "story". There's no way for staff to reach her. | Blocker | Use the confirmed measurement (500). Write **"1 story"**. List the unverified items. Add **"How should staff reach you? Text / Email / Phone, and language: Español / English"**. |
| After sending | "When will I hear? How?" | "I'll let you know when there's an update." The progress bar says **"Step 7 of 8 · Staff notes"**. Time shows as "Received 15:18". | No channel, no timeline. "Staff notes" is the staff step, not hers. 24-hour time. | Major | "You'll get a text in Spanish when staff review it, **usually within 10 business days**." Resident progress: **"Sent. Waiting for staff."** Use "3:18 pm". |
| After sending | — | Dock: Talk to a person only | Thin. | Minor | Use **"When will I hear back?"**, **"Save my case number"**, **"Withdraw my case"** and **"Talk to a person"**. |
| Talk to a person | Wants a human who speaks Spanish | "In the real service I'd connect you… This prototype has no live line." | Even in a demo, this should show what the real handoff looks like. | Major | Mock it: "LA County Planning: (213) xxx-xxxx, Mon–Fri 8–5. Spanish available. I've saved your case so you won't repeat yourself." |
| Decision | "Accepted! Now what?" | "You can now apply for the full ADU permit. Bring this case number." | Apply where? Bring it where? The unverified parcel and zone are never mentioned again. | Major | Add **"Start the permit application"** (a link that carries the case), **"What documents do I need?"**, and a line saying "Staff still need to confirm your parcel and fire zone during the permit." |
| Throughout (phone) | Scrolls to read | The sticky header is 179px (three rows) and the sticky dock is 189px. Together they cover 368/812px, or **45% of the screen**. "Your case" sits below the footer at about 12,700px down, so she never sees it. | Cramped reading. The case summary is invisible on mobile. | Major | Collapse the phone header to one 56px row (brand, a "3/8" step pill, and an overflow menu holding Staff and Talk to a person). Hide the mic-blocked note after 5 seconds. Add a **"Your case (3 of 8 done)"** pill that opens a bottom sheet. |

### 2.2 Derek, 44, architect, City of LA, desktop

| Stage | What he thinks / expects | What happened | Issue | Severity | Specific fix |
|---|---|---|---|---|---|
| Start | Will paste everything at once | Typed: "1840 N Vermont Ave LA 90027 - I'm the architect. detached ADU, 2-story, 1,150 sf, existing SFR. need R1 setbacks + height for RD/ R1-1 zone" | — | — | — |
| Address | — | "**ZIP 90027 crosses a city line.** Which city or area is 1840 N Vermont Ave in?" It offered only "Los Angeles" or "Somewhere else". | "LA" isn't recognized (only "l.a." is). The claim that the ZIP crosses a line is false, because the ZIP table maps 90027 to LA only. That's a needless extra turn. | Major | Add "LA" and "LA City" to the places list. When a ZIP maps to one jurisdiction, don't ask. Never assert a boundary fact the data doesn't support. |
| Address result | Wants zone and APN | Card shows the APN, "Zoning: LA City Planning", and "Yes, that's my property" | No zone designation. "My property" is wrong for an agent of the owner. | Major | Show **"Zone: R1-1 (demo)"** and overlays. Button: **"Yes, this is the property"**. |
| Role | "I just told you." | Asked "who am I helping today?" again. Everything in his first message was dropped. | Hand-holding he hates, and wasted input. | Blocker | Pre-fill from the first message: "Got it: architect, detached, 2 stories, 1,150 sq ft, existing single-family home. Anything to change?" Offer **"Looks right"** and **"Edit"**. |
| Pro form | Expects a fast form | The form layout breaks at 1280: the title, sub-copy, four fields and two buttons squeeze into one row. Selects truncate to "Detach" and "Single". "Save details" is a giant block. | Looks broken to exactly the user who judges polish. | Major | Use a two-column grid with the header above and the actions below. Set a minimum width on selects. |
| Pro form | — | Fields: type, existing, area, stories. Nothing pre-filled. | Missing the fields pros carry: height (ft), lot area, zone, setbacks, client/owner name, license number. His stated values aren't pre-filled. | Major | Add **"Height to ridge (ft)"**, **"Side / rear setback (ft)"**, **"Owner name"** and **"License #"**. Pre-fill from the chat. |
| Pro form | — | Dock: Not sure / How tall can it be? | Irrelevant. | Minor | Use **"Paste project data"**, **"Skip to upload"** and **"Talk to a person"**. |
| Summary | "I just filled a form. Why review it again?" | The "Your project so far" card follows. Size shows "About 1,150". | An extra click, and "About" hedges a number he entered exactly. | Minor | After a pro form, skip the summary and go straight to upload. Show exact values without "About". |
| Upload | Wants to upload a full set | One file only. Chip: "What is a site plan?" | Condescending to a pro, and no multi-sheet support. | Minor | For pros, show **"Upload plan set (site plan + elevations)"** and accept multiple files. Hide the "What is" chips. |
| Check what I read | Corrects by chat: "side setback is 4 ft, rear 4'" | Side updated to 4. **Rear was silently ignored.** The field shows "7 ft 6 in" inside an "ft" box. | Silent partial update, plus a unit display bug. | Major | Parse every value in a message, and echo each one: "Updated side to 4 ft and rear to 4 ft." Store feet as a decimal and show 7′‑6″ next to the field. |
| Check what I read | Keeps 1,150 over the plan's 500 | "Your plan will need to match before staff review it, so I'll note the difference." | Good. | — | — |
| Rule check | Wants exact citations | "Rear setback: Yours: **7 ft 6 in ft**". "R1…R6, R8" (no R7) for "7 rules". Every source is "Gov. Code §66310 and following". Height: "About 16 to 18 ft". | Double unit, a gap in numbering, chapter-level citations, and vague limits. For Derek, "about" kills trust. | Major | Cite sections (for example §66321(b)(4) for height). Give exact limits with conditions ("16 ft; 18 ft within ½ mi of major transit; +2 ft to match roof pitch"). Number rules consecutively per case. Add **"Copy citations"**. |
| Rule check | "Size meets? My plan says 500, I said 1,150." | Size: **Meets the rule** at 1,150 | A rule passes on a value that conflicts with the plan. | Major | When the stated and plan values differ, show **"Staff will check: plan and stated size differ."** |
| Rule check | "Staff will check your elevations." | — | Elevations were never requested. | Major | Ask for them: "Upload elevations so staff can check height". Offer that as a chip. |
| Rule check | "exact height limit? within 1/2 mi of transit so 18ft + 2 for roof pitch per 66321?" | "Things like height… I check them **in step 5**… we'll get there." He is already in step 5. | A context-blind canned reply. This is the moment Derek decides the agent is a toy. | Blocker | The rule-question intent must know the current step. In step 5, answer with the rule row and its citation, and say if the transit allowance needs a lookup the agent doesn't have. |
| Confirm | — | The card doesn't mention the plan/size conflict or the edited values | Hides the two things staff will question. | Major | Add **"You changed: ADU size (plan 500 → 1,150), side distance (5 → 4 ft)"** and **"Plan needs updating before review."** |
| Sent | City case | "**Sending to the county permit system.** The county confirmed it received…" The tracker says "Received by the county". | Wrong agency for a City of LA case. | Major | Use the jurisdiction's name: "LA Department of City Planning received your pre-check." |
| More info requested | Will reply with rev B | Status shows "Decision: More info requested", progress says "Step 8 of 8 · Decision", **no reply or upload button.** His typed reply got "I can explain any rule result…" | **Dead end.** The resident can't complete the case, which defeats the business goal. | Blocker | Add **"Reply to staff"** and **"Upload a revised plan"** to the receipt. Set the status to **"Waiting for you"**. Send the reply back into the same case and log it. |

### 2.3 Lena, 39, Altadena, Eaton Fire rebuild, phone, blurry photo

| Stage | What she thinks / expects | What happened | Issue | Severity | Specific fix |
|---|---|---|---|---|---|
| First message | "our house burned in the eaton fire. 2150 lake ave altadena. we had a back unit too, need to rebuild both" | Parcel matched, Altadena / County card. No acknowledgment of the fire. | The most important fact is ignored. It's good that "burned" doesn't trigger the 911 banner. | Major | Lead with: "I'm sorry about your home. Since this is an Eaton Fire rebuild, there may be a faster county path for rebuilding what was there. I'll check both." Set `rebuild=true` from this message. |
| Address result | — | "Overlays such as fire zones… Checked against your parcel in step 5." | It promises a fire-zone check that step 5 never delivers ("can't check yet"). | Major | Don't promise it. Say "Staff will confirm fire-zone rules." |
| Questions | Tired, wants it short | Asked role, kind, size, stories, lot… then **"Are you rebuilding after the Eaton Fire?"** after she had said it twice. | Feels like the agent wasn't listening, at the worst emotional moment. | Blocker | Skip it when the fire is already mentioned. For Altadena, ask the fire question **first**, because it changes the path. |
| Questions | "we had a back unit too" | Asked "What kind of ADU are you thinking about?" | "Thinking about" is wrong for a rebuild. | Minor | For a rebuild: **"What was the back unit?"** with chips **"Detached unit"**, **"Converted garage"** and **"Not sure"**. |
| Lot | "the house burned down so nothing right now" | "Noted. An ADU usually goes with a main home, so I'll treat this as building both." Summary: **"On the lot now: Empty lot"**. | Clinically correct, emotionally tone-deaf. | Major | Add the option **"House lost in a fire, rebuilding"** and show that on the summary. |
| Questions (all) | — | Dock: Not sure / How tall can it be? / Talk to a person | Irrelevant to a rebuild. | Major | Use **"What's the fire rebuild process?"**, **"Do I need this for a like-for-like rebuild?"** and **"Talk to a person"**. |
| Upload | Has a blurry photo of an old plan | Blurry photo: "Needs a clearer copy", with specific how-to-fix steps, plus **Upload a clearer copy** and **Use it anyway** | Strong. The fix copy is clear and humane. | — | Keep. Add **"Get my old plans from county records"**, since many fire survivors' paper plans burned. |
| Check what I read | Fixes what she can | "**0 read clearly**, 3 to double-check, 4 I couldn't read". Red "Couldn't read" and "· needed". Continue stays disabled until she ticks "I don't know. Mark it for staff." | The gate is good. The red, the "0 read clearly" framing and the dangling "·" add stress. | Minor | Use amber, not red. Summary: **"I need your help with 2 distances. 'I don't know' is fine."** Fix the stray "·". |
| Rule check | "What do I do?" | 8 rules: 2 meet, 3 staff check, 3 can't check. The **Fire rebuild path is last (R9)**: "You may qualify for a faster rebuild process." | The one rule that changes her path is buried and vague. | Major | Pin it at the top: **"Fire rebuild: you may not need an ADU review to rebuild what was there. Staff will confirm."** Add a source link and a chip **"Tell me about the rebuild path."** |
| Rule check | "what is the faster rebuild process?? do i even need to do this" | "I can explain any rule result, or help you change your project." It offered "Why isn't it allowed?". | Fallback that doesn't answer, plus a frightening chip. Tapping it returned "Nothing in your project breaks a rule." | Major | Add a rebuild intent. Show the "Why isn't it allowed?" chip only when there is a "Not allowed" result. |
| Confirm | — | Sent with 6 of 8 rules unresolved, and no nudge to improve | Hurts the business goal. A weak case goes straight to staff. | Major | Before Send, when 3 or more items are unresolved: "Staff will likely ask for a clearer plan. Upload one now to avoid a back-and-forth?" Offer **"Upload clearer plan"** and **"Send as is"**. |
| Outage | — | "Isn't responding… **It has not been submitted yet.** I'll send it as soon as the system is back." Tracker: "**Sent** · Waiting for the county system". | Excellent honesty in the message, contradicted by the tracker label "Sent". | Minor | Tracker step label: **"Queued"**, not "Sent", until the system confirms receipt. |
| Throughout | — | The mic note "The microphone is blocked here. Allow it in your browser, or type instead." stays in the dock permanently | The fallback copy is clear, but it eats sticky space. | Polish | Dismiss it after 6 seconds or on the next keystroke. Add "(Settings › Site permissions › Microphone)". |

### 2.4 Sam, LA County planner, desktop, skeptical

| Stage | What he thinks / expects | What happened | Issue | Severity | Specific fix |
|---|---|---|---|---|---|
| Queue | "What's urgent? What's mine?" | KPI "1 of 3 cases arrived complete with citations". Three items; the two sample cases aren't clickable (`<li>` with no button), and the new case has no due date. | Dead items, and the KPI isn't explained. | Minor | Make the rows buttons. Add a due date and an **"Eaton Fire rebuild"** tag. Tooltip on the KPI: "Complete = no unverified items and every rule cited". |
| Header | — | Resident progress bar "Step 7 of 8 · Staff notes" and "Talk to a person" stay in the staff header | Resident chrome inside the staff tool. | Minor | Hide resident progress and "Talk to a person" in Staff view. Show "Signed in as: Planner". |
| Case header | "Who sent this, and can I reach them?" | "Sent 15:18 by **helping a family member**" / "by architect or contractor" | No name, contact, license or language preference. "by helping a family member" is ungrammatical. | Major | "Sent by **Maria G. (owner)** · prefers Spanish · text 323-…". For pros: "Derek K., architect, license C-12345, for owner …". |
| Unable to verify | Reads the top box first | It lists unverified items only. **"Staff will check" items (height on two stories, main home on an empty lot, the Eaton Fire rebuild path) are not at the top.** | Breaks the promise made to the resident ("Both go to the top") and Sam's core need. | Blocker | Rename the box **"Needs your judgment (n)"** and list both Unverified and Staff-will-check items, each tagged. |
| Unable to verify | — | "R8 Fire, historic and coastal zones: Zone maps aren't connected **in this prototype**." | Prototype language in the product UI. It's also an agency gap, not a case gap. | Minor | "Overlay lookup unavailable: check GIS for fire (VHFHSZ), historic and coastal." Add a link: **"Open parcel in GIS"**. |
| Agent summary | Wants the gist in one read | "Helping a family member wants…". Lena's summary omits that it's a **fire rebuild** and that the main house is being rebuilt too. | Ungrammatical, and the most important routing fact is missing. | Major | Lead with route-changing facts: "**Eaton Fire rebuild.** Owner rebuilding main house + detached ADU (~600 sq ft, 1 story). Plan blurry; side and rear distances unknown." |
| Project vs measurements | — | Maria: Project "About 800 sq ft" vs measurement "500 sq ft". No flag, and the audit trail doesn't record her choosing 500. | Contradictory data with no explanation. | Blocker | Use one source of truth. Show "Stated 800 → resident chose plan value 500" and log it in the audit trail. |
| Measurements | Wants to see the plan | **No site plan image in the staff view.** Sources read "**Edited by you**" and "**You told me**". | Sam can't verify anything without the drawing. The labels are written from the resident's point of view. | Blocker | Embed the plan with the measured dimensions overlaid. Labels: **"Edited by resident"** and **"Stated by resident"**. |
| Property | — | "Zoning: LA County Regional Planning". "Medium confidence" on almost every section. | That's the agency, not the zone. The confidence badges don't say why. | Major | Show "Zone: R-1-7500 (demo) · Overlays: VHFHSZ (unverified)". Give each confidence a reason ("Medium: 1 value measured, not labeled"). |
| Rule checks | Skims | Every rule takes equal space and passes are expanded; citations are chapter-level | Noise. He scrolls past passes. | Minor | Collapse passes into "5 rules met (show)". Expand exceptions. Use section-level citations. |
| Decision: accept | — | Ticking items unlocks Accept, and the ticks are logged. Accept asks for confirmation. No note field. | Ticking means "I looked", not "I resolved". He can accept with the parcel still unmatched. | Major | For each flagged item: **"Resolved / Not needed now / Ask resident"**, with an optional note. Make Accept say "Accept with 2 open items" when items are still open. |
| Decision: more info | Expects a useful draft | Draft: "please send: - **Your parcel number (APN)**" (Maria) / "- **ADU size**" (Derek) | Asks residents for city-side data (the APN). The size request is vague and in English only. | Major | Draft from the flags: "Your plan shows 500 sq ft but you entered 1,150. Please upload the current plan." Leave out data the agency can look up. Translate it into the resident's language. |
| Decision: not eligible | — | Free-text reason required | Fine, but slow. | Minor | Add a rule picker (R-numbers) that pre-writes the reason with its citation. |
| Opening a case | — | Clicking "See what staff get" (the demo link) immediately sets "Staff opened your case. You can no longer withdraw it." | In the demo, the resident loses Withdraw just by previewing. In the product, a preview shouldn't count as opening. | Minor | Use "See what staff get" as a read-only preview that doesn't change the case status. |

---

## 3. Suggestion-chip map

The dock is changed by `setEx()` in only 7 places, so it lags behind the conversation. The rules:

- Chips answer "what would I ask right now?"
- They never duplicate inline options.
- They never suggest a state that doesn't exist (for example "Why isn't it allowed?" with no Not-allowed result).
- They disappear once a question has been answered.

| Stage | Current chips (dock) | Recommended chips |
|---|---|---|
| Start | What is an ADU? · How much does it cost? · How long does it take? · Talk to a person | What is an ADU? · How much does it cost? · I don't know my address · Español · Talk to a person |
| After the address result | *(unchanged)* What is an ADU? · How much does it cost? · How long does it take? · Talk to a person | That's not my address · What does "unincorporated" mean? · Why do you need my address? · Talk to a person |
| Questions: role | Not sure · How tall can it be? · Talk to a person | Why do you ask? · Talk to a person |
| Questions: type / size / stories / lot | Not sure · How tall can it be? · Talk to a person (same for every question) | Per question. Type: What's the difference? · Show pictures. Size: How big is 800 sq ft? · Read it from my plan. Stories: How tall can it be? Lot: What counts as multifamily? Always: Talk to a person. Drop "Not sure", which is already inline. |
| Questions: Altadena / fire mentioned | *(same)* | What's the fire rebuild process? · Do I need this for a like-for-like rebuild? · Talk to a person |
| Professional form | Not sure · How tall can it be? · Talk to a person | Paste project data · Skip to upload · Ask me one at a time · Talk to a person |
| Upload | I don't have a site plan yet · What is a site plan? · Talk to a person | What is a site plan? · Where can I get one? · Take a photo of a paper plan · Talk to a person. Drop "I don't have one yet", which is already a button on the card. Pros: Upload plan set · Talk to a person. |
| After upload / blurry | *(unchanged from upload)* | Good: Looks right, continue · Replace file. Blurry: How do I take a clear photo? · Get plans from county records · Continue without a clear plan |
| Review fields | Why do you need the distances? · Talk to a person | Why do you need the distances? · How do I measure from the fence? · I don't know these · Talk to a person |
| Rule check | Why isn't it allowed? · What does "Staff will check" mean? · Talk to a person (always) | Conditional. Only with Not allowed: Why isn't it allowed? · Change my project. Only with Staff/Can't check: What does "Staff will check" mean? Always: What is a setback? · What happens next? · Talk to a person. Fire rebuild: Tell me about the rebuild path. |
| Confirmation | Why isn't it allowed? · Talk to a person | What exactly is sent? · Can I undo this? · Improve my case first · Talk to a person |
| After sending | Talk to a person | When will I hear back? · Save my case number · Withdraw my case · Talk to a person. Queued: Try sending now · What does "queued" mean? |
| After the decision | Talk to a person | Accepted: Start the permit application · What documents do I need? · How much is the permit? More info: Reply to staff · Upload a revised plan. Not eligible: Why not? · Change my project · Talk to a person. |

---

## 4. Top 15 fixes, ranked by impact on the user and the business goal

1. **Close the "Request more info" dead end** (Blocker). Add Reply / Upload revised plan, a "Waiting for you" status and the reply back into the same case. Without this, incomplete cases can never become complete.
2. **Remember what people say** (Blocker). Carry entities from any earlier message into later questions: role, type, size, stories, fire rebuild, "for my mother". Confirm them back in one line instead of re-asking. This fixes Derek's role re-ask, Lena's Eaton Fire re-ask and Maria's lost context.
3. **Fix value-integrity bugs** (Blocker). "Under 800" is stored as 800. The confirmation card and staff Project section keep the stated size after the plan value is chosen. The resident's choice isn't in the audit trail. Use one source of truth for every value.
4. **Put "Staff will check" items in the staff "Needs your judgment" box** (Blocker). It keeps the promise made to the resident and serves Sam's core need. Lead the agent summary with route-changing facts (fire rebuild, plan conflicts).
5. **Show the site plan in the staff view**, with resident edits labeled "Edited by resident · plan read X" (Blocker for Sam's trust).
6. **Spanish (and language detection)** (Blocker for Maria). Add a language toggle, Spanish synonyms in the parsers (no sé, casa, dueña, garaje), and resident messages in the chosen language.
7. **Context-aware chips** (Major). Apply the map in section 3. Show conditional rule chips only when their state exists, and never duplicate inline options.
8. **Collect contact details and language before Send, and say when and how they'll hear back** (Major). Without this, "I'll let you know" is an empty promise and staff can't reach the resident.
9. **Answer the questions people actually type** (Major). Make the rule-question intent step-aware (no "we'll get there" in step 5). Add intents for glossary terms (setback, unincorporated), cost and the fire-rebuild path. Typed "what is a site plan" should route like the chip.
10. **Correct the R2/R3 rule text and cite sections** (Blocker for trust). Replace "no more than 4 feet from…" with "Cities can't require more than 4 ft…". Cite §66314 and §66321 with exact limits instead of "About 16 to 18 ft". Number rules consecutively.
11. **Shrink sticky chrome on phones and surface "Your case"** (Major). Use a one-row header and a dismissible mic note. A case pill opens a bottom sheet, because today the case sits 12,700px down.
12. **Nudge toward completeness before Send** (Major, business goal). When 3 or more items are unresolved, offer "Upload a clearer plan" before sending. On a plan/stated conflict, mark Size "Staff will check", not "Meets".
13. **Staff flag resolution, not just "I looked"** (Major). Use Resolved / Not needed / Ask resident with a note. Make Accept say "Accept with n open items". Draft more-info messages from the flags, never asking residents for agency data like the APN.
14. **Plain-language and honest labels** (Major). Use "Looks OK" (with "staff confirm") instead of "Meets the rule". Write "The county handles permits for your address" instead of "Unincorporated…", "Planning office" instead of "Zoning", and "Yes, this is the address". Remove "in this prototype" from user-facing copy. Use the correct agency on receipts ("LA Department of City Planning received…"). Show "Queued", not "Sent", in the tracker.
15. **Pro-form layout and fields** (Major for Derek). Fix the broken one-row layout at 1280. Pre-fill from chat. Add height (ft), setbacks, owner name and license number. Skip the redundant summary after the form and accept multi-file plan sets.

---

## 5. What works well and should be kept

- **People-in-the-loop framing:** "I can't approve anything. Staff make every decision." It appears in the greeting, the lede and the rule summary. It sets the right model without nagging.
- **Disabled-until-ready gates with a reason line** ("To continue: 2 values need a number or 'I don't know'"). This is exactly right and matches the Accept gate on the staff side.
- **The blurry-plan recovery:** a specific diagnosis, a concrete how-to-fix, and the option to continue with "I don't know. Mark it for staff."
- **Mismatch prompt** ("Your plan shows 500 sq ft, but earlier you said… Which is right?"). It never picks silently.
- **Outage honesty:** "It has not been submitted yet. … You don't need to do anything."
- **Four result states** (Meets / Not allowed / Staff will check / Can't check yet), with text labels as well as color.
- **Visible agent steps with real timings.** They feel accountable without being noisy.
- **Staff audit trail** that logs each flag tick and the decision.
- **Accessibility basics:** 5.8:1 secondary text contrast, 44px chips and buttons, a `role="log"` live region, visible `:focus-visible` rings, a reduced-motion rule and a clear mic fallback message. Remaining small targets: source pills (32px), the view toggle (38px), demo links (32px) and checkboxes (20px). Pad these to 44px.
- **The demo aids don't get in the way.** "Demo scenarios" is collapsed below the fold. The upload "Demo:" links are quiet. Underline both demo links consistently.
