# Airbnb Manager State

## Property 1

- Name: Cottage
- Listing ID: 694585336959561770
- Neighborhood: Mission
- Smoobu listing ID: !YOR889
- Current price: $5,524/month on the first available stay (8/22/2026-9/21/2026), originally shown as $5,700/month
- Safe price: $4,440/month, roughly $148/night
- Aspirational price: $5,550/month, roughly $185/night
- Vacancy date: 2026-08-22
- Booking history:
- Views history: unavailable from source
- Inquiry history: unavailable from source
- Price history:
- Competitor history:
- Booking lead times:
- Seasonality notes: July 2026 demand is supported by summer SF events, but direct listing interest data is unavailable.
- Confidence: medium
- Observed Smoobu rates: 148 and 185 on visible date bands in the pricing calendar.
- Public Airbnb page on 2026-07-12 showed Cottage unavailable through 2026-08-21, with first visible availability on 2026-08-22 and a 30-night minimum.
- Public Airbnb page on 2026-07-14 showed the first available 30-night stay at $5,524/month, originally $5,700/month, for 2026-08-22 to 2026-09-21.

## Property 2

- Name: Upstairs
- Listing ID: 1067472780343387122
- Neighborhood: Mission
- Smoobu listing ID: !STR2678
- Current price: $7,966/month on the first available stay (8/9/2026-9/8/2026), originally shown as $8,220/month
- Safe price: $6,210/month, roughly $207/night
- Aspirational price: $8,070/month, roughly $269/night
- Vacancy date: 2026-08-09
- Booking history:
- Views history: unavailable from source
- Inquiry history: unavailable from source
- Price history:
- Competitor history:
- Booking lead times:
- Seasonality notes: July 2026 demand is supported by summer SF events, but direct listing interest data is unavailable.
- Confidence: medium
- Observed Smoobu rates: 207 and 269 on visible date bands in the pricing calendar.
- Public Airbnb page on 2026-07-12 showed Upstairs unavailable through 2026-08-08, with first visible availability on 2026-08-09 and a 30-night minimum.
- Public Airbnb page on 2026-07-14 showed the first available 30-night stay at $7,966/month, originally $8,220/month, for 2026-08-09 to 2026-09-08.

## Notes

