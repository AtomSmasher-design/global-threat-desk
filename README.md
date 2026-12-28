# Global Threat Desk: UK emergency preparedness and live warnings

A free, single-file emergency and major-incident desk for the UK. One HTML file of about 1.5 MB. Open it in any browser. The plans and checklists work with or without a signal; the live sections update while you are online.

**[Open it in your browser now](https://atomsmasher-design.github.io/global-threat-desk/Global_Threat_Desk_UK_Emergency_PREP_v3.27.3.html)**: works on phones, nothing to install.

**[Download v3.27.3](https://github.com/AtomSmasher-design/global-threat-desk/raw/main/Global_Threat_Desk_UK_Emergency_PREP_v3.27.3.html)** (1.5 MB, SHA-256 below)

**[Android app v3.27.3](https://github.com/AtomSmasher-design/global-threat-desk/raw/main/Global_Threat_Desk_UK_Emergency_PREP_v3.27.3.apk)** (0.6 MB, Android 8 or later, see below)

## What it covers

- **Major incidents:** cyber attacks, attacks on and failures of infrastructure (power, water, transport, undersea cables), big IT outages (Microsoft, AWS, Google, Cloudflare) and major earthquakes and disasters. The front page lists major incidents only; the live wire keeps to the same subjects, with no politics, sport or general news. 56 dated dossiers with evidence grades sit alongside it.
- **UK warnings in one place:** Met Office weather warnings for every hazard (wind, rain, thunder, snow and ice, fog, heat), UKHSA cold- and heat-health alerts for England, a cold spell check for Wales, Scotland and Northern Ireland, flood warnings for England, Wales and Scotland, GOV.UK emergency alerts, the GB electricity grid, and a 48-hour forecast for your area. It says plainly when nothing is in force.
- **Live power cut map:** power cuts reported across the UK right now, by area, with how many homes are off and when power is expected back. Check a postcode without it leaving your device. Covers six of the seven UK electricity networks. Electricity North West shares its live list with registered users only, so its area is greyed out and linked.
- **Blackout plan:** what to do in the first hour, the first day and the first three days, with a printable plan.
- **Water:** how much to store for your household, plus frozen and burst pipes and the 24-hour emergency line for every UK water company.
- **Food:** a 7-day hot-food menu cooked on a camping stove, with a shopping list, gas cartridge count, calories and protein worked out for your household.
- **Heat, medical, hygiene, power, documents and contacts:** checklists that work out quantities for your household and how many days you choose.
- **UK emergency numbers:** 999 and 112, 111, power cut 105 (Northern Ireland 03457 643 643), gas 0800 111 999 (Northern Ireland 0800 002 001), and Floodline.

## How to use it

1. Download `Global_Threat_Desk_UK_Emergency_PREP_v3.27.3.html` with the link at the top of this page.
2. Open it in your browser (Chrome, Firefox, Safari or Edge). No installation and no account are needed.
   On a phone, if it opens as a page of code, it has opened in a text viewer: use the **Open it in your browser now** link above instead.
3. Keep a copy on your phone, on a USB stick, and print the survival pack.

## Android app

The APK holds the same v3.27.3 page as the HTML file, with its own home-screen icon. Plans and checklists work without a signal.

- **Install:** download the APK, open it and allow your browser to install apps when Android asks. It is not on the Play Store, so Android will warn you first. Use the HTML version if you would rather not.
- **Permissions:** internet and network status for the live sections. Approximate location is asked for only if you press "Use my location" for the forecast, and you can refuse.
- **Your data:** stays in the app and is left out of Android's cloud backup. Uninstalling the app deletes it, so export a backup from My desk first.
- The app and the browser version keep separate data. Use Export backup and Import backup to move your plan between them.

## Privacy

There are no adverts, no tracking and no account. Your plan, kit list and saved reports stay in your own browser; use the export button to back them up.

The live sections read public feeds from your browser: official sources (Met Office, Environment Agency, Natural Resources Wales, SEPA, UKHSA, GOV.UK, Elexon, the electricity network companies, CISA, NCSC, USGS, GDACS, NASA), Open-Meteo for forecasts, news publishers and their Bluesky accounts, a public file on GitHub for SP Energy Networks, and, for sites a browser cannot read directly, public relay services. Those services see an ordinary web request from your connection. A postcode you check on the power cut map is looked up on your device and never sent. A forecast place you type is cut to a town or the first half of a postcode and is kept only on your device. Until you choose a place, the forecast shows Cardiff as an example. You can switch relays or any source off in Live wire settings, and the offline tools keep working without them.

## What's new in v3.27.3

**More of the UK**

- **North Wales, Merseyside, Cheshire, and central and southern Scotland are now on the power cut map.** That makes six of the seven UK networks, and all of Wales. SP Energy Networks leaves out cuts affecting fewer than 5 customers, and the desk says so.
- **South Wales, the Midlands and the South West have more ways in.** They relied on one relay, and failing news feeds could put it on hold. Official checks no longer obey that hold, and there is a last-resort route that needs no relay. The same fix covers the Met Office, GOV.UK alerts and flood pages.

**"No power cuts" now needs proof**

- Every network's list must show when it was made. Lists that are old, undated, dated in the future, empty or incomplete show as not reached. The limit is 30 minutes, or 45 for SP Energy Networks and the last-resort route. An all-clear is withdrawn if its list goes out of date while you are looking at it. SSEN's empty list is the one exception, because its reply carries its own time.
- A cut listed without a postcode is no longer missed. The desk says it cannot be certain, and why.
- In a very large power cut, every postcode counts. Before, only the first 600 in each cut were kept.
- The postcode check now mentions planned work.
- A security page or error message sent in place of data now counts as a refusal, so the backup route is used.
- Northern Powergrid is judged by when its list was loaded, not by its newest fault, so a quiet night should not make it look out of date.

## What's new in v3.27.1

- **Power cuts for the Midlands, South Wales and the South West are back.** National Grid's live database stopped updating on 25 December. The desk refused the old list and showed those areas as not reached. It now reads National Grid's live file instead whenever the database falls behind.
- **A backup route for every network on the map.** If Northern Powergrid, UK Power Networks or NIE Networks refuses the request or does not answer, the desk asks for the same public list through a relay.
- **A second full relay (cors.dev)** for the UK warnings, live wire and power cuts, for when the main one is down. If you set your own relay list, it is left as it was.

## What's new in v3.27

**New**

- **Live power cut map** in the Blackout tab, with a one-line summary on the Brief. See cuts across the UK by area, how many homes are off and when power is expected back. Type a postcode to see whether a cut is reported there, or how far away the nearest one is. The lookup happens on your device.
- **Cold spells across the whole UK.** Official cold-health alerts cover England only, so the desk also checks the forecast at 21 towns and cities in Wales, Scotland and Northern Ireland, and tells you when two or more days are set to average 2 °C or colder. That is the measure the Cold Weather Plan for England used. It is a forecast, not an official warning, and is labelled that way.
- **See what was checked.** The UK board lists the weather and health alerts that were checked and are not in force, and when the UK Health Security Agency last changed its alerts.
- The blackout timeline now covers the end of the old copper phone network on 31 January 2027, after which most home phones stop working when the broadband router loses power.
- New dossier on the 17 December cyberattack on Poland's Orlen. The US water dossier now includes the Turntag malware and the full scale published in December.

**Fixed and made safer**

- The desk is stricter about replies that only look like an all-clear. Old copies, changed formats and missing dates are refused and shown as not checked, never as "none".
- If you go offline, the power cut map keeps the last known cuts on screen with their time, and does not say "none" until it has checked again.
- A thunderstorm warning no longer marks the Wind box as well.
- "Today", "Tomorrow" and "Yesterday" are right on the weekends the clocks change, and the outage clock always uses UK time, whatever the device is set to.
- An earthquake reported by both USGS and GDACS is shown once, and routine grid price notices are explained in plain words.
- Android app: the save, print and copy functions now answer only to the desk's own page.

## What's new in v3.26.6

- The UK warnings now have a second, independent route. If the main relay is down, Met Office warnings, GOV.UK emergency alerts and the Welsh and Scottish flood pages are fetched through a backup reader (r.jina.ai). The desk asks it for a live copy and refuses anything old or from the wrong page.
- A relay that now needs a paid key has been removed. If you set your own relay list, it is left as it was.
- Grid operator notices with no set type now read "General notice" instead of "OTHER".
- Stories that name no place now say "Location not stated" instead of showing a region.
- Six source links that had moved or been taken down now point to the new page or an archived copy.

## What's new in v3.26

- **Six fronts to follow** now picks itself from the live feeds and official UK warnings. Each card says why it was chosen, and you can follow a story or mark it read.
- **Outage simulator:** set a length from 6 hours to 7 days for a power cut, water loss, communications outage or supply problem, and see how far your own stored water and kit would go.
- **Regional radar and personal watch list:** see reports by region, and track the words that matter to you.
- **Desk log:** private notes kept on your device. They are left out of backups and saved copies unless you choose to include them.
- **What changed since your last visit** shows new warnings and stories.
- Seven new dossiers, including the attack on the UK energy sector attributed to Russia's FSB, NemesIIS, and the APEXX airline payment breach.
- Business headlines such as "strikes a deal" no longer show as attacks on infrastructure.
- The food safety link now goes to the current GOV.UK power-cut guidance.
- Every theme prints as dark text on white paper.
- Undoing an outage start time keeps your ticked checklist, and the water and kit boxes always show the figure being used.
- A story you follow or mark read keeps its own place, even when a newer story uses the same words.

## What's new in v3.24

- Northern Ireland: choosing Northern Ireland now changes every urgent-care line on screen to your local GP out-of-hours service, including the first-aid card and the gas heater safety rule. NHS 111 does not run there.
- Choosing your water company updates Contacts on paper straight away.
- AI headlines from Axios that start with words like "Agentic" or "Artificial intelligence" now reach the AI tab.
- Headlines that write A.I., U.K. or U.S. with full stops are now recognised, so they are tagged as UK stories or national-scale outages like any other.
- One damaged summary in the offline news reads properly.

## What's new in v3.23

- The front page shows the latest major incidents only, newest first: no politics, war news, share-price stories or general headlines.
- Infrastructure stories need a real attack on a power, water, transport or communications system, or an outage at national scale.
- General news outlets only add infrastructure stories and real cyber incidents. Cyber news comes from the security press, official agencies and Axios.
- Axios and METR come through properly. METR research and Axios AI reporting appear in the AI tab.
- New wars and invasions still count; daily war reports do not.
- Clearer labels: infrastructure attack, infrastructure outage, IT outage, recovery update.
- UK warnings take the colour of the level in force: yellow, amber or red. Flood alerts show as blue notices.
- The GB grid frequency graph is back on the UK signals board.

## Check your download is genuine

The SHA-256 fingerprint of v3.27.3 is:

```
1e791c6a327e1fd3f3f46a575016d62eb87cf5029a5a88f4e02810749ca40534
```

- Windows: `certutil -hashfile Global_Threat_Desk_UK_Emergency_PREP_v3.27.3.html SHA256`
- Mac or Linux: `shasum -a 256 Global_Threat_Desk_UK_Emergency_PREP_v3.27.3.html`

The SHA-256 fingerprint of the Android app is:

```
60f6be0769bb6772c366fa99da666d64c7a29b10da706b77fbd22e2fa800f0e5
```

If the result does not match, do not use the file.

## Important

This is guidance for preparing, not a replacement for the emergency services. In danger, ring 999. Live reports are publishers' own reporting, sorted automatically. Phone numbers were checked on 13 November 2026 against each organisation's own website.

Free to use. No adverts, no tracking, no payment.

## Credits

Made by AtomSmasher-design, and given away free. Built with Claude (Anthropic), ChatGPT (OpenAI) and Gemini 4 Neon (Google). Neon worked on the v3.26 build, its bug checks and the first version of the Android app, and ran the full bug sweep of v3.27 before release. Neon and ChatGPT both found faults in v3.27.1 and v3.27.2 that are fixed in v3.27.3.

Thank you to the people and organisations whose open data makes this possible:

**Power cuts**

- [UK Power Networks, Live Faults](https://ukpowernetworks.opendatasoft.com/explore/dataset/ukpn-live-faults/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [SSEN Distribution, Real Time Outage Dataset](https://data-api.ssen.co.uk/dataset/realtime_outage_dataset), CC BY 4.0
- [SP Energy Networks, National Energy Outage Data](https://spenergynetworks.opendatasoft.com/explore/dataset/national-energy-outage-data/), CC BY 4.0. SP Energy Networks accepts no liability for its accuracy.
- [Supported by NGED Open Data](https://connecteddata.nationalgrid.co.uk/dataset/live-power-cuts) (National Grid Electricity Distribution)
- [Supported by Northern Powergrid Open Data](https://northernpowergrid.opendatasoft.com/explore/dataset/live-power-cuts-data/)
- [NIE Networks Powercheck](https://powercheck.nienetworks.co.uk/)
- [UK Power Cuts map](https://github.com/egonspengler24/uk-dno-outage-map) by egonspengler24, whose public files carry the SP Energy Networks list and are a last resort for National Grid, SSEN and Northern Powergrid

The desk regroups these lists by area and postcode. The networks have not endorsed it.

**Warnings, grid and weather**

- Met Office, UK Health Security Agency, GOV.UK Emergency Alerts, Environment Agency (real-time data API, Beta), Natural Resources Wales and SEPA
- Elexon for the GB electricity grid, and [Open-Meteo.com](https://open-meteo.com/) for forecasts
- CISA, NCSC, USGS, GDACS and NASA for cyber advisories, earthquakes and disasters

**News** comes from each publisher's own feed or Bluesky account and links back to the publisher. **Map and postcode data** is credited under Licence below.

## Licence

MIT. Free to use, copy, adapt and share, including versions for other countries. Keep the licence notice in your copy. See [LICENSE](LICENSE). It covers both the HTML file and the Android app.

Some parts belong to other people and keep their own terms:

- **Fonts:** Archivo, Public Sans and JetBrains Mono are used under the SIL Open Font License 1.1. Their copyright notices and the full licence are at the end of the HTML file. Keep them there in any copy you make.
- **News, warnings, power cuts and forecasts:** headlines, summaries, official warnings, live power cut data and weather data belong to the publishers, agencies and network companies they came from. The MIT licence does not cover them.
- **Map and postcode data:** network areas are supported by National Energy SO Open Data. Northern Ireland, Ireland and Isle of Man outlines are from Natural Earth. Postcode positions contain OS data © Crown copyright and database right 2026, Royal Mail data © Royal Mail copyright and database right 2026, and National Statistics data © Crown copyright and database right 2026. The full credits are under the map. Keep them in any copy you make.
- **Names:** an adapted version should use its own name and Android app ID, so nobody mistakes it for this one.
