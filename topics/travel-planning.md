> 来源：2026-12-05 从 `hansenlin05/agent-shared-knowledge` 迁入。原文为跨项目通用方法，与 AI 协作规范分库后归入本库。正文保持原样，不在此文件内独立维护迁移说明。

# Travel Planning and Travel-Document Production

Set from a cross-border winter city trip (2026-11 planning cycle), after a round of
research on travel-planning industry consensus. Distilled to be reusable for any
city trip, cross-border rail/bus travel, and the documents produced around them.

## 1. Industry consensus (researched 2026-11-28)

Sources: itinerary-planning guides (hetuzhi, people-also-ask), pre-departure
document checklists (yomooo, checklistforge, visaclick). Convergent rules:

- Anchor-first scheduling: lock the most capacity-constrained bookings first
  (fixed-time trains, timed-entry tickets), then schedule everything else around
  those anchors. Fixing sights first and hunting tickets later forces rework.
- One main activity per day, plus light fillers. A full day of distant stops
  burns time in transit, queues and wayfinding.
- Same-area activities on the same day; plan routes with no backtracking.
- Buffers: reserve entry/queue time per segment, keep unallocated slack each day,
  and treat transit times as ranges, not single values. Check each segment:
  previous end + transit + entry preparation must fit inside the reservation
  window. Slack at the end of the day cannot rescue a morning timed slot.
- Re-verify opening hours and closures 1–2 days before each visit; holiday
  schedules override regular weekly schedules (a regular closed weekday may be
  open on a holiday, and vice versa). Do not rely on second-hand guides.
- Prefer transport with high frequency or changeable rules; keep arrival and
  departure days loose; plan luggage storage before the travel day.
- One-page quick-reference itinerary: dates, lodging, transport, bookings,
  order numbers, addresses and phone numbers in one place; printed and digital
  copies stored separately; shared with all travellers.
- Border/customs preparedness: be ready to state purpose of visit, accommodation,
  return transport and funds; carry printed confirmations of bookings.
- Separate the travel authorisations from the entry record. A 10-year B1/B2 visa
  issued to a PRC passport holder needs a valid EVUS enrolment for every mode of
  arrival including land and rail; EVUS is not ESTA and does not replace the visa.
  A separate Form I-94 arrival record is still required at a land border for
  non-US/non-Canadian citizens. Check both, because clearing one does not clear
  the other.
- Advance I-94 enrolment is a 7-day window before arrival, not an arbitrary
  "at least 7 days in advance" deadline. A prepaid provisional I-94 does not
  guarantee admission; CBP finalises the record at the port of entry. After
  entry, retrieve the actual I-94 online and check the admitted-until date and
  class of admission. Land departure may not be recorded automatically for a
  non-Canadian citizen, so keep tickets and entry stamps as exit evidence.

## 2. Itinerary planning practice

- Non-changeable, already-paid transport (e.g. issued train tickets) is the
  skeleton. Cancel-and-rebook is not a plan; schedule around what is paid for.
- Walk-in-only restaurants: arrive shortly before opening; the queue is shortest
  at opening. List same-area backups with addresses in the plan.
- **Do not build an itinerary block around a long stationary wait.** A multi-hour
  dead window in one place feels boring in execution even when the calendar fits.
  Convert it into a movable or active segment, or set an anchor whose opening or
  busy period occupies the window.
- **Time arrival to when a venue actually becomes lively, not to the earliest
  entry.** Some venues stay quiet until a particular hour (for example a public
  center or food hall that only fills around 7pm). Confirm that window and set
  arrival to it; arriving early manufactures the dead wait the schedule was
  trying to absorb.
- **For unavoidable long waits and long rail segments, carry portable
  entertainment and remind the traveller to bring it.** Put a handheld game
  console or equivalent into the carry inventory as a named row, so the reminder
  survives packing and is not an afterthought.
- **For waits or events held on grass or bare ground, carry a sit pad or compact
  cushion.** Sitting on grass or the ground through a long wait is uncomfortable
  and often damp; a folding seat or foam pad fixes it. Add it as a named row in
  the carry inventory whenever the plan involves lawn waiting, ground seating,
  or standing-area viewing.
