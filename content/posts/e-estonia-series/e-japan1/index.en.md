---
title: "Extra ~e-Estonia Series 4. Deep dive into e-Japan ①~"
subtitle: ""
date: 2026-09-26T00:00:00+09:00
draft: false
author:
  name: "koki uchibori"
  link: ""
description: "The fourth article in the e-Estonia series. After renaming Japan's e-government \"e-Japan,\" it sorts out what it is trying to achieve and how it is structured, from My Number to the Information Provision Network System and the Government Cloud."
keywords: ["my-number", "jpki", "information-provision-network", "myna-portal", "government-cloud", "digital-agency", "j-lis", "lgwan", "once-only", "x-road"]
license: ""
comment: false
weight: 0
tags:
  - e-japan
  - digital-id
categories:
  - E-Government
collections:
  - e-estonia
hiddenFromHomePage: false
hiddenFromSearch: false
hiddenFromRss: false
hiddenFromRelated: false
summary: ""
resources:
featuredImage: ""
featuredImagePreview: ""
toc:
  enable: true
math:
  enable: false
lightgallery: false
password: ""
message: ""
repost:
  enable: false
  url: ""
---

## Introduction

This is the fourth article in the e-Estonia series.

Up to the last article, we looked at what Estonia built and how. From here on, it's Japan's turn.

But when I actually set out to write about Japan's e-government, I hit a problem before even starting: it isn't clear what to call it in the first place. Estonia has e-Estonia, a national brand name. Japan, on the other hand, has no established name that corresponds to it.

So this article starts with a definition: what this series will call the Japanese side.

## About the Term e-Japan

First, as a premise, e-Japan is not a word I coined. It's the name of a national strategy decided in January 2001 by the government's Strategic Headquarters for the Promotion of an Advanced Information and Telecommunications Network Society (the IT Strategic Headquarters). Its goal was clear: to become the world's most advanced IT nation within five years.

