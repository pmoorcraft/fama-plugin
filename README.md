# Fama for Claude

[Fama](https://www.tryfama.com) is link building for B2B SaaS teams and SEO agencies, judged by **Link strength**: how much one exact link would help your own pages, rather than a domain score that guest-post farms can inflate.

This plugin connects Claude to Fama's remote MCP server and adds two skills that teach Claude how to use it:

- **link-building**: work through the link target list (free listings, communities, guest posts, sites to pitch, sites AI answers cite, unlinked mentions, lost links and reporter queries), judge any site, build free listings, and see what changed.
- **outreach-campaign**: find contacts, draft pitches, review them with you, and turn sending on only when you ask.

Fama never sends or spends on its own. Pitches go out only after you approve them, actions that cost credits ask for your confirmation first, and orders are placed and paid by a workspace admin in Fama.

## Setup

1. Install the plugin, or add `https://www.tryfama.com/api/mcp` as a connector.
2. Sign in with your Fama account when Claude asks.
3. Try: "What should I build links for next?"

You need a Fama workspace: sign up at https://www.tryfama.com.

## Contact data and opt-outs

**Where contact details come from.** `find_contacts` returns the name, role and work email address of people who run or edit the sites in your campaign. The sources are the site's own public pages, article bylines, your connected inbox, and [Hunter](https://hunter.io).

**Why Fama may hold them.** Legitimate interests under GDPR Article 6(1)(f): contacting people in their professional role about content and links on the site they run.

**How a listed person is removed.** They email pedro@yieldcraft.com. Fama deletes their details from every customer's campaigns and blocks the address, so it is not found or emailed again.

**How opt-outs are honoured.** Every outreach email says how to opt out: reply "no" or "unsubscribe", or use the mail app's unsubscribe button. Contacts who opt out are skipped in every campaign, for every Fama customer.

## Links

- Documentation: https://www.tryfama.com/mcp
- Privacy policy: https://www.tryfama.com/privacy
- Terms: https://www.tryfama.com/terms