- **Test dinner choices against the earliest possible departure for a variable late activity.** Use the earliest reported reporting time, leave time for the meal and final preparation, and keep the first choice in the same building or nearest block. Drop off-site backups when the early-departure case applies; a packed meal or in-room food is more reliable than a short taxi ride.
- **Rank restaurant-hour sources before choosing an anchor.** Current venue page first, destination authority second, owner-updated map entry third, and aggregators only as conflict signals. A conflict on the target weekday does not prove closure, but it disqualifies the venue from being the sole anchor; keep it as a same-day phone-confirmation backup.
- **Disambiguate restaurant names by city and street address.** Same-name venues in different countries can dominate search results. Carry the city and address through search queries, evidence tables and traveller documents. A regulator inspection page proves existence or inspection status, not current opening hours.
- When a timed-entry activity follows an uncontrollable queue (walk-in dining),
  insert a skippable stop between them; it absorbs overrun without moving the
  timed slot. Prefer slightly earlier timed slots over later ones.
- Weather-dependent activities (open-air decks, viewing platforms): do not
  prepay. Mark them "decide on the day by weather/visibility", check same-day
  ticket availability online in the morning, and define where the freed time
  goes if skipped. Note which part of the attraction is outdoor vs indoor —
  an indoor level keeps value in bad weather; only the open-air part depends
  on the sky.
- Holiday opening hours must be read from the venue's official holiday table,
  which overrides the regular weekly table.
- For recurring annual events (fireworks, festivals), separate "event confirmed
  for this year" from "minute-level program published". An official event page
  can go live carrying only anchor facts (headline time, broadcast start,
  viewing-spot advice) while the detailed rundown stays pending. Record which
  layer was verified and at what date: a "program pending" note that outlives
  the event page's launch becomes a stale claim that hides changed anchor
  times (for example a show moved from an exact minute to "at midnight").
- For a recurring event, the presenting sponsor's page can stay sparse while
  the host venue's own news post and event page already publish the minute-level
  program. Check both layers before recording a program as pending, and quote
  the host venue's dated post when the sponsor page only carries anchor facts.
- When an optional employee-escort slot is held in a free-looking afternoon
  window, check it against fixed blocks in that day's detailed timeline. A
  bounding description such as "after the campus visit and before dinner" can
  silently overlap check-in or luggage handling; state the exact minutes and
  any block that must be compressed.
- On-site ticket purchase is a fallback, not a plan, for a peak-holiday
  timed-entry anchor. An operator FAQ may confirm that same-day tickets are
  sold at the box office or kiosks while also stating they are subject to
  availability and wait times; those two statements are not a contradiction.
  Lock the preferred arrival window online in advance and treat the on-site
  channel as the contingency only.
- Dynamic single-page ticketing systems cannot be verified by static fetch. A
  fetch that returns only a shell is not evidence of sold-out or availability;
  record the redirect chain from the official domain to its ticketing platform
  as channel-liveness evidence, state explicitly that slot inventory is
  unverifiable offline, and leave the purchase decision to the buyer's live
  page.
- On the departure day of a multi-night stay, do not route back to the hotel:
  check out with luggage, confirm storage at the day's destination in advance,
  and go directly from there to the departure station.
- Bundled multi-attraction tickets frequently require all included venues to be
  visited on the same single day, even when the itinerary spreads those venues
  across different days. Verify the validity rule before recommending a bundle:
  a same-day bundle silently breaks split-day plans, and once one venue's visit
  is weather-contingent (decided on the day), even a valid bundle is worse than
  separate tickets because it forces prepayment on an uncertain decision.
- City-style passes save money only when the schedule actually accommodates the
  extra included attractions. When the binding constraint is time, not price, a
  pass changes nothing and should be declined with that reasoning stated
  explicitly.
- Late-evening arrivals need the final leg home planned in advance (transit
  cutoffs, taxi availability at the border/after customs).
- Cross-border shopping: keep receipts together for inspection; know the duty
 -free allowance and the length-of-stay threshold that sets it; both directions
  of cannabis transport stay illegal regardless of local legality.
- Keep a working document (not a deliverable) recording final decisions, their
  reasons and excluded options, so a future session can reconstruct why.
- When a multi-round research archive holds decisions later superseded by a paid
  or issued booking, put the current decision record at the top with a clear
  archive declaration, delete the obsolete decision blocks, and keep source
  quotes and audit evidence. A retired conclusion left in the body can be
  revived by a later reader.
- Verify holiday dining and venue hours per exact date and per branch before
  writing them into an itinerary. A flagship and a mall branch of the same chain
  can have opposite holiday status, and an event venue that hosts a special
  evening program can be closed on the following holiday. Conflicting aggregator
  hours disqualify a venue from being the sole anchor; keep phone confirmation
  as a pending check.
- Do not assume station or hotel facilities from brand norms. Check whether the
  departure station actually has food counters, WiFi, ATMs and vending machines
  before planning a packed meal or offline work there. Derive the in-room supply
  list from the property's official room amenities page, and state explicitly
  which personal care and water items are unconfirmed and should be carried.