By coincidence, in the same year 2001, [X-Road](https://x-road.global/) went live in Estonia. Twenty-five years later, as of 2026, Estonia has achieved 100% digitalization of government services (in 2024), and Japan is halfway through standardizing municipal systems. It seems Japan hasn't yet become the world's most advanced IT nation.

Back to the topic. The e-Japan Strategy has since been rebranded many times. The rough flow is as follows.

- 2001: e-Japan Strategy / IT Basic Act takes effect (enacted November 2000)
- 2003: e-Japan Strategy II
- 2006: New IT Reform Strategy
- 2009: i-Japan Strategy 2015
- 2010: New Strategy in Information and Communications Technology
- 2013: Declaration to be the World's Most Advanced IT Nation
- 2016: Basic Act on the Advancement of Public and Private Sector Data Utilization
- 2018: Declaration to be the World's Most Advanced Digital Nation
- 2021: Basic Act on the Formation of a Digital Society (IT Basic Act abolished) / Digital Agency launched
- Since then: Priority Policy Program for Realizing a Digital Society (revised every year)

In other words, the current official framework is the Basic Act on the Formation of a Digital Society and the priority program based on it, not e-Japan. As a name, it finished its job long ago.

Even so, I use the term e-Japan in this series for the simple reason that it makes for an easy contrast when placed next to e-Estonia. From here on, when I write e-Japan, please read it as referring to Japan's entire e-government effort from 2001 to the present.

## The Big Picture of e-Japan

### What it is trying to achieve

The overarching goal set by the Digital Agency and the Ministry of Internal Affairs and Communications (MIC) is to realize "a digital society where no one is left behind." But from this slogan alone, it's hard to grasp what would count as achieving it. Breaking it down, it can be organized into three pillars.

The first is identity verification, so that you can reliably confirm who you're dealing with. To complete procedures online, nothing starts until you can authenticate the person on the other side of the screen. The My Number Card and the public individual authentication that uses it take on this role.

The second is data exchange, so that agencies can exchange data with each other. Instead of residents running around collecting documents for every procedure, the government side can obtain the information it needs.

The third is standardizing the infrastructure, aligning systems that differed from municipality to municipality. If business specifications and data formats are aligned, the range that the second pillar, data exchange, can handle also widens.

If these three mesh, "once-only," where information submitted once can be reused for other procedures, and "one-stop," where multiple procedures are completed in one place, come into view. Even small municipalities will be able to offer digital services on par with big cities, regional gaps will be corrected, and as a result we'll get closer to "a digital society where no one is left behind." That's the storyline e-Japan has in mind.

What it aims for is actually not that different from Estonia. The once-only principle we saw in the Estonia articles is held up in Japan in almost the same way, under the word "once-only." But the third pillar, the step of "aligning systems across the country," never came up in the Estonian story. In Estonia, the state builds the infrastructure, the state runs it, and state agencies hold citizens' data as registers. In Japan, even when the state creates a system, the actual data is split across more than 1,700 municipalities. This difference comes from the premise of local autonomy.

### The main players

Before getting into the systems, let me sort out, as a premise, who is driving e-Japan. Three organizations will appear again and again in what follows: the Digital Agency, MIC and J-LIS.

At the center is the Digital Agency, launched on September 1, 2021. Before that, there were the IT Strategic Headquarters and a Government CIO (from 2013). But both were in the position of setting strategy and coordinating ministries, and it was each ministry and each municipality that actually procured and ran systems. In other words, for nearly 20 years there was no organization that could design the migration of the whole country's systems centrally, with technical backing. Whereas in Estonia RIA and its predecessor have been responsible for the state's infrastructure since the 1990s, the Digital Agency is a control tower placed later on top of systems already in operation. That said, it doesn't just set policy: the Digital Agency itself runs the state-side infrastructure such as the Myna Portal, the Information Provision Network System and the Government Cloud.

Meanwhile, the infrastructure related to local government, such as the Basic Resident Register system, issuing My Number Cards and LGWAN, falls under MIC. The practical work is handled by J-LIS (Japan Agency for Local Authority Information Systems), since 2021 a corporation jointly managed by the national and local governments, which issues My Number Cards, runs the public individual authentication service, and operates Juki-net (the Basic Resident Register Network).

### The overall system

If you diagram how these organizations are actually connected through systems, it looks like this.

{{< diagram src="e-japan-architecture-en.svg" >}}

As a rule, the actual data is held by municipalities, and the Information Provision Network System is used for exchange across agencies. Below, I go through the elements in the diagram in the order of identity verification, data exchange, and infrastructure standardization.

#### Identity verification

Identity verification rests on three things: My Number, the My Number Card, and public individual authentication (JPKI). Of these, My Number and the My Number Card have similar names, but who holds them and where they can be used are completely different. Sorted out, it looks like the table below.

| | My Number | My Number Card (JPKI) |
|---|---|---|
| What it is | A 12-digit number | An IC card storing digital certificates |
| Who has it | All residents (assigned automatically) | Only those who applied for it |
| Where it can be used | Only government tasks defined by law | Government, plus the private sector (opening bank accounts, etc.) |

The situations where My Number can be used started with three fields, tax, social security and disaster response, and have gradually expanded, but they're still strictly limited by law. Also, the number itself is never used for data exchange across agencies.

The mechanism that uses the digital certificates in the card for identity verification and digital signatures is the [Public Certification Service for Individuals (JPKI)](https://www.jpki.go.jp/prepare/digital_certificate.html). There are two kinds of certificates, one for user authentication and one for signing, so the one used to log in and the one used to sign documents are separate. The reason the My Number Card can be used for things like opening private bank accounts is that it runs on this mechanism, not on the number.

The place citizens use JPKI most is logging in to the Myna Portal. The Myna Portal is the citizen-facing window for checking information the government holds about you and making applications. All the mechanisms mentioned so far run behind the scenes; the Myna Portal is the front side on top of them, and it's almost the only screen citizens actually see.

One of its features is checking the history of your information being provided to other agencies. In the Estonia articles, I introduced the mechanism (Andmejälgija) that lets citizens check "who looked at my data" from the portal. Japan has the same feature.

#### Data exchange

Next is the data exchange mechanism that connects systems. Here there's a premise that characterizes Japan's design: the common number is not used as the key for exchange. My Number is a common number assigned to all residents, and each agency also holds it in its own system, but the number itself isn't used for exchanges across agencies. Personal information stays with each agency as before (called distributed management), and when exchanging data, codes that differ by agency are used. Japan built it this way because it had reasons it had to, but I'll leave that for the next article. For now, just keep in mind that the common number isn't used as the exchange key, and linking across systems is done by converting codes.

What handles this code conversion is the [Information Provision Network System](https://www.soumu.go.jp/main_content/000691748.pdf). Even for the same person, the code at the Japan Pension Service and the code at a municipality are different values, and only this system can link the two. The information that can be exchanged is itself limited to what's defined in the appended table of the My Number Act.

{{< admonition note "Why are per-agency codes safer?" false >}}
Even if the codes differ by agency, tracing them back, they still link to the same single person. Why can just inserting one conversion layer be called safe?

The point is not to eliminate the linking but to limit the places where linking can happen to one. If the common number is used as the exchange key, agencies can fetch each other's data just by specifying the number, and freely cross-match (name matching) it. Under per-agency codes, each agency can use only its own code in an exchange, so on its own it can't specify and fetch another agency's data. To cross-match, you must always go through the Information Provision Network System, where only exchanges permitted by the appended table pass, and every exchange that passes is recorded. In addition, the codes aren't calculated from My Number, so even if a My Number leaks, the codes can't be guessed. That the linking has a single origin doesn't change. But it's set up so that the origin can be used only through routes defined by law. Note that what's protected is the exchange route; each agency's database also stores the My Number itself.

{{< diagram src="per-organization-codes-en.svg" >}}

{{< /admonition >}}

Traffic of the Information Provision Network System goes over [LGWAN (Local Government Wide Area Network)](https://www.j-lis.go.jp/lgwan/about/cms_15039.html) for municipalities and over the Government Common Network for national agencies. LGWAN is a government-only network, separated from the internet, connecting municipalities with each other and with the national government.

Let's line up the elements so far along a single actual exchange. Here's what happens when the Japan Pension Service queries a municipality for a person's income information.

{{< diagram src="e-japan-sequence-en.svg" >}}

The intermediate servers at both ends of the diagram are the exchange receivers that each agency places in front of its core systems. They hold a replica of the data subject to exchange, and answer queries without hitting the core systems directly. The municipal ones aren't set up individually by each municipality; the intermediate server platform operated by J-LIS is shared nationwide.

Here I want to come back to LGWAN, the route the exchanges take. The basic skeleton of connecting agencies without gathering data is similar to X-Road, but Japan and Estonia think very differently about how to protect that route. Sorted out, it looks like the table below.

| | LGWAN | X-Road |
|---|---|---|
| Where security is ensured | Isolation of the network itself | Layers above the transport (mutual TLS, digital signatures, timestamps, logs) |
| Underlying lines | Government-only closed network | Any |
| Who can join data exchange | Municipalities and national agencies | Public bodies plus vetted private companies |

LGWAN is built on the idea of perimeter defense, whereas X-Road is built on an idea close to zero trust. A closed network is robust, but once the perimeter is breached, the inside tends to be defenseless, and it comes at the cost of being hard to connect with outside services.

On the other hand, a zero-trust-style design can ensure security without relying on the transport and connects easily with the outside, but it assumes that every participating agency can run operations such as certificate management, digital signatures and log preservation itself. In exchange for not trusting the transport, each participant takes on that much extra work. In Japan, each agency and municipality still has many legacy systems and workflows built up over many years, and IT staff typically juggle several systems at once. There's no organizational capacity to roll a zero-trust mechanism out to every participant. On top of that, by March 2004 almost every municipality was connected to LGWAN, so it had been established as the government's route long before the Information Provision Network System started running. I suspect reusing the existing closed network was chosen over rolling out a new mechanism from scratch.

#### Infrastructure standardization

The last pillar is the effort to standardize municipal systems. Until now, more than 1,700 municipalities have each procured and run their own systems for core operations such as the Basic Resident Register, taxes and welfare. The same work has different specifications in each municipality, and every time a system changes, each municipality pays for modifications separately. Aligning this is the effort based on the Act on Standardization of Local Government Information Systems, which took effect in 2021, and it has two parts.

The first is standardization, aligning business specifications. For 20 operations, including the Basic Resident Register and fixed asset tax, the ministries in charge of each system set standard specifications, and municipalities are required to migrate to systems that comply with them. The migration deadline was in principle the end of fiscal 2025, but extensions are allowed for systems that are hard to migrate in time.

The second is the Government Cloud, as the place to run the aligned systems. The name makes you imagine a cloud the state runs itself, but the reality is different. The Digital Agency set about 300 technical requirements and selected and contracted private cloud services that meet them. On top of that, it's the vendors procured by each municipality that actually build and run the systems. In other words, what's standardized is less the infrastructure itself than the definition of the spec: "if a cloud meets these requirements, you may run on it."

However, using the Government Cloud is only an obligation to make efforts for municipalities. Compliance with the standard specifications is mandatory, but where to run them is ultimately left to each municipality.

{{< admonition note "Services selected for the Government Cloud" true >}}
As of September 2026, five are covered: AWS, Google Cloud, Microsoft Azure, Oracle Cloud Infrastructure and Sakura Cloud. Sakura Cloud was conditionally selected in 2023, and in March 2026 it was confirmed to meet all the requirements and formally adopted as the first domestic service.
{{< /admonition >}}

## What e-Japan Lets You Do

So far, we've looked at what e-Japan is trying to build and how it's structured. That's the blueprint, so to speak. Here, I want to look at what you can actually do with those parts. Note that e-Japan is a project still in motion, and information changes over time. Please read what follows strictly as the situation as of September 2026.

With the My Number Card, the situations where you can receive government and private services are increasing, if slowly. You can get a copy of your residence certificate at a convenience store, the card itself now doubles as your health insurance card (Myna health insurance card) and your driver's license (Myna driver's license), and you can file a moving-out notice online when you move. Loading the digital certificate itself onto smartphones is also progressing: it became available on Android devices in 2023 and on iPhone in 2025.

Laid out like this, what you can do is steadily growing. But the three pillars are progressing at different speeds. Identity verification has started to actually function as the foundation for the services above. Data exchange works within the scope defined by law, but that scope itself is limited. And infrastructure standardization is still partly mid-migration even after the principal deadline of the end of fiscal 2025. As a result, once-only, not having to submit information you've already submitted, is held up as a goal but hasn't reached the point where most people feel it in their everyday procedures.

## Closing Thoughts

In this article, I've looked at what e-Japan aims for and how it's structured. Organized into three pillars, identity verification, data exchange and infrastructure standardization, what it aims for isn't that different from Estonia. But Japan carries conditions that Estonia didn't have: it doesn't use the common number as the exchange key, municipalities keep the data, and systems across the country have to be aligned.

There's still a distance between the vision and the reality. But that distance can't be explained by "they weren't motivated" or "they lacked technical skill." In 2001, Japan set the goal of being the world's most advanced, brought the Basic Resident Register Network online in 2002, and handed out ID cards too. It started doing similar things at the same time as Estonia.

So what was different? Next time, tracing how Japan ended up handing out ID cards twice, I'll look at the "reasons it had to be built this way" that I put off in this article.

## Sources

- e-Japan Strategy: decided by the IT Strategic Headquarters on January 22, 2001. "Aim to become the world's most advanced IT nation within five years." https://www.soumu.go.jp/johotsusintokei/whitepaper/ja/h14/html/E3011000.html
- X-Road launch: full operation in December 2001. https://x-road.global/xroad-history
- Estonia's 100% digitalization of government services: achieved in December 2024 with online divorce. https://investinestonia.com/100-digital-0-bureaucrazy-estonia-retires-government-paperwork/
- Government CIO: established by law in the 2013 amendment to the Cabinet Act, etc. (Government CIO Act). https://www.cas.go.jp/jp/houan/130301cio/youkou.pdf
- Launch of the Digital Agency: September 1, 2021, at the same time as the Basic Act on the Formation of a Digital Society took effect. https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/d12bde7e-a950-493b-987c-0f8d4bbd1b6b/20210901_laws_r3_37_outline.pdf
- History of RIA: the Estonian Informatics Centre (EIK), established in 1996, was reorganized into RIA (Information System Authority) on June 1, 2011. https://ria.ee/en/news/estonian-informatics-centre-became-estonian-information-systems-authority
- Number of municipalities: 1,718 cities, towns and villages; 1,741 including special wards. https://www.soumu.go.jp/kouiki/kouiki.html
- Scope of My Number use: use began in January 2016 in three fields, tax, social security and disaster response. https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/04f27e76-a9d0-4deb-90f2-99cb6a22e5b4/e01fa6d7/20231226_policies_mynumber_roadmap_01.pdf
- Generating per-agency codes: generated by the core system from the resident record code, not derived from My Number. https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/fb0b3edb-47c6-4eed-abeb-f161194a703f/0360a4bb/20230628_policies_posts_mynumber_security_04.pdf
- LGWAN: set up in fiscal 2001; connection of all municipalities (except Miyake Village) completed in March 2004. https://www.j-lis.go.jp/data/open/cnt/3/180/1/L-2_gaiyou_Internet_201804.pdf
- How X-Road ensures security: the Security Server handles mutual TLS, digital signatures, timestamps and logs. The underlying network isn't specified. https://docs.x-road.global/Architecture/arc-g_x-road_arhitecture.html
- Act on Standardization of Local Government Information Systems: mandates compliance with standard specifications for 20 operations, makes use of the Government Cloud an obligation to make efforts, with a migration deadline in principle at the end of fiscal 2025. https://www.city.funabashi.lg.jp/shisei/keikaku/003/p147879.html
- Adoption of Sakura Cloud for the Government Cloud: conditionally selected in November 2023; on March 27, 2026, it was confirmed to meet all 305 technical requirements and formally adopted. https://it.impress.co.jp/articles/-/29161
- Digital certificates on smartphones: started on May 11, 2023 for Android and June 24, 2025 for iPhone. https://k-tai.watch.impress.co.jp/docs/news/1499482.html , https://www.businessinsider.jp/article/2506-mynumbercard-iphone/
