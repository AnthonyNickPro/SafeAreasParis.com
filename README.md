# Safe Areas Paris

**Crime & safety map for Paris — 20 arrondissements + 122 suburban communes, built on official French police data.**

> An independent analytical project by Anthony Nick (Independent Analytics Lab). It turns officially published crime statistics into a comparable, street-aware view of recorded crime across Paris and its suburbs.

**Live site:** https://safeareasparis.com/

<img width="802" height="469" alt="paris-crime-map-1en" src="https://github.com/user-attachments/assets/1f39e291-5a3b-4984-aed9-deb113da4215" />

## What it is

Official French crime data is published only at the **arrondissement** level — and not overlaid on a road network. That makes it almost impossible to judge a specific address or street. Safe Areas Paris applies a uniform analytical model across **142 zones** (the 20 Paris arrondissements and 122 suburban communes) to produce a comparable **Local Crime Level**.

- **Source:** Ministère de l'Intérieur — SSMSI, published on [data.gouv.fr](https://www.data.gouv.fr/) under the **Licence Ouverte / Etalab**.
- **Coverage:** 20 arrondissements + 122 suburban communes (142 zones).
- **Method:** incidents weighted by severity (1–10), normalised by area, then expressed as a percentage of the highest zone (=100).
- **Context layers:** QRR priority-security zones (16 in Paris / Île-de-France) and temporary October 2026 riot markers.

## Features

- **Address & hotel lookup** — search any address or hotel; the map centres on it and shows the surrounding Local Crime Level.
- **Crime categories** — filter by offence type to see how different crimes distribute across the city.
- **Saved places** — a personal list of addresses you have already checked, to compare and share.
- **Neighbourhood reports** — ~140 public crime reports for districts, produced with the same methodology.
- **Hotels** — about 1,000 hotels, hostels and apartments, comparable by area crime level, stars, type and price; browse by landmark or historic district.

## What it is not

- Not real-time monitoring and not predictive.
- Not a safe/unsafe label. A lower Local Crime Level does not guarantee safety; a higher one does not imply incidents will occur.
- Data reflects **recorded** crime only; reporting rates vary by area.

## Methodology (summary)

1. **Categories** relevant to public-space exposure: sexual violence, physical violence outside the family, armed robbery, violent theft without a weapon, drug trafficking, drug use.
2. **Severity weighting** — each category gets a 1–10 coefficient (an analytical parameter set by the author, not an official risk rating).
3. **Aggregation** — yearly sum of (incidents × weight) per zone.
4. **Normalisation** — divided by area, then scaled so the highest of the 142 zones = 100.
5. **Interpretation** — a comparative density indicator of recorded crime, not an absolute measure of safety.

Full legal framework and methodology: https://safeareasparis.com/legal.php

## About the author

Built by **Anthony Nick** — product architect and developer with 25+ years in web, data analytics and UX/UI. Independent Analytics Lab.

- GitHub: https://github.com/AnthonyNickPro

## Legal & disclaimer

Data from the Ministère de l'Intérieur (SSMSI), reused under Licence Ouverte / Etalab with source attribution. The analytical methodology, derived indices, texts and interface are the original work of the author and are protected; copying, extraction or commercial reuse of the processed datasets or methodology is not permitted without written authorisation.

This platform visualises historical police records and provides no real-time monitoring, forecasts or safety guarantees. Local Crime Level values are comparative indicators only.

© SafeAreasParis.com, 2026.
