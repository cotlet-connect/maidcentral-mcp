# MaidCentral API integration and MCP server: connect MaidCentral to ChatGPT, Claude and any AI agent

**MaidCentral API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your MaidCentral account.** MaidCentral has no official MCP server and no ChatGPT or Claude app; it has an API that an administrator can switch on under Company, Settings, Integrations (checked 27 Nov 2026). Cotlet.dev connects your own signed-in MaidCentral account to any AI agent, so you ask in plain words and the AI helps you check payroll hours and exceptions, prepare batch invoices, chase unbooked quotes and compare booked hours with capacity.

## What you can ask

> List customers with completed jobs this month that are not yet invoiced and prepare one batch invoice per customer. Send nothing yet.

> List each cleaner's hours, incentive pay and exceptions for the last pay period and flag jobs missing a clock in or out.

> Which quotes and leads from the last 14 days were not booked? Draft a follow-up for each and show the weekly close rate.

> Compare booked hours with the capacity of my teams for the next four weeks and tell me which days I can still sell and which are full.

> List scorecards from the last week rated below 4 with the customer, cleaner and comment, and draft a reply to each.

## What owners and office managers of larger residential cleaning companies ask their AI to do in MaidCentral

From owners and office managers of larger residential cleaning companies' posts on Reddit, forums, review sites and the MaidCentral help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Batch invoicing for multi-visit customers | "List customers with completed jobs this month that are not yet invoiced and prepare one batch invoice per customer. Send nothing yet." | When you ask |
| Weekly payroll check | "List each cleaner's hours, incentive pay and exceptions for the last pay period and flag jobs missing a clock in or out." | Weekly |
| Quotes that did not become jobs | "Which quotes and leads from the last 14 days were not booked? Draft a follow-up for each and show the weekly close rate." | Weekly |
| Sell to capacity | "Compare booked hours with the capacity of my teams for the next four weeks and tell me which days I can still sell and which are full." | Weekly |
| Low scorecards to fix | "List scorecards from the last week rated below 4 with the customer, cleaner and comment, and draft a reply to each." | Weekly |
| Revenue report that matches QuickBooks | "Compare MaidCentral income for last month with the totals I paste from QuickBooks and list the days and jobs that differ." | Your own endpoint, called from a sheet or n8n |
| Teams routed to jobs for tomorrow | "Show tomorrow's job schedule per team with travel gaps and overlaps and suggest which jobs to swap. Change nothing." | When you ask |
| Customers we are losing | "List recurring customers who cancelled or paused this month, with their frequency and last cleaner." | Monthly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## MaidCentral API

MaidCentral has an API for leads, quotes, booking and pricing; an administrator adds an API user under Company, Settings, General, Integrations tab, and Support turns the option on if it is missing (checked 27 Nov 2026). Docs: https://support.maidcentral.com/apidocs/introduction-5 . Cotlet.dev needs no API key: your AI agent works in your own signed-in MaidCentral account.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its MaidCentral tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"maidcentral":{"command":"uvx","args":["maidcentral-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t maidcentral-mcp .
docker run -i --rm -e COTLET_API_KEY maidcentral-mcp
```

Tools: `maidcentral_guide`, `maidcentral_status`, `maidcentral_open`, `maidcentral_read`, `maidcentral_click`, `maidcentral_type`, `maidcentral_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install maidcentral-mcp        # or run it once: uvx maidcentral-mcp connect
maidcentral-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 maidcentral_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 maidcentral_agent.py status    # is MaidCentral ready in your Cotlet.dev account
python3 maidcentral_agent.py guide     # MaidCentral screens and sign-in link
python3 maidcentral_agent.py read      # open MaidCentral, read the page, close the browser
python3 maidcentral_agent.py tools     # list Cotlet.dev tools
python3 maidcentral_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in MaidCentral

These are real jobs MaidCentral users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in MaidCentral account.

### Invoices and revenue

#### Can ChatGPT or Claude handle batch invoicing for multi-visit customers in MaidCentral?

Yes. MaidCentral has a Batch invoicing screen under Customers. With Cotlet, ChatGPT or Claude lists the customers with completed jobs this month that are not invoiced yet and prepares one batch invoice per customer. Nothing is sent until you say yes.

Ask your agent: "List customers with completed jobs this month that are not yet invoiced and prepare one batch invoice per customer. Send nothing yet."

As an API endpoint: Yes. Save the not invoiced list as an endpoint in Cotlet and call it from n8n, Make or Zapier on the last day of the month to get one list per customer.

#### Can ChatGPT or Claude make my MaidCentral revenue report match QuickBooks?

Partly. The QuickBooks totals come from QuickBooks, signed in in the same Cloud Browser, or from numbers you paste. With Cotlet, your agent reads last month's income in MaidCentral's Revenue reports, compares it and lists the days and jobs that differ. Nothing changes.

Ask your agent: "Compare MaidCentral income for last month with the totals I paste from QuickBooks and list the days and jobs that differ."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet, with the month as input, and call it from n8n, Make or a script when you close the books.

### Payroll and hours

#### Can ChatGPT or Claude check each cleaner's hours, incentive pay and missing clock events in MaidCentral every pay period?

