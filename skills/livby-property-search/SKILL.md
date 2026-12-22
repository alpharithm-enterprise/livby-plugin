---
name: livby-property-search
description: Find available rental listings (places offered by listers) in the Livby database with search_listings_sql, search_listings_vector, and list_location_values, and render each match's photos inline. Use when someone asks for an apartment, room, sublet, or short-term rental, wants listing photos or pictures, or wants to refine an earlier housing search.
---

# Livby property search

Livby collects rental posts from across the web and from direct submissions.
Posts are cleaned, enriched (rent, bedrooms, dates,
neighborhood, furnished, sublet, short term), and refreshed every evening.

You interpret the person's request into tool arguments. The server does not turn
prose into filters for you. Tools only search **available places** (lister
posts), not people looking for housing.

## Which tool to use

### `list_location_values` — place-name catalog

Use when a place name is unclear, possibly misspelled, or a SQL search returned
nothing for that area.

- Optional `q` is a substring (e.g. `william`, `astoria`, `jersey`).
- Returns `locations` as `{value, listing_count}` tokens from active
  `location_tags`, plus `known_boroughs`.
- Does **not** count toward the daily search quota.
- Broad regions: `new jersey` / `NJ` → `jersey city` or `hoboken` (server also
  expands those). `nyc` / `new york city` → pass `["nyc"]` (server expands to
  boroughs) or name boroughs explicitly.

### `search_listings_sql` — hard constraints

Use when the person named concrete filters: place, budget, bedrooms, bathrooms,
move-in windows, pets, broker fee, entire unit, private room, and similar.

**Closed / fixed values**

- Hard booleans (pets, female-only, no broker, entire unit, private room,
  private bathroom, subsidy/voucher, near subway, accessible): set `true` only
  when asked; omit otherwise.
- Soft booleans (`is_furnished`, `is_sublet`, `is_short_term`,
  `is_lease_take_over`, `available_immediately`): prefer `keywords` on the first
  search — see below. Do not AND them as hard filters unless they insist.
- `state`: two-letter uppercase USPS only (`NY`, `NJ`). Never a full name.
- Studio → `bedroom_max=0` (and usually `is_entire_unit=true` for a whole unit).
- Bathrooms: `bathroom_min` / `bathroom_max`. Exact count → set both to the same
  value (e.g. 1 bath → `bathroom_min=1`, `bathroom_max=1`).

**Places (`locations`)**

- Lowercase tokens that appear in `location_tags`.
- Prefer the most specific place the person named.
- NYC boroughs: `manhattan`, `brooklyn`, `queens`, `bronx`, `staten island`.
- **"NYC" / "New York" / "New York City"** → always set `locations`. Prefer
  `["nyc"]` or explicit boroughs. Never omit place for an NYC ask and search by
  budget or beds alone.
- Examples: "Williamsburg" → `["williamsburg"]`. "Manhattan or Brooklyn" →
  `["manhattan", "brooklyn"]` (OR). "cheap room nyc" → `["nyc"]` plus rent/room.
- If unsure, call `list_location_values` first.

**Rooms vs apartments**

- Private room in a shared unit → `has_private_room=true`.
- Private / en-suite bathroom → `has_private_bathroom=true`.
- `bedroom_count` on results is the **whole unit** size (a room in a 3BR still
  shows `bedroom_count=3`). Tell the person it is a room in an N-bedroom unit;
  do not call it an "N-bedroom apartment" unless `is_entire_unit` is true.

**Move-in / dates**

Tool date args (ISO `YYYY-MM-DD`):

- `available_from_on_or_before` — move-in by this day
- `available_from_on_or_after` — move-in on/after this day
- `available_to_on_or_after` — still available through at least this day

Use them when the ask maps cleanly to dates. If the window is vague (“for March”,
“next month”, “the summer”), put that phrasing in `keywords` and keep place +
beds + rent. Prefer overlapping availability in results; say when dates miss.

**Soft intent → `keywords` (first try)**

These columns are often null/false on good posts. Put them in `keywords` so they
rank matches without emptying the result set:

- ASAP / available immediately → `keywords` include `asap`
- Furnished / sublet / short term / lease take-over → same words in `keywords`

Only set the matching boolean to `true` if they clearly require that flag.

**Subsidy / vouchers**

HASA, Section 8, CityFHEPS, FHEPS, or “I have a voucher” → `is_subsidized=true`,
and put the named program in `keywords`. The flag is any subsidized / assistance
listing, not proof of that exact program.

Other ranking-only words (`quiet`, `sunny`, `near the L`, `backyard`, …) also go
in `keywords`. Keywords alone are refused — always pair with at least one
structured filter (place, rent, beds, …).

### Progressive filter relaxation (empty SQL results)

If `search_listings_sql` returns nothing, **do not stop**. Keep place + beds +
baths + rent when present:

1. If you used soft booleans as hard filters, drop them into `keywords` and retry:
   `available_immediately` → then `is_sublet` / `is_short_term` /
   `is_lease_take_over` → then `is_furnished`.
2. **Widen sparse neighborhoods**: adjacent areas via `list_location_values` or
   known neighbors (Tribeca → `financial district`, `soho`, `chinatown`; tiny
   hood → its borough). Keep beds + rent.