- Keep ticket status fields consistent across every deliverable. A timed-entry
  ticket that is still a todo must not be described as purchased in a pocket
  guide or day-by-day row, even when another file lists it as the top priority.
- Reconcile paid bookings against the primary confirmation email before finalizing
  the itinerary. The ticketed arrival window can differ from the planned slot, and
  a purchase task left open in the checklist after payment is a status conflict.
- When a traveller wants to avoid cross-border card fees, compare the card's
  foreign-currency conversion markup with a local exchange bureau's buy-sell
  spread and check bureau holiday hours. Warn explicitly against credit-card cash
  advances abroad, which carry both a fixed fee and immediate interest, and note
  hotel charges that cannot be settled in cash.
- Compare net foreign-payment cost, not the headline markup. Subtract cash back
  earned on the converted purchase from the issuer's FX surcharge, then compare
  that net rate with the bureau's quoted spread and any forgone hotel folio
  credits. Short trips with modest spend often differ by only a few dollars, so
  frame cash exchange as budget control and POS-failure backup rather than a
  meaningful saving.
- Cash payment does not lower the customary US table-service tip. Separate the
  POS prompt base (post-tax default percentages versus pre-tax custom entry,
  which cardholders can also select) from merchant processing fees deducted from
  card tips, which reduce the server's take-home rather than the customer's bill.
- When two travellers share transit, check the region's one-rider-per-card rule
  before buying a second stored-value card. Modern contactless bank-card tap-to-pay
  often lets the second rider tap a personal credit card at adult fare with a
  transfer window, so a second physical card is unnecessary. Check exceptions
  separately: some operators accept only their own stored-value card or a
  machine-issued paper ticket at their gates, and some have ended free transfers
  from stored value. Also check whether fare inspectors ask for the card's last
  four digits.
- Size foreign cash to the specific transactions where cash changes the outcome,
  such as table-service bills with manual pre-tax tips, rather than to the entire
  trip spend. Keep remaining spend on card to preserve folio credits and cash back.
- Treat a hand-carried official status printout as authoritative over any earlier
  "pending" note in planning files, and close the corresponding todo. Quote bag
  policies verbatim: "large bags and suitcases are not permitted" means small
  bags are allowed and usually implies a complimentary coat check, not a blanket
  bag ban. Distinguish visitor channels (employee-hosted guest versus public
  tour) and compare each venue's bag dimensions against the carrier's personal
  item limit, since they are often not the same size.
- Keep border-presentation sheets to itinerary facts and travel status. Detailed
  pre-entry application steps, fee schedules and third-country re-entry policy
  explanations belong in planning files, not in the document handed to a border
  officer.
- Do not place foreign embassy or consulate hotlines on a border-presentation
  sheet. Official visitor-admission guidance asks for identity, purpose, funds
  and departure evidence, not foreign mission contacts. Keep consular hotlines
  in the traveller phone list and paper emergency card instead. Identify which
  consular district covers the destination city, and verify the current central
  number on the mission official page because older directory numbers can be
  stale.
- A carry-on suitcase that stays with the travellers is not equivalent to checked
  baggage. Do not build the loss drill around the suitcase disappearing. Model
  the backpack carrying documents and payment as the real loss scenario, and
  treat suitcase risks as misplacement, wrong claim or a hotel-handover error.
  Keep cash split for payment separation and backpack-contingency relief rather
  than for a checked-baggage loss assumption.
- Separate originals from copies in traveller-facing rules. Passports, visa foils,
  and any physical status permit must be carried as originals in hand luggage,
  with photocopies and offline photos kept separately as loss backups; booking
  confirmations, tickets, funds evidence, and a one-page trip overview can be
  printed or offline digital copies. Verify electronic enrollment rules before
  calling a printout mandatory: some programs confirm status electronically and
  only recommend printing for records. Fill verifiable traveller fields from
  first-party documents and leave unknown fields explicitly blank instead of
  guessing.
- Grade transport by continuous functional walking for low-energy travellers:
  set an explicit threshold around 20 to 25 minutes, replace any longer stretch
  with transit or a taxi, and do not count strolling inside an attraction as a
  walking segment. Concentrate the paid rides immediately before the single
  unmissable anchor instead of distributing them across the whole day.
- Read event access notices for their qualifier before treating a time as a
  hard cutoff. "Progressively limited access to the grounds from entryways in
  the vicinity of <landmark>" restricts only those entryways, not the whole
  venue, so a later arrival is possible but front positions near the landmark
  are lost. Quote the scope and the time separately in the plan.
- A university campus is not an open attraction during term breaks. Check the
  academic calendar, library hours and visitor-centre hours together: outside
  term the teaching buildings use card access, the library and visitor centre
  may be closed for the entire break, and only outdoor quads remain. Treat the
  result as an exterior walk, not a campus visit with interior stops.