- Update after each booking or price change.
- Default to Hold when evidence is thin.
- Treat the config file as authoritative for account and listing setup.
- 2026-07-12: No price change recommended. Competitor comps in Mission, Dolores, Castro, and Noe Valley look healthy, but the workspace does not expose listing views, inquiries, or vacancy dates, so the safest action is to hold.
- 2026-07-12: Live comps still point to healthy month-long demand in Mission, Castro, and Noe Valley, with July event support from SF Travel and SFMTA. No direct listing views or inquiries are available from the source, so keep both listings on hold and avoid cutting prices without stronger evidence.
- 2026-07-12: Manual rerun at 15:41 Europe/Stockholm still found no direct views, inquiries, or vacancy data. July demand signals remain supportive, so both Cottage and Upstairs stay on Hold at their current bands.
- 2026-07-12: Workflow updated to read Performance Insights Messages for views and inquiries when available, and to treat the first available dates as the source of truth for current pricing instead of already-booked dates.
- 2026-07-12: Public Airbnb calendars now show Cottage unavailable through August 21, 2026 with first visible availability on August 22, 2026 and a 30-night minimum. Upstairs is unavailable through August 8, 2026 with first visible availability on August 9, 2026 and a 30-night minimum.
- 2026-07-12: Public comp calendars also look tight: Mission, Dolores, Castro, and Noe Valley long-stay comps are heavily blocked through July/August, with visible long-stay minimums of 2, 30, and 31 nights on several listings.
- 2026-07-12: The combination of blocked calendars, long-stay minimums, and July SF events supports cautious upward pricing tests, but direct views and inquiries remain unavailable from the source.
- 2026-07-12: Exact first-available Airbnb pricing was confirmed on the public listing pages. Cottage shows $5,700/month for 2026-08-22 to 2026-09-21 and Upstairs shows $8,220/month for 2026-08-09 to 2026-09-08, both with 30-night minimums.
- 2026-07-13: Public Airbnb pages still show Cottage unavailable through 2026-08-21 and Upstairs unavailable through 2026-08-08. First available 30-night stays remain priced at $5,700/month for Cottage (2026-08-22 to 2026-09-21) and $8,220/month for Upstairs (2026-08-09 to 2026-09-08).
- 2026-07-13: Competitor pages in Mission, Dolores, Castro, and Noe Valley continue to show strong long-stay demand signals, but the source still does not expose listing views or inquiries. Keep recommendations conservative when analytics are missing.
- 2026-07-13: User reported a likely parsing bug: the Cottage calendar shows $185/night from August 22 onward, but the script reported about $190/night, which suggests it may be averaging a month-long total instead of reading the nightly base rate.
- 2026-07-13: User also reported a likely false availability read on the Cottage public page: the script said the 2026-08-22 to 2026-09-21 stay was unavailable even though the listing was visible as available, so the availability check likely keys off generic page text rather than the actual booking state.
- 2026-07-13: Browser re-check confirmed the same first-available monthly prices on the public pages: Cottage at $5,700/month for 2026-08-22 to 2026-09-21 and Upstairs at $8,220/month for 2026-08-09 to 2026-09-08.
- 2026-07-13: Logged-in host analytics were not accessible in the available browser session, so views and inquiries remain unavailable from source.
- 2026-07-13: Comparable Mission/Dolores/Castro/Noe Valley listings remained tight for the same late-August to late-September window, which supports Hold rather than a price cut.
- 2026-07-14: Live public Airbnb pages now show discounted first-available monthly totals of $5,524 for Cottage (originally $5,700) and $7,966 for Upstairs (originally $8,220).
- 2026-07-14: Cottage's calendar still shows Aug 22, 2026 as the first visible available date for a 30-night stay; the booking panel text is noisy, so the calendar is the better signal.
- 2026-07-14: Upstairs's calendar shows Aug 9, 2026 as the first visible available date for a 30-night stay and Sep 9+ as available.
- 2026-07-14: Mission/Dolores/Castro/Noe comp pages remain tight; the sampled comps were unavailable for the same late-August/late-September window and carry strong ratings/review counts, but no direct views or inquiries are exposed.
- 2026-07-14: Recommendation chosen today: hold Cottage, and test a very small upward move on Upstairs because the comp set is tight, demand is seasonally supported, and the listing still sits just under its aspirational band.
- 2026-07-15: Live public Airbnb pages still show Cottage at $5,524/month for 2026-08-22 to 2026-09-21 and Upstairs at $7,966/month for 2026-08-09 to 2026-09-08.
- 2026-07-15: Cottage is 38 days from vacancy; Upstairs is 25 days from vacancy.
- 2026-07-15: Views and inquiries remain unavailable from the logged-out browser session / public sources, so recommendations stay conservative.
- 2026-07-15: Mission, Dolores, Castro, and Noe Valley comp listings continue to look tight for the same 30-night window, with several strong-review homes unavailable.
- 2026-07-15: Outside Lands (Aug 7-9, 2026) and Stern Grove (through Aug 16, 2026) still support summer demand; recommendation remains hold on Cottage and a cautious slight increase or hold on Upstairs.
- 2026-07-16: Live public Airbnb pages still show Cottage at $5,524/month for 2026-08-22 to 2026-09-21 and Upstairs at $7,966/month for 2026-08-09 to 2026-09-08.
- 2026-07-16: Cottage is 37 days from vacancy; Upstairs is 24 days from vacancy.
- 2026-07-16: Views and inquiries remain unavailable from the accessible browser/public sources.
- 2026-07-16: Mission, Dolores, Castro, and Noe Valley comp listings continue to look tight for the same 30-night window, with several strong-review homes unavailable: Dolores 4.93/42 reviews, Castro 4.88/779, Noe Valley 5.0/24, Mission 4.75/24.
- 2026-07-16: Official SF travel/event sources still show summer support from Stern Grove through August 16 and July/August festival activity in the city.
- 2026-07-16: Recommendation chosen today: hold Cottage; test a modest increase on Upstairs if the next pricing check still shows no demand softening.