Yes. With Cotlet, ChatGPT or Claude reads the payroll pages in your signed-in MaidCentral account and lists each cleaner's hours, incentive pay and exceptions for the pay period. It flags jobs with no clock in or out. Nothing changes.

Ask your agent: "List each cleaner's hours, incentive pay and exceptions for the last pay period and flag jobs missing a clock in or out."

As an API endpoint: Yes. Save the payroll check as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to get exceptions per cleaner before you run payroll.

#### Can ChatGPT or Claude run payroll in MaidCentral?

Partly. With Cotlet, your agent checks hours and exceptions in MaidCentral and prepares the numbers. Payroll steps that change data wait until you say yes, and Cotlet does not pay anyone. Paying cleaners stays with you.

Ask your agent: "Prepare the payroll numbers for the last pay period in MaidCentral and list anything that needs a fix. Change nothing."

### Quotes and sales

#### Can ChatGPT or Claude follow up on MaidCentral quotes that did not become jobs?

Yes. With Cotlet, ChatGPT or Claude reads the quotes and leads from the last 14 days in your signed-in MaidCentral account, finds the ones not booked, drafts a follow-up for each and shows the weekly close rate. Nothing is sent until you say yes.

Ask your agent: "Which quotes and leads from the last 14 days were not booked? Draft a follow-up for each and show the weekly close rate."

As an API endpoint: Yes. Save the unbooked list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get it in your inbox.

#### Can ChatGPT or Claude tell me which days I can still sell in MaidCentral?

Yes. MaidCentral's Revenue Production Planning report shows booked hours against capacity. With Cotlet, your agent reads it for the next four weeks and tells you which days still have room and which are full. It only reads.

Ask your agent: "Compare booked hours with the capacity of my teams for the next four weeks and tell me which days I can still sell and which are full."

As an API endpoint: Yes. Save the capacity check as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to post the open days in Slack.

### Customers and scorecards

#### Can ChatGPT or Claude find low scorecards in MaidCentral and draft a reply to each?

Yes. MaidCentral's Scorecard Results report has export options. With Cotlet, ChatGPT or Claude reads last week's scorecards in your signed-in account, lists those below 4 with customer, cleaner and comment and drafts a reply to each. Nothing is sent until you say yes.

Ask your agent: "List scorecards from the last week rated below 4 with the customer, cleaner and comment, and draft a reply to each."

As an API endpoint: Yes. Save the low scorecard list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to alert the office manager.

#### Can ChatGPT or Claude list the recurring customers I am losing in MaidCentral?

Yes. MaidCentral has a Customer counts report. With Cotlet, ChatGPT or Claude reads it in your signed-in account and lists the recurring customers who cancelled or paused this month, with their frequency and last cleaner. It only reads.

Ask your agent: "List recurring customers who cancelled or paused this month, with their frequency and last cleaner."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier to get it by email.

### Schedule and teams

#### Can ChatGPT or Claude check that my teams are routed well to tomorrow's jobs in MaidCentral?

Yes. MaidCentral has a Job schedule and a Schedule efficiency map. With Cotlet, ChatGPT or Claude reads tomorrow's schedule per team in your signed-in account, points out travel gaps and overlaps and suggests which jobs to swap. It changes nothing.

Ask your agent: "Show tomorrow's job schedule per team with travel gaps and overlaps and suggest which jobs to swap. Change nothing."

As an API endpoint: Yes. Save the schedule check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to send the gaps to your dispatcher.

## Questions from MaidCentral users

**Does MaidCentral have an API?**

Yes. MaidCentral has an API for leads, quotes, booking and pricing; an administrator adds an API user under Company, Settings, General, Integrations tab, and Support turns the option on if it is missing; the developer docs are at https://support.maidcentral.com/apidocs/introduction-5 (checked 27 Nov 2026). Cotlet.dev needs no key: it works in your own signed-in MaidCentral account.

**How do I connect MaidCentral to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to MaidCentral once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no MaidCentral API key.

**Is there a way to use Claude with MaidCentral?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own MaidCentral account.

**Is there a MaidCentral MCP server?**

MaidCentral has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own MaidCentral account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does MaidCentral have an API or MCP server I can use for my cleaning business?**

MaidCentral has no official MCP server. An administrator can turn on an API user under Company, Settings, Integrations, and the API covers leads, quotes and booking (checked 27 Nov 2026). Cotlet.dev works in your MaidCentral account in a browser.

**Can ChatGPT or Claude run payroll in MaidCentral?**

It can check hours and exceptions and prepare the numbers. Payroll steps that change data or pay people wait for your approval.

## Find it on

- [MaidCentral on Cotlet.dev](https://cotlet.dev/integrations/mcp/maidcentral?utm_source=github&utm_medium=readme&utm_campaign=maidcentral&utm_content=find)
- [PyPI package maidcentral-mcp](https://pypi.org/project/maidcentral-mcp/)
- [Odel](https://odel.app/modules/cotlet/maidcentral)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/maidcentral/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/maidcentral?utm_source=github&utm_medium=readme&utm_campaign=maidcentral

Start free: https://cotlet.dev/signup?app=maidcentral&utm_source=github&utm_medium=readme&utm_campaign=maidcentral
