---
layout: post
title: "Dive apps with a built-in dive site list"
date: 2026-12-16 12:00:00 +11:00
type: post
published: true
status: publish
categories: []
tags: []
author-name: Ben Doherty

description: ""
twitter-body: ""
featuredimg:
blyg_id: 01h0sfhpqnf9hps8mxbs0dp9a4
---


This is all still a WIP, both the blog post, and the feature.

## Back story
  
I've been getting [invo](https://github.com/subsurface/subsurface/pulls?q=is%3Apr++involves%3Anotionparallax)[lved](C:\repos\blog\_drafts\dive-apps-with-site-lists.md) with the [Subsurface dive logging software](https://subsurface-divelog.org/) a bit recently. Mostly little things that affect me, and make my life better. (Selfishness leads to altruism it seems.)

There was an oldish issue that suggested that Subsurface add a [Global Dive Site Catalogue](https://github.com/subsurface/subsurface/issues/4589) so that people could see in their app where they could dive near where they were. Because I'm nosey, I got involved, and as usual got more involved than I should have done.

I ended up proposing a system where the site data (coordinates, max depth, and name) all live in Open Street Map (OSM), then every hour a process sucks up OSM's data and puts it into a git repo, then dive logging sites embellish the base data.

```mermaid
flowchart LR
    D[Divers and mappers] --> osm_ds --> A[(OpenStreetMap)]
    D --> osm_edit --> A
    A -->|scheduled query| B[(osm-dive-data, a git repo)]
    B --> C[Subsurface] --> |sends people to|osm_ds
    B --> E[Another dive app] --> |sends people to|osm_ds
    B --> F[Any other dive app]
    C -.- G[your own notes, dives]
    E -.- H[descriptions, photos, ratings]
    osm_ds[OSM Divespot]
    osm_edit[Any OSM editor]
```

## How it works

It's made of a few pieces:

### Open Street Map (OSM)
OSM is an a mapping platform that is maintained by their community. People there are map nerds, they really care about the data, what it means, and how it's represented. So they love to get into complex discussions about the best way to describe things in the world. Which is perfect, because the places we go diving are in the world.

It already has [tags for dive sites](https://wiki.openstreetmap.org/wiki/Tag:sport%3Dscuba_diving) (although I'm suggesting a [very slight tweak to them](https://wiki.openstreetmap.org/wiki/Talk:Tag:sport%3Dscuba_diving#Distinguishing_dive_areas,_entry_points_and_underwater_features)). It also has an open licence (ODbL) so the data can be reused freely. It even has an edit history and a bunch of editing tools to get the map to match the world, and to settle disputes about how the world really is. Most importantly it has stable-ish IDs so that other tools/apps/sites can reference it[^ont].

[^ont]: the ontology question: is "the dive site" the lake, the pier, or the sunken plane? [Wiki](https://wiki.openstreetmap.org/wiki/Talk:Tag:sport%3Dscuba_diving#Distinguishing_dive_areas,_entry_points_and_underwater_features), [forum](https://community.openstreetmap.org/t/dive-sites-telling-the-site-the-entry-and-the-things-divers-visit-underwater-apart/151208). For example: [Kreidesee](https://www.openstreetmap.org/#map=16/53.6988/9.1320), 58 dive features, and no dive tag on the lake itself, vs [Little Blue Lake](https://www.openstreetmap.org/search?query=little+blue+lake&zoom=10&minlon=139.76806640625003&minlat=-38.245730236135316&maxlon=141.35284423828128&maxlat=-37.36360851770405#map=19/-37.927738/140.679692&layers=PND) which has an access point ([the pier](https://www.openstreetmap.org/node/14462580053)) and a dive area ([the lake boundary](https://www.openstreetmap.org/way/96196597)), and once someone maps where the car is, that could go in as an _attraction_.

![Dive sites from OpenStreetMap around Dahab, in Subsurface]({{ site.baseurl }}/assets/26/12/osm-dives-subsurface-dahab.png)

Dive sites from OpenStreetMap around Dahab, displayed in Subsurface through a prototype of the map UI

### OSM-dive-data

This is a really simple [repo](https://github.com/notionparallax/osm-dive-data) that has a GitHub action that pulls the dive related data from OSM using their Overpass tool. It has a [map](https://notionparallax.github.io/osm-dive-data/) for sanity checking, but the important part is [the data](https://github.com/notionparallax/osm-dive-data/tree/data). That's a GeoJSON file with one site per line. Every time there's a change when the action runs, it s commits the change. So when a client wants an update they only have to pull those new changes. That makes it super light on data when you're out and about, and it means that no data about where you're diving gets sent to a server. It also works offline when you're in the jungle or on a boat.

![Every dive site in the extract]({{ site.baseurl }}/assets/26/12/osm-dives-extract-map.png)

As of 15 December there are 4,336 sites in there.

### OSM-divespot

This is another [repo](https://github.com/notionparallax/osm-divespot) that runs a [tool](https://notionparallax.github.io/osm-divespot/) that adds and edits dive sites. When you zoom into where you want to add a site it guides you so that you make a good quality contribution, starting with checking if there's already a site nearby that you should be editing instead of duplicating it.

Somehow it's ended up being another one of my sites that don't have a server. You authenticate with your OSM account and the [edits](https://resultmaps.neis-one.org/osm-changesets?comment=osmdivespot) go in.

The main reason for it existing is that it can take site data through URL params, and so any dive log can send the user there with a simple link, something like this:

```txt
https://notionparallax.github.io/osm-divespot/?lat=-33.7181&lon=151.3240&name=SS%20Duckenfield&depth=18&date=2026-11-30
```

That [link](https://notionparallax.github.io/osm-divespot/?lat=-33.7181&amp;lon=151.3240&amp;name=SS%20Duckenfield&amp;depth=18&amp;date=2026-11-30), so if you've actually dived the SS Duckenfield wreck (I haven't) you can add some more data to it.

![Placing the pin]({{ site.baseurl }}/assets/26/12/osm-dives-divespot-place.png)

![Checking the exact tags before saving]({{ site.baseurl }}/assets/26/12/osm-dives-divespot-check-and-save.png)

Neither OSM-divespot or OSM-dive-data has any graphic design work at all done on them yet, so if you hate how they look, let the hate flow through you and turn it it into a design proposal please!

### Showing them in Subsurface

This idea started as a Subsurface PR ([#5184](https://github.com/subsurface/subsurface/pull/5184)), so all the examples are shown in Subsurface. Hopefully it'll be the first app to get this going too. They've got a large and active user base, so hopefully this will help them, and they'll be enthusiastic about adding sites.

![The world, in Subsurface]({{ site.baseurl }}/assets/26/12/osm-dives-subsurface-world.png)

![Sydney, in Subsurface]({{ site.baseurl }}/assets/26/12/osm-dives-subsurface-sydney.png)

Flags are my sites, the blue dots are from OSM.

![Hovering over sites at Hemmoor (Kreidesee)]({{ site.baseurl }}/assets/26/12/osm-dives-subsurface-hemmoor-hover.gif)  
  
Just to reiterate, this is a source of dive site data, so anyone can query it to to form the basis of a list of dive sites. If someone feels that sites should have a new piece of metadata, they can propose it, and make it happen, then everyone has it, and each app can choose to pass it on to it's users or not.

### Where to next

This whole thing is a draft PR. So there's a long way to go, but if it gets enough buy in, I'll finish building it, and then hopefully you'll be able to use it wherever you find your dive sites. Lobby your app maker to plug into this data source!

These images show mock-ups, not working code[^mock]

[^mock]: That's not _strictly_ true, Claude makes it easier to build semi working prototypes than to do it in Illustrator. These images are from a cloned, UI only, mock-up of subsurface.

![Mock-up: site suggestions while logging a dive]({{ site.baseurl }}/assets/26/12/osm-dives-mockup-logging-a-dive.png)

![Mock-up: a site linked to OpenStreetMap]({{ site.baseurl }}/assets/26/12/osm-dives-mockup-linked-site.png)

![Mock-up: one of your own sites, with possible matches]({{ site.baseurl }}/assets/26/12/osm-dives-mockup-unlinked-site.png)

## The node ID is the key

- location and name live in OSM, embellishments live in the app
- e.g. [node/429831145](https://www.openstreetmap.org/node/429831145) is the SS Duckenfield, whichever app you're in
- an app can disappear without taking the list with it: scuba-sites.com is read-only, and its Subsurface export ends on 31 December 2026
- ids can change, so apps should keep their own copy of the name and position

## How it got here

- 8 September 2025: [the original request](https://github.com/subsurface/subsurface/issues/4589)
- January 2026: [privacy, and why Subsurface won't run a site-sharing website](https://github.com/subsurface/subsurface/issues/4589#issuecomment-3775693516)
- 22 November: [my first go at the awkward details](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7074868474)
- 30 November: [the architecture options](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7267891813), then [what I'd do: OSM plus git](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7270930600)
- 1 December: [Rainer offers the dive-sites.net data](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7319291834), [Michael likes the OSM idea](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7326286428)
- 2 December: [the extract, and how it compares with dive-sites.net](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7331721782)
- 3 December: [OSM-divespot and the draft PR](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7366556695)
- 4 December: [the case for an API and an algorithm instead](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7425645069)
- 9 December: [asking the OSM forum about tagging](https://community.openstreetmap.org/t/dive-sites-telling-the-site-the-entry-and-the-things-divers-visit-underwater-apart/151208)
- 13 December: [progress, and why not OpenDiveMap](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7664865464)
- 15 December: [file or API, side by side](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7719327180)
- 16 December: [asking Divelogs and Divegrade if they'd build on the node ID](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7761067726)

## What's not solved

- it's thin: ≈4,300 sites, against the 60,000+ logged on [dive-sites.net](https://dive-sites.net/) (Rainer, who runs it, [says many of those are wrong](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7319291834))
- OSM never forgets, so secret wrecks and private land should stay off it
- nearly all the new sites so far are mine
- tagging isn't settled

## More than 100 apps

- [110 apps and websites with a site list]({% post_url 2026-12-17-dive-apps-site-list %}), at least 87 of them released in 2026, at least 19 in November alone
- [xkcd 927](https://xkcd.com/927/)
- 71 of the 110 don't say where their sites came from
- a dozen or so already use OSM data. How many send fixes back?
- [Dive Vibe](https://divevibe.io): [its data repo](https://github.com/jbunderwater/dive-vibe-community), and the [ScubaBoard thread](https://scubaboard.com/community/threads/i-open-sourced-a-database-of-2-800-dive-sites-across-122-destinations-free-for-everyone.667171/) where people correct it, [my post there](https://scubaboard.com/community/threads/i-open-sourced-a-database-of-2-800-dive-sites-across-122-destinations-free-for-everyone.667171/post-10869020)

## Where those tokens could have gone

- a few really great dive logs, instead of 110 new ones
- open source ones that would take the help: [Subsurface](https://github.com/subsurface/subsurface), [Submersion](https://submersion.app), [OpenDiving](https://opendiving.app)
- why starting a new one is easier than joining an old one
- the cost to maintainers of AI-written contributions: [Dirk's rant](https://github.com/subsurface/subsurface/issues/5205#issuecomment-7711202529)
- the code for my tools and the Subsurface PR was written with Claude Code too

a hundred logbooks is fine but a hundred lists of the same reefs isn't

### Other people on this

Closest to the point:

- [How AI Is Changing Open Source](https://enblog.eischmann.cz/2026/07/23/how-ai-is-changing-open-source/) (Jiří Eischmann, July 2026): dozens of vibe-coded forks of the MeshCore radio firmware, many abandoned within months. "once you have your own implementation, why would you contribute improvements back to a shared open-source project?"
- [The Great Snowflaking](https://andrewbaker.ninja/2026/09/12/the-great-snowflaking-how-ai-could-break-the-open-source-model-and-force-github-to-reinvent-itself/) (Andrew Baker, September 2026): why spend two hours evaluating five similar projects when you could "generate a sixth" in ten minutes? Long and speculative.
- [A Hacker News comment by m000](https://news.ycombinator.com/item?id=46765783) (January 2026): predicts "10 different vibe-coded packages for the same thing" and abandonment, "made it in a weekend and left it to rot"

The numbers:

- App Store: ≈560,000 new apps in the first half of 2026, roughly double the year before, while downloads rose 2%. Sensor Tower estimates, [reported second-hand](https://www.appetiteui.com/blog/app-store-vibe-coding-statistics). Nobody knows how many were made with AI.
- [Vibe Coding Kills Open Source](https://arxiv.org/abs/2601.15494) (Koren et al., January 2026): a theoretical model of maintainers losing income. The abstract doesn't mention duplicate apps.

Why people don't just join in:

- [AI Slopageddon and the OSS Maintainers](https://redmonk.com/kholterhoff/2026/02/03/ai-slopageddon-and-the-oss-maintainers/) (RedMonk, February 2026): Ghostty, tldraw and curl restricting what they accept from outsiders

The other side:

- [Home-Cooked Software](https://maggieappleton.com/home-cooked-software) (Maggie Appleton, 2024): lots of small apps made for people you know is a good thing
- [antirez](https://news.ycombinator.com/item?id=46766385) (creator of Redis): expects plenty of throwaway projects, but thinks the foundations will stay collaborative

## What I'd like people to do

- add a site you know
- if you're building an app: read the extract, key on the node ID, send fixes to OSM
- [join in on the issue](https://github.com/subsurface/subsurface/issues/4589)

## What they look like

The first screenshot of 107 of the [110 apps]({% post_url 2026-12-17-dive-apps-site-list %}), numbered as in the list. They come from the App Store where there's an iPhone app, and otherwise from the website on a phone. The other three are missing: ScubaDooba blocks automated browsers, and OpenDive Atlas and DiveCohorts weren't working on 23 December 2026. Tap a sheet to see it full size.

[![Screenshots of apps 1 to 56]({{ site.baseurl }}/assets/26/12/dive-apps-contact-sheet-1.webp)]({{ site.baseurl }}/assets/26/12/dive-apps-contact-sheet-1.webp)

[![Screenshots of apps 57 to 110]({{ site.baseurl }}/assets/26/12/dive-apps-contact-sheet-2.webp)]({{ site.baseurl }}/assets/26/12/dive-apps-contact-sheet-2.webp)

