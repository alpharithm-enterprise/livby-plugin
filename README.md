# Livby

Livby searches available rental listings for people using Claude and ChatGPT. The plugin adds the `livby-property-search` skill and connects to Livby's remote MCP server. It does not run a local server and does not read API keys or credentials from the user's machine.

## How it works

Clients connect to the Livby MCP server at https://mcp.livby.ai/mcp. Tool calls send the search the user asked for: filters such as neighborhood, budget, bedrooms, and amenities, or a short description for semantic search, which Livby runs through OpenAI's vector search. Livby returns rent, unit size, neighborhood, availability dates, amenity flags, photo links on Livby's server that redirect to the image, and an inquiry form link on Livby's server.

Livby logs each search for the daily quota and abuse prevention. The log includes the search, the result ids, the IP address, the client's user agent, a session id, and the account email when a client connects with a Livby account. The plugin does not request conversation history, does not modify listings, and does not contact landlords.

## Privacy & PII safeguards

**This plugin never returns the contact details of any user, lister, or renter.** Rental posts often contain personal information, so Livby removes it on the server before a result reaches the model or the user:

- **No contact or identity fields:** The poster name, phone, email, social profile, raw post text, street address, unit, and map coordinate fields are excluded from every search result.
- **Scrubbed listing text:** Titles and descriptions go through rule-based redaction and an AI rewrite that remove names, phone numbers, email addresses, social handles, links, numbered street addresses, and unit numbers. The rules run again each time a listing is returned.
- **General locations only:** Numbered street addresses and unit numbers are removed from location data. Neighborhoods, cities, transit stops, and cross streets can appear.
- **Inquiries go to Livby:** Each listing links to a form on Livby's server. If the user chooses to submit it, their name, email, optional phone, and message are stored and emailed to the Livby team, not to the poster. Nothing entered in the form is returned to the model.

## Links

- Setup: https://mcp.livby.ai/setup
- Support: https://mcp.livby.ai/support
- Privacy Policy: https://www.livby.ai/privacy
- Terms of Service: https://www.livby.ai/tc
