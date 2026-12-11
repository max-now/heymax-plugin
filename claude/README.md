# HeyMax

HeyMax helps members plan travel rewards with Claude. Claude can find award flights and cash fares, plan how to fund a trip with airline miles, bank points, Max Miles, and HeyMax First, pick the linked card that earns the most, and find merchants where a purchase earns Max Miles.

## What the plugin contains

- A connection to the HeyMax User MCP server, which HeyMax runs. It holds the tools and the member's data. Each member signs in with their own HeyMax account in their browser.
- Four skills: `rewards`, `search-flights`, `plan-miles-funding`, and `card-maximiser`. They tell Claude which HeyMax tools to call and how to answer.

The plugin sends the member's requests to the HeyMax server only, and runs nothing on the member's computer.

## What it changes

The skills only plan. Members complete Max Miles transfers and HeyMax First draws in the HeyMax app. The one change the skills make to account data is a recorded loyalty balance in HeyMax's planning record, and they save it only when the member asks. It does not change the balance at the airline or bank.

## Affiliate links

Merchant recommendations include HeyMax affiliate links, and Claude labels each one as a tracked HeyMax link. HeyMax earns a commission when a member buys through one, and the member earns Max Miles. Any purchase takes place on the merchant's own site.

## Availability and support

HeyMax is available to members in Singapore and Hong Kong. Linked-card analysis and HeyMax First are available only in Singapore.

Get help from the [HeyMax help centre](https://help.heymax.ai/en/). The [privacy policy](https://heymax.ai/company/policy) and the [terms of use](https://heymax.ai/company/terms) cover the plugin.
