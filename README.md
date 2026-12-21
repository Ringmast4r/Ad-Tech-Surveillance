<div align="center">

<img width="100%" alt="AD TECH SURVEILLANCE" src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:9B4318&height=220&section=header&text=AD%20TECH%20SURVEILLANCE&fontSize=57&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=GitHub%20%7C%20Markdown%20%7C%20ADINT%20%7C%20Research&descSize=16&descAlignY=58"/>

[`GitHub`](https://github.com/) [`Markdown`](https://www.markdownguide.org/) `ADINT` `Research` - ADINT: a field guide to ad-tech surveillance. How advertising data (MAID, RTB bidstream, SDK location) becomes warrantless intelligence.

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=20&pause=1000&color=9B4318&center=true&vCenter=true&multiline=true&repeat=true&width=950&height=90&lines=ADINT%3A+a+field+guide+to+ad-tech+surveillance%3BGitHub+%2F+Markdown+%2F+ADINT+%2F+Research)](https://git.io/typing-svg)

<br>

[![Project](https://img.shields.io/badge/Project-Ad--Tech--Surveillance-9B4318?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ringmast4r/Ad-Tech-Surveillance)
[![Format](https://img.shields.io/badge/Format-Markdown-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ringmast4r/Ad-Tech-Surveillance/tree/main)

[![Stars](https://img.shields.io/github/stars/Ringmast4r/Ad-Tech-Surveillance?style=flat-square&color=9B4318)](https://github.com/Ringmast4r/Ad-Tech-Surveillance/stargazers)
[![Forks](https://img.shields.io/github/forks/Ringmast4r/Ad-Tech-Surveillance?style=flat-square&color=9B4318)](https://github.com/Ringmast4r/Ad-Tech-Surveillance/network/members)
[![Repo Size](https://img.shields.io/github/repo-size/Ringmast4r/Ad-Tech-Surveillance?style=flat-square&color=9B4318)](https://github.com/Ringmast4r/Ad-Tech-Surveillance)
[![Last Commit](https://img.shields.io/github/last-commit/Ringmast4r/Ad-Tech-Surveillance?style=flat-square&color=9B4318)](https://github.com/Ringmast4r/Ad-Tech-Surveillance/commits/main)

</div>

---

<div align="center">

<img width="100%" src="./assets/banner-header.svg" alt="Ad-Tech Surveillance"/>

[![Focus](https://img.shields.io/badge/FOCUS-ADINT-c2410c?style=for-the-badge&labelColor=080808)](#what-this-is)
[![Entities](https://img.shields.io/badge/ENTITIES-423-f97316?style=for-the-badge&labelColor=080808)](#the-full-roster)
[![Events](https://img.shields.io/badge/RECEIPTS-302-000000?style=for-the-badge&labelColor=080808)](#timeline-of-receipts)
[![Concepts](https://img.shields.io/badge/GLOSSARY-195-ea580c?style=for-the-badge&labelColor=080808)](#glossary)
[![Sources](https://img.shields.io/badge/SOURCES-146-b45309?style=for-the-badge&labelColor=080808)](#sources-to-watch)

**The ads on your phone are the sensor. The auction is the collection point. The government is a customer.**

A field guide to the industry that repurposes advertising data (mobile ad IDs, real-time bidding bidstream, and app SDK location feeds) into tracking, pattern-of-life analysis, and warrantless intelligence.

</div>

---

<a id="what-this-is"></a>
## `> what_this_is`

```
you@github:~$ cat ad-tech-surveillance.txt

  PURPOSE:     Map the pipeline that turns advertising data into surveillance.
  SCOPE:       Data brokers, ad-tech firms, surveillance vendors, government
               buyers, regulators, and the researchers exposing all of them.
  COVERAGE:    423 organizations across 49 countries, 302 dated incidents,
               195 glossary terms, 146 sources worth monitoring.
  METHOD:      Passive research, primary sources, cross-verified. No hacking.
  STATUS:      [ ACTIVE - maintained long-term ]
```

Every phone running ad-supported apps is broadcasting where it is, thousands of times a day, to companies that were never hired to watch anyone. This repository documents who those companies are, how the data moves from a weather app to a federal agency, and the enforcement actions and laws now trying to close the gap. It is the public field-guide companion to the research base behind the article ["The Silent Enemy."](https://ringmast4r.substack.com/p/the-silent-enemy-how-the-ads-on-your)

Read it as three things: a **map of the companies**, a **timeline of the receipts**, and a **glossary** that explains the machine in plain language.


<a id="how-the-pipeline-works"></a>
## `> how_the_pipeline_works`

The surveillance is not a hack. It is the advertising system working exactly as designed.

1. **The app emits.** An ordinary app (weather, prayer, games, dating, a QR scanner) loads an ad. To sell that ad slot it broadcasts a **bid request** to hundreds of bidders at once. Under the OpenRTB protocol that request can carry the device's **mobile advertising ID (MAID)**, GPS latitude and longitude with an accuracy radius, IP address, device model, and the app in use. In parallel, embedded **SDKs** pipe location straight to their vendor with the host app's permissions.

2. **Anyone listening keeps it.** Every bidder in the auction sees the bid request. Nothing stops a participant from logging the data and never bidding. This is **bidstream harvesting**: firms like Mobilewalla built billion-person datasets from auctions they lost, and vendors like Anomaly Six and Venntel built surveillance products by listening to the stream.

3. **Aggregators clean and join it.** Middlemen and brokers (Gravy Analytics, Kochava, Datastream, Predicio) collect these feeds, discard the noise, and stitch the pings into continuous movement histories per device.

4. **Identity graphs de-anonymize it.** The MAID is "anonymous" only until it is joined against an **identity graph** (LiveRamp, Experian, TransUnion). A handful of location points, especially a device's overnight home location, re-identify a named person. "Privacy-compliant" is a marketing claim, not a technical property.

5. **The product is pattern-of-life.** The output is **pattern-of-life analysis**: where you live, work, sleep, worship, and who you associate with, reconstructed from one device's trail. Sold as Locate X, Fog Reveal, Webloc, and Anomaly Six to government, defense, intelligence, and local police, plus marketers, hedge funds, and insurers.

The two supply channels are the **RTB bidstream** and **SDK location feeds**. Everything downstream is a question of who buys the exhaust.


<a id="inside-real-time-bidding"></a>
## `> inside_real_time_bidding`

Real-time bidding is the auction that runs every time an ad slot loads, and it is the single largest source of the location data in this market. The Irish Council for Civil Liberties measured it at roughly 294 billion bid broadcasts per day in the US and 197 billion in Europe, and calls RTB the biggest data breach ever recorded.

**What one bid request carries.** Under the OpenRTB protocol the Device object can include `ifa` (the advertising ID / MAID) and a nested Geo object with latitude and longitude, an accuracy radius in meters, and a flag for whether the fix came from GPS, IP lookup, or user input. Around that sit the IP address, user agent, device make and model, the app or site being viewed, and inferred audience segments. The spec says `ifa` should not be a durable identifier; nothing enforces it. The fields exist so bidders can target, and any bidder can simply keep them.

**Everyone in the auction sees it.** Each bid request is broadcast to every participant, win or lose, and no recipient is contractually barred from retaining and reselling it. One demand-side-platform seat, bought or rented, is a population-scale feed of location and behavior. That is bidstream harvesting (also called failed-bid harvesting): the FTC found roughly 60 percent of Mobilewalla's billion-person dataset came from RTB auctions, and its 2024 Mobilewalla order was the first ever to treat collecting auction data for anything other than bidding as an unfair practice.

**Why the noise makes it more dangerous, not less.** Raw bidstream location is coarse, delayed, incomplete, frequently ZIP-code-level, and salted with fraudulent coordinates. Analyses put 40 to 80 percent of it as inaccurate or synthetic, and serious vendors throw most of it away. So RTB data is not continuous live tracking. It is sparse sampling that becomes powerful only after it is filtered and joined over time against an identity graph. A device seen at the same address night after night still resolves to a home no matter how much noise surrounds it.

**The attempts to close it.** The Google RTB settlement's RTB Control (live 2026) lets an opted-in user strip encrypted IDs, advertising IDs, IPs, and cookie-match data out of Google's bid requests and generalize the user agent, degrading targeting from behavioral to contextual. In Europe, courts ruled the TCF consent string is itself personal data processed without a valid legal basis. Both target the same thing: the person-level identifiers riding inside the bid request.


<a id="the-buy-versus-compel-loophole"></a>
## `> the_buy_versus_compel_loophole`

The legal core of the whole business is one distinction. Under **Carpenter v. United States** (2018), the government needs a warrant to compel historical location records from a phone carrier. But the prevailing theory holds the Fourth Amendment applies only to compelled disclosure, so an agency that *buys* equivalent location data from a broker argues no search occurred. This is the **data broker loophole**, and DHS, ICE, CBP, IRS, the FBI, the Secret Service, and DoD components have all used it.

The ground is shifting. In **Chatrie v. United States** (2026-06-29) the Supreme Court held that executing a geofence warrant is a Fourth Amendment search and rejected the third-party doctrine for location history, holding that people do not truly "share" the data ordinary phone use generates. But agencies are expected to argue that MAID-keyed purchased data sits outside Carpenter and Chatrie, since it is keyed to advertising identifiers rather than names. The **Fourth Amendment Is Not For Sale Act** would close the purchase loophole by statute. It passed the House in April 2024 and stalled in the Senate.

Meanwhile a second bypass runs alongside it: the **Privacy Act of 1974** binds only databases the government itself maintains, so an agency that could not lawfully build a database of every American's movements simply rents one built by industry. Fourth Amendment avoided because the data is bought not compelled; Privacy Act avoided because the database is rented not owned.


<a id="the-players"></a>
## `> the_players`

The full 423-organization roster is [below](#the-full-roster). These are the load-bearing names.

### Government, defense, and intelligence supply

- **Gravy Analytics / Venntel.** Gravy is a Virginia aggregator claiming billions of daily location signals; its subsidiary **Venntel** was the central node between the ad-tech supply chain and federal law enforcement, marketing 15 billion location points a day from 250 million devices to ICE, CBP, FBI, IRS, and DHS. FTC order December 2024 banning sensitive location data sales; Gravy was breached in January 2025 with terabytes of location data stolen via a misappropriated AWS key.
- **Babel Street (Locate X).** Its **Locate X** product lets a government user geofence any area and follow individual devices across time using commercial ad-derived location. A 2024 investigation by 404 Media and partners showed it tracking visitors to abortion clinics, with buyer vetting found lax. Customers span the Secret Service, CBP, ICE, Treasury, FBI, and DoD.
- **Anomaly Six.** A secretive Virginia contractor founded by ex-military Babel Street alumni; it embedded its own SDK in 500-plus apps, claims the ability to track roughly 3 billion devices, and demoed the capability by tracking CIA and NSA personnel in a pitch to Zignal Labs (revealed by The Intercept, 2022).
- **Fog Data Science (Fog Reveal).** Sells **Fog Reveal**, a web tool giving state and local police cheap (around 7,000 dollars a year) access to billions of historical location points searchable by geofence or ad ID. Founded by former DHS officials, sourced from Venntel, exposed by EFF and AP in 2022.
- **PenLink (Webloc / Tangles).** Nebraska digital-investigations firm merged with Cobwebs Technologies under Spire Capital. **Webloc** ingests SDK and RTB data on ~500 million devices, retains three years of history per device, and answers polygon-on-a-map queries. A no-bid ICE contract in September 2024 and DHS expansion in 2026 triggered a congressional call for an inspector-general investigation.
- **Near Intelligence.** Once claimed data on 1.6 billion users; supplied data used to target anti-abortion ads at Planned Parenthood visitors. Filed Chapter 11 in December 2023 amid a Wyden investigation over whether its location data would be deleted or sold in bankruptcy; assets went to Azira.
- **Palantir.** Data-integration and link-analysis platforms for government, intelligence, and law enforcement including ICE; sits across most of these categories as the analysis layer.

### Commercial location brokers

- **Kochava.** Idaho attribution company that also ran a location data marketplace. Sued by the FTC in August 2022 in what became the landmark data-broker case; settled May 2026 with a ban on selling sensitive location data without consent.
- **Mobilewalla.** Georgia broker that harvested RTB bidstream at scale and profiled Black Lives Matter protesters by inferred race in 2020. The FTC's December 2024 order was the first ever to ban collecting RTB data for purposes other than bidding.
- **X-Mode / Outlogic.** Location SDK company (renamed Outlogic after Digital Envoy acquired it) that paid developers to embed its SDK; its data from Muslim prayer apps reached military contractors. Subject of the FTC's first-ever sensitive-location ban, January 2024.
- **SafeGraph and Veraset.** SafeGraph sold Planned Parenthood visitor data until caught in 2022 and was banned from Google Play; early investors included former Saudi intelligence chief Turki al-Faisal. It spun its raw-data business off as **Veraset**, which sells bulk device-level GPS (70 billion-plus daily pings).
- **Placer.ai.** Foot-traffic analytics built on SDK panels; admitted in 2022 that customers accessed data on 17 Planned Parenthood locations, including visitor home heatmaps.
- **Datastream Group and Predicio.** Datastream supplied the 3.6 billion-point German dataset at the center of the **Databroker Files** investigation. Predicio, a French middleman, paid prayer and weather apps for GPS and sold it onward to Gravy and thence to Venntel and DHS.

### Identity resolution and the classic brokers

- **LexisNexis Risk Solutions.** Risk-data giant whose driving-behavior database ingested per-trip data from automakers including GM for insurer pricing; central to the 2024 GM Smart Driver revelations and criticized for selling data to ICE.
- **Acxiom and Epsilon.** The old guard of consumer data: thousand-attribute profiles on hundreds of millions of people, now inside the largest ad-agency groups (Acxiom under IPG/Omnicom, Epsilon under Publicis). They are the identity backbone the location data resolves against.

### Foreign and commercial ADINT vendors

The same bidstream is for sale abroad, and several vendors productize it directly.

- **Patternz.** An ADINT platform reported to profile roughly 5 billion people worldwide using bidstream data, marketed to government agencies as a ready-made tracking and targeting tool.
- **Rayzone Group (Israel).** Markets Echo, a commercial Ad-INT product, and (with TargetTeam) the Starlink/Stargetz method that de-anonymizes users behind a network by correlating advertising identifiers and app signals with a terminal's IP range and physical location, with no interception required.
- **Insanet (Israel).** Reported by Haaretz in 2023 to have built Sherlock, spyware delivered through the advertising ecosystem itself: a malicious ad targeted at a specific ad ID, turning ad-tech into an intrusion vector.

The blowback is documented. USCENTCOM has confirmed hostile actors buying commercial location data to target US personnel in theater, and the free "preview" datasets brokers hand out on marketplaces mean a foreign service need not even pay for the raw material.


<a id="glossary"></a>
## `> glossary`

The core vocabulary. The full set of 195 terms lives in the local database; these are the load-bearing ones.

**The identifiers and the auction**

- **MAID (Mobile Advertising ID)**: The per-device ID the platforms created for advertisers (Apple's IDFA, Google's GAID/AAID). It is the join key that links an app session, a bid request, an SDK upload, and a broker file to the same phone. Resettable in theory, rarely reset in practice, so a MAID plus a location history usually identifies a person.
- **RTB (Real-Time Bidding)**: The millisecond auction behind most online ads. When a page or app loads, user data (identifiers, location, device details) is broadcast to hundreds of bidders. The Irish Council for Civil Liberties calls it the biggest data breach ever recorded, at hundreds of billions of broadcasts per day in the US and EU.
- **Bidstream**: The flow of RTB bid requests: MAIDs, IP, precise GPS, device details, app context. Anyone with a seat on an exchange (or buying from someone who has one) can harvest it without ever winning an ad. Industry analyses put 40 to 80 percent of bidstream location as inaccurate or synthetic, which is why serious vendors filter heavily.
- **Bidstream harvesting**: Registering as a buyer to receive and retain bid-request data at scale without winning auctions. The FTC found roughly 60 percent of Mobilewalla's billion-person dataset came from RTB auctions.
- **OpenRTB**: The IAB Tech Lab protocol underlying programmatic auctions. Its Device object carries `ifa` (the advertising ID) and a nested Geo object with lat, lon, an accuracy radius, and a flag for whether the fix came from GPS or IP. The spec says `ifa` should not be a durable identifier; nothing enforces that.
- **SDK (Software Development Kit)**: Third-party code bundled inside apps. Location and monetization SDKs collect GPS, Wi-Fi, and sensor data from within the host app and ship it to their vendor. One embedded library collects from every installed copy of every app that includes it; Exodus Privacy found tracker SDKs in over 75 percent of popular Android apps.

**The tradecraft**

- **ADINT (advertising intelligence)**: Intelligence tradecraft that repurposes the advertising ecosystem (bidstream access, demand-side platforms, broker feeds) as a surveillance sensor network. Coined by University of Washington researchers in 2017, who showed that buying ads across a grid of cells and watching which cell serves a target's MAID localizes the phone to roughly 8 meters. No hacking; the surveillance is the product working as designed.
- **Pattern-of-life analysis**: Inferring where a person lives, works, sleeps, and worships, and who they associate with, by following one device's location trail over weeks or months. The core capability sold by Fog Reveal, Locate X, Webloc, and Anomaly Six.
- **Identity graph / identity resolution**: A database linking every identifier belonging to one person or household (cookies, MAIDs, emails, postal addresses) so any observed identifier resolves to a persistent person-level profile, defeating the resettable design of each individual ID.
- **De-anonymization / re-identification**: Recovering a named individual from "anonymous" ad data by joining location patterns (home, workplace, clinic) to public records. Demonstrated in the Gravy breach analysis and the priest-outing cases.
- **Geofencing**: Drawing a virtual perimeter around a physical place (clinic, protest, agency headquarters) and pulling every device observed inside it. Used commercially for ad targeting and by surveillance tools such as the Anomaly Six CIA/NSA demo.
- **Bidstream / SDK supply chain**: The two-channel flow from phone to buyer. An SDK or bid request emits MAID plus lat/lon; aggregators buy or harvest the feeds; brokers clean and join them; end buyers include marketers, hedge funds, surveillance vendors, and government agencies buying what they would need a warrant to compel.

**The tools you will see named**

- **Locate X**: Babel Street's phone-location product built on app-harvested data, sold to the Secret Service, CBP, and DEA.
- **Fog Reveal**: Fog Data Science's warrantless location-query tool, around 7,000 dollars a year, used by hundreds of police agencies; officers draw boxes around scenes and pull device lists with no warrant.
- **Webloc**: PenLink/Cobwebs' ad-based geolocation product, ~500 million devices, three-year history, polygon queries; sold to ICE, the Navy, Army Space and Missile Defense Command, Hungarian intelligence, and El Salvador's police.

**The ad-tech plumbing**

- **DSP (demand-side platform)**: The buying side of programmatic advertising, the software advertisers use to bid across exchanges. A DSP seat gives access to raw bid requests, which is why surveillance vendors and brokers acquire or rent one.
- **SSP / ad exchange**: The selling side (Google AdX, PubMatic, Magnite, OpenX, Index Exchange, Xandr). Publishers auction inventory here, and the SSP decides what user data gets packaged into each bid request, making it the chokepoint where RTB data leaves the publisher.
- **Cookie syncing**: The handshake by which two ad-tech firms map their separate cookie or ID spaces to each other so they can trade data about the same user. The Google RTB settlement blocks it for opted-in users.
- **ID bridging / ID provenance**: Inserting an inferred identifier into a bid request when no direct cookie or device ID is present. OpenRTB added attributes so parties must disclose who bridged the ID and whether the match was deterministic or probabilistic.
- **Audience segment**: A labeled list of users sold for targeting (Xandr alone had 650,000-plus documented segments), including sensitive categories like health conditions, religion, or "heavy purchasers." Segments double as a surveillance taxonomy of the population.
- **Data clean room**: A controlled environment (Google Ads Data Hub, AWS Clean Rooms) where two parties match and analyze user datasets without raw data changing hands. Marketed as privacy tech, but it enables identity matching at scale under contractual rather than technical limits.

**Tracking after the cookie**

- **App Tracking Transparency (ATT) / IDFA**: Apple's 2021 requirement that apps ask before using the IDFA. Opt-out ran 75 to 85 percent when users were prompted, so the industry shifted to fingerprinting and heavier RTB, IP, and SDK reliance. The collection ecosystem absorbed the hit.
- **Fingerprinting**: Identifying a device by combining signals a user cannot reset (IP, user agent, fonts, screen, hardware quirks, canvas rendering) into a signature unique to up to 99 percent of devices. It survives cookie clearing and MAID resets, which is why Google's 2025 decision to permit it alarmed regulators.
- **Identity resolution / RampID**: Stitching cookies, MAIDs, emails, and postal addresses into one persistent person, run by LiveRamp (RampID), TransUnion/Neustar, Experian, and The Trade Desk (UID2). One LiveRamp complaint alleges coverage of roughly 700 million consumers.
- **Unified ID 2.0 (UID2)**: The Trade Desk's open identifier built from hashed emails or phone numbers, promoted as the post-cookie standard. Lawsuits and the FTC argue a hashed identifier is still personal data because the hash still uniquely tracks a person.

**Beyond the phone**

- **ACR (automatic content recognition)**: Smart-TV software that fingerprints on-screen pixels and audio, including HDMI inputs, and matches them server-side to identify everything watched, feeding the TV maker's ad business. Basis of the Texas suits against Samsung, Sony, LG, TCL, and Hisense.
- **Telematics data**: Vehicle-generated location, speed, and braking data from connected-car systems (OnStar) brokered to insurers and analytics firms. Central to the 2024 GM Smart Driver revelations, where per-trip data reached LexisNexis and Verisk for insurance pricing.
- **Retail media network**: An ad business run by a retailer (Amazon Ads, Walmart Connect, Kroger Precision Marketing) built on shopper loyalty and transaction data, one of the fastest-growing sources of person-level purchase profiles.
- **Netflow data**: Non-content metadata about which endpoints talked to which servers. The NSA admitted buying netflow that covers wholly domestic communications, another purchase of commercial data in place of a warrant.

**The law**

- **Carpenter v. United States (2018)**: Held that historical cell-site location records require a warrant, a narrow carve-out from the third-party doctrine. The government responded by buying equivalent data from brokers, where the exception is argued not to apply.
- **Chatrie v. United States (2026-06-29)**: Held that executing a geofence warrant is a Fourth Amendment search and rejected the third-party doctrine for location history. Left open how it applies to purchased, MAID-keyed commercial data, the expected next legal front.
- **Data broker loophole (buy-versus-compel)**: Government agencies purchasing commercially available location data instead of getting a warrant, on the theory that a voluntary purchase is not a search.
- **Sensitive location data**: A category built by FTC consent orders (X-Mode, InMarket, Gravy/Venntel, Mobilewalla, Kochava): precise location revealing visits to medical and reproductive facilities, places of worship, schools, shelters, unions, and military sites, which may not be sold without affirmative express consent.
- **Fourth Amendment Is Not For Sale Act**: Bill requiring court orders before agencies buy Americans' data from brokers. Passed the House 219-199 in April 2024; stalled in the Senate.
- **California Delete Act / DROP**: 2023 law (SB 362) creating the Delete Request and Opt-out Platform, live January 2026: one deletion request that every registered broker must honor, with 200-dollars-per-day penalties from August 2026.
- **Precise geolocation (1,750-foot standard)**: The emerging state-law line for location precise enough to be "sensitive," adopted by Maryland, New Jersey, Oregon, and Connecticut. It is the exact granularity the MAID/bidstream ecosystem monetizes.

**Defensive countermeasures (partial, individual)**

None of this stops the system; it raises the marginal cost of tracking a specific person. On iOS, disable tracking under Settings > Privacy > Tracking (kills the IDFA) and turn off Personalized Ads. On Android, delete the Advertising ID under Settings > Privacy > Ads. Avoid free flashlight, weather, prayer, QR, and VPN apps (highest SDK density) and prefer paid apps. Use Pi-hole or NextDNS to block known bidstream endpoints. Opt out of major brokers via DeleteMe, Optery, or Kanary. For a free local workflow, [f*ck Data Brokers](https://databrokers.dev/) prepares and optionally sends registry-based requests through your mailbox; it does not search broker sites or prove deletion, so review recipients and personal fields before sending. Politically, the only lever that closes the loophole is the Fourth Amendment Is Not For Sale Act.



<a id="the-full-roster"></a>
## `> the_full_roster`

All 423 organizations in the database, grouped by role. The `notes`, per-entity source links, and full histories live in the local source database; the descriptions below are the curated one-line identities.

### Data Brokers (MAID / location marketplaces)  (106)

| Name | Country | What they do |
|:--|:--|:--|
| **Bluedot Innovation** | Australia/USA | High-accuracy geofencing SDK. |
| **Thomson Reuters CLEAR** | Canada | Investigative platform aggregating public records, credit-header, phone, utility, and license-plate data into person dossiers for law enforcement, government, and corporate investigators. |
| **Predicio** | France | French location data middleman that paid app developers (including Muslim prayer app Salaat First and weather apps) for SDK-collected GPS data and sold it onward to Gravy Analytics. |
| **Adsquare** | Germany | Mobile audience and location data exchange. |
| **Caruso** | Germany | European connected vehicle data platform. |
| **Anil Mathews** | IN | Founder and former CEO of Near Intelligence, the location data firm started in Singapore in 2012; charged by SDNY prosecutors with inflating Near's revenue by over $25 million ahead of its SPAC merge… |
| **Rahul Agarwal** | IN | Former CFO of Near Intelligence, charged alongside Anil Mathews in the SDNY accounting fraud case; per DOJ, a fugitive accused of diverting over $1 million to a Singapore entity he controlled. |
| **Otonomo** | Israel | Israeli connected-car data marketplace that ingested location and telemetry from automaker partnerships covering 40M+ vehicles and resold it to insurers, cities, and commercial buyers. |
| **Ubimo (Quotient)** | Israel/USA | Location intelligence for ad targeting. |
| **Unacast** | Norway | Norwegian-founded location data and foot traffic analytics firm that merged with Gravy Analytics to form one of the largest location data collections. |
| **Quadrant** | Singapore | Singapore-based location data platform selling over 20 billion mobile location events per day from 900+ million devices across 219 countries, via SDK and aggregated feeds. |
| **Lifesight** | Singapore/USA | Location intelligence platform. |
| **UberMedia / InMobi** | USA/India | MAID-linked audience building. |
| **Huq Industries** | United Kingdom | UK location intelligence firm claiming over one billion location events daily from 161 countries, selling mobility insight to local councils, retail, real estate and finance. |
| **Tamoco** | United Kingdom | SDK and bidstream data; sold to public sector. |
| **Wejo** | United Kingdom | UK connected-vehicle data broker backed by GM that collected trillions of data points from 12M+ vehicles and sold traffic, insurance, and advertising insights. |
| **Blis** | United Kingdom / United States | Location-based audience targeting. |
| **Experian Mobile Audiences** | United Kingdom / United States | MAID-linked consumer segments. |
| **Experian** | United Kingdom/Ireland | Credit reference agency and marketing data broker; subject of the ICO's flagship UK data broking enforcement action, largely overturned on appeal. |
| **Experian Marketing Services** | United Kingdom/United States | Marketing data arm of the Experian credit bureau, selling audience segments, identity resolution (Tapad, acquired 2020) and data enrichment to advertisers. |
| **Acxiom** | United States | One of the oldest consumer data brokers, holding multi-thousand-attribute profiles on hundreds of millions of consumers; the data arm of agency holding company IPG since 2018. |
| **Acxiom (IPG)** | United States | Legacy consumer graph, MAID extensions. |
| **Advan Research** | United States | Foot traffic analytics via MAID data. |
| **Airlines Reporting Corporation (ARC)** | United States | Data broker owned by major US airlines that sold bulk traveler flight records to CBP, ICE and others through its Travel Intelligence Program; TIP sunset announced November 2025. |
| **Arity** | United States | Allstate's data analytics subsidiary that embedded SDKs in consumer apps to build what it marketed as the world's largest driving behavior database, covering 45 million Americans. |
| **Arity (Allstate subsidiary)** | United States | Mobility data and analytics arm of insurer Allstate; alleged by the Texas AG to have embedded an SDK in consumer apps (Life360, GasBuddy, Fuel Rewards, Routely) to harvest real-time location and driv… |
| **Arity (Allstate)** | United States | Telematics SDK in driving apps; sells behavioral driving data. |
| **Arity LLC (Allstate subsidiary)** | United States | Allstate's data analytics arm; paid app developers to embed its SDK in apps like Life360, collecting driving and location data on 45 million plus people, resold for insurance pricing. |
| **Azira** | United States | Successor company formed in 2024 to acquire Near Intelligence's assets out of bankruptcy; sells consumer behavior and location intelligence. |
| **Azira (formerly Near Intelligence)** | United States | Near Intelligence, which sourced mobile location data from ad exchanges, filed for bankruptcy 2023-12-08 after scandals including tracking visitors to Jeffrey Epstein's island and selling abortion-cl… |
| **Background Alert Inc.** | United States | People-search data broker. |
| **Background Alert, Inc.** | United States | California people-search data broker that marketed the ability to dig up scary amounts of information; agreed with the CPPA to shut down operations through 2028 or face a $50,000 fine, for failing to… |
| **BeenVerified** | United States | Consumer background-check and people-search subscription service offering reports built from public records, social media, and purchased data. |
| **BIGDBM** | United States | Consumer identity graph, 250M+ US individuals. |
| **Cambridge Mobile Telematics** | United States | Telematics platform for insurance and fleet. |
| **Collective Data Solutions LLC** | United States | Kochava subsidiary covered by the 2026 FTC order. |
| **Complementics** | United States | Data aggregator middleman that received location data from app publishers such as Sygic and passed it to Gravy Analytics, ultimately reaching Venntel and US government buyers. |
| **CoreLogic** | United States | Property, mortgage, and tenant-screening data broker with records on most US properties; sells analytics to lenders, insurers, landlords, and marketers. |
| **Cuebiq** | United States | New York location intelligence firm whose SDK collects opted-in location data for footfall attribution; runs Data for Good programs with academics and public health researchers. |
| **Data Axle** | United States | B2B and consumer identity and contact data. |
| **Datastream Group** | United States | US data broker that supplied the 3.6 billion location point dataset on people in Germany at the center of the Databroker Files investigation. |
| **Datastream Group (Datasys)** | United States | US broker that offered precise location data on devices at sensitive military sites including German airbases; sourced from bidstream via Eskimi. |
| **Datastream Group (Onemata)** | United States | Florida data broker that offered billions of precise location points including devices of US military and intelligence personnel at sensitive German bases; operates under the Onemata brand. |
| **Digital Element** | United States | IP geolocation data. |
| **Digital Envoy** | United States | IP-geolocation and data company that acquired X-Mode in 2021 and operated it as Outlogic. |
| **Docusearch** | United States | People-search and investigation service that sold Amy Boyer's SSN, address and workplace to her stalker Liam Youens, who murdered her in October 1999. |
| **Epsilon** | United States | Marketing data and email/loyalty services giant with data on hundreds of millions of consumers; runs the Abacus cooperative database of catalog and purchase data. |
| **Epsilon (Publicis)** | United States | Core ID and data onboarding. |
| **Equifax IXI Services** | United States | Equifax division (IXI Network) aggregating anonymized wealth, income, and asset data from financial institutions for marketing segmentation such as Financial Cohorts. |
| **Factual / Foursquare** | United States | Places graph plus Pilgrim SDK visitation data. |
| **Foursquare** | United States | Location technology company whose places and movement data appeared among the 93 suppliers in the leaked Xandr segment file; absorbed Placed and Factual. |
| **Gimbal** | United States | Proximity and location SDK and analytics. |
| **Gravy Analytics** | United States | Virginia location intelligence aggregator claiming to process billions of daily location signals, largely sourced from bidstream data and app SDK suppliers; parent of Venntel. |
| **Gravy Analytics Inc.** | United States | Location intelligence broker; parent of Venntel; processed billions of location signals sourced in part from RTB. |
| **GroundTruth** | United States | Location-based advertising and analytics. |
| **Growbots, Inc. and UpLead LLC** | United States | B2B contact-data brokers that settled with the CPPA in 2024 for roughly $35,000 each over failure to register by the 2024 Delete Act deadline; the agency's first registration enforcement wave. |
| **Instant Checkmate** | United States | Background-check and people-search subscription site under PeopleConnect, selling criminal, contact, and social profile reports. |
| **Intelius** | United States | Long-running people-search and background report brand offering address history, relatives, criminal records, and reverse phone lookups. |
| **Jeff White** | United States | Founder and CEO of Gravy Analytics and its government-facing subsidiary Venntel; also associated with Unacast, which combined with Gravy in 2023. His companies were subject to a 2024-2025 FTC order o… |
| **Jerico Pictures Inc. dba National Public Data** | United States | Florida people-search broker behind the 2024 breach of roughly 2.9 billion records. |
| **Kochava** | United States | Idaho-based mobile attribution and measurement company that also operated a data marketplace selling precise geolocation tied to mobile advertising IDs. |
| **Kochava Inc.** | United States | Idaho mobile measurement and data marketplace firm sued by the FTC in August 2022 for selling precise location tied to MAIDs covering hundreds of millions of devices, including visits to sensitive lo… |
| **Liq** | United States | Location and identity data marketplace. |
| **MaxMind** | United States | IP geolocation and identity enrichment. |
| **Microbilt** | United States | Sold carrier-derived phone location services to the bail bond industry; access leaked down to bounty hunters and the black market. |
| **Mike Yeagley** | United States | Government contractor and technologist who brokered commercial adtech location data to the Pentagon and intelligence agencies; warned Washington in 2019 that Grindr ad data exposed national security… |
| **Mobilewalla** | United States | Georgia-based consumer intelligence broker that collected over 500 million ad IDs paired with precise location, largely by harvesting RTB bidstream data from auctions it lost. |
| **Mobilewalla Inc.** | United States | Georgia data broker that harvested MAIDs and precise geolocation from RTB bidstream auctions beyond auction participation. |
| **National Public Data (Jerico Pictures, Inc.)** | United States | Florida background-check data broker (also known for its massive 2024 breach) fined the statutory maximum $46,000 by the CPPA for registering 230 days late under the Delete Act. |
| **Near Intelligence** | United States | Location data broker (originally Near, India/Singapore roots, later US-listed via SPAC) claiming data on 1.6 billion users; supplied data used to target anti-abortion ads at Planned Parenthood visito… |
| **Near Intelligence (now Azira)** | United States | Location data broker claiming data on 1.6B people in 44 countries; data used in Veritas Society anti-abortion geofencing and in the exposed Epstein island visitor report. |
| **Near Intelligence Inc.** | United States | Location data broker serving retail/restaurant advertisers; went public via SPAC; later bankrupt. |
| **Neustar IP Intelligence** | United States | IP-to-identity resolution. |
| **Onemata** | United States | Aggregates global MAID and location feeds. |
| **Oracle** | United States | Ran BlueKai, Datalogix, ID Graph and the Data Marketplace; paid $115 million to settle a class action over web-wide tracking and data sales, and exited the adtech business in September 2024. |
| **Oracle Data Cloud** | United States | Historic aggregator (Datalogix and BlueKai lineage). |
| **Outlogic (X-Mode Social)** | United States | Location broker banned by the FTC in 2024 from selling sensitive location data; previously sold to defense contractors. |
| **PeopleConnect** | United States | Parent holding company for people-search brands TruthFinder, Instant Checkmate, Intelius, and Classmates. |
| **Radar Labs** | United States | Location platform / geofencing SDK. |
| **Radaris** | United States | People-search site publishing detailed person profiles; notorious for making removal difficult and republishing removed data. |
| **Retenta** | United States | Location data retargeting platform. |
| **Reveal Mobile** | United States | Audience builder from location data. |
| **Rickenbacher Data LLC (dba Datamasters)** | United States | Data broker fined $42,000 by CalPrivacy in January 2026 for failing to register under the Delete Act. |
| **S&P Global, Inc.** | United States | Financial data and analytics giant fined $62,000 by CalPrivacy in January 2026 for 313 days of non-registration as a data broker, showing the Delete Act reaches mainstream data companies, not only pe… |
| **SafeGraph** | United States | Places and foot traffic data company founded by Auren Hoffman that formerly sold device-level location data; sold Planned Parenthood visitor data until caught in 2022. |
| **Sensor Tower** | United States | App install/usage analytics via hidden VPN apps (Onavo-style). |
| **Skyhook Wireless** | United States | Wi-Fi and GPS location positioning SDK. |
| **Smartcar** | United States | Vehicle API platform; app-to-car data access. |
| **Spatial.ai** | United States | Demographic and behavioral enrichment on location data. |
| **Spokeo** | United States | People-search site aggregating names, addresses, phones, emails, social profiles, and property records into searchable person profiles sold by subscription. |
| **Thasos Group** | United States | Foot traffic data from mobile signals. |
| **TransUnion** | United States | Credit bureau that has expanded aggressively into marketing, identity resolution, and adtech through acquisitions, selling audience and identity data alongside credit services. |
| **TransUnion Marketing Solutions (TruAudience/Neustar)** | United States | Credit bureau TransUnion's marketing and identity business, built on the $3.1 billion Neustar acquisition (2021), offering identity resolution and audience targeting. |
| **TransUnion TruAudience** | United States | Identity and MAID resolution. |
| **TruthFinder** | United States | Subscription background-report and people-search service marketed with dramatic criminal-records advertising. |
| **UberMedia** | United States | Commercial adtech data broker whose location feeds powered PlanetRisk's VISR; reporting notes it was eventually kicked out of all four major ad exchanges; later acquired by Near. |
| **Venntel (Gravy Analytics subsidiary)** | United States | MAID-based location broker that historically sold ad-derived location data to ICE, CBP, FBI and others; subject of FTC action banning sale of sensitive location data. |
| **Venntel (Gravy Analytics)** | United States | Location data broker whose smartphone-derived database was bought by IRS-CI (2017-2018), CBP, ICE, and others. Subject of FTC order finalized 2025-01-14 for illegally selling location data. |
| **Veraset** | United States | SafeGraph spinoff selling bulk device-level GPS movement data (70B+ daily pings, 768M+ US devices) to governments, hedge funds, real estate, advertisers and other brokers. |
| **Verisk Analytics** | United States | Insurance analytics and data broker; its driving-behavior data exchange received telematics data from GM, Honda, and Hyundai vehicles for use in insurance underwriting. |
| **Whitepages** | United States | One of the oldest people-search and contact-data sites, offering reverse phone lookup, address history, and background reports; also sells identity verification APIs (Ekata was spun off and sold to M… |
| **X-Mode Social** | United States | Location data broker that paid app developers to embed its SDK and harvested GPS locations; banned from Apple and Google app stores in December 2020 yet continued receiving data, per AppCensus. |
| **X-Mode Social (Outlogic)** | United States | SDK-based location data broker that harvested data from apps including Muslim Pro and sold it to defense contractors serving US military and intelligence customers. |
| **X-Mode Social / Outlogic** | United States | Location SDK company (renamed Outlogic after acquisition by Digital Envoy) that paid app developers to embed its SDK and sold raw location data, including to US military contractors. |
| **Zumigo** | United States | Location aggregator that received real-time location access from carriers like T-Mobile and resold it to companies including Microbilt. |
| **LexisNexis Risk Solutions** | United States / United Kingdom | Risk data giant selling identity, insurance, telematics, and public-records analytics; its driving-behavior database ingested per-trip data from automakers including GM for insurer pricing. |

### Surveillance Vendors and Analytics  (97)

| Name | Country | What they do |
|:--|:--|:--|
| **Azimuth Security** | Australia | Exploit developer supplying Five Eyes government agencies. |
| **Fivecast** | Australia | OSINT collection and risk analytics platform for defense and intelligence customers. |
| **Echosec Systems (Flashpoint)** | Canada | Social media and dark web monitoring platform, acquired by Flashpoint. |
| **EXFO** | Canada | Network test and monitoring vendor with lawful-intercept-adjacent products. |
| **JSI Telecom** | Canada | Lawful intercept collection and analysis systems. |
| **Sandvine** | Canada | Deep packet inspection appliances. |
| **TargetTeam** | Cyprus | Cyprus-registered, Israeli-owned intelligence firm founded by alumni of Rayzone and Cognyte; its Stargetz system de-anonymizes Starlink users by correlating terminal signatures with phone advertising… |
| **WiSpear (MerlinX)** | Cyprus | Wi-Fi interception technology and surveillance vans; linked to the Intellexa founder network. |
| **Atos / Bull** | France | French IT group whose Bull unit built the Eagle mass-interception system. |
| **Thales (Amesys / Nexa)** | France | French defense group associated with the Amesys/Nexa mass-interception product lineage. |
| **Trovicor** | Germany | Monitoring centers for government communications interception; ex Nokia Siemens Networks intelligence unit. |
| **Utimaco** | Germany | Lawful interception management systems (LIMS) for telecom operators. |
| **Intellexa** | Greece | Spyware alliance marketing the Predator implant. |
| **Intellexa Consortium** | Greece/Cyprus/Ireland (multi-jurisdiction) | Decentralized web of companies founded by Tal Dilian that builds and sells the Predator spyware, capable of zero-click phone compromise, to government clients worldwide. |
| **Ability Inc** | Israel | Interception and geolocation systems (ULIN) for government customers. |
| **Allot Communications** | Israel | DPI and network intelligence vendor. |
| **Black Cube** | Israel | Private intelligence and corporate espionage firm. |
| **BriefCam** | Israel | Video synopsis and analytics software for surveillance footage. |
| **Bsightful** | Israel | Israeli firm reported by Forbes in 2020 to siphon masses of smartphone location data from the advertising ecosystem via demand-side platform access for intelligence customers. |
| **Candiru** | Israel | Mercenary spyware vendor targeting Windows and browsers, sold to governments. |
| **Cellebrite** | Israel | Mobile device forensics and extraction tools (UFED) sold to law enforcement worldwide. |
| **Cobwebs Technologies** | Israel | Israeli web intelligence (WEBINT/OSINT) company whose platform harvests open, deep and dark web plus location data for law enforcement and intelligence investigations. |
| **Cognyte** | Israel | Israeli security analytics company spun off from Verint, selling investigative analytics and web intelligence platforms to governments. |
| **Dani Arditi** | Israel | Former head of Israel's National Security Council and one of the owners of Insanet, the firm behind the ad-delivered Sherlock spyware revealed by Haaretz in 2023. |
| **Fifth Dimension** | Israel | Israeli AI-driven intelligence analytics firm. |
| **Insanet** | Israel | Israeli firm revealed by Haaretz in September 2023; owned by former defense establishment figures including ex-NSC head Dani Arditi; its Sherlock product delivers spyware through the online advertisi… |
| **ISA (Israel Security Academy and Enterprises)** | Israel | Israeli security company behind Patternz, a phone surveillance platform built on real-time bidding ad data, advertised as processing 90 TB daily and profiling roughly 5 billion user IDs for national… |
| **ISA (Patternz)** | Israel | Israel-registered company selling Patternz, a platform that exploits real-time bidding ad data from 600,000+ apps to profile more than 5 billion users with location precision reported as fine as 1 me… |
| **ISA (Patternz) and Nuviad** | Israel | Patternz used RTB bidstream data from hundreds of thousands of apps to build profiles on 5B+ users for national security agencies; Nuviad was the linked ad firm. |
| **NICE Systems** | Israel | Video surveillance, analytics, and legacy communications-intercept vendor. |
| **NSO Group** | Israel | Israeli maker of Pegasus spyware; the best-known player in the mercenary spyware market that firms like Intellexa compete in. |
| **Oosto (AnyVision)** | Israel | Facial recognition and video analytics vendor, formerly AnyVision. |
| **Paragon Solutions** | Israel | Maker of the Graphite mobile spyware platform. |
| **Patternz** | Israel | Previously unreported surveillance tool revealed by ICCL in November 2023 that ingests RTB bidstream data to profile a claimed five billion people, including movement routes and children. |
| **Patternz (ISA)** | Israel | ADINT platform built on bidstream data, marketed to security agencies worldwide as a way to track individuals' locations and devices via ad auctions. |
| **QuaDream** | Israel | Israeli spyware vendor behind the Reign implant; shut down in 2023. |
| **Rafi Ton** | Israel | CEO of ISA, seller of the Patternz phone-surveillance platform, and of adtech firm Nuviad; publicly stated Patternz analyzes behavior across more than 600,000 apps, per 404 Media's investigation. |
| **Rayzone Group** | Israel | Israeli cyber intelligence firm whose Echo product turns advertising ecosystem data into a government tracking tool; an early leader in ADINT, sold to law enforcement and intelligence agencies on mul… |
| **Septier Communication** | Israel | Cellular interception and lawful intercept hardware. |
| **Toka** | Israel | Offensive cyber and IoT-hacking capabilities sold to government agencies. |
| **Circles Technologies** | Israel/Cyprus | SS7-based phone geolocation and interception, affiliated with the NSO Group ecosystem. |
| **Voyager Labs** | Israel/USA | AI-based social media investigation platform sold to law enforcement; sued by Meta over scraping. |
| **Cobwebs Technologies / Penlink** | Israel/United States | Israeli-founded web intelligence firm (2015) acquired by Spire Capital in 2023 and merged with US vendor Penlink; operates Webloc, an ad-data geolocation surveillance system. |
| **Area S.p.A.** | Italy | Italian communications interception systems vendor. |
| **Hacking Team (Memento Labs)** | Italy | Italian spyware vendor (Remote Control System), rebranded Memento Labs. |
| **Innova S.p.A.** | Italy | Italian lawful intercept vendor. |
| **IPS S.p.A.** | Italy | Italian communications interception and monitoring vendor. |
| **Negg Group** | Italy | Italian spyware vendor. |
| **RCS Lab** | Italy | Italian lawful-intercept and spyware vendor (Hermit implant). |
| **SIO S.p.A.** | Italy | Italian spyware and interception vendor. |
| **Tykelab** | Italy | SS7 network surveillance and phone geolocation; subsidiary of RCS Lab. |
| **Social Links** | Netherlands | OSINT platform aggregating social media and open-source data for investigations. |
| **Endace** | New Zealand | Packet-capture hardware used in network monitoring and interception. |
| **Cytrox** | North Macedonia | Spyware developer behind Predator, part of the Intellexa alliance. |
| **Mollitiam Industries** | Spain | Spanish spyware and mass-monitoring vendor. |
| **Gamma Group** | UK/Germany | Maker of the FinFisher/FinSpy government spyware suite. |
| **Verint Systems** | USA/Israel | Lawful intercept and communications analytics vendor; spun off Cognyte. |
| **BAE Systems Applied Intelligence** | United Kingdom | Cyber and intelligence division of BAE Systems; sold mass-surveillance systems to foreign governments. |
| **Aelius Exploitation Technologies** | United States | Government-only bidstream and MAID analytics. |
| **Anomaly Six** | United States | Secretive Virginia government contractor founded by ex-military Babel Street alumni; embedded its own SDK in 500+ apps and claims ability to track roughly 3 billion devices, demoed by tracking CIA an… |
| **Anomaly Six (A6)** | United States | Alexandria/Northern Virginia commercial telemetry and location-intelligence firm founded 2018 by former military intelligence officers; famously demonstrated tracking of CIA and NSA personnel. Holds… |
| **Babel Street** | United States | Virginia OSINT and analytics contractor; its Locate X product lets government users geofence any area and follow individual devices across time using commercial ad-derived location data. |
| **Brendan Huff** | United States | Co-founder of Anomaly Six; former U.S. Army counterintelligence officer who previously managed Babel Street's relationship with the Defense Department, per WSJ reporting. |
| **Clearview AI** | United States | Facial recognition firm with a database of roughly 40 billion photographs scraped from the public internet by 2024, sold predominantly to law enforcement. |
| **Dataminr** | United States | Real-time alerting platform mining social media and open-source data for government and corporate clients. |
| **Digital Receiver Technology (DRT)** | United States | Maker of cell-site simulators known as dirtboxes. |
| **Flock Safety** | United States | Automated license plate reader (ALPR) camera network sold to police departments, HOAs, and businesses. |
| **Fog Data Science** | United States | Small US firm selling Fog Reveal, a web tool giving state and local police cheap access to billions of historical location points from over 250 million devices, searchable by geofence or ad ID. |
| **General Motors / OnStar** | United States | Automaker and telematics unit that sold driver geolocation and behavior data to consumer reporting agencies without consent via the Smart Driver feature; under FTC order finalized January 2026. |
| **Giant Oak** | United States | OSINT screening and behavioral analytics (GOST) sold to government agencies including DHS. |
| **Glimmerglass** | United States | Optical tap and cyber collection systems for signals intelligence. |
| **Harris Corporation** | United States | Original maker of the StingRay cell-site simulator, merged into L3Harris. |
| **HawkEye 360** | United States | RF geolocation from satellites, tracks RF emitters, not ad-bidstream. |
| **Jeffrey Chapman** | United States | Founder and CEO of Babel Street; former U.S. Navy intelligence officer, Naval Academy alumnus, and former senior Treasury Department executive; founded the company in 2009 as Agincourt Solutions, ren… |
| **Jeffrey Heinz** | United States | Co-founder of Anomaly Six; U.S. Army veteran who managed Babel Street's relationships with the Justice Department, U.S. Cyber Command, civilian federal agencies, and the intelligence community before… |
| **L3Harris** | United States | Defense contractor; makes the StingRay family of cell-site simulators. |
| **NetScout** | United States | Network visibility and deep packet inspection vendor. |
| **PacketForensics** | United States | Network interception and man-in-the-middle appliances. |
| **Palantir** | United States | Data integration and link-analysis platforms for government, intelligence, and law enforcement, including ICE. |
| **Palantir Technologies** | United States | Named in post-ruling commentary as DHS analytics contractor (reported contract up to 1 billion dollars) benefiting from purchased-data flows. |
| **PenLink** | United States | Nebraska-based digital investigations company serving US law enforcement; combined with Cobwebs Technologies under Spire Capital ownership to add AI-powered open-source and location intelligence. |
| **Penlink (Cobwebs Technologies)** | United States | Sells Webloc, an ad-data geolocation system developed by Israeli-founded Cobwebs, tracking up to 500M devices with 3-year histories. |
| **Penlink (incl. Cobwebs Technologies)** | United States | Sells Webloc, which converts consumer app and digital advertising location data into searchable investigative tools for law enforcement; acquired Israel-founded Cobwebs Technologies. |
| **Penlink (Pen-Link Ltd)** | United States | Lincoln, Nebraska digital-investigations firm. After merging with Cobwebs Technologies (2023) it sells Webloc (ad-based geolocation of ~500M devices), Tangles (OSINT), PLX (communications interceptio… |
| **PenLink (Pen-Link Ltd.)** | United States | Lincoln, Nebraska law-enforcement technology vendor. Sells Webloc (bulk commercial location data sourced from consumer apps and advertising networks) and Tangles (social media scraping plus API surve… |
| **PlanetRisk** | United States | Early pioneer of commercial location intelligence for government; spawned several successor firms. |
| **Reveal Technology** | United States | Veteran-founded defense technology company; products Farsight (geospatial) and Identifi (human terrain). Acquired Anomaly Six in January 2026 to add commercial location and behavioral-pattern intelli… |
| **Securus** | United States | Prison communications provider whose location-finding service let a Missouri sheriff track judges and others without legal process, triggering the FCC carrier investigations. |
| **Securus Technologies** | United States | Prison telecom provider whose location-lookup service let law enforcement locate nearly any US phone using carrier data purchased through aggregators, triggering the carrier location-data scandal. |
| **Semantic AI** | United States | Link-analysis and investigative analytics software for government and enterprise. |
| **ShadowDragon** | United States | OSINT link-analysis tools (SocialNet) sold to law enforcement. |
| **Skopenow** | United States | Automated OSINT people-search and investigation reporting platform. |
| **SS8 Networks** | United States | Lawful intercept platforms for telecom carriers. |
| **Torchlight AI** | United States | Pattern-of-life analytics from commercial location data for DoD/IC. |
| **Venntel** | United States | Gravy Analytics subsidiary that repackaged commercial location data for US government customers including ICE, CBP, FBI, IRS and DHS; marketed 15 billion location points daily from 250 million device… |
| **Venntel Inc.** | United States | Gravy Analytics subsidiary that repackaged adtech location data for government customers including DHS components. |
| **Zignal Labs** | United States | Social media monitoring and narrative intelligence platform. |

### Ad-Tech Firms (RTB / exchanges / SSPs / SDKs)  (83)

| Name | Country | What they do |
|:--|:--|:--|
| **IAB Europe** | Belgium | Brussels-based industry body that operates the Transparency and Consent Framework used for GDPR consent signaling in RTB; held joint controller for TC Strings and fined 250,000 euros. |
| **Index Exchange** | Canada | Privately held Canadian ad exchange/SSP connecting premium publishers to DSPs via real-time bidding. |
| **Pangle** | China | ByteDance-run mobile ad network that participated in Twitter's MoPub exchange, giving a China-based firm access to US bidstream data, disclosed in responses to Senator Wyden. |
| **Pangle (ByteDance)** | China | ByteDance's mobile ad network. |
| **Qihoo 360 / Baidu adtech** | China | Domestic MAID-equivalent tracking in China. |
| **Temu / Whaleco Services** | China/USA | E-commerce platform named as an RTB data recipient. |
| **Criteo** | France | French retargeting and commerce media company tracking users across thousands of partner websites to serve personalized ads. |
| **Adjust** | Germany | Mobile measurement and attribution firm, acquired by AppLovin in 2021, tracking app marketing performance across networks. |
| **Datarade** | Germany | Berlin-based online data marketplace connecting buyers and sellers of datasets, including ad-derived location data later shown to expose German and EU security personnel. |
| **AppsFlyer** | Israel | Israeli mobile measurement partner (MMP) attributing app installs and in-app events across ad networks; a central data conduit in mobile advertising. |
| **Nuviad** | Israel | Small ad platform linked in 404 Media reporting to ISA's Patternz surveillance tool, providing the advertising ecosystem access that fed RTB data into the platform. |
| **Eskimi** | Lithuania | Lithuanian demand-side advertising platform identified as the alleged upstream source of the Datastream Group dataset containing 3.6 billion location coordinates from German devices. |
| **Yandex / AppMetrica** | Russia | Russian tech giant whose AppMetrica analytics SDK, embedded in about 52,000 apps including VPN and messaging apps, sends device and network data to servers in Russia and Finland. |
| **Yandex AppMetrica** | Russia | Mobile analytics SDK with GPS collection. |
| **Muslim Pro** | Singapore | Mobile prayer application with over 98 million downloads; its location data collected via X-Mode SDK was sold onward to U.S. military contractors. |
| **LG Ad Solutions** | South Korea | LG's CTV ad business (formerly Alphonso, in which LG took a majority stake in 2021) monetizing webOS smart TV ACR data. |
| **Samsung Ads** | South Korea | Samsung's CTV advertising arm using ACR viewing data from the world's largest smart TV installed base for targeting and measurement. |
| **Samsung Electronics** | South Korea | TV maker whose ACR-driven Samsung Ads business was the target of the Texas AG suit; first manufacturer to settle (2026-02-26), agreeing to opt-in consent for Texans. |
| **MediaGo (Baidu USA)** | USA/China | Ad platform operated by Baidu USA. |
| **Avast** | United Kingdom | Antivirus vendor that sold user browsing data through subsidiary Jumpshot; paid $16.5 million to the FTC and was banned from selling browsing data for advertising. |
| **Amazon Ads** | United States | The largest retail media business in the world (~$56B+ annual ad revenue), monetizing shopping, Prime Video, Twitch, and device data with a closed-loop targeting and measurement stack. |
| **Apple** | United States | Platform owner that created the IDFA advertising identifier and then gated it behind App Tracking Transparency opt-in with iOS 14.5 in April 2021, collapsing deterministic mobile tracking on iOS. |
| **AT&T** | United States | US telecom carrier that sold customer location data to aggregators, ran ad-supported tracking programs, and built the Xandr adtech unit from AppNexus before selling it to Microsoft. |
| **Charles Manning** | United States | Founder and CEO of Kochava, the Idaho-based mobile measurement and data marketplace firm sued by the FTC in 2022 over sales of sensitive geolocation data; led the company's multi-year defense through… |
| **Comscore** | United States | Digital and cross-platform audience measurement company using panels, census tags, and TV set-top and ACR data; long-time Nielsen rival. |
| **DoubleVerify** | United States | Ad verification and measurement firm scoring brand safety, fraud, and viewability across the open web and CTV; its tags observe massive volumes of user-level ad traffic. |
| **Flurry Analytics** | United States | Mobile analytics and advertising tracking company owned by Yahoo/Verizon; publishes opt-in rate data for Apple's App Tracking Transparency framework. |
| **FullContact** | United States | Identity resolution company selling person-level enrichment APIs that turn an email, phone, or social handle into a full profile for marketers and fraud teams. |
| **General Motors OnStar** | United States | Automaker whose OnStar telematics unit collected per-trip driving behavior via the Smart Driver program and sold it to LexisNexis and Verisk, where insurers used it to raise premiums. |
| **Google** | United States | Operator of the largest RTB exchange; 2026 class action settlement forces an RTB Control setting stripping identifiers from bid requests for opted-in US users. |
| **Gracenote** | United States | Content metadata and recognition company powering program identification for TVs and cars; supplies the content IDs underlying much ACR-based measurement. |
| **Grindr** | United States | LGBTQ dating app whose ad-network data flows enabled the outing of Msgr. Burrill, the CLCR priest-tracking project, and lawsuits over shared HIV status data. |
| **H.I.G. Capital** | United States | Miami-based global private equity firm; owner of the PeopleConnect people-search roll-up. |
| **HUMAN Security** | United States | Bot mitigation and ad-fraud detection company (formerly White Ops) that fingerprints devices and traffic at internet scale to separate humans from bots. |
| **IAB Tech Lab** | United States | Industry standards body that maintains the OpenRTB specification whose Device, Geo, and User objects define how ifa, lat/lon, IP, and user IDs are carried in bid requests. |
| **InMarket Media** | United States | Advertising platform that collected precise location via its own apps and third-party SDK integrations, sorting consumers into nearly 2,000 audience segments for ad targeting. |
| **InMarket Media LLC** | United States | Digital marketing and data aggregator collecting location via its own apps and third-party SDK integrations. |
| **Instacart Ads** | United States | Grocery delivery platform's ad business monetizing basket-level purchase data across hundreds of retail banners for CPG targeting. |
| **Integral Ad Science** | United States | Ad verification vendor measuring viewability, fraud, and brand safety, processing bid-level and page-level data across billions of impressions daily. |
| **Kenneth Harlan** | United States | Executive of mobile ad firm MobileFuse LLC, arrested August 2025 and charged for his role in the round-tripping scheme that inflated Near Intelligence's revenue before its SPAC listing. |
| **Kroger Precision Marketing / 84.51** | United States | Kroger's data science subsidiary 84.51 and its retail media arm monetize loyalty-card purchase histories from most Kroger transactions for ad targeting and personalized pricing. |
| **LiveRamp** | United States | Identity resolution company (spun from Acxiom) whose RampID identity graph links online and offline identifiers for ad targeting; claims data on 700 million consumers. |
| **Lotame** | United States | Data management platform; bidstream enrichment. |
| **Magnite** | United States | Largest independent sell-side ad platform, formed from the merger of Rubicon Project and Telaria, strong in CTV via the SpotX acquisition. |
| **Meta** | United States | Fined EUR 200M under the DMA (2025-04-23) over the consent-or-pay personalized-advertising model on Facebook/Instagram. |
| **Meta Platforms** | United States | Second-largest digital advertiser globally; a walled garden whose Pixel and in-app ad systems have generated repeated privacy controversies, including sensitive data collection via tracking pixels on… |
| **Microsoft (Xandr / Microsoft Advertising)** | United States | Owner of former AppNexus/Xandr stack; sunset the Xandr Invest DSP 2026-02-28, consolidating buying into the AI-driven Microsoft Advertising Platform. Monetize SSP and Curate continue. |
| **Microsoft / Xandr** | United States | Microsoft's advertising exchange and DSP/SSP business, acquired from AT&T in 2022 (formerly AppNexus). A leaked Xandr file revealed 650,000-plus audience segments from 93 data providers. |
| **MobileFuse** | United States | Mobile ad network with location targeting. |
| **MobileFuse LLC** | United States | Programmatic mobile advertising platform; CEO Kenneth Harlan charged in the Near round-tripping scheme; MobileFuse also named in the SEC action. |
| **mParticle** | United States | Customer data platform focused on mobile-first brands, collecting and syndicating first-party behavioral data to ad and analytics partners. |
| **Neustar** | United States | Identity resolution, marketing analytics, and caller-ID data company; its OneID/Fabrick identity system links offline and online identifiers for ad targeting and measurement. |
| **Nielsen** | United States | TV and cross-media audience measurement incumbent whose panels and big-data integrations (including ACR data licensed from smart TV makers) underpin ad currency in the US. |
| **OneTrust** | United States | Largest consent management platform (CMP) vendor, providing cookie banners and privacy compliance tooling to websites implementing the TCF. |
| **OpenX** | United States | Independent ad exchange/SSP; paid a $2 million FTC settlement in December 2021 for COPPA violations after collecting personal data from child-directed apps and geolocation from opted-out users. |
| **Oracle Advertising** | United States | Oracle's former adtech and data broker arm (BlueKai, Datalogix, AddThis, Grapeshot, MOAT, ID Graph); once one of the largest third-party data marketplaces. |
| **Oracle Advertising (Oracle Data Cloud)** | United States | Former third-party data giant built from BlueKai (DMP), Datalogix (offline purchase data), AddThis, Grapeshot, and Moat; sold audience segments on billions of profiles before Oracle shut the whole bu… |
| **Placer.ai** | United States | Foot traffic analytics platform providing dashboards of visits to physical locations, built on SDK-sourced mobility panels. |
| **PubMatic** | United States | Independent sell-side platform (SSP) running programmatic auctions for publishers across web, app and CTV. |
| **Quantcast** | United States | Audience intelligence platform. |
| **Recrue Media** | United States | Ad agency hired by the Veritas Society (Wisconsin Right to Life) that drew geofences around Planned Parenthood buildings and parking lots using Near Intelligence's platform to target visitors with an… |
| **Roku** | United States | Largest US streaming OS by active accounts; its platform business is primarily advertising, monetizing viewing behavior, ACR on Roku TVs, and its ad exchange. |
| **Roundel** | United States | Target Corporation's retail media network, selling audiences built from Target Circle loyalty and guest transaction data across onsite and offsite placements. |
| **Samba TV** | United States | Independent ACR software vendor embedded in TVs from Sony, Sharp, TCL, Philips and others, selling viewership data for targeting and measurement. |
| **Segment** | United States | Customer data platform (CDP) that collects first-party event data from apps and sites and routes it to hundreds of downstream marketing and analytics tools. |
| **Sincera** | United States | Programmatic metadata firm acquired by The Trade Desk; its data now published free via OpenSincera (open.sincera.io, live 2025-06-06). |
| **SpaceX** | United States | Aerospace manufacturer and operator of Starlink satellite internet constellation. |
| **Spire Capital** | United States | U.S. private equity firm that owns Penlink and acquired Cobwebs Technologies, consolidating lawful-intercept and OSINT surveillance tooling. |
| **Starlink** | United States | Satellite internet constellation operated by SpaceX; Israeli firms demonstrated techniques to de-anonymize and track users via ad bidstream data. |
| **T-Mobile** | United States | US carrier expanding aggressively into advertising (T-Mobile Advertising Solutions), buying adtech firms and using subscriber app-usage data for ad targeting. |
| **Tapad** | United States | Cross-device identity graph vendor whose probabilistic device graph links phones, TVs, and browsers to households for targeting and measurement. |
| **The Trade Desk** | United States | Largest independent demand-side platform (DSP); creator of Unified ID 2.0, an email/phone-hash-based identifier meant to replace third-party cookies. |
| **Throtle** | United States | Identity resolution and data onboarding company specializing in healthcare and pharmaceutical marketing, linking patient-level identities deterministically for HIPAA-sensitive campaigns. |
| **Twitter MoPub** | United States | Twitter's mobile ad mediation subsidiary identified in the NCC Out of Control report as the hub relaying app user data to large numbers of downstream adtech third parties. |
| **Veritas Capital** | United States | New York private equity firm focused on government and technology companies; financial sponsor behind Babel Street. |
| **Veritas Society** | United States | Nonprofit created by Wisconsin Right to Life that ran geofenced anti-abortion ad campaigns targeting phones detected at abortion clinics, via ad agency Recrue Media and Near Intelligence data. |
| **Verizon** | United States | US telecom carrier with a long adtech history: UIDH supercookies, the Verizon Selects/Verizon Up programs, and ownership of AOL/Yahoo (Oath, later Verizon Media) until the 2021 Apollo sale. |
| **Vizio Inscape** | United States | Vizio's ACR data subsidiary that captured second-by-second viewing data from smart TVs and sold it linked to household demographics; the archetypal smart TV tracking case. |
| **Walmart Connect** | United States | Walmart's retail media network selling ads targeted with shopper transaction and loyalty data; acquired Vizio to add smart TV ACR data and CTV inventory. |
| **X (Twitter)** | United States | Ad-funded platform fined EUR 120M in the first DSA non-compliance decision (2025-12-05), partly for a deficient advertisement repository and blocking researcher data access. |
| **Xandr** | United States | Microsoft-owned real-time bidding platform accused by noyb of a 0 percent response rate to GDPR access and erasure requests and of holding inaccurate sensitive segment data. |
| **Microsoft (Xandr advertising)** | United States (EU HQ Ireland) | Target of Ireland's first class action (ICCL, 2025-05-26) over RTB broadcasts of intimate personal data by its advertising business. |
| **Singular** | United States/Israel | Mobile attribution and marketing analytics company competing in the MMP market. |

### Government Buyers  (40)

| Name | Country | What they do |
|:--|:--|:--|
| **El Salvador National Civil Police (PNC)** | El Salvador | Purchased Webloc in 2021 and 2022 per Citizen Lab, giving it ad-data geolocation surveillance capability. |
| **European Commission** | European Union | EU executive; expressed concern after the November 2025 Databroker Files showed its Berlaymont headquarters and staff exposed via purchasable location data, and issued staff ad-tracking guidance. |
| **Bundeswehr / German Federal Ministry of Defence** | Germany | Exposed in Databroker Files datasets; ministry acknowledged that essentially every soldier with a phone is exposed to ADINT risk. |
| **Hungarian civilian intelligence (NIK, Constitution Protection Office, NBSZ)** | Hungary | Three Hungarian intelligence bodies using Cobwebs/Webloc ad-data geolocation since early 2022, with licenses renewed March 2026 weeks before the 2026-04-12 elections. |
| **Hungarian intelligence services (Constitution Protection Office, National Information Centre, Special Service of National Security)** | Hungary | Secretly deployed Webloc since 2022, making Hungary the first confirmed EU member state using the ad-data mass tracking tool. |
| **NATO** | International (Brussels HQ) | 9,600 location pings from 543 devices found at NATO HQ in the Belgian preview datasets; NATO asked researchers not to identify tracked personnel. |
| **Israel Security Agency (Shin Bet / ISA)** | Israel | Israeli domestic security agency with a documented cellphone-tracking program and pending legal expansion of device-search powers. |
| **Bureau of Alcohol, Tobacco, Firearms and Explosives (ATF)** | United States | U.S. federal law enforcement agency under the Department of Justice; canceled its contract for PenLink's Webloc ad-tech location tracking system in June 2026 after congressional pressure and revelati… |
| **Defense Intelligence Agency (DIA)** | United States | DoD intelligence agency that buys commercial smartphone location data in bulk and permits warrantless queries of US device locations with internal approval, per a January 2021 memo to Senator Wyden. |
| **Department of Homeland Security (DHS)** | United States | Parent department of CBP, ICE and the Secret Service; spent millions on Venntel and Babel Street commercial telemetry data for immigration and border enforcement starting around 2017-2018. |
| **DOJ National Security Division** | United States | Runs the Data Security Program (EO 14117 rule) restricting bulk US sensitive personal data transfers, including precise geolocation, to countries of concern. |
| **Federal Bureau of Investigation (FBI)** | United States | Admitted in March 2023 (Director Wray) to past purchases of ad-derived US location data for a national security pilot; in March 2026 Director Kash Patel declined to rule out buying Americans' locatio… |
| **In-Q-Tel** | United States | The CIA's venture capital arm; supplied seed funding to PlanetRisk, the contractor that built the Locomotive/VISR phone tracking capability from commercial ad data, per Means of Control. |
| **Internal Revenue Service, Criminal Investigation (IRS-CI)** | United States | Subscribed to Venntel's commercial phone-location database in 2017 and 2018 and queried it without court orders; Wyden and Warren requested an IG investigation in 2020. |
| **IRS Criminal Investigation (IRS-CI)** | United States | Subscribed to Venntel's location database in 2017-2018 (12,000 queries per year) and searched it without court orders to try to locate suspects; use investigated by TIGTA. |
| **National Security Agency (NSA)** | United States | US signals intelligence agency; admitted in declassified 2023 correspondence to buying commercially available netflow data covering domestic internet communications without warrants. |
| **Office of Senator Ron Wyden** | United States | Leading congressional investigator of the ad-tech surveillance pipeline: Near/Veritas letter (2024-02), Patternz inquiries to Google, and the 2026-05 servicemember location data letter. |
| **Office of the Director of National Intelligence (ODNI)** | United States | Commissioned the Senior Advisory Group panel report on commercially available information (January 2022, declassified June 2023) that acknowledged the IC's large, poorly tracked CAI purchases. |
| **Senator Ron Wyden** | United States | Oregon senator leading oversight of government purchases of ad-derived data since 2020: DIA memo, NSA netflow disclosure, IRS and DHS investigations, and the Fourth Amendment Is Not For Sale Act. |
| **State of Montana** | United States | US state; first to close the law-enforcement data broker loophole via SB 282 (2025). |
| **Texas Secretary of State** | United States | Administers the Texas data broker registry under the Texas Data Broker Law (Bus. & Com. Code ch. 509), as amended by SB 2121 and SB 1343 effective 2025-09-01. |
| **U.S. Attorney's Office, Southern District of New York** | United States | Brought the August 2025 criminal case against Near Intelligence and MobileFuse executives. |
| **U.S. Court of Appeals for the Fourth Circuit** | United States | Remand court. Its 7-7 en banc split (2025) was vacated; on remand it must decide particularity, probable cause at each step of the three-step Google protocol, and the good-faith exception. |
| **U.S. Customs and Border Protection** | United States | DHS border agency that bought Venntel and Babel Street location data access and tapped advertising-ecosystem data to track movements. |
| **U.S. Customs and Border Protection (CBP)** | United States | Federal agency; purchased Locate X and Venntel data; in Mar 2026 officially acknowledged the RTB bidstream as a source of its surveillance location data. |
| **U.S. Department of Homeland Security (DHS)** | United States | Federal department; Venntel customer for commercial location data. |
| **U.S. Department of Justice** | United States | Federal prosecutor that used a deferred prosecution agreement to extract $150M from Epsilon for selling consumer lists to elder-fraud schemes, and prosecuted the responsible executives. |
| **U.S. Immigration and Customs Enforcement** | United States | DHS agency that is a major downstream buyer of commercial location data and surveillance tooling (Venntel, Babel Street, Penlink Tangles/Webloc). |
| **U.S. Immigration and Customs Enforcement (ICE)** | United States | Federal agency; buyer of Webloc, Venntel data, and LexisNexis database access; issued a Jan 2026 RFI soliciting ad-tech surveillance tools. |
| **U.S. Supreme Court** | United States | Decided Chatrie v. United States, No. 25-112, on 2026-06-29 (6-3, Kagan majority), holding geofence acquisition of Google Location History is a Fourth Amendment search; vacated and remanded to the Fo… |
| **US Central Command (CENTCOM)** | United States | Combatant command that reported multiple threat reports of adversary exploitation of commercial location data to target or surveil US personnel in theater. |
| **US Central Command (USCENTCOM)** | United States | Confirmed in May 2026 that it 'has received multiple threat reports concerning adversary exploitation of commercial location data to target or surveil US personnel in theater,' including during Opera… |
| **US Customs and Border Protection (CBP)** | United States | Used Venntel and Babel Street location data for border enforcement; paid Venntel $476,000 in August 2020; told Wyden in September 2023 it would stop using commercial telemetry data after FY2023. |
| **US Department of Homeland Security (DHS)** | United States | Awarded Penlink a 2.9M dollar no-bid contract (potential 8.3M) for the PLX platform; DHS documentation shows real-time location with timestamps sourced from Penlink since at least 2022. |
| **US Department of Justice Antitrust Division** | United States | Brought United States v. Google, winning the April 2025 ruling that Google monopolized ad exchange and publisher ad server markets; seeking structural remedies. |
| **US Immigration and Customs Enforcement (ICE)** | United States | Used Venntel location data to identify immigrants later arrested; ended purchases in 2023 after oversight, then resumed in 2025 with Penlink Webloc/Tangles and renewed Venntel testing. |
| **US Immigration and Customs Enforcement (ICE) / Homeland Security Investigations (HSI)** | United States | DHS component. Issued the 2026-01-23 'FY26 RFI: Big Data & Ad Tech' seeking ad-tech-compliant location data and analytics for criminal, civil, and administrative investigations; holds 2025 PenLink We… |
| **US Secret Service** | United States | Used Babel Street's Locate X; admitted in 2024 it took no steps to verify user consent behind the location data despite claiming the data was consensually collected. |
| **US Special Operations Command (USSOCOM)** | United States | Military command that bought access to Babel Street's Locate X and paid Anomaly Six for commercial telemetry feeds, including a $589,500 SOCAFRICA purchase in September 2020. |
| **US Treasury OFAC** | United States | Sanctions authority that designated Intellexa Consortium entities and executives in March and September 2024, the first spyware-related sanctions of their kind. |

### Regulators and Enforcers  (37)

| Name | Country | What they do |
|:--|:--|:--|
| **ACCC** | Australia | Australian Competition and Consumer Commission; its March 2024 Digital Platform Services Inquiry report examined data brokers and data firms operating in Australia. |
| **OAIC** | Australia | Office of the Australian Information Commissioner; made submissions on data broker privacy risks to the ACCC inquiry and enforces the Privacy Act. |
| **Belgian Data Protection Authority** | Belgium | The APD/GBA, which issued the landmark February 2022 decision that the TCF violates the GDPR and fined IAB Europe. |
| **Belgian Data Protection Authority (APD/GBA)** | Belgium | Issued the 2022 TCF decision against IAB Europe largely upheld on appeal in May 2025. |
| **Office of the Privacy Commissioner of Canada (OPC)** | Canada | Canadian federal privacy regulator; led the joint Tim Hortons location tracking investigation (PIPEDA Findings 2022-001) with three provincial authorities. |
| **Cyberspace Administration of China (CAC)** | China | Chinese internet regulator; fined Didi Global 8.026 billion yuan in July 2022 for data security and personal information violations including precise location collection. |
| **Autorite de la concurrence** | France | Fined Apple EUR 150M on 2025-03-31 over ATT implementation asymmetries. |
| **CNIL** | France | French data protection authority; fined Criteo 40 million euros in 2023 for consent failures in targeted advertising. |
| **Bundeskartellamt** | Germany | German antitrust authority forcing Apple to neutralize ATT prompt design; examining Apple ad attribution with the European Commission (Article 102 TFEU). |
| **Irish Data Protection Commission (DPC)** | Ireland | Lead EU GDPR supervisor for most big tech; sued by ICCL for failing to investigate Google's RTB bidstream broadcast for over five years. |
| **Irish Data Protection Commission (Irish DPC / DPC)** | Ireland | Lead EU regulator for Google and most big tech firms; criticized for slow handling of the 2018 Google RTB complaint, leading to ICCL litigation. |
| **Datatilsynet** | Norway | Norwegian Data Protection Authority; imposed the NOK 65 million Grindr fine over unlawful sharing of user data with adtech partners, upheld through appeals. |
| **Information Commissioner's Office (ICO / UK ICO)** | United Kingdom | UK data protection authority; published the 2019 adtech/RTB update report, issued the 2020 Experian data broking enforcement notice, and is running a 2025 online tracking strategy covering cookie ban… |
| **UK Competition and Markets Authority (CMA)** | United Kingdom | Released Google from Privacy Sandbox commitments on 2025-10-17, concluding competition concerns no longer arise, enabling the Sandbox shutdown. |
| **UK Information Commissioner's Office (ICO)** | United Kingdom | Publicly opposed Google's fingerprinting policy reversal; warned consent requirements still apply to fingerprinting. |
| **California Office of the Attorney General (Rob Bonta)** | United States | Enforces the CCPA; announced a location data industry investigative sweep on 2025-03-10 targeting ad networks, app providers, and data brokers. |
| **California Privacy Protection Agency** | United States | California privacy regulator (CalPrivacy) administering the DELETE Act data broker registry and the DROP deletion platform; launched a Data Broker Enforcement Strike Force in November 2025. |
| **California Privacy Protection Agency (CPPA / CalPrivacy)** | United States | Administers the Delete Act data broker registry and the DROP deletion platform; runs Delete Act enforcement. |
| **California Privacy Protection Agency (CPPA)** | United States | California regulator administering the Delete Act data broker registry and the DROP bulk deletion portal, with enforcement deadlines from August 2026. |
| **Connecticut Department of Consumer Protection** | United States | Agency designated by Connecticut SB 4 (2026) to run the new annual data broker registry starting 2027-01-01. |
| **Consumer Financial Protection Bureau** | United States | Proposed in December 2024 to treat data brokers as consumer reporting agencies under the FCRA, then withdrew the rule on May 15, 2025 after the administration change. |
| **Consumer Financial Protection Bureau (CFPB)** | United States | Proposed the Regulation V rule treating data brokers as FCRA consumer reporting agencies (NPRM published 2024-12-13). |
| **DHS Office of Inspector General (Joseph Cuffari)** | United States | DHS internal watchdog. Issued OIG-23-61 (2023-09-28) finding CBP, ICE, and Secret Service violated DHS privacy policy and the E-Government Act by procuring commercial telemetry data without approved… |
| **Federal Communications Commission** | United States | Fined AT&T, Verizon, T-Mobile and Sprint nearly $200 million in April 2024 for selling subscriber real-time location data; its forfeiture authority survived Supreme Court review in June 2026. |
| **Federal Trade Commission** | United States | US consumer protection regulator that has brought the location data broker enforcement wave: X-Mode, InMarket, Kochava, Gravy/Venntel, Mobilewalla. |
| **Federal Trade Commission (FTC)** | United States | US consumer protection regulator that banned X-Mode/Outlogic, InMarket, and Gravy Analytics/Venntel from selling sensitive precise location data in 2024-2025 enforcement actions. |
| **Government Accountability Office (GAO)** | United States | Congressional audit agency. |
| **Maryland Office of the Attorney General** | United States | Exclusive enforcer of the Maryland Online Data Privacy Act (MODPA), effective 2025-10-01; violations treated as unfair or deceptive trade practices under the Maryland Consumer Protection Act. |
| **New Jersey Division of Consumer Affairs** | United States | Unit of the NJ Department of Law and Public Safety that will establish and maintain the public data broker and data collector registry under A5328 (P.L.2026, c.25). |
| **New Jersey Division of Consumer Affairs (DCA)** | United States | State regulatory body charged with enforcing New Jersey's consumer protection laws, including the administration of the P.L.2026, c.25 data broker and data collector registry starting in March 2027. |
| **Oregon Department of Justice** | United States | Enforces the Oregon Consumer Privacy Act, including HB 2008's ban on selling precise geolocation data (1,750-foot radius) effective 2026-01-01; also administers Oregon's separate data broker registry… |
| **Texas Attorney General** | United States | Sued Samsung, Sony, LG, TCL and Hisense in December 2025 over ACR screen fingerprinting under Texas CUBI and DTPA; Samsung settled 2026-02-26. |
| **Texas Office of the Attorney General** | United States | Most aggressive state privacy enforcer; created a dedicated privacy enforcement team in 2024, runs the Texas Data Broker Law registration sweep, sued Allstate/Arity, and won $1.375 billion from Googl… |
| **Texas Office of the Attorney General (Ken Paxton)** | United States | Most aggressive state privacy enforcer; enforces TDPSA and the Texas Data Broker Law. |
| **Treasury Inspector General for Tax Administration (TIGTA)** | United States | Treasury watchdog over IRS. July 2026 report found the IRS has 1,120+ data-sharing agreements with outside organizations, some it cannot identify, with no centralized database. |
| **U.S. Securities and Exchange Commission (SEC)** | United States | Filed parallel civil fraud charges against Near Intelligence and MobileFuse executives (Litigation Release LR-26469, August 2025). |
| **Vermont Attorney General** | United States | Enforces Vermont's data broker law (first-in-nation registry, 2018), significantly amended by H.211 (signed 2026-06-16, effective 2027-01-01); also conducting Age-Appropriate Design Code (Act 63) rul… |

### Researchers, Journalists and Watchdogs  (42)

| Name | Country | What they do |
|:--|:--|:--|
| **Wolfie Christl** | AT | Vienna-based researcher and co-founder of Cracked Labs; documented Patternz internals, the Webloc geolocation system, and corporate surveillance in everyday life; research partner on ICCL's RTB secur… |
| **Cracked Labs** | Austria | Vienna nonprofit founded by Wolfie Christl researching corporate surveillance; exposed Xandr's 650,000 ad targeting segments and documented the Webloc ad-based geolocation surveillance system. |
| **noyb** | Austria | Max Schrems' European privacy NGO; filed the July 2024 GDPR complaint against Microsoft's Xandr with the Italian Garante over RTB data practices. |
| **noyb (None of Your Business)** | Austria | Max Schrems' European privacy NGO filing mass GDPR complaints, including 500 plus draft complaints over unlawful cookie banners and dark patterns. |
| **Citizen Lab** | Canada | University of Toronto research lab; published the Dec 2025 analysis of PenLink's Webloc and documents the mercenary spyware industry. |
| **The Citizen Lab** | Canada | University of Toronto research lab documenting surveillance vendors; published the April 2026 Webloc/Penlink report on ad-based geolocation surveillance. |
| **Exodus Privacy** | France | French nonprofit running a static-analysis platform that fingerprints tracker SDKs embedded in Android APKs; its 2017 audit found 44 trackers across 300+ popular apps. |
| **Predicta Lab** | France | Security firm whose CEO Baptiste Robert analyzed the leaked Gravy Analytics dataset, showing devices at the White House, Kremlin, Vatican, and military bases and demonstrating de-anonymization. |
| **Johnny Ryan** | IE | Senior fellow at the Irish Council for Civil Liberties leading its Enforce unit; author of the 2023 Europe's/America's hidden security crisis reports on real-time bidding data reaching foreign advers… |
| **Irish Council for Civil Liberties** | Ireland | NGO whose Enforce unit, led by Senior Fellow Johnny Ryan, drives GDPR complaints and litigation against real-time bidding across the EU. |
| **Irish Council for Civil Liberties (ICCL)** | Ireland | Dublin NGO whose Enforce unit, led by Johnny Ryan, produced the defining research on RTB as a security and privacy hazard, including the 2023 'Europe's hidden security crisis' and 'America's hidden s… |
| **Irish Council for Civil Liberties (ICCL) / Enforce unit** | Ireland | Civil liberties organization whose Enforce unit (director Dr Johnny Ryan) litigates and publishes on Real-Time Bidding as a surveillance channel: RTB scale reports (294 billion US / 197 billion EU br… |
| **Irish Council for Civil Liberties (ICCL) / ICCL Enforce** | Ireland | Leads RTB accountability litigation: v DPC over refusal to investigate Google RTB, first Irish class action v Microsoft (2025-05-26), and the January 2025 FTC complaint with EPIC. |
| **Irish Council for Civil Liberties (ICCL) Enforce** | Ireland | Irish NGO whose Enforce unit, led by Senior Fellow Johnny Ryan, documents RTB as 'the biggest data breach ever recorded' (hundreds of billions of daily broadcasts) and litigates against the ad tech i… |
| **Norwegian Consumer Council** | Norway | Government-funded consumer protection organization (Forbrukerradet) that published the January 2020 Out of Control report on adtech data sharing by 10 popular apps to 135+ third parties. |
| **American Civil Liberties Union (ACLU)** | United States | Civil liberties organization whose FOIA litigation produced thousands of pages of DHS Venntel/Babel Street records in 2022 and which campaigns for the Fourth Amendment Is Not For Sale Act. |
| **AppCensus** | United States | Academic watchdog that exposes SDK data leakage. |
| **Atlas Data Privacy Corp** | United States | Privacy-tech company that demonstrated Locate X tracking harms and filed 151 New Jersey Daniel's Law lawsuits in 2024 for 20,000+ law enforcement officers. |
| **Atlas Data Privacy Corporation** | United States | Data removal company that, as assignee for about 19,000 New Jersey judges and law enforcement officers, filed 140+ Daniel's Law suits against data brokers in 2024 and more in 2025. |
| **Atlas Privacy** | United States | Data removal company whose investigators obtained access to Babel Street's Locate X with minimal vetting and demonstrated tracking of phones to abortion clinics; suing Babel Street under New Jersey's… |
| **Byron Tau** | United States | Investigative journalist, formerly of The Wall Street Journal, author of Means of Control (2024); broke the Anomaly Six, Venntel/CBP, and gig-app SIGINT stories and documented the ex-IC to adtech dat… |
| **Catholic Laity and Clergy for Renewal** | United States | Denver nonprofit that spent about 4 million dollars buying hookup app tracking data to identify gay priests and share findings with bishops. |
| **Center for Democracy & Technology** | United States | Said the ruling slammed the door shut on treating phone location data as freely available to police; staff co-authored the Tech Policy Press loophole analysis. |
| **Consumer Reports** | United States | Nonprofit product-testing and investigative organization whose Digital Lab investigates smart TV snooping, loyalty data, and ran the 2025 Kroger secret shopper profiles investigation. |
| **Demand Progress** | United States | Advocacy group that organized the 2026-03-19 letter from roughly 130 civil society organizations opposing FISA Section 702 reauthorization until the data broker loophole is closed. |
| **Duke University Sanford Tech Policy (Data Brokerage Project)** | United States | Justin Sherman's research team that bought sensitive data on US military personnel for as little as 0.12 dollars per record and documented brokers selling Americans' mental health data. |
| **Electronic Frontier Foundation** | United States | Digital rights organization that exposed Fog Data Science, Veraset's DC deal, and Locate X vetting failures, and campaigns against the data broker loophole. |
| **Electronic Frontier Foundation (EFF)** | United States | Digital rights group tracking government location data purchases, FTC broker enforcement, Locate X, and ICE procurement (2026 surveillance shopping spree analysis). |
| **Electronic Privacy Information Center (EPIC)** | United States | Washington DC privacy advocacy and research organization that files FTC complaints and reports on data brokers, ACR tracking, and location data sales. |
| **EPIC (Electronic Privacy Information Center)** | United States | Washington DC privacy advocacy group tracking FTC data broker enforcement and testifying for state geolocation sale bans (e.g. Virginia S.338). |
| **Future of Privacy Forum** | United States | DC think tank producing detailed trackers and analyses of state data broker and privacy laws; source for the NJ data broker/data collector analysis and Connecticut legislative history. |
| **Institute for Justice** | United States | Litigation shop pushing the Chatrie logic onto ALPR databases; attorney Michael Soyfer quoted arguing courts should scrutinize what is in the database, not just what police accessed. |
| **Jack Poulson** | United States | Former Google research scientist turned transparency researcher and journalist; runs All-Source Intelligence and Tech Inquiry, documenting surveillance contractors including Anomaly Six and PlanetRis… |
| **Joseph Cox** | United States | Investigative journalist and co-founder of 404 Media; broke the Secret Service Locate X purchase, SOCOM's Anomaly Six payment, the Patternz investigation, and the 2024 Locate X abortion clinic tracki… |
| **Legal Aid Society Digital Forensics Unit** | United States | Public defender digital forensics team; its Decrypting a Defense newsletter (2026-07-06) covered Chatrie plus protester phone extractions and World Cup surveillance buildout. |
| **NACDL (National Association of Criminal Defense Lawyers)** | United States | Issued 2026-06-29 release; its Fourth Amendment Center (Michael Price) helped litigate. Maintains the Chatrie litigation resource page useful for tracking remand filings. |
| **Planned Parenthood** | United States | Healthcare nonprofit providing reproductive services; visitors to 600 clinics were targeted with geofenced anti-abortion ads via Near and SafeGraph data. |
| **Princeton CITP** | United States | Princeton Center for Information Technology Policy, home of the OpenWPM tool and the 2016 1-million-site tracking measurement by Englehardt and Narayanan. |
| **Project On Government Oversight (The Constitution Project)** | United States | Policy counsel Don Bell: the ruling shows Congress needs to make it illegal to purchase data from third party companies without a warrant. |
| **Sam Biddle** | United States | Technology reporter at The Intercept; co-authored the April 2022 expose showing Anomaly Six demonstrating its tracking of CIA and NSA employees' phones during a pitch to Zignal Labs. |
| **Transparency Cascade Press (Capture Cascade Timeline)** | United States | Documentary timeline archive; its Chatrie event entry flags the open lead that DHS/ICE legal memos may cabin Chatrie to Google-style demands while preserving broker purchases. |
| **University of Washington Tech Policy Lab** | United States | UW research lab (with the Security and Privacy Research Lab) that produced the 2017 ADINT paper showing targeted ads can be bought to track individuals by MAID. |

### News Outlets  (18)

| Name | Country | What they do |
|:--|:--|:--|
| **L'Echo** | Belgium | Belgian French-language financial daily; partner in the Targeting the EU investigation on 278 million Belgian location pings. |
| **Le Monde** | France | French daily; partner in the November 2025 Databroker Files EU investigation. |
| **Bayerischer Rundfunk (BR)** | Germany | Bavarian public broadcaster whose data journalism team (BR Data/AI + Automation Lab) co-ran the Databroker Files. |
| **netzpolitik.org** | Germany | German digital rights news outlet that, with Bayerischer Rundfunk, ran the Databroker Files investigations exposing ad-tech location data risks to German and EU security. |
| **netzpolitik.org and Bayerischer Rundfunk** | Germany | German partners in the Databroker Files investigations exposing US military personnel tracking in Germany via broker data (with WIRED). |
| **Haaretz** | Israel | Israeli newspaper whose investigations documented the ADINT industry, including Rayzone's Echo and the May 2026 TargetTeam Stargetz/Starlink de-anonymization expose. |
| **BNR Nieuwsradio** | Netherlands | Dutch business news radio station; partner in the November 2025 Databroker Files EU investigation analysing Belgian location pings. |
| **NRK** | Norway | Norwegian public broadcaster whose journalist Martin Gundersen used GDPR requests to trace app location data through Predicio and Complementics to Gravy Analytics and Venntel. |
| **VSquare** | Poland | Central European investigative outlet that, with Citizen Lab, documented Hungarian intelligence use of Webloc ahead of the 2026 elections. |
| **404 Media** | United States | Journalist-owned outlet founded by ex-Motherboard reporters; broke the Locate X abortion clinic tracking story and first reported the Gravy Analytics hack. |
| **Krebs on Security** | United States | Brian Krebs' investigative security blog covering data broker breaches (National Public Data, Radaris) and policy rollbacks like the CFPB data broker rule withdrawal. |
| **Tech Policy Press** | United States | Published the window's most detailed analysis of the broker/MAID workaround and legislative fix (2026-07-10). |
| **Techdirt** | United States | Tech policy outlet (Karl Bode) tracking the adtech-to-surveillance pipeline and data-broker sales of military location data. |
| **The Markup** | United States | Nonprofit data-driven investigative outlet; analyzed the 650,000-segment Xandr file with netzpolitik.org and covers FTC data broker enforcement. |
| **The Markup / CalMatters** | United States | Nonprofit investigative tech newsroom (now part of CalMatters) behind Pixel Hunt, Blacklight and data broker accountability reporting that triggered congressional findings in 2026. |
| **The Pillar** | United States | Catholic newsletter that purchased commercially available app signal data to out USCCB official Jeffrey Burrill as a Grindr user in July 2021. |
| **The Record (Recorded Future News)** | United States | Broke the Flock Safety post-Chatrie pushback and the ALPR-as-next-target framing (2026-07-10). |
| **PPC Land** | Unknown | Trade outlet covering programmatic advertising, DSPs/SSPs and ad tech policy, useful for industry-side detail on RTB litigation and TCF changes. |


<a id="timeline-of-receipts"></a>
## `> timeline_of_receipts`

The 172 most consequential dated incidents (FTC actions, breaches, exposures, court rulings, and new laws) of 302 total events in the database, grouped by year. Upcoming compliance deadlines are included.

<!-- 172 significant of 302 total events -->


**2016**

| Date | Event | Result |
|:--|:--|:--|
| 2016-03-07 | **FCC Verizon supercookie consent decree** Verizon settled the FCC investigation into UIDH supercookie header injection used for ad targeting without disclosure, paying $1.35M and agreeing to opt-in consent for third-party UIDH shar… | $1.35M fine, three-year compliance plan, opt-in consent requirement |

**2017**

| Date | Event | Result |
|:--|:--|:--|
| 2017-02-06 | **FTC and New Jersey settle with Vizio over Inscape ACR tracking** Vizio and Vizio Inscape Services settled charges of collecting viewing histories from 11 million smart TVs without consent and selling the data with demographics attached. | $2.2M payment, deletion of pre-2016 data, affirmative consent required, biennial privacy… |

**2018**

| Date | Event | Result |
|:--|:--|:--|
| 2018-06 | **Carpenter v. United States decided** The Supreme Court held that law enforcement needs a warrant to obtain historic cell-site location data from a carrier. The government's response was to buy equivalent data from brokers, whe… | Source: Supreme Court, 585 U.S. 296 (2018) |

**2019**

| Date | Event | Result |
|:--|:--|:--|
| 2019-01-08 | **Motherboard bounty hunter phone tracking test** Joseph Cox paid a bounty hunter 300 dollars to locate a T-Mobile phone using real-time carrier location data resold through Zumigo and Microbilt; about 250 bounty hunters had similar access. | Carriers pledged to end location aggregator sales; senators demanded FCC/FTC investigatio… |

**2020**

| Date | Event | Result |
|:--|:--|:--|
| 2020 | **Sensor Tower covert VPN data collection exposed** BuzzFeed News exposed that Sensor Tower collected user data through hidden VPN apps, in a method structurally similar to Facebook's discontinued Onavo product. | Source: BuzzFeed News |
| 2020-01-14 | **Norwegian Consumer Council publishes Out of Control** Traffic analysis of 10 popular apps documents transmission of GPS, IP, and Android Advertising ID to at least 135 adtech third parties; GDPR complaints filed the same day against Grindr and… | Led to the Norwegian DPA's 65M NOK fine against Grindr (2021) and catalyzed EU adtech enf… |
| 2020-02 | **WSJ reveals Venntel sales to ICE and CBP** The Wall Street Journal reported that Venntel sold access to smartphone location data drawn from ordinary apps to ICE and CBP, which used it for immigration arrests and border enforcement w… | Kicked off years of congressional inquiries (Wyden), FOIA litigation (ACLU) and eventual… |
| 2020-08 | **Secret Service Locate X purchase revealed** FOIA documents obtained by Joseph Cox confirm the Secret Service paid $35,844 for Babel Street's Locate X covering September 2017 to September 2018. | Concrete contract evidence of warrantless location data purchases by federal law enforcem… |
| 2020-11-16 | **Motherboard Muslim Pro / X-Mode investigation** Motherboard revealed Muslim Pro and other apps sent granular location data to X-Mode, which sold it to US military contractors. | Apple and Google banned the X-Mode SDK from their app stores in December 2020; Muslim Pro… |
| 2020-11-16 | **Motherboard exposes X-Mode/Muslim Pro military data pipeline** Motherboard showed the US military obtained app location data via Babel Street's Locate X and via X-Mode SDK data from apps including Muslim Pro, sold through defense contractors. | Muslim Pro cut ties with X-Mode; Apple and Google later banned the X-Mode SDK from their… |
| 2020-11-16 | **Muslim Pro location data sold toward US military use** Motherboard revealed X-Mode harvested location data from Muslim Pro and other Muslim-focused apps and sold it to defense contractors serving the US military. | Muslim Pro terminated all data partners; Apple and Google banned the X-Mode SDK; FTC late… |
| 2020-12-03 | **NRK GDPR supply chain trace published** NRK journalist Martin Gundersen used GDPR access requests to document how location data from Sygic and Funny Weather apps flowed through Predicio and Complementics to Gravy Analytics and Ve… | First public sketch of the SDK-to-aggregator-to-government chain; contributed to Google's… |

**2021**

| Date | Event | Result |
|:--|:--|:--|
| 2021 | **CDC buys SafeGraph location data** CDC paid SafeGraph 420,000 dollars for a year of aggregated location data, used to analyze curfew compliance, school visits, and policy effectiveness including in the Navajo Nation (reveale… | Contract disclosed via FOIA; fueled congressional scrutiny of government data purchases. |
| 2021 | **Digital Envoy acquires X-Mode, renames it Outlogic** X-Mode Social transferred most operations to Outlogic as part of its 2021 acquisition by Digital Envoy after app-store bans over its military data sales. | Rebranded broker later hit with the FTC's first sensitive-location-data ban. |
| 2021-01-15 | **DIA memo to Wyden admits warrantless US location queries** DIA memo disclosed the agency buys commercial smartphone location data including US device locations and had queried the US segment five times in 2.5 years with internal approval only. | Established the IC's post-Carpenter legal theory that purchased data requires no warrant;… |
| 2021-04 | **LexisNexis ICE contract revealed** The Intercept reported that LexisNexis Risk Solutions holds a direct contract with ICE providing database access covering hundreds of millions of individuals. | Source: The Intercept |
| 2021-04-26 | **Apple enforces App Tracking Transparency in iOS 14.5** IDFA access becomes opt-in via a mandatory system prompt; global opt-in rates settle around 15-25%, breaking deterministic cross-app tracking and attribution on iOS. | Meta and other ad platforms lost billions in attributed revenue; industry shifted toward… |
| 2021-06 | **Google bans SafeGraph SDK from Play Store** Google gave developers seven days to remove SafeGraph's location-harvesting SDK from Android apps, following Motherboard reporting on SafeGraph selling user location data. | SafeGraph pivoted to places/POI data and pushed raw movement data into spinoff Veraset. |
| 2021-12-15 | **Norwegian DPA finalises Grindr GDPR fine** Datatilsynet issues its final NOK 65 million fine against Grindr for sharing user data with advertising partners without valid consent, reduced from an initially notified NOK 100 million. | Fine upheld by the Privacy Appeals Board and confirmed in 2023; landmark European adtech… |

**2022**

| Date | Event | Result |
|:--|:--|:--|
| 2022 | **Anomaly Six demo tracking NSA/CIA staff** Anomaly Six demoed tracking NSA and CIA staff to Fort Meade and Langley using purchased ad-tech data, with no hack, court order, or employee awareness. | Source: WSJ + 404 Media |
| 2022 | **Post-Dobbs location data abortion surveillance documented** After Dobbs v. Jackson Women's Health Organization, reproductive rights and civil liberties groups documented that commercially available location data was being used to identify individual… | Source: EFF; ACLU |
| 2022 | **FBI signs Babel Street contract worth up to $27 million** The FBI contracted for 5,000 licenses of Babel Street software in a deal worth as much as 27 million dollars. | One of the largest disclosed federal OSINT/location tooling deals. |
| 2022-02-02 | **Belgian DPA decision against IAB Europe TCF** The Belgian APD found the Transparency and Consent Framework violates the GDPR and fined IAB Europe 250,000 euros, ordering an action plan. | Action plan approved January 2023 led to TCF v2.2; decision largely upheld on appeal in 2… |
| 2022-02-02 | **Belgian DPA rules IAB Europe TCF violates GDPR** The Belgian DPA fined IAB Europe 250,000 euros, finding the Transparency and Consent Framework underpinning most European programmatic advertising unlawful, with IAB Europe a data controlle… | Fine upheld by the Belgian Market Court on 2025-05-15; TCF action plan approved; ruling a… |
| 2022-05-16 | **ICCL publishes RTB scale report** First public quantification of RTB broadcast volume: 747 exposures per US person per day, 376 in Europe, roughly 178 trillion broadcasts per year across the US and Europe. | Framed RTB as 'the biggest data breach ever recorded'; figures became standard citations… |
| 2022-06-01 | **Canadian regulators rule against Tim Hortons app tracking** The OPC and three provincial privacy authorities find the Tim Hortons app collected granular location via US vendor Radar every few minutes without adequate consent, with contract terms per… | Tim Hortons agreed to delete data and implement a privacy program; case cited as argument… |
| 2022-07-22 | **T-Mobile $350M breach class settlement** T-Mobile agreed to a $350M settlement plus $150M in security spending for the August 2021 breach affecting more than 76 million US residents. | Record telecom breach settlement; fund fully distributed by 2025 |
| 2022-08 | **EFF/AP expose Fog Data Science** EFF public records work and Associated Press reporting revealed Fog Reveal, a tool giving local police warrantless searches of billions of location points from 250 million devices. | Multiple agencies dropped subscriptions; became central example in Fourth Amendment data… |
| 2022-08 | **FTC v. Kochava filed** FTC sued Kochava over sale of MAID plus geolocation datasets; case ongoing. | Source: FTC. Case ongoing. |
| 2022-08 | **Fog Reveal exposed by EFF and AP** EFF and the Associated Press documented Fog Reveal, Fog Data Science's roughly $7,000-per-year warrantless location-query tool used by hundreds of US law enforcement agencies including El P… | Source: EFF / AP |
| 2022-08 | **FTC sues Kochava over sale of precise location data** FTC files suit in federal court in Idaho alleging Kochava's sale of MAID-linked precise location data from hundreds of millions of devices exposed visits to sensitive locations. | Litigated for nearly four years; settled via proposed stipulated order 2026-05-04. |
| 2022-08-29 | **FTC sues Kochava** The FTC filed suit against Kochava for selling geolocation data that could track people to reproductive health clinics, places of worship and shelters, weeks after the Dobbs decision. | Initially dismissed in May 2023, amended complaint survived in 2024; settled May 2026 wit… |
| 2022-08-29 | **FTC sues Kochava over sensitive location data sales** First major FTC lawsuit against a location data broker, alleging unfair sale of geolocation data tracking visits to reproductive health clinics, places of worship and shelters. | Motions to dismiss denied (2024 and February 2025); proposed settlement announced May 4,… |

**2023**

| Date | Event | Result |
|:--|:--|:--|
| 2023 | **Unacast-Gravy Analytics merger** Norway-founded Unacast merged with Gravy Analytics, touting one of the largest collections of consumer location data. | Combined entity later suffered the January 2025 breach and FTC ban. |
| 2023-02 | **FTC GoodRx and BetterHelp health data actions** GoodRx paid a $1.5 million penalty in the first ever Health Breach Notification Rule case (February 1, 2023); BetterHelp paid $7.8 million in March 2023 for sharing mental health data with… | Bans on sharing health data for advertising; first consumer redress for health privacy. |
| 2023-05 | **Veritas Society geofencing of abortion clinic visitors exposed** Reporting revealed Wisconsin Right to Life's Veritas Society used geofencing data to push anti-abortion ads into social feeds of people whose phones were detected at clinics from 2019 to 20… | Prompted Senator Wyden's investigation into the data supply chain. |
| 2023-06-15 | **CNIL fines Criteo 40 million euros** The French regulator fined retargeting firm Criteo for five GDPR infringements, chiefly failing to verify consent for targeted advertising, after complaints from Privacy International and n… | Conseil d'Etat upheld the fine in March 2026. |
| 2023-07 | **PenLink/Spire Capital acquires Cobwebs Technologies** Private equity firm Spire Capital bought Israeli web intelligence firm Cobwebs Technologies for a reported $200 million and merged it with US law enforcement contractor PenLink. | Created a combined US-marketed digital investigations and OSINT platform for police and g… |
| 2023-09-11 | **FTC order against TruthFinder and Instant Checkmate** PeopleConnect background-report brands charged with deceiving users about report accuracy and violating FCRA while marketing reports for employment and tenant screening. | $5.8M payment, FCRA compliance obligations, ban on deceptive accuracy claims |
| 2023-09-14 | **Insanet's ad-delivered Sherlock spyware exposed** Haaretz revealed Insanet's Sherlock, which weaponizes the online ad ecosystem to infect targets' Windows, Android and iOS devices, sold with Israeli Defense Ministry approval. | Showed ad targeting infrastructure itself can deliver spyware against journalists, activi… |
| 2023-09-28 | **DHS OIG report finds CBP, ICE, Secret Service broke privacy law** OIG-23-61 found the three components violated the E-Government Act of 2002 by using commercial telemetry data without privacy impact assessments, including one official tracking coworkers. | CBP committed to stop commercial telemetry data purchases after FY2023; ICE program wound… |
| 2023-09-28 | **DHS OIG report OIG-23-61 issued (background)** DHS OIG found CBP, ICE, and Secret Service did not adhere to DHS privacy policies or the E-Government Act of 2002 before procuring and using Commercial Telemetry Data (app-derived historica… | ICE and CBP location data purchases shut down in 2023; the report is the baseline the 202… |
| 2023-11-14 | **ICCL publishes 'Europe's hidden security crisis' RTB reports** Twin ICCL reports revealed that real-time bidding broadcasts sensitive data about EU and US military personnel, judges and political leaders, with bidstream data reaching firms in Russia an… | Amplified pressure on EU and US lawmakers; cited in subsequent FTC and congressional acti… |
| 2023-11-14 | **ICCL publishes hidden security crisis RTB reports** Johnny Ryan's ICCL Enforce, with Wolfie Christl's research, publishes reports showing RTB broadcasts data on EU and US military and political figures to foreign states, and documents Patter… | MEP letters to the European Commission; groundwork for 404 Media's Patternz expose |
| 2023-12-08 | **Near Intelligence files Chapter 11** Location broker Near Intelligence filed for bankruptcy protection and agreed to sell its business, months after going public via SPAC. | Assets sold to Azira LLC in March 2024; Wyden asked the FTC to force deletion of Near's l… |

**2024**

| Date | Event | Result |
|:--|:--|:--|
| 2024 | **Near Intelligence collapses** Near Intelligence collapsed after DOJ and FTC scrutiny; its customer book was absorbed downstream. | Source: SEC filings |
| 2024-01 | **FTC bans X-Mode and InMarket from selling sensitive location data** First FTC orders prohibiting data brokers from selling precise/sensitive location data, citing X-Mode sales that reached military contractors and InMarket SDK collection practices. | Orders finalized April-May 2024; created legal predicate for Wyden's argument that IC pur… |
| 2024-01 | **FTC X-Mode/Outlogic and InMarket orders** Back-to-back January 2024 settlements: X-Mode/Outlogic banned from selling sensitive location data (announced January 9), InMarket banned from selling any precise location data (announced J… | X-Mode order finalized April 2024; both required data deletion and consent programs. |
| 2024-01 | **FTC settlement with X-Mode / Outlogic** First-ever FTC ban on sensitive location data sales; X-Mode/Outlogic prohibited from selling locations of medical clinics, places of worship, schools, and domestic abuse shelters, with requ… | Source: FTC |
| 2024-01 | **FTC settlement with InMarket Media** FTC found InMarket collected location data from 100 million devices without adequate consent and prohibited it from selling precise location data. | Source: FTC |
| 2024-01 | **FTC proposed orders against X-Mode/Outlogic and InMarket** First two FTC settlements aimed at location data brokers: X-Mode/Outlogic (raw location sales without removing sensitive sites) and InMarket (SDK location collection without adequate disclo… | X-Mode order finalized 2024-04; InMarket order finalized 2024-05-01. |
| 2024-01 | **Patternz RTB surveillance tool exposed** 404 Media revealed Israeli firm ISA's Patternz, which harvested RTB bidstream data from apps like 9gag, Kik, and Truecaller to build profiles on 5B+ people for national security agencies, p… | Google closed an ad account associated with Nuviad after Sen. Wyden's inquiry; PubMatic a… |
| 2024-01-09 | **FTC X-Mode/Outlogic order** The FTC announced its first-ever data broker location order, banning X-Mode/Outlogic from selling sensitive location data and requiring deletion of past data. | Finalized April 2024; template for InMarket, Gravy/Venntel and Mobilewalla orders. |
| 2024-01-09 | **FTC issues first sensitive location data ban (X-Mode/Outlogic)** The FTC's first-ever prohibition on use and sale of sensitive location data targeted X-Mode Social and successor Outlogic, followed nine days later by a similar order against InMarket Media. | Order finalized April 2024; required deletion of unlawfully collected location data and a… |
| 2024-01-09 | **FTC bans X-Mode/Outlogic from selling sensitive location data** First FTC order prohibiting a data broker from selling sensitive location data revealing visits to health clinics, places of worship, and shelters; template for later Gravy Analytics and Mo… | Sensitive location data sales banned; supplier assurance and deletion programs required |
| 2024-01-09 | **FTC order against X-Mode/Outlogic** First-ever FTC prohibition on use, sale and disclosure of sensitive location data, against X-Mode Social and successor Outlogic; finalized April 2024. | Template for subsequent orders against InMarket, Gravy/Venntel, Mobilewalla and Kochava. |
| 2024-01-25 | **Wyden releases NSA netflow purchase documents** After a three year fight and a hold on the NSA director nominee, Wyden released letters in which NSA admitted buying commercially available netflow data covering domestic internet communica… | NSA purchases confirmed publicly; calls for the IC to purge data bought from brokers viol… |
| 2024-02 | **Near Intelligence bankruptcy and Wyden Planned Parenthood revelations** After Near Intelligence filed for Chapter 11 in December 2023, Senator Wyden revealed its location data had targeted visitors to about 600 Planned Parenthood clinics with anti-abortion ads… | FTC later reached a settlement with Near restricting sensitive location data; company ass… |
| 2024-02 | **Wyden letter reveals Near Intelligence fed Veritas Society anti-abortion geofencing of Planned Parenthood** Sen. Wyden's investigation showed Near Intelligence location data was used by Recrue Media for the Veritas Society (Wisconsin Right to Life) to geofence nearly 600 Planned Parenthood locati… | Wyden asked the FTC and SEC to investigate Near; Near had entered bankruptcy and rebrande… |
| 2024-02-13 | **Wyden reveals Near/Planned Parenthood ad targeting** Senator Wyden's office disclosed that Near Intelligence data was used by the Veritas Society to geofence nearly 600 Planned Parenthood clinics and serve 14.3 million anti-abortion ads to vi… | Referral to FTC and SEC; intensified pressure over sensitive location data and bankruptcy… |
| 2024-02-13 | **Wyden letter names Near Intelligence as source of Planned Parenthood visitor data** Senator Ron Wyden revealed data broker Near Intelligence tracked visits to nearly 600 Planned Parenthood locations in 48 states to fuel the largest known anti-abortion ad campaign. | Wyden urged FTC and SEC action against Near; case cited in FTC location data enforcement. |
| 2024-02-22 | **FTC Avast browsing data settlement** Avast charged with selling re-identifiable browsing data via Jumpshot to 100+ third parties while marketing anti-tracking software. | $16.5 million payment, ad-data sales ban; order finalized June 2024, refund claims opened… |
| 2024-03 | **Near Intelligence Epstein island visitor report exposed** WIRED found an exposed Near Intelligence analysis tracking about 200 devices that visited Jeffrey Epstein's Little St. James island across 11,279 coordinates, tracing visitors to homes in 8… | Near confirmed creating the report but not the client; demonstrated centimeter-level de-a… |
| 2024-03-07 | **CJEU ruling on IAB Europe TC String** The Court of Justice of the EU held the TC String is personal data and IAB Europe is a joint controller for its creation and encoding. | Framework returned to Brussels Market Court for final judgment. |
| 2024-03-11 | **NYT exposes GM Smart Driver data sales to insurers** Kashmir Hill's New York Times reporting revealed GM OnStar Smart Driver enrolled drivers, often unknowingly, in per-trip behavior tracking sold to LexisNexis and Verisk and used to raise in… | GM ended Smart Driver and cut LexisNexis/Verisk ties (April 2024); Texas AG suit (Aug 202… |
| 2024-03-28 | **Grindr UK class action over HIV status sharing filed** Grindr users sued in the High Court of England and Wales alleging the app shared HIV status, test dates and medication data with ad companies between 2018 and 2021. | Litigation ongoing; Grindr also lost its challenge to Norway's 65 million kroner GDPR fin… |
| 2024-04 | **FTC finalizes X-Mode/Outlogic order** Ban on selling or sharing sensitive location data, sensitive locations list program, deletion of historical location data and derived products. | Order in force. |
| 2024-04-17 | **House passes Fourth Amendment Is Not For Sale Act** H.R. 4639 passed 219-199 with 123 Republicans and 96 Democrats, requiring court orders before government purchase of data that would otherwise need a warrant. | Died in the Senate amid administration opposition; reintroduced within later FISA reform… |
| 2024-04-22 | **Grindr UK class action over HIV data sharing filed** Austen Hays filed a High Court claim for about 670 claimants alleging Grindr shared HIV status, test dates, ethnicity, and sexual orientation with ad-analytics firms Localytics and Apptimiz… | Litigation ongoing; follows Norway's 2021 fine of about $6M over Grindr ad-data consent v… |
| 2024-04-29 | **FCC fines four wireless carriers nearly $200 million** Forfeiture orders against AT&T, Verizon, T-Mobile and Sprint for selling real-time subscriber location data to aggregators without consent. | Second Circuit and DC Circuit upheld fines in 2025; Fifth Circuit sided with AT&T; Suprem… |
| 2024-05 | **ACCC data brokers report released** The ACCC's Digital Platform Services Inquiry March 2024 report on data brokers examines nine Australian data firms, documenting opaque collection, matching of online and offline data, and l… | Fed into Australia's Privacy Act reform debate and calls for stronger consumer control. |
| 2024-05-01 | **FTC finalizes InMarket order** InMarket prohibited from selling, sharing, or licensing precise location data and sensitive-location audience products; deletion and consent-withdrawal requirements. | Order in force. |
| 2024-07 | **Burrill v. Grindr lawsuit filed** Msgr. Jeffrey Burrill sued Grindr in Los Angeles County Superior Court over the 2021 outing in which Catholic Laity and Clergy for Renewal purchased Grindr-derived MAID location data (2017-… | Grindr said it would respond vigorously; the case is the leading named-victim example of… |
| 2024-07-09 | **noyb GDPR complaint against Microsoft Xandr** Complaint filed with the Italian Garante alleging Xandr ignores GDPR access and erasure rights and processes inaccurate sensitive RTB data. | Pending before the Italian data protection authority. |
| 2024-07-16 | **Databroker Files launch: 3.6 billion German location points exposed** netzpolitik.org and BR publish the first Databroker Files investigation showing Datastream Group shared 3.6 billion location data points on millions of people in Germany via the Datarade ma… | German ministries acknowledged risk; Berlin DPA made preliminary GDPR assessments; sparke… |
| 2024-09 | **ICE awards Penlink no-bid Tangles/Webloc contract** ICE gave Penlink a 2.3 million dollar no-bid contract for Tangles OSINT and Webloc warrantless phone-location tools, first reported by 404 Media and Forbes. | Neighborhood-scale phone monitoring capability documented inside ICE. |
| 2024-10-23 | **404 Media Locate X abortion clinic demonstration** Atlas Privacy investigators, with access to Babel Street's Locate X obtained with minimal vetting, tracked a phone from Alabama to a Florida abortion clinic; 404 Media and partners publishe… | EFF published protective guidance; Atlas litigation against Babel Street continued; renew… |
| 2024-10-23 | **Locate X used to track a phone from Alabama to a Florida abortion clinic** Atlas Privacy advocates obtained access to Babel Street's Locate X and followed one device from an Alabama residence across state lines to a Florida abortion clinic for a two-hour visit, no… | Renewed pressure on lawmakers to ban warrantless purchase of location data; EFF and other… |
| 2024-10-23 | **Atlas Privacy Locate X demonstrations (abortion clinic and NJ officers)** Atlas Data Privacy obtained Babel Street Locate X trial access and tracked a device from an Alabama residence across state lines to a Florida abortion clinic, and tracked named Rahway NJ of… | Evidence feeding 151 NJ Daniel's Law lawsuits (20,000+ officers) against data brokers; EF… |
| 2024-12 | **FTC settlement with Gravy Analytics / Venntel** Gravy Analytics and Venntel banned from selling or using sensitive location data. | Source: FTC |
| 2024-12 | **FTC proposed orders against Gravy Analytics/Venntel and Mobilewalla** Twin actions: Gravy/Venntel for selling sensitive location data without verified consent (including to government customers via Venntel); Mobilewalla for harvesting MAIDs and geolocation fr… | Both finalized 2025-01-14. |
| 2024-12-03 | **FTC December 2024 location broker sweep (Gravy/Venntel and Mobilewalla)** The FTC announced simultaneous actions against Gravy Analytics/Venntel and Mobilewalla for unlawfully collecting and selling sensitive location data, including the first ban on harvesting R… | Gravy/Venntel order finalized January 15, 2025; Mobilewalla required to delete data and b… |
| 2024-12-03 | **FTC action against Gravy Analytics and Venntel** FTC charged the primary supplier of government location data with unlawfully tracking and selling sensitive location data including health and worship site visits; order finalized January 1… | Venntel restricted from selling sensitive location data; ICE nonetheless described testin… |
| 2024-12-03 | **FTC actions against Gravy Analytics, Venntel and Mobilewalla** Twin FTC orders barring sale of sensitive location data, including the first restrictions on collecting data from the RTB bidstream (Mobilewalla) and on brokers supplying government buyers… | Gravy/Venntel order finalized January 2025. |
| 2024-12-03 | **FTC orders against Gravy Analytics/Venntel and Mobilewalla** Twin FTC actions barred Gravy/Venntel from selling sensitive location data and banned Mobilewalla from harvesting RTB bid request data for non-auction purposes, the first such bidstream res… | Both orders finalized January 2025; historic location data ordered deleted. |
| 2024-12-03 | **FTC orders against Gravy Analytics and Venntel** FTC takes action against Jeff White's Gravy Analytics and Venntel for unlawfully selling sensitive location data; order finalized January 2025 requiring deletion of historic location data. | Companies barred from selling sensitive location data outside narrow national security/la… |
| 2024-12-03 | **FTC bans Gravy Analytics/Venntel and Mobilewalla sensitive data sales** FTC proposed orders barring Gravy Analytics, Venntel and Mobilewalla from selling sensitive location data and requiring deletion of three years of historic data; Gravy/Venntel order finaliz… | Core supplier to federal location surveillance placed under consent order. |
| 2024-12-03 | **FTC bans Gravy Analytics/Venntel and Mobilewalla from selling sensitive location data** FTC actions alleged unlawful tracking and sale of location data revealing visits to health clinics, places of worship, military sites, and other sensitive locations; Mobilewalla also harves… | Orders prohibit sensitive location data sales, require deletion or de-identification of t… |
| 2024-12-10 | **Fog Data Science doctor-visit tracking intake form revealed** 404 Media published Fog Data Science's Project Intake Form asking police for a target's known locations including doctors' offices to isolate the person's device within ad-ecosystem locatio… | Raised post-Roe alarm that health visits are used as tracking anchors; EFF renewed calls… |

**2025**

| Date | Event | Result |
|:--|:--|:--|
| 2025 | **Flock Safety cameras exposed to open internet** Researcher Jon 'Gainsec' Gaines and 404 Media demonstrated that Flock Safety ALPR cameras were exposed to the open internet without MFA and hackable in 30 seconds. | Source: 404 Media |
| 2025-01 | **Gravy Analytics breach and leak** Hackers breached location broker Gravy Analytics and leaked 30 million plus location data points tied to thousands of apps whose developers often had no relationship with Gravy, demonstrati… | Confirmed breach; intensified scrutiny of bidstream-sourced location brokers. |
| 2025-01 | **Gravy Analytics breach** Approximately 30 million location data points dumped publicly weeks after the FTC settlement, including precise coordinates tied to device identifiers for people who had visited medical cli… | Source: Security press |
| 2025-01 | **FTC settlement with Mobilewalla** FTC settlement with Mobilewalla over MAID and location data practices. | Source: FTC |
| 2025-01 | **FTC action against General Motors / OnStar** GM and OnStar banned from selling drivers' precise location data for 5 years following an investigation into OnStar's data-brokering practices. | Source: FTC |
| 2025-01 | **EPIC/ICCL complaint over Google RTB data sharing** A complaint filed by EPIC and the Irish Council for Civil Liberties alleged that Google's RTB system was sharing Americans' sensitive behavioral data with entities subject to Chinese govern… | Source: EFF coverage |
| 2025-01 | **Gravy Analytics/Unacast data breach** A hacker used a misappropriated key to pull location data from Unacast's AWS environment; leaked sample exposed 30 million-plus location points worldwide. Class actions followed. | Demonstrated breach risk of centralized broker troves; litigation ongoing. |
| 2025-01 | **FTC orders against Gravy Analytics/Venntel and Mobilewalla finalized** FTC finalizes consent orders: Gravy/Venntel barred from selling sensitive location data (with national security and law enforcement carve-out) and must delete non-consented data; Mobilewall… | First US enforcement squarely aimed at bidstream harvesting; carve-outs still permit gove… |
| 2025-01-04 | **Gravy Analytics data breach** A hacker using a misappropriated AWS key exfiltrated data from Gravy Analytics/Unacast, claiming 17 TB; leaked samples exposed about 30 million location points from thousands of apps includ… | Reported to Norwegian DPA; multiple US class actions filed; stark proof that broker trove… |
| 2025-01-04 | **Gravy Analytics breach exposes mass location trove** A hacker used a misappropriated AWS key to steal Gravy Analytics data, claiming 17 TB; samples held about 30 million precise location records tied to apps like Grindr, Tinder and FlightRada… | Breach disclosed to Norwegian regulators; demonstrated that broker stockpiles of RTB-deri… |
| 2025-01-13 | **Texas v Allstate and Arity filed** First enforcement lawsuit under any state comprehensive privacy law (TDPSA), over covert SDK collection and sale of driving data on 45 million Americans. | Litigation ongoing in Texas state court. |
| 2025-01-13 | **Texas AG sues Allstate and Arity** First enforcement lawsuit under any state comprehensive privacy law (TDPSA), plus Texas Data Broker Law registration count: Arity's SDK embedded in apps like Life360 covertly collected driv… | Litigation ongoing as of research date; no verified resolution found. |
| 2025-01-13 | **Texas AG sues Allstate and Arity, first TDPSA enforcement action** Suit alleges secret SDK-based harvesting of location and driving data on ~45 million Americans via apps including Life360, GasBuddy, Fuel Rewards, and Routely; claims under TDPSA, Texas Dat… | Litigation pending as of sources consulted; established the SDK location feed as a top st… |
| 2025-01-13 | **Texas v. Allstate and Arity (SDK driving data)** Texas AG Paxton sued Allstate and Arity under the Texas Data Privacy and Security Act for covertly harvesting geolocation and motion data from 45M+ consumers via the Arity Driving Engine SD… | First-ever enforcement suit under a state comprehensive privacy law; data was used to jus… |
| 2025-01-14 | **FTC finalizes Gravy Analytics/Venntel and Mobilewalla orders** Final consent orders: bans on selling sensitive location data, sensitive location data programs, supplier assessment programs, and for Mobilewalla a prohibition on collecting personal data… | Orders in force; first FTC order squarely restricting bidstream harvesting. |
| 2025-01-14 | **FTC finalizes order against Venntel/Gravy Analytics (background)** The FTC finalized its order against Venntel and parent Gravy Analytics for illegally selling sensitive location data, the same broker previously supplying CBP, ICE, and IRS-CI. Sources: htt… | Restrictions on sale of sensitive location data; underpins the March 2026 argument that r… |
| 2025-01-16 | **FTC action against GM and OnStar** FTC alleged GM sold precise geolocation and driving behavior data collected every three seconds to consumer reporting agencies without consent. | Order finalized January 2026: five-year ban on disclosures to consumer reporting agencies… |
| 2025-01-16 | **EPIC and ICCL Enforce file FTC complaint over Google RTB** Complaint alleges Google's RTB bidstream violates PADFAA and the FTC Act by exposing Americans' sensitive data, including to foreign-adversary jurisdictions. Source: https://epic.org/docume… | Pending; no confirmed FTC action found as of 2026-07. |
| 2025-02-16 | **Google fingerprinting ban lifted** Google ads platform policies stop prohibiting partners from using device fingerprinting, reversing a 2019 ban. ICO publicly objected (December 2024). | Probabilistic fingerprinting becomes a sanctioned identifier across Google's ad ecosystem… |
| 2025-02-19 | **Techdirt details Eskimi-to-Datastream military bidstream pipeline** Techdirt (building on WIRED/404 Media/BR/netzpolitik) reports Lithuanian adtech firm Eskimi's data on US military/intelligence personnel in Germany (3.6B coordinates, up to 11M MAIDs in one… | Reinforced congressional pressure (Wyden) on FTC/adtech supply-chain accountability. |
| 2025-02-20 | **CPPA Delete Act settlement with Background Alert** Enforcement action against Florida people-search broker for failing to register and pay fees under California's Delete Act. | Background Alert must cease operations through 2028 or pay a 50,000 dollar fine. |
| 2025-02-20 | **CPPA orders National Public Data to pay maximum Delete Act fine** Jerico Pictures Inc. dba National Public Data fined $46,000 (statutory maximum, $200/day for 230 days late) for failing to register as a data broker by the 2024-01-31 deadline. | $46,000 fine ordered. |
| 2025-02-27 | **Background Alert forced shutdown settlement** CPPA settlement requires people-search broker Background Alert, Inc. to cease operations within 15 days and stay shut through 2028 or face a $50,000 fine, for failing to register on the 202… | Broker shut down through 2028. |
| 2025-03 | **California AG investigative sweep into location data industry** California AG Rob Bonta launched an investigative sweep into the location data industry under the CCPA, sending formal letters to ad networks, mobile app providers, and data brokers statewi… | Source: Arnold & Porter. Outcome pending. |
| 2025-03-10 | **California AG investigative sweep of the location data industry** AG Bonta sends inquiry letters to advertising networks, mobile app providers, and data brokers over CCPA compliance with opt-out of sale/sharing and limits on sensitive personal information… | Investigations opened; no public resolutions verified as of research date. |
| 2025-03-24 | **Virginia SB 754 signed (reproductive and sexual health data)** Amends the Virginia Consumer Protection Act to bar obtaining, disclosing, selling, or disseminating personally identifiable reproductive or sexual health information without consent; effect… | Private right of action via VCPA: greater of actual damages or $500; treble or $1,000 min… |
| 2025-03-28 | **The Trade Desk privacy class actions filed** Two class actions in N.D. Cal. (Adsrvr pixel) and C.D. Cal. (UID2) allege illegal tracking, profiling and RTB using PII without consent, plus California wiretap violations. [date as reporte… | Pending as of research date; no ruling confirmed. |
| 2025-03-31 | **France fines Apple over ATT** Autorite de la concurrence imposes EUR 150M fine: ATT implementation not necessary or proportionate, consent pop-ups asymmetric versus Apple's own apps. | Fine paid context; no ATT redesign ordered by France. |
| 2025-04-17 | **Judge Brinkema rules Google monopolized ad tech markets** In US v. Google (E.D. Va.), the court found Google unlawfully monopolized the publisher ad server and open-web ad exchange markets and illegally tied AdX to its publisher ad server. | Remedies phase began September 2025; DOJ seeks divestiture; a ruling is expected as early… |
| 2025-04-23 | **European Commission fines Meta EUR 200M under DMA (consent-or-pay ads)** First DMA non-compliance fines (Apple and Meta); Meta's binary consent-or-pay model for personalized advertising violated Art. 5(2) DMA. Source: https://www.taylorwessing.com/en/insights-an… | Meta had moved to a less-personalized-ads option in 2024-11; fine covered 2024-03 to 2024… |
| 2025-05 | **CFPB withdraws data broker rule** The CFPB under Russell Vought quietly withdrew a proposed rule that would have limited US data brokers' sale of Americans' personal information under FCRA. | Federal data broker rulemaking dead; action shifted to FTC and states. |
| 2025-05-05 | **Montana SB 282 signed: first state to close the law-enforcement data broker loophole** Gov. Gianforte signed SB 282, effective 2025-10-01, barring Montana government from buying precise geolocation, electronic communications content, and other sensitive data without a warrant… | Signed 2025-05-05, effective 2025-10-01. Source: https://www.eff.org/deeplinks/2025/05/mo… |
| 2025-05-08 | **CPPA fines National Public Data 46,000 dollars** CPPA Board orders Jerico Pictures dba National Public Data to pay the statutory maximum for registering 230 days late under the Delete Act (registered 2024-09-18 only after enforcement cont… | Fine ordered; separate from the company's 2024 mega-breach fallout. |
| 2025-05-14 | **Brussels Market Court judgment on IAB Europe TCF** Final appellate judgment following the CJEU ruling: TC String is personal data, IAB Europe jointly responsible for TC String processing, DPA substantive findings confirmed, fine partially a… | TCF's legal basis remains under a cloud; IAB Europe continues operating TCF v2.2. |
| 2025-05-14 | **Brussels Market Court rules on IAB Europe TCF** Court of Appeal largely upholds Belgian DPA: TC String is personal data, IAB Europe is joint controller for TCF (not OpenRTB-only processing), no valid GDPR legal basis for TC String proces… | Consent framework underpinning most EU RTB confirmed non-compliant as operated; IAB Europ… |
| 2025-05-15 | **CFPB proposes then withdraws data broker FCRA rule** The December 2024 proposed rule would have subjected data brokers to the FCRA as consumer reporting agencies; the CFPB withdrew it on May 15, 2025. | Federal data broker rulemaking dead for now; enforcement shifted to states and the FTC. |
| 2025-05-26 | **Irish High Court permits ICCL class action against Microsoft RTB** First representative action under Ireland's Representative Actions Act 2023 / EU Collective Redress Directive; targets RTB data broadcasts by Microsoft's advertising business. Source: https… | Proceedings underway; seeks injunctive GDPR compliance affecting Microsoft EU-wide. |
| 2025-06-03 | **Oregon HB 2008 signed (geolocation and children's data sale ban)** Amends the Oregon Consumer Privacy Act to prohibit the sale of precise geolocation data (1,750-foot radius, present and past) and the sale of under-16 personal data; targeted advertising an… | Sale bans effective 2026-01-01; AG enforcement, no private right of action. |
| 2025-06-20 | **Texas SB 2121 and SB 1343 signed (data broker law overhaul)** SB 2121 drops the principal-source-of-revenue test: law covers entities collecting/processing/transferring personal data not collected directly from the individual if >50 percent of revenue… | Effective 2025-09-01; registration with Texas Secretary of State. |
| 2025-06-24 | **Connecticut SB 1295 enacted (CTDPA amendments)** Lowers CTDPA threshold to 35,000 consumers, covers any entity processing sensitive data or selling personal data regardless of volume, expands sensitive data (neural data, financial info, g… | Most provisions effective 2026-07-01; profiling impact assessments from 2026-08-01. No pr… |
| 2025-07-22 | **LiveRamp motion to dismiss denied** Judge Jon Tigar allows wiretap, California constitutional privacy and intrusion-upon-seclusion claims to proceed against LiveRamp over RampID identity graph. [date as reported: 2025-07-22 (… | Case proceeds toward discovery/class certification; no settlement confirmed as of 2026-07. |
| 2025-08 | **EFF wins public-records fight over Penlink materials** EFF defeats trade-secret claims, establishing Penlink's law enforcement marketing and sales materials are public records. | Enables downstream reporting on Webloc/Tangles sales to US agencies. |
| 2025-09-30 | **ICE buys Penlink Tangles and Webloc** ICE signs a no-bid contract worth up to 2.3M dollars (term 2025-09 to 2026-09) for Tangles OSINT and Webloc ad-based location tracking, first reported by 404 Media. / ICE HSI signed a no-bi… | Resumption of federal ad-data location purchases previously halted under the Biden admini… |
| 2025-11-13 | **CPPA approves Delete Act regulations** Regulations implementing the data broker registry and Delete Act obligations approved, effective 2026-01-01. | New regs effective 2026-01-01; 2026 registration fee 6,000 dollars; deadline 2026-01-31. |
| 2025-11-19 | **CPPA Data Broker Enforcement Strike Force launched** Dedicated unit inside CalPrivacy's Enforcement Division to investigate data broker compliance with the DELETE Act and CCPA, after eight public 2025 actions. | DELETE Act regulations approved November 13, 2025; enforcement advisory issued December 1… |
| 2025-11-19 | **CPPA launches Data Broker Enforcement Strike Force** Dedicated unit inside the CPPA Enforcement Division focused on Delete Act registration and compliance failures. | Signals scaled-up 2026 enforcement ahead of DROP obligations. |
| 2025-12 | **Texas DPS warrantless Webloc checkpoint query** Texas Department of Public Safety used Webloc to identify six phones physically present at both an immigration checkpoint and a particular store, building investigative leads against six id… | Source: Citizen Lab Webloc analysis (Dec 2025) (dated to publication of the documenting r… |
| 2025-12 | **Bundeskartellamt ATT objections and Apple prompt revision** German regulator finds ATT prompts favored Apple's own apps; Apple agrees to standardize wording and layout; regulator examines Apple's opt-in-free ad attribution with the European Commissi… | Final ruling pending as of research date. |
| 2025-12-05 | **First DSA non-compliance decision: X fined EUR 120M** EC fines X for dark-pattern verified checkmarks, a deficient advertising repository (missing ad content, topic, paying entity), and obstructing researcher access to public data. Source: htt… | X given 60 working days to fix verification and 90 to file an action plan on ad transpare… |

**2026**

| Date | Event | Result |
|:--|:--|:--|
| 2026-01-01 | **California DROP platform goes live** The Delete Request and Opt-Out Platform lets Californians send one deletion request to all registered data brokers; brokers must process requests via DROP at least every 45 days starting Au… | First-of-its-kind universal deletion mechanism in the US. |
| 2026-01-01 | **DROP opens to California consumers; Oregon geolocation sale ban takes effect** Consumers begin filing single deletion requests routed to 600+ registered brokers via DROP; same day, Oregon HB 2008's ban on selling precise geolocation data becomes operative. | 260,000+ California consumers queued deletion requests by mid-2026. |
| 2026-01-09 | **IAB Europe wins TCF corrective measures appeal** IAB Europe won its appeal against the Belgian DPA's 2023 decision on TCF corrective measures, part of the long-running litigation over whether the TC String and RTB comply with GDPR. | TCF survives in amended form; TCF v2.3 adoption deadline February 28, 2026. |
| 2026-01-23 | **ICE HSI posts FY26 RFI: Big Data and Ad Tech** ICE Homeland Security Investigations posted a Request for Information (SAM.gov opportunity 411452e8b3614944b9c50cc3aa24fb42) as market research into commercial big data and 'Ad Tech complia… | ICE said it will select several respondents for live demonstrations of operational capabi… |
| 2026-03 | **FBI Director Patel declines to rule out location data purchases** At a Senate hearing, Kash Patel told Wyden the FBI uses all tools and purchases commercially available information it deems consistent with the Constitution and ECPA, declining to commit to… | Renewed push by Wyden for a statutory ban on federal purchases of consumer data; bicamera… |
| 2026-03 | **Government Surveillance Reform Act reintroduced with data broker purchase ban** Bipartisan bill (Sen. Wyden, Sen. Mike Lee, Rep. Warren Davidson, Rep. Zoe Lofgren) that would prohibit government agencies from buying Americans' data without a judicial order, targeting t… | Pending as of 2026-07-15. |
| 2026-03-03 | **Context: congressional scrutiny of ICE location-data purchases (pre-ruling)** Over 70 House and Senate Democrats asked DHS Inspector General to investigate ICE warrantless purchases of Americans' location data, citing the 2023 IG finding that CBP, Secret Service, and… | IG response not located in this pass; pairs with post-Chatrie calls to close the purchase… |
| 2026-03-03 | **72 congressional Democrats request DHS OIG investigation of ICE/DHS location data purchases** Sen. Wyden, Rep. Espaillat, and 70 other Democrats (72 total) wrote DHS Inspector General Joseph Cuffari asking him to investigate whether ICE and other DHS components are purchasing illega… | Investigation status not confirmed as of 2026-07-15. This is the 'March 2026 congressiona… |
| 2026-03-05 | **CBP RTB location data pilot documents published** 404 Media obtained and EFF analyzed a CBP document covering a 2019-2021 pilot acknowledging use of commercially available marketing location data sourced through real-time bidding, stating… | First explicit agency admission in documents that ad-serving RTB is the collection mechan… |
| 2026-03-18 | **FBI Director Patel confirms commercial data purchases; DIA pressed at worldwide threats hearing** At the Senate Select Committee on Intelligence annual worldwide threats hearing, FBI Director Kash Patel testified the FBI purchases 'commercially available information that is consistent w… | No FBI vendors or contract values disclosed; FBI declined comment on brokers used. |
| 2026-04-09 | **Citizen Lab publishes Webloc report on Penlink** Citizen Lab documents Webloc, a Cobwebs/Penlink ad-data geolocation surveillance system monitoring hundreds of millions of people, used by Hungarian intelligence, US agencies including ICE… | Extended the ADINT accountability record beyond Israel and the US into Latin American and… |
| 2026-04-29 | **DHS no-bid contract for Penlink PLX reported** Prism Reports details a 2.9M dollar no-bid DHS award (potential 8.3M) for Penlink PLX real-time communications and location analysis. | Expands documented DHS reliance on Penlink beyond ICE's Webloc/Tangles purchase. |
| 2026-05 | **FTC-Kochava settlement bans sensitive location data sales** Kochava and subsidiary agreed to an order prohibiting sale or disclosure of sensitive location data covering medical facilities, shelters, schools, places of worship and military sites. | Landmark consent order defining sensitive location categories for the data broker industr… |
| 2026-05 | **Rep. Cloud questions ATF Director Cekada on commercial geolocation purchases** At a May 2026 House hearing, Rep. Michael Cloud (R-TX) questioned ATF Director Robert Cekada about ATF's purchase of commercial geolocation data (PenLink Webloc). Exact hearing date not con… | Triggered ATF internal review and briefings to Wyden and Cloud offices. |
| 2026-05-04 | **FTC-Kochava settlement** The FTC and Kochava filed a proposed settlement in the District of Idaho banning Kochava and Collective Data Solutions from selling sensitive location data without affirmative express conse… | Ends the longest-running location data broker litigation; closes out the FTC's first-gene… |
| 2026-05-04 | **FTC announces proposed Kochava settlement** Proposed stipulated order ends the nearly four-year FTC v. Kochava litigation: no selling, sharing, or disclosing sensitive location data without affirmative express consent; supplier asses… | Subject to court entry; one secondary summary claimed the order became binding 2026-06-26… |
| 2026-05-29 | **Lawmakers warn adversaries are using commercial location data against US servicemembers** Fourteen bipartisan lawmakers led by Sen. Wyden and Rep. Harrigan warned that foreign adversaries obtained commercially available data to target US servicemembers' locations in active war z… | Lawmakers said the Pentagon has not taken basic protective steps; pressure on DoD, NSA, D… |
| 2026-06-04 | **Supreme Court decides FCC v AT&T** 8-1 ruling that FCC forfeiture orders do not violate the Seventh Amendment because carriers can demand a jury trial de novo when the DOJ sues to collect. | Roughly $200 million in carrier location data fines sustained; FCC forfeiture authority p… |
| 2026-06-12 | **ATF briefs Sen. Wyden's office on Webloc usage** ATF officials briefed Wyden's office, disclosing 341 Webloc searches (55 training/demonstrations, 64 violent crime support, 222 tied to active ATF case numbers), all warrantless. Sources: h… | Preceded public confirmation of the contract cancellation. |
| 2026-06-16 | **Vermont H.211 signed (data broker law amendments)** Expands data broker and brokered personal information definitions (linked or reasonably linkable, derived data, unique identifiers, household devices), adds consumer deletion right with 30-… | Substantive provisions effective 2027-01-01; penalties $200/day, $1,000/day, $25,000 for… |
| 2026-06-26 | **ATF cancels PenLink Webloc ad-tech location surveillance contract** The ATF terminated its contract for PenLink's Webloc tool, which allowed warrantless tracking of devices via commercial ad-tech location and bidstream data. The decision followed bipartisan… | ATF stated the tool 'does not meet our needs' and committed to not using ad-tech location… |
| 2026-06-29 | **SCOTUS Chatrie ruling: privacy protections apply to cellphone location history** 6-3 decision in the Okello Chatrie geofence warrant case (2019 Richmond VA bank robbery, Call Federal Credit Union). Majority (Kagan) held individuals retain a privacy expectation in locati… | Extends Carpenter-line protection to geofence/location-history data; applies to governmen… |
| 2026-06-29 | **SCOTUS decides Chatrie v. United States** 6-3 opinion by Kagan (joined by Roberts, Sotomayor, Kavanaugh, Jackson) holds that acquiring cell phone Location History from Google via geofence warrant is a Fourth Amendment search regard… | Fourth Circuit judgment vacated; case remanded for reasonableness, particularity, probabl… |
| 2026-06-29 | **Buy-vs-compel loophole becomes the post-Chatrie battleground** Reaction cycle converges on the gap the ruling leaves: it governs compelled disclosure only. POGO's Don Bell calls on Congress to criminalize warrantless purchases from third parties (Cyber… | No court or agency has applied Chatrie to purchased broker data as of 2026-07-15; advocat… |
| 2026-06-30 | **New Jersey enacts sweeping data broker law (P.L.2026, c.25 / A.5328)** Governor Mikie Sherrill signed Assembly Bill A.5328 into law, immediately banning the sale or licensing of sensitive personal data (including precise location) with $50,000-per-record civil… | Prohibits sensitive data sales immediately and establishes a public registry starting in… |
| 2026-06-30 | **New Jersey A5328 signed, effective immediately** Governor Mikie Sherrill signs P.L.2026, c.25: registration for both data brokers and first-party data collectors with fees from $5,000 to $1,500,000 per year (seven tiers by NJ consumer cou… | Sale ban effective 2026-06-30; public registry at Division of Consumer Affairs inoperativ… |
| 2026-07-01 | **Connecticut CTDPA amendments SB 1295 take effect** Amendments under SB 1295 (Public Act 25-113) expanded the Connecticut Data Privacy Act (CTDPA) by lowering applicability thresholds to 35,000 consumers, removing Gram-Leach-Bliley Act (GLBA… | Lowered the data volume threshold and removed entity-level GLBA exemptions, bringing more… |
| 2026-07-01 | **Connecticut SB 1295 amendments take effect** Lowered thresholds, expanded sensitive data, separate consent for sensitive data sales, and minors' targeted-advertising ban become operative under the CTDPA. | In force. |
| 2026-07-10 | **Tech Policy Press flags ICE MAID theory as the expected workaround** Laperruque and Ringrose predict the government will continue arguing that purchasing location data keyed to Mobile Advertising IDs rather than phone numbers avoids Fourth Amendment concerns… | Frames the ad-tech surveillance pipeline (MAID/SDK/bidstream-derived location) as formall… |
| 2026-07-12 | **Intercept reveals Anomaly Six Havana syndrome contract** FOIA records show Project Yellowfin, a nearly 6M dollar Pentagon contract under which Anomaly Six's location intelligence supports the Anomalous Health Incidents Cross-Functional Team throu… | Confirms commercial ad-derived telemetry in use for counterintelligence-adjacent Pentagon… |
| 2026-08-01 | **California DROP enforcement window opens** Under the Delete Act, all registered data brokers must process bulk deletion/opt-out requests from 300,000 plus DROP-enrolled Californians between August 1 and September 15, 2026, at 200 do… | Pending; largest forced mass-deletion exercise against the broker industry. |
| 2026-08-01 | **California DROP processing enforcement begins** 600+ registered data brokers must access DROP at least every 45 days, honor deletion requests within 90 days, and delete inferences and derived profiles; $200 per unprocessed request per da… | Upcoming as of 2026-07-15; largest coordinated deletion mandate in US history. |
| 2026-10-01 | **Connecticut SB 4 geolocation sale ban takes effect** Sale of Connecticut consumers' precise geolocation data (1,750-foot radius) prohibited; surveillance pricing, facial recognition, and genetic data provisions also begin. | Upcoming; data broker registration at Department of Consumer Protection follows 2027-01-0… |

**2027**

| Date | Event | Result |
|:--|:--|:--|
| 2027-03-27 | **New Jersey data broker/collector registry becomes operative** Division of Consumer Affairs public registry of data brokers and data collectors goes live, 270 days after A5328 enactment; tiered registration fees then due. | Upcoming. |


<a id="sources-to-watch"></a>
## `> sources_to_watch`

Outlets and researchers with live feeds worth monitoring to keep this current. The database tracks 146 sources in total.

<!-- 27 feeds with RSS of 146 total sources -->

| Source | Focus | RSS |
|:--|:--|:--|
| **FTC press releases** | Enforcement orders against location data brokers (X-Mode, InMarket, Gravy/Venntel, Mobilewalla) | `https://www.ftc.gov/feeds/press-release.xml` |
| **Senator Ron Wyden press office** | Primary source for congressional oversight of government purchases of ad-tech data (MAID, bidstream, location… | `https://www.wyden.senate.gov/rss/feeds/?type=press (confirmed valid RSS 2.0, feed title 'U.S. Senator Ron Wyden of Oregon Press Feed', items dated 2026-07-14)` |
| **netzpolitik.org Databroker Files series** | German/EU location-data trade, MAID datasets, military and EU-institution exposure, regulatory follow-up (Ger… | `https://netzpolitik.org/feed/` |
| **Techdirt data brokers tag** | Adtech-to-surveillance pipeline, broker sales of military data, US/EU policy failures (Karl Bode) | `https://www.techdirt.com/feed/` |
| **CalMatters Technology** | California privacy enforcement, Delete Act/DROP, The Markup's parent newsroom | `https://calmatters.org/feed/` |
| **CyberScoop** | Cybersecurity news, digital surveillance, government intelligence contracting, and privacy developments. | `https://cyberscoop.com/feed/` |
| **Haaretz Tech News** | English-language coverage of the Israeli surveillance industry (ad-intelligence firms like Rayzone/Insanet cl… | `https://www.haaretz.com/srv/technology-news-rss (confirmed valid RSS 2.0 via curl 2026-07-15); all-headlines alternative: https://www.haaretz.com/srv/haaretz-latest-headlines` |
| **IAPP (International Association of Privacy Professionals)** | Comprehensive news coverage, resource centers, and legal tracking of global privacy legislation and enforceme… | `https://iapp.org/news/rss/` |
| **Krebs on Security** | Data broker breaches and investigations, cybercrime, policy rollbacks | `https://krebsonsecurity.com/feed/` |
| **netzpolitik.org** | Databroker Files series on adtech location data and EU espionage risk (German, some English) | `https://netzpolitik.org/feed/` |
| **netzpolitik.org Databroker Files** | European investigations into ad-tech location data as an espionage and national security risk | `https://netzpolitik.org/feed/` |
| **PPC Land** | Programmatic ad industry trade coverage: RTB litigation, TCF changes, DSP/SSP market moves | `https://ppc.land/rss/` |
| **SCOTUSblog** | Analysis and news coverage of the Supreme Court of the United States, including major privacy and Fourth Amen… | `https://www.scotusblog.com/feed/` |
| **TechCrunch** | Data breach confirmations (Gravy Analytics), surveillance tech powering ICE (Zack Whittaker, Lorenzo Francesc… | `https://techcrunch.com/feed/` |
| **Techdirt** | Commentary and syndication of ad-data surveillance stories (Epstein/Near, CBP) | `https://www.techdirt.com/feed/` |
| **Techdirt location data coverage** | Running commentary and aggregation of government location data purchase stories | `https://www.techdirt.com/feed/` |
| **The Conversation** | Academic analysis and explanatory journalism covering public policy, law, and technology. | `https://theconversation.com/us/articles.atom` |
| **The Hill** | Congressional and political news, including digital privacy legislation and court cases. | `https://thehill.com/feed/` |
| **The Register** | Technical coverage of SDK tracking, RTB security findings, adtech enforcement | `https://www.theregister.com/headlines.atom` |
| **WIRED Security** | Ad tech surveillance of military personnel, Near Intelligence/Patternz coverage (Dhruv Mehrotra, Dell Cameron) | `https://www.wired.com/feed/category/security/latest/rss` |
| **Decrypting a Defense (LAS Digital Forensics Unit)** | Defense digital forensics practice notes, surveillance procurement | `https://digitalforensicslas.substack.com/feed` |
| **EPIC** | US data broker policy, FTC enforcement tracking, state legislation testimony | `https://epic.org/feed/` |
| **ICCL Enforce (Johnny Ryan)** | RTB as data breach, TCF/GDPR litigation, national security risk reports | `https://www.iccl.ie/feed/` |
| **arXiv (cs.CR)** | Preprints of measurement papers on cookie syncing, fingerprinting, mobile ad tracking | `https://rss.arxiv.org/rss/cs.CR` |
| **Lawfare** | Legal analysis of CAI, data brokerage national security threats, Fourth Amendment doctrine | `https://www.lawfaremedia.org/feeds/all` |
| **The Citizen Lab** | University of Toronto lab researching surveillance vendors including ad-based geolocation systems | `https://citizenlab.ca/feed/` |
| **Digiday** | DSP/SSP business moves (Xandr shutdown), cookies, ATT backlash, ID bridging vs spoofing explainers. | `https://digiday.com/feed/` |


<a id="methodology-and-provenance"></a>
## `> methodology_and_provenance`

This guide is built from a curated research database maintained as a long-term single source of truth on ad-tech surveillance. Entries come from primary sources wherever possible: FTC complaints and orders, court opinions, congressional letters, agency inspector-general reports, federal contract records, and the investigative reporting of the outlets listed above. Claims were cross-verified across independent sources before inclusion, and dates are given in ISO form where known.

The database itself (SQLite, with the full set of articles, events, concepts, and per-entity source links) is kept locally and is not published here. This repository is the readable, curated field-guide rendering of it. Company descriptions summarize public reporting and enforcement records; they are documentation of publicly reported conduct, not accusations beyond what the cited public record supports.

Coverage is US-heavy because the enforcement record, the government-purchase disclosures, and the strongest investigative reporting are US-centric, but the roster spans 49 countries and the pipeline is global.

<a id="how-this-is-maintained"></a>
## `> how_this_is_maintained`

New developments (enforcement actions, breaches, laws, newly named companies) are researched, cross-verified, and added to the source database, then this field guide is regenerated from it. The goal is a durable reference that stays current across years, not a one-time snapshot.

<a id="related-work"></a>
## `> related_work`

| Repository | What it covers |
|:--|:--|
| [Surveillance-Industry](https://github.com/Ringmast4r/Surveillance-Industry) | Country-by-country field guide to the global surveillance-vendor industry ("Merchants of Surveillance") |
| [surveillance-capabilities-map](https://github.com/Ringmast4r/surveillance-capabilities-map) | Interactive map of US police surveillance capabilities and contracts |

<a id="use-and-disclaimer"></a>
## `> use_and_disclaimer`

Research and educational use. Everything here is assembled from public reporting and public records. Nothing in this repository is legal advice. Company and agency conduct is described as reported by the cited public sources.

<div align="center">

**Maintained by** [@Ringmast4r](https://github.com/Ringmast4r)

<img width="100%" src="./assets/banner-footer.svg" alt="Document. Archive. Accountability."/>

</div>

---

<div align="center">

<img width="100%" alt="AD TECH SURVEILLANCE footer" src="https://capsule-render.vercel.app/api?type=waving&color=0:9B4318,100:000000&height=120&section=footer&text=RINGMAST4R%20%2F%2F%20RESEARCH&fontSize=18&fontColor=ffffff&fontAlignY=65"/>

</div>