- Once a timed-entry reservation is confirmed, recalculate every earlier
  walk-in stop from the reservation time backwards. The old planned arrival at
  the walk-in venue is stale; a confirmed 11:30 slot moves a no-reservation
  lunch from 11:30 to roughly 12:00 even when the original chain was built the
  other way round.
- Do not spawn a new paper card for a subset of information already in the
  itinerary. Transport rules, emergency numbers and daily chains are slices of
  the same chain; a separate sheet creates a second version that drifts. Fix
  the paper set at one double-sided quick-reference sheet plus one border
  overview, and add new facts by editing and reprinting those two files.

## 3. Travel-document production

- Two-layer document set: a detailed version (page count free) for planning, and
  a pocket quick-reference version with a hard print ceiling (count sheets × 2
  for double-sided). The ceiling is a hard constraint; verify after every edit.
- A one-page English overview prepared for border/customs inspection: purpose of
  visit, traveller and visa/passport table with blanks to fill, itinerary
  summary, accommodation with phone, cross-border transport with booking number,
  return plan. Facts only, no revision history, no marketing tone.
- Customs-facing documents may carry project-specific exclusions (topics the
  traveller does not want to present at the border). Record such exclusions in
  the working document and enforce them on every future sync.
- Generate documents from a single markdown source with a script; never edit
  generated docx in place for content changes (see the agent repository's root `PITFALLS.md` and `pitfalls/files-cloud-and-sync.md`).
  Verify page counts by converting to PDF and counting pages, and spot-check
  rendered pages visually.
- Deliverable travel documents state the current plan as fact: no "removed X",
  "changed from previous plan" annotations (see `00_preferences/PREFERENCES.md`).
- Status fields such as fees paid, tickets issued and bookings confirmed must
  agree across every deliverable and the working document. Scan all versions for
  the status term before finishing: a quick-reference card or a customs overview
  that says a fee was prepaid while the working document still lists it as a
  todo is a live contradiction.
- Put navigation-ready addresses (street addresses, station names, phone numbers)
  in a dedicated table; travellers copy-paste them into maps or dial them.
- Meal plan as a table: slot → first choice with address and hours → backup.
  Mark which bookings are unnecessary (walk-in), optional, or mandatory.

- When someone claims a travel document is "no longer needed", treat it as a hypothesis: enumerate the official changes in the last 12 months that could be misread (fee changes, preclearance, app renames, paper-form removal, stamp policy, nationality exemptions) and check each against first-party sources before accepting or rejecting it.
- Border paperwork has two separate layers: the admission record itself (e.g. I-94) and the proof of it (paper stub, passport stamp, electronic lookup). Retiring the proof does not retire the record; make that distinction explicit in traveller-facing documents.
- State advance-application windows with the authority's original preposition: "within/up to N days before" is not "at least N days before". Quote the exact wording in the source list so a later session can catch a reversed direction.
- For a regenerated document set, proof in three passes: source lines missing from the new file (only planned edits allowed), generated docx versus its markdown unit by unit, and page count plus a policy-specific scan (forbidden topics, status fields). Record the expected diff count so an accidental omission cannot hide among intentional changes.

- Check BOTH ends of a cross-border itinerary. Re-entry into the home country is a separate requirement from admission to the destination: a permanent resident returning by commercial carrier (train, bus, ship, plane) must usually present a valid PR card, while a visitor must hold a valid visitor visa. Private-vehicle rules differ. Do not let a passport-only checklist imply that the return leg needs no document.
- When a traveller's status is written as "PR / visitor" in an existing document, treat the ambiguity as a blocker, not as two acceptable cases. Confirm the status before writing any return-leg requirement into a deliverable.
- Verify the current form number for money declaration, not just the threshold. Currency-reporting forms are renamed over time (e.g. FinCEN 114 to FinCEN 105), and the threshold may apply to the whole group rather than per person; quote the official sentence for both.
- For evidence-first research logs, keep a per-claim table mapping each fact to its exact English quote, URL, publication date and a confidence tag (direct fetch vs search-indexed official page vs third party). A later session can then audit a single line without re-running the whole search.

- A traveller's Canadian status must be identified precisely before writing return-leg requirements: permanent resident, visitor and study permit holder are three different regimes. A study permit is not a travel document; re-entry normally requires a valid passport plus a valid visitor visa or eTA, with a narrow waiver when the traveller only visited the US and returns within the authorized stay. Never fill an ambiguous "PR / visitor" field with a guessed status: ask and then propagate the answer to every deliverable, including the border overview.
- When a traveller confirms a visa is in the new passport, remove the earlier "carry both old and new passports" contingency from all documents rather than leaving both instructions side by side; keep the superseded assumption only as an explicitly marked exclusion in the audit log.

- For a research log that must be auditable, put the source links and verbatim English quotes at the BOTTOM of each claim block, not only in a single consolidated source list at the end. A standard block: `**Sources and English originals**` → bullet with source name, full URL, evidence grade → blockquote with the exact source sentence. Where a table already embeds English quotes in a column, add the links below the table rather than duplicating the quotes.
- Mark blocks that have no external source explicitly ("no English original: source is a user screenshot / booking email / analysis derived from earlier blocks / unverified"). An empty citation section looks like an omission; an explicit reason makes the audit pass.
- Rail baggage planning differs from air: Amtrak allows one personal item plus two carry-ons per passenger with per-item size/weight caps, and checked baggage exists only on equipped trains and stations. Verify the specific train number before recommending checked luggage; a station showing "checked baggage service available" does not prove every train on that route accepts bags. For a short cross-border trip, carry-on-only is usually the lower-risk plan.

- Rail arrival lead time is station- and direction-specific, not one global number. An operator's general rule may be 30 minutes before departure (60 with baggage or ticketing help), while a preclearance station can require 60 minutes and close gates 25 minutes before departure, and another station may close gates 5 minutes before. Read both the border-crossing page and the specific station page, quote both, and state which side performs immigration: if it happens on arrival, the origin station does not need the preclearance buffer. Station pages can add details absent from general guidance (assigned seating, ticket shown at the gate); include them when justifying the buffer.

- When a traveller drops a planned stop, propagate it to every deliverable and to budgets, phone lists, address tables, luggage notes and priority rules, then re-verify generated files unit by unit. In the working research log, retire earlier conclusions with a top-level declaration instead of deleting their source quotes, so the audit trail survives without reading as current guidance.

- Do not anchor the single main activity of a day on a venue whose holiday status is contested between its official page and third-party guides. A contradiction does not decide which side is true, but it does decide risk: if the anchor may be closed, swap to a venue with an unambiguous official "open every day of the year" statement and demote the contested venue to an optional stop pending same-day confirmation. Venue ambiguity is resolved by reading the official page again 1–2 days before, not by betting the day on it.

- Personal pre-requisite actions with a deadline window (e.g. an in-person registration that must be done within 48 hours of the visit) must appear as an explicit row in the day's timeline at the moment the traveller is physically nearby, not only in a separate to-do list. A to-do line without a time slot is routinely skipped on execution day.

- A traveller's recollection of how a venue worked on an earlier trip is a hypothesis about the past, not a current rule. When they say "last time I just walked in / waited a short time", check whether the venue has since remodelled or changed its access model (queue to reservation, walk-in to timed entry, menu or hours changes). Confirm the current mechanism from the venue's own announcement and quote the change date. Keep the old experience in the record as context for why the expectation exists, but write the current procedure into the plan.
- Venues can publish two different advance-booking windows at different times (e.g. an opening announcement says 48 hours while the current merchant page says two weeks). When both require the same in-person action, record the conflict, state the shared invariant that actually drives the plan, and avoid letting one number silently overwrite the other during a later edit.

## 4. Document layers, hard-deadline chains and time effects

Migrated here from `06_design/CREATION_RESEARCH.md`, where travel-document structure had drifted into a design file. This is the single home for this topic.

- Maintain one itinerary in four layers: a decision-and-rationale record (the single source of truth: final decisions, key evidence, rejected options and why), a detailed version (day-by-day timeline plus source index), a quick-reference version (bookings, hard deadlines, daily main line, addresses and phone numbers), and a research archive (verbatim quotes, conflict rulings, missing-evidence list). Deliverables state only the current plan; dropped items leave no trace in deliverables, and their rationale stays in the decision record.
- Build the schedule from the hard-deadline chain first: official minimum arrival time, gate-closing time, last usable transport, opening windows. List "recommended" and "last usable" separately; the last-usable value is a fallback only and does not go into the planned time.
- Tag every item with its action type: must book / walk-in only / self-registration in advance / free with no ticket / weather-dependent same-day decision. "Can be booked" and "must be booked" are different execution meanings and must not be conflated.
- Classify time effects into three kinds: unique window that cannot be dropped, no unique window so droppable, and shrinkable but not removable. "Closed that day" means unavailable, not droppable. Reserve queue and entry buffers for non-droppable items, and name one explicitly skippable item as the flexibility.
- Do not preset weather-dependent items as confirmed. Write both a clear-weather and a rain branch with a budget placeholder, and decide on the day whether to buy tickets.
- Audit luggage dependencies as a separate route check: do not plan a mid-route luggage drop until the drop-off is confirmed by the operator. Carry it and go straight to the next stop instead of doubling back.
- A trimmed version for a specific external audience (e.g. a border-inspection overview showing only part of the itinerary) must record its exclusion rule in the decision record, and every later sync must re-check against that rule so excluded content is not reintroduced from another version.
- Confirm what "page" means before setting a page count: one sheet printed double-sided equals two faces. When maintaining markdown and DOCX as a pair, keep markdown as the single source; after editing, re-render and re-check page count and overflow.

- Corporate-headquarters visits have three different access paths that must not be merged: an official public tour (often exterior and lobby only, explicitly stopping before security), a public open-house slot with timed reservations, and an employee-escort route. When the official page says the tour cannot enter security-controlled areas and the public open day falls outside the trip, an employee escort is the only route into the interior, but its rules usually exist only in internal policy. Treat third-party accounts as corroboration, not a guarantee, and ask the employee to confirm on-duty days, blackout dates, guest count, required guest data, visitor registration deadline, valid ID for foreign nationals, and exactly which areas are accessible. Default the plan to the publicly described space only; never promise office or production-floor access on the strength of the employee's department name.

- When a traveller reverses a stated exclusion (e.g. "we do not want art museums" followed by "let's go to the glass museum"), treat the new instruction as overriding the old one but confirm the placement before editing. If the newly requested venue is already scheduled on a different day and the traveller offers to drop another anchor, enumerate the options explicitly: keep it on the original day with a short visit, move it to the freed day for a longer visit, or attend on both days. Two visits to the same venue on consecutive days is usually a duplicate and should be called out rather than silently accepted.
- When moving a venue between days, check the baggage rule of the new venue on the departure day. A gate that forbids large bags or suitcases but offers complimentary coat check still leaves the rolling-suitcase case unconfirmed; default to hotel storage and state that the coat-check question is unresolved. Also verify the venue's holiday table for the new day before committing: a venue open on a regular weekday may have a shorter holiday window (e.g. 11:00-16:00 on January 1), which must still contain the intended visit plus lunch and the onward transfer.

- **Accommodation-supplied vs traveller-supplied is a category, not an assumption.** Hotels supply bed linen, towels, soap/shampoo, and usually a hair dryer; they routinely do NOT supply toothbrush, toothpaste, slippers, combs, shower caps or disposable cups — and the traveller's home-country convention is often the opposite (a Chinese hotel provides the full wash kit). Build an explicit two-column table "venue provides / must bring" for every lodging stay. A missing row is indistinguishable from an unchecked box, so the gap stays silent. Note also that the same property can be the exception on a specific item (a Canadian hotel that does supply an in-room kettle while the country-wide norm is not to), so do not generalise a country rule to the booked property without checking the property's own page.
- **Electrical appliances: check the traveller's actual device before ruling it in or out.** Voltage compatibility is decisive for heating appliances (a 220 V kettle on 120 V heats water only lukewarm), and a plug-shape adapter changes pin geometry but never voltage. Corded appliances without batteries or fuel are generally permitted in both cabin and checked baggage, subject to being empty, dry and disconnected, with the cord coiled and held by a soft tie rather than tape. When a prior recommendation against carrying a device rested on an unstated assumption about that device, restate the recommendation against the real device once the traveller confirms it, and record the earlier conclusion as superseded rather than silently editing it away.
- **Organise a packing list by life-need category, not by luggage tier or activity.** Tier-based organisation ("what goes in the backpack / cabin bag / suitcase") drops every category that belongs to no tier and no activity — daily personal care, paper products, sleep comfort, writing tools. Keep a category-completeness table at the end of the checklist and re-run it before each revision; see `topics/audit-methodology.md` for the method and a reusable template.
- **When syncing a shared packing-list library into a specific trip, exclude the templates for other climate bands and scan for leak-through items.** A checklist derived from a generic library can inherit extreme-cold items (chemical warmers, snow goggles) into a mild winter city trip through older scenario notes. Keep the "hotel provides / must bring" split and a category-completeness list at the end of the trip's checklist, and grep the sibling files for the excluded band's keywords after every sync.
- **Use a project-local master file when one trip has several deliverables.** The master file assigns one responsibility to each document, states the authority order, and defines the propagation path for new evidence and changed user requirements. Keep project file inventories out of global agent rituals; global rules should point to the pattern, not name one trip's files.
- **Keep safety guidance in two layers once on-site printing is planned.** One maintenance document holds rules, evidence pointers, and change history; activity cards hold only field questions, observable checks, stop conditions, and emergency actions. Before a print file exists, call the page target a content budget, not a verified page count.
- **For guided commercial activities, separate three levels of trust.** Check statutory operator licensing, insurance, and vehicle/driver rules separately from industry good practice and from immediate stop red lines. A historical published licence list is a dated snapshot, not current approval; an operator's name on such a list does not prove every subcontracted activity is covered.
- **Recompute split cash totals from the denominations.** A stated overall cap can stay correct while the per-location amounts add up to more. Verify total, immediately available amount, reserve amount, and each traveller's share with the same denomination table before propagating the figure to any deliverable.
- **Generic operator price lists do not override a custom booking.** When a current package page states meal or gratuity terms that conflict with a traveller-specific confirmation or written answer, keep the custom terms as the execution value, record the conflict in evidence, and ask for one written clarification. Do not rewrite the itinerary to the generic page and do not average the two.
- **Fees and taxes need separate confirmation.** A published tax rate and a valid-looking registration number format establish the rule and the syntax, not that a particular invoice is tax-inclusive or that a supplier is currently registered. Use the regulator's registry where available, and ask the supplier to state whether the total includes tax.
- **Re-open saved forecast URLs before relying on them.** A domain recommended in an old research note can later be repurposed. Keep the old URL only as evidence of the earlier recommendation, and propagate the current verified URL to every active task and bookmark. A live forecast page should define its probability window and update time before it is used as a daily decision input.

- **A municipal business licence is not a sector operator licence.** A city may require a business licence "no matter the type of business", while tourism, food, transport or guiding can separately require a territorial/provincial operator licence, safety plan, insurance and activity-specific permissions. When an operator supplies one certificate, read its issuing authority and category: record exactly what it proves, keep the sector-specific approvals as open verification items, and do not let a current-looking city licence close a regulator-level gap. Also compare addresses on the certificate with the booking documents; different registered, project and mailing addresses are normal, but ask for one written clarification instead of silently changing the itinerary.
- **Late-night activities need a recovery chain, not only a departure time.** Estimate the hotel-return range, allow 30–45 minutes for drying gear, checking the next day's notices, washing and settling down, then set a sleep target and the next wake time. Use the actual sunrise, sunset and usable daylight window for daytime activities rather than an ordinary early-morning city schedule. Do not place full checkout packing immediately after a late aurora return; leave only minimal close-down actions for that night and move main packing to the final morning. If the operator's T-1 notice moves the next meeting earlier, recalculate wake-up from the meeting time with an explicit preparation buffer instead of treating the baseline wake time as fixed.
- **Rename paired travel sources and outputs as one operation.** A Markdown source and its generated DOCX should share the same basename. Audit names for uniqueness, recognisability and retrievability in their project scope, with the distinguishing words visible in a narrow file list; language is secondary. A rename is incomplete until the generator constants, every active reference and every storage mirror use the new name and the old active name has zero residue. Keep historical chronology entries unchanged when they describe the former name. When files are searched across projects, add a short project prefix to active working and deliverable files because the containing folder does not make a filename unique in global search; standard entry files and original evidence attachments can be exceptions.

## 5. Baggage rules and cold-weather writing tools

Evidence trail: `web-research/travel-planning.md` section 9.

- **Answer baggage questions in three layers.** Departure security screening follows the departure country. The carrier can be stricter. Customs and quarantine follow the arrival country. A solid food item may pass screening and still be prohibited at arrival. Never answer "can I check it" with one rule from only one layer.
- **Split ambiguous items by mechanism before researching them.** A disposable air-activated warmer is a powder or granular item. A battery warmer is a battery device. A chemical glow stick is a liquid or gel item. A mercury lamp is a prohibited mercury item. A corded kettle is an ordinary appliance. Meat can be solid, liquid, fresh, cooked, shelf-stable or strongly scented. The category decides the rule.
- **Use conservative packing when no item-specific official page exists.** If the authority has a general rule that covers the item, label the conclusion as an inference, not an item approval. If one carrier explicitly prohibits the underlying material, do not carry it even when another authority allows a narrow exception.
- **For batteries, prefer the cabin.** Keep spare batteries and battery devices in carry-on unless the carrier publishes a specific checked-baggage exception. Treat a warmer with a built-in battery as a device, not as a disposable heat patch.
- **For corded kettles, empty and dry the appliance.** A kettle is normally acceptable in both cabin and checked baggage. Keep the one you need in the cabin. Coil the cord with a soft tie and protect the heating plate and spout. Voltage compatibility is a separate question from baggage permission.
- **For food, classify by state, origin and packaging.** Solid food at room temperature travels more easily than sauces and stews. Frozen liquids are not treated as solids by screening. Meat crossing a border requires a customs check even when it is in checked baggage. Retail sealing, country of origin and shelf stability are common conditions for cooked meat. Strongly scented food is a common prohibition. Dry ice needs carrier approval, vented packaging and a stated per-passenger limit.
- **For extreme cold, use a pressurised oil-based refill.** Manufacturer claims put common pressurised refills near -30 F. Gel pens, fountain pens and ordinary ballpoints have weaker or unstated low-temperature performance. Pencils do not freeze but break more easily and leave erasable marks. Carry two pressurised pens, keep one in an inner pocket, and let a cold pen warm gradually before use. Record manufacturer temperature claims as claims, not independent test results.
- **Recheck official pages before travel.** Security, carrier and customs rules change. Read the authority for the departure airport, the operating carrier, and the arrival country within the final weeks before travel. A dated research note is a planning input, not a permanent permission.
- **Decide whether to drop personal toiletries by the strength of the source, not by assumption.** When luggage is capped at one cabin case plus a daypack, the question of whether a hotel supplies large pump bottles has a four-level source ladder: destination law on government sites is the most stable and binding but usually bans small bottles without guaranteeing large ones; chain sustainability pages are stable but only bind at brand level; a hotel's own room-amenities page confirms that toiletries exist but never states bottle size; booking-platform amenity fields and guest photos are case-specific and stale. A large chain with both a law and a published bulk-dispenser policy supports a high-confidence inference of large bottles, never a guarantee. Independent local properties covered by neither should be assumed to supply small bottles or none. Carry enough for sensitive skin, a specific brand, or medicated products regardless of the inference.
- **Treat "does the hotel provide X" as source-dependent, not global.** The answer can be settled by a binding law in one jurisdiction and remain unknown in a neighbouring one. Write the verdict as fact, inference, or unknown, name the source tier behind it, and keep a first-hand observation scoped to the exact property and date it was made. Do not promote one hotel's observed small bottles into a rule for a whole region.

## 6. Guided trips, live conditions and reusable templates

- **Separate the pickup window from the activity start in operator notices.** A quoted pickup range such as "10:20 to 11:00" is the collection window, not the start of the activity; peak-season queuing makes any quoted total duration an estimate. Record both verbatim, recompute the downstream meal and rest slots from the latest plausible finish, and carry a compact meal when the gap collapses. Never place an uncontrollable outdoor estimate on a hard-departure day without first checking late check-out, luggage storage and the recovery chain.
- **Match weather-dependent viewing formats to the forecast window.** Align the activity index with hourly cloud cover and apparent temperature in local time, then pair the relocatable format with the clearest window and the fixed-site format with the clouded-out night. Verify the recommended forecast source is currently live: a seasonally stale official page must be replaced by a live data feed plus a real-time camera before it drives a same-day decision.
- **Judge group-trip radio gear by what the operator already provides.** A single unlicensed amateur transceiver without a callsign is receive-only and adds little on a guided trip where the operator handles safety communications. License-exempt short-range units are useful for separation in town or at a base, subject to verifying the regulatory ID marking on the device; they do not replace emergency services or the operator's satellite backup.
- **Refine reusable checklists from actual add-ons and omissions, not from generic templates.** Compare what the traveller carried beyond the plan against what they wished they had, extract the underlying stability preferences, and rebuild the checklist by life-need category with a paired device inventory. Keep Markdown as the single source and generate the DOCX with the same basename, then assert line-by-line parity and rendered page count.

## 7. Codifying the workflow into an SOP and absorbing market skills

- **Turn principles into an ordered checklist, not a new skill.** When a reusable planning methodology already exists as topic notes, add a single execution SOP with explicit gates (budget and scope before drafts, source grading, pacing, cost reconciliation, document propagation, print assertions, dual-end sync, and an evidence-filled pre-delivery self-check). A personal skill whose triggers and outputs vary with every flight and operator tends to accumulate trip-specific names and overlap with marketplace skills.
- **Absorb market skill methodology without installing unaudited packages.** Common transferable checks: budget/scope gate before any itinerary draft; official-first source hierarchy with query dates; conflicting figures listed side by side instead of picking one; 3 to 5 core nodes per day with queues and transfers counted into load; an indoor alternative and exit path for every outdoor anchor; a pre-delivery self-check table where each rule is filled with evidence. Cross-check bundled tickets so included transport is not double counted.
- **Purify templates by stripping project proper nouns and tables.** Remove destination names, operator names, real document numbers, and sample contract text from reusable templates; keep only field structure and analysis dimensions. Store a research log with verbatim quotes, URLs, access dates, grades, and a fact/inference/uncertainty split as the sole place for evidence, and keep sensitive identity files local only.