3. **Always call `search_listings_vector`** with the original ask in `query` and
   **hard post-filters only**: `locations`, `rent_*`, `bedroom_*`, `bathroom_*`,
   plus clear room/unit flags (`has_private_room`, `has_private_bathroom`,
   `is_entire_unit`, `is_subsidized`). Do **not** pass soft
   booleans as vector post-filters after relaxation — leave furnished/ASAP/sublet
   in `query` text.

Tell the person when you widened the search.

### Landmarks are not budgets

For “near Temple / NYU / Grand Central / Barclays / Columbia / PATH”:

- Do **not** search with only `rent_max` or only `has_private_room`.
- Resolve a nearby place via `list_location_values` when you can, **or**
- Call `search_listings_vector` with the landmark in `query` **and** pass hard
  post-filters (`locations`, `rent_max`, `bedroom_*`) so results stay on-constraint.
- Out-of-market landmarks (Temple / Philadelphia) should use Philly place tokens
  or accept empty inventory — do not dump random NYC rooms.

### `search_listings_vector` — soft / semantic intent

Use when the request is mostly vibe or descriptive, after SQL is thin/empty, or
for landmarks with hard post-filters.

- `query`: their words, including soft intent (furnished, ASAP, landmark, vibe).
- Optional post-filters (SQL after recall): `locations`, `rent_*`, `bedroom_*`,
  `bathroom_*`, `is_furnished`, `is_sublet`, `is_pet_friendly`, `has_private_room`,
  `has_private_bathroom`, `is_entire_unit`, `is_subsidized`. Prefer
  place/budget/beds; avoid soft booleans on the first empty-SQL fallback.
- Prefer SQL first when hard constraints dominate; use vector to fill soft gaps
  or rescue empty SQL after relaxation.

## Reading results

- `success` is true when the search ran. Empty `properties` / `property_count: 0`
  means nothing matched; that is not a failed search.
- `source` is `"sql"` or `"vector"`.
- Listings include rent, beds/baths, borough, **neighborhood**, **location_tags**,
  scrubbed text as `sanitized_title` / `sanitized_description`,
  `available_from` / `available_to`, and flags such as `is_furnished`, `is_sublet`,
  `is_pet_friendly`, `has_private_room`, `has_private_bathroom`, `is_entire_unit`,
  `is_subsidized`, `available_immediately`.
- `image_urls` are absolute photo links on this server. Each one redirects to the
  picture. Render them inline (see Photos). An empty list means the post had no photo.
- `inquiry_url` is a form on this server for that listing. When someone wants to
  inquire, give them that link. The form asks for their name, email, and message,
  and emails Livby admins, not the poster.
- Results do **not** include poster name, phone, email, raw post text, street,
  unit, or map coordinate columns. The server also strips phones, emails,
  handles, links, street addresses, and unit numbers from `sanitized_title`,
  `sanitized_description`, and `location_tags` before they are returned. Do not
  reconstruct a removed contact or address, and do not repeat a person's name
  if one is still in the text.
- `searches_remaining_today`: each SQL or vector call counts; location lookup does
  not. Resets at midnight New York time.

## Photos

People rarely choose a rental without seeing it. Show the pictures in the reply,
with the listing they belong to.

Use only that listing's `image_urls`, copied exactly, in the order given. Each
URL redirects to the picture; that is expected. Do not invent a URL, rewrite a
host, or reuse another listing's photo.

Render them inline as markdown images so the client draws the photo in the
message:

`![neighborhood, size, rent](image_urls url)`

Put the images directly under that listing's rent, size, and neighborhood.
Alt text is neighborhood, size, and rent — not a street, unit, or person's name.

- One listing: embed every `image_urls` entry (at most 8).
- Several listings: embed the first 3 per listing and say how many more that
  listing has.
- A client that cannot draw the image still gets the markdown image, which
  keeps the photo on the listing. Do not drop the photo or replace it with a
  description of a picture you did not open.
- Describe a room, the light, or the condition only after you have actually
  viewed that image. Otherwise do not guess what the photo shows.
- When `image_urls` is empty, say there is no photo. Do not use a placeholder.
- When listings otherwise match, lead with the ones that have photos. Still
  mention a strong match that has none, and say that it has none.

## Presenting listings

- Lead with rent, size, area (prefer neighborhood), dates, and when posted.
- Render that listing's photos inline (see Photos). Do not leave them as a bare
  link list when an image can be shown.
- Paraphrase `sanitized_title` and `sanitized_description`. Leave out a person's
  name if one remains. Say the neighborhood, borough, or city instead of a
  street or unit.
- `list_location_values` omits street and unit tokens. Do not show a token that
  is a house number plus a street, or a unit number, and do not pass it as
  `locations`.
- When they want to inquire about a listing, share its `inquiry_url`. Do not
  invent a phone number or email, and do not claim the link reaches the poster.
- Quote rent exactly. Say when a listing misses part of the request (not marked
  furnished, dates outside the window, or a nearby neighborhood after widening).
- Posts are user-generated. Tell the person to verify a listing before sending
  money or personal information.
- If nothing matched after relaxation + vector fallback, say so and suggest
  widening place or budget.

## Errors

- "Daily search limit reached": say when it resets; do not retry.
- "At least one structured filter is required": ask for area or budget, use
  `list_location_values`, or use vector with a clear query.
- Other errors: retry once, then report.
