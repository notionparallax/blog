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

- 109 apps and websites with a site list, at least 87 of them released in 2026, at least 19 in November alone
- [xkcd 927](https://xkcd.com/927/)
- 71 of the 109 don't say where their sites came from
- a dozen or so already use OSM data. How many send fixes back?
- [Dive Vibe](https://divevibe.io): [its data repo](https://github.com/jbunderwater/dive-vibe-community), and the [ScubaBoard thread](https://scubaboard.com/community/threads/i-open-sourced-a-database-of-2-800-dive-sites-across-122-destinations-free-for-everyone.667171/) where people correct it, [my post there](https://scubaboard.com/community/threads/i-open-sourced-a-database-of-2-800-dive-sites-across-122-destinations-free-for-everyone.667171/post-10869020)

## Where those tokens could have gone

- a few really great dive logs, instead of 109 new ones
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

---

## App List

109 apps and websites, compiled 16 and 17 December 2026 from ScubaBoard, the App Store, GitHub and web searches. Apps from dive computer manufacturers and wreck-only databases are left out.

- **Released:** App Store first release, or the date of the forum post or GitHub repo (marked \*). "After" means it launched some time after that month, usually the month its web address was registered. "By" means it was already online.
- **Sites claimed:** the developers' own figures, not tested. "–" means no count was given.
- **Source of sites:** "–" means nothing stated was found. OSM is OpenStreetMap.
- **Open source:** "–" means no sign of it was found, not that the app is confirmed closed.
- **Platforms:** Android is listed only where there was evidence of it, so some will be missing.

The list is probably incomplete, especially for Android-only and web-only apps.

| # | App | Released | Sites claimed | Area | Source of sites | Open source | Platforms | Found via |
|---|---|---|---|---|---|---|---|---|
| 1 | [Thermocline](https://scubaboard.com/community/threads/thermocline-a-dive-log-for-iphone-and-mac-testflight-beta.671837/) | Nov 2026\* | 73,000+ (with wrecks) | World | Partly OSM ([≈13,700 sites published](https://github.com/616fun/thermocline-site-data)) | OSM data only | iOS, Mac (beta) | ScubaBoard |
| 2 | [DiveSight](https://divesight.ai) | Jun 2026 | 28,000+ | World | – | – | iOS, Android, web | ScubaBoard |
| 3 | [Fin](https://divewithfin.com) | Aug 2026 | 27,000+ | World | Public directories, OSM, NOAA | – | iOS, Android | App Store |
| 4 | [Scubaspot](https://scubaspot.co) | Jan 2026 | 21,508 | World | AI-created dataset, plus users | – | iOS, Android | ScubaBoard |
| 5 | [Submersion](https://submersion.app) | Mar 2026 | 20,999 | World | OSM, wreck and reef registers, Wikidata | Yes (GPL-3.0) | iOS, Android, Mac, Windows, Linux | ScubaBoard |
| 6 | [DiveHub - LogBook](https://apps.apple.com/app/id6804405374) | Nov 2026 | 20,000+ | World | – | – | iOS | App Store |
| 7 | [Diveryo](https://diveryo.com) | Aug 2026 | 20,000+ | World | – | – | iOS, Android | Web search |
| 8 | [Divearoo](https://divearoo.com/map) | By Dec 2024 | 20,000+ | World | – | – | Web | Web search |
| 9 | [Into the Blue](https://apps.apple.com/app/id6761263744) | May 2026 | 15,000+ | World | – | – | iOS | App Store |
| 10 | [Divemap (De Roo)](https://divemap.be) | Oct 2026 | 14,600+ | World | – | – | iOS | App Store |
| 11 | [SeaLog](https://sealog.life) | Aug 2026 | 14,308 on website; "nearly 5,000" in store | World | – | – | iOS, Android | App Store |
| 12 | [My Dive Locker](https://www.mydivelocker.com) | Aug 2026 | 14,000+ | World | – | – | iOS, Android | App Store |
| 13 | [Divegrade](https://divegrade.com) | After Nov 2026 | 13,101 | World | – | – | Web | GitHub |
| 14 | [Super Dive Log](https://divelogandplanner.com) | Sep 2026 | 13,000+ | World | – | – | iOS | App Store |
| 15 | [Below](https://below.app) | Mar 2026 | 12,218 | World | – | – | iOS | Web search |
| 16 | [DiveDiveDive](https://divedivedive.io) | Nov 2026 | 11,000+ | World | – | – | iOS | App Store |
| 17 | [Underwater Atlas](https://underwateratlas.com/directory/) | After Mar 2026 | 10,357 | World | – | – | Web | Web search |
| 18 | [Divemates](https://divemates.app) | Aug 2026 | 10,000+ | World | "Multiple open and licensed sources" | – | iOS, Android | Web search |
| 19 | [WikiBubbles](https://wikibubbles.com) | Aug 2025 | 10,000+ | World | – | – | iOS, web | Web search |
| 20 | [Currents](https://www.trycurrents.app) | Jul 2024 | 10,000+ | World | – | Some components | iOS | Web search |
| 21 | [DIVR](https://divr-connect.com) | Aug 2026 | Nearly 10,000 | World | – | – | iOS, Android, web | ScubaBoard |
| 22 | [Dive log (Diver.Today)](https://diver.today) | Nov 2026 | 9,000 | World | – | – | iOS, Mac | ScubaBoard |
| 23 | [DuikRadar](https://duikradar.nl/en/) | Oct 2026 | 8,000+ | World | OSM, plus its own | – | iOS, Android | App Store |
| 24 | [Dive Monkey](https://tersacore.com/divemonkey) | Nov 2026 | 7,000+ | World | – | – | iOS, Android | App Store |
| 25 | [Unnamed beta](https://scubaboard.com/community/threads/looking-for-beta-testers.664570/) | Nov 2025\* | 7,000+ | Not stated | – | – | Web | ScubaBoard |
| 26 | [Divers Atlas](https://diversatlas.org) | Jun 2026 | 6,600+ | World | Divers; "no AI" | – | iOS, Android, web | ScubaBoard |
| 27 | [Bloo](https://www.divebloo.com) | Apr 2026 | 6,500+ | World | – | – | iOS | ScubaBoard |
| 28 | [Kdiver](https://kdiver.com) | Sep 2026 | 6,100+ | World | – | – | iOS, Android | Web search |
| 29 | [PickADive](https://pickadive.com/app) | Aug 2026 | 4,800+ | World | Includes OSM, Wikidata, NOAA | – | iOS, web | App Store |
| 30 | [Dive Vibe](https://divevibe.io) | Mar 2026\* | 3,900+ | World | OSM, contributors, AI research | Says yes; [data repo](https://github.com/jbunderwater/dive-vibe-community) is public | Web | ScubaBoard |
| 31 | [DIVEROUT](https://diverout.com/en/dive-sites) | Mar 2024 | 3,675 | World | – | – | iOS, web | Web search |
| 32 | [Open Dive Maps](https://github.com/jjwallace/open-dive-maps) | Dec 2026\* | ≈3,360 | World | OSM | Code public; no licence detected | Web | GitHub |
| 33 | [dive-sites-open](https://github.com/AndreiC79/dive-sites-open) | Oct 2026\* | 3,311 | World | OSM, Wikidata | Data is ODbL | Dataset | GitHub |
| 34 | [OpenDiveMap](https://opendivemap.com) | After Feb 2026 | 3,123 | World | Says divers; [nearly all of it matches SSI's guide](https://github.com/subsurface/subsurface/issues/4589#issuecomment-7664865464) | Says yes; data is ODbL | Web | Web search |
| 35 | [Scuba Guide](https://scuba.guide/data-sources) | After Sep 2026 | 2,987, plus 3,288 basic listings | World | Official and public sources, AI-assisted research; basic listings from OSM and mooring lists | – | Web | Web search |
| 36 | [Marla Blue](https://apps.apple.com/app/id6673897108) | Dec 2025 | 1,500+ | 6 countries/regions | – | – | iOS | App Store |
| 37 | [Be Underwater](https://www.beunderwater.com) | Apr 2026 | 1,400+ | World | – | – | iOS | App Store |
| 38 | [SemoSea](https://www.semosea.com) | Oct 2026 | 1,000+ | World | Credits OSM, perhaps only for the map | – | iOS, Android | App Store |
| 39 | [Diveity](https://diveity.com/dive-spots) | After Dec 2024 | 836 | 20 countries | – | – | Web | Web search |
| 40 | [Dive Odyssea](https://apps.apple.com/app/id6755657136) | Oct 2026 | 650+ | 11 countries | – | – | iOS | App Store |
| 41 | [DiveCodex](https://divecodex.com) | Jun 2026\* | No total; Spain 311 | Several countries | Author says they check it | – | Web | ScubaBoard |
| 42 | [ScubaBook](https://www.scubabook.app) | Dec 2026 | 250+ | 32 countries | "Catalog with sources" | – | iOS, Android | App Store |
| 43 | [OpenDive Atlas](https://opendiveatlas.org) | Oct 2026\* | 200+ | World | Starter list, plus divers; checked by AI and moderators | Yes (MIT) | Web | GitHub |
| 44 | [DivePal](https://divepal.app) | Apr 2024\* | 244 now; 9,000+ in 2024 | Turkey now | – | – | iOS | ScubaBoard |
| 45 | [Where2Dive](https://where2dive.pages.dev/about) | Mar 2026 | 182 | 10 regions | "Open data" and community | – | iOS, web | Web search |
| 46 | [THALIVUE](https://apps.apple.com/app/id6818677666) | Oct 2026 | 120 | Not stated | – | – | iOS | App Store |
| 47 | [ScubaAtlas](https://scubaatlas.cc/sites) | After Feb 2026 | 116 | World | – | – | Web | Web search |
| 48 | [SharkPoint](https://sharkpoint.app) | Nov 2026 | Thousands | World | Includes OpenDiveMap | – | iOS, Android | App Store |
| 49 | [Divevia](https://apps.apple.com/app/id6775374630) | Jun 2026 | Thousands | World | – | – | iOS | App Store |
| 50 | [CURRENTly](https://www.divecurrently.com) | Jun 2026 | Thousands | World | – | – | iOS, Android | Web search |
| 51 | [Blue Trails](https://bluetrails.eu) | May 2026 | Thousands | Not stated | – | – | iOS, Android | App Store |
| 52 | [Dive Archive](https://apps.apple.com/app/id6804485826) | Sep 2026 | Thousands | World | Unnamed "open-source directory" | – | iOS | App Store |
| 53 | [theDiveGlobe](https://www.thediveglobe.com) | After Sep 2025 | Thousands | World | – | – | Web | Web search |
| 54 | [Divé Go](https://divego.app) | Oct 2026 | Hundreds | World | – | – | iOS, Android | App Store |
| 55 | [Diveology](https://diveology.com.au) | Nov 2026 | – | World | – | – | iOS | App Store |
| 56 | [Into the Deep](https://apps.apple.com/app/id6832270518) | Nov 2026 | – | World | – | – | iOS | App Store |
| 57 | [Nautilus DiveKit](https://apps.apple.com/app/id6811002242) | Nov 2026 | – | Not stated | – | – | iOS | App Store |
| 58 | [Divefolio](https://divefolio.pages.dev/en/licenses) | Nov 2026 | – | Not stated | OSM | – | iOS | App Store |
| 59 | [DivePass](https://divepass.app) | Nov 2026 | – | Selected destinations | – | – | iOS | App Store |
| 60 | [Scuba Sync](https://scuba-sync.com) | Dec 2026 | – | World | – | – | iOS, Android | App Store |
| 61 | [Dive Explorer](https://apps.apple.com/app/id6760249731) | Jul 2026 | – | World | – | – | iOS | App Store |
| 62 | [DiveHub (Kamushkin)](https://dive-hub.ru) | May 2026 | – | World | – | – | iOS | App Store |
| 63 | [Anemone](https://getanemone.com) | May 2026 | – | World | Users can add to it | – | iOS | App Store |
| 64 | [Dive Journey](https://www.divejourney.net) | Dec 2025 | – | World | – | – | iOS | Web search |
| 65 | [Bommie](https://www.bommie.app/about) | Aug 2026 | – | World | – | – | iOS | App Store |
| 66 | [Divey](https://apps.apple.com/app/id6803098690) | Sep 2026 | – | World | "Curated" | – | iOS | App Store |
| 67 | [MyDivingSites](https://www.mydivingsites.com) | Nov 2026 | – | Not stated | Divers, reviewed by editors | – | iOS, Android | Web search |
| 68 | [DiveToolbox](https://divetoolbox.com) | Apr 2026 | – | World | Divers | – | iOS, Android | App Store |
| 69 | [divemap](https://play.google.com/store/apps/details?id=gr.divemap.twa) | Unknown | – | World | "Community-verified" | – | Android | Web search |
| 70 | [Scubbl](https://scubbl.com/en) | Jun 2026\* | "A large number" | World | Starting data unknown; users correct it | – | Android; iOS per the post | ScubaBoard |
| 71 | [OpenDiving](https://opendiving.app) | Jun 2025\* | – | World | OSM, Wikidata, divers | Yes (AGPL-3.0) | Web | GitHub |
| 72 | [Scuba-Go](https://github.com/OmarOzalp/scubago) | Sep 2026\* | – | World | – | Yes (MIT) | Web | GitHub |
| 73 | [DiveAtlas.site](https://diveatlas.site) | Sep 2026\* | – | World | Operators, parks, directories, some OSM | Code public; non-standard licence | Web | GitHub |
| 74 | [Dive Buddy](https://apps.apple.com/app/id6749588500) | Aug 2025 | – | World | – | – | iOS | App Store |
| 75 | [DiveBuddies](https://apps.apple.com/app/id6739330868) | Jun 2025 | – | World | – | – | iOS | App Store |
| 76 | [Scuba Hub](https://apps.apple.com/app/id6840178153) | Dec 2026 | – | Not stated | – | – | iOS | App Store |
| 77 | [ISC Diver](https://apps.apple.com/app/id6772054932) | Jul 2026 | – | World | – | – | iOS | App Store |
| 78 | [DiveBuddy](https://apps.apple.com/app/id6754206325) | Jul 2026 | – | Not stated | "Community-maintained" | – | iOS | App Store |
| 79 | [Divenote](https://apps.apple.com/app/id6759113368) | Feb 2026 | – | Not stated | – | – | iOS | App Store |
| 80 | [Loggerhead](https://apps.apple.com/app/id6817492189) | Nov 2026 | – | Selected destinations | – | – | iOS | App Store |
| 81 | [Global Dive Sphere](https://apps.apple.com/app/id6742438583) | Aug 2025 | – | World | – | – | iOS | App Store |
| 82 | [Divy](https://apps.apple.com/app/id6826641030) | Nov 2026 | – | World | – | – | iOS | App Store |
| 83 | [Reef Friend](https://apps.apple.com/app/id6832263652) | Nov 2026 | – | World | – | – | iOS | App Store |
| 84 | [ScubaBuddy](https://apps.apple.com/app/id6753926515) | Oct 2025 | – | World | – | – | iOS | App Store |
| 85 | [Caveradar](https://apps.apple.com/app/id6761065504) | May 2026 | – | Not stated (caves) | – | – | iOS | App Store |
| 86 | [apnia](https://apps.apple.com/app/id6779599095) | Aug 2026 | – | Not stated (freediving) | – | – | iOS | App Store |
| 87 | [Dive Map (route planner)](https://apps.apple.com/app/id6465683856) | Jul 2025 | – | Several countries | – | – | iOS | Web search |
| 88 | [DiveCohorts](https://www.divecohorts.com/) | After Jan 2025 | – | World | Divers; took over the public sites from scuba-sites.com | – | Web | GitHub |
| 89 | [ReefGo](https://reefgo.app) | Nov 2026 | 9,000+ (with reefs and rigs) | US coastal states | State programs | – | iOS | App Store |
| 90 | [Dive Sites Australia](https://divesites.com.au/) | By Sep 2026 | 2,855 | Australia | Operators, government and heritage records, [other dive guides](https://divesites.com.au/about) | – | Web | Direct |
| 91 | [NEDS](https://apps.apple.com/app/id6823422255) | Nov 2026 | 300 | New England | – | – | iOS | App Store |
| 92 | [AquaExposure](https://www.aquaexposure.com/en/outils/comparateur-sites-plongee) | After Apr 2025 | 195 | Belgium, France, Switzerland, Monaco | Official sites, cross-checked; users can suggest more | – | Web | Web search |
| 93 | [Diverie](https://diverie.com/en/) | Aug 2026 | 180 | Japan | – | – | iOS, Android | App Store |
| 94 | [TurkeyScuba](https://turkeyscuba.com/en) | Oct 2026 | 150+ | Turkey | – | – | iOS, Android | App Store |
| 95 | [Explore Diving 探索潛水](https://explorediving.org/) | Dec 2025 | 90+ | Taiwan | – | – | iOS, Android | Web search |
| 96 | [SpearIQ](https://apps.apple.com/app/id6793681823) | Jul 2026 | 53 | California | – | – | iOS | App Store |
| 97 | [DiveSlate](https://diveslate.com) | Apr 2026 | 50+ | Florida | – | – | iOS, Android | App Store |
| 98 | [Maui Dive Guide](https://www.mauidiveguide.com) | Feb 2026 | 50+ | Maui | – | – | iOS, Android | App Store |
| 99 | [CDC](https://ezovr.com/apps/cdc/) | Oct 2026 | 40, plus 18 wrecks | Cyprus | "Open sources and our own research" | – | iOS, Android | App Store |
| 100 | [Dive in Ireland](https://apps.apple.com/app/id6755295864) | Nov 2025 | 18 | Ireland | Hand-picked | – | iOS | App Store |
| 101 | [AquaLink](https://aqualink.ae) | Dec 2026 | 13 | UAE, Musandam | – | – | iOS | App Store |
| 102 | [SurgeCast](https://surgecast.app) | Oct 2026 | 13 | Monterey area | Entry points checked against OSM | – | iOS, Android | App Store |
| 103 | [DiveTopo](https://divetopo.com) | Jul 2026\* | – | France | Public seabed and aerial survey data | Yes (MIT) | Web | GitHub |
| 104 | [KeepDiving UAE](https://apps.apple.com/app/id6839084372) | Nov 2026 | – | UAE | – | – | iOS | App Store |
| 105 | [Salt Signal](https://apps.apple.com/app/id6767114140) | Jul 2026 | – | NSW | – | – | iOS | App Store |
| 106 | [SIAMDIVE](https://apps.apple.com/app/id6787005046) | Jul 2026 | – | Not stated | – | – | iOS | App Store |
| 107 | [Alon PH](https://apps.apple.com/app/id6807049480) | Sep 2026 | – | Philippines | – | – | iOS | App Store |
| 108 | [Freedive Pinas](https://apps.apple.com/app/id6825624902) | Nov 2026 | – | Philippines | – | – | iOS | App Store |
| 109 | [FreedivingPh](https://apps.apple.com/app/id6776502250) | Jun 2026 | – | Philippines | – | – | iOS | App Store |
