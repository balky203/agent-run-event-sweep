# Agent-Run Event Sweep

Find the local events your calendar feeds miss, and get them as drafts you can approve.

I built this for [Long Island Playbook](https://longislandplaybook.com), my family guide for two New York counties. It looks through the places feeds miss, such as libraries, town pages, farms, museums and community calendars. It keeps an event only when the organizer's own page states the date and start time, and the page is about this year.

## Use it

Install the plugin, then name the area you cover. Three ways to ask:

> Run the event sweep for Bergen County, NJ

> Find family events around Ann Arbor, MI for the next two weeks

> Run the event sweep for Asheville, NC, and skip the city library because my site already pulls its calendar

You get one file, `data/candidates/events-<date>.json`, plus a short summary. The summary lists every event it left out and why. Check the drafts and publish the ones you like yourself.

If your site has its own listing format, tell Claude where it is. Otherwise the sweep uses the one in `skills/event-sweep/templates/`.

## What it does and doesn't do

- It searches the web and reads public event pages.
- It writes one file in your project, and runs short local commands to check dates and that the file is valid.
- It never publishes, signs in, emails anyone, submits a form or changes your existing listings.
- The plugin has no server and no tracking, and it sends nothing to me.

## If something looks off

- **Too few events:** name a few towns or venues to check, or widen the dates.
- **An event is missing:** look in the "left out" list first. Most often the page gave no start time.
- **Map points are 0, 0:** that's on purpose. The sweep never guesses a location.

Questions, problems or security reports: hello@agentrunplaybook.com

I write about running the site this way every Tuesday at [The Agent-Run Playbook](https://www.agentrunplaybook.com/), a free newsletter.

Josh

MIT License
