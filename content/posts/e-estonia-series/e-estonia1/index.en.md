---
title: "Extra ~e-Estonia Series 2. Deep dive into e-Estonia ①~"
subtitle: ""
date: 2026-09-17T00:00:00+09:00
draft: false
author:
  name: "koki uchibori"
  link: ""
description: "The second article in the e-Estonia series. What is e-Estonia? Digging into underlying technologies such as X-Road and digital ID, and tracing the history of how they came about and spread."
keywords: ["x-road", "id-card", "mobile-id", "smart-id", "e-residency", "sk-id-solutions", "cybernetica", "ria"]
license: ""
comment: false
weight: 0
tags:
  - e-estonia
  - estonia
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

This is the second article in the e-Estonia series.

Across the whole series, I ultimately want to think about why e-Estonia worked, and whether there is anything e-Japan can learn from it. As groundwork, this article looks closely at e-Estonia itself. Specifically, I start from what e-Estonia is in the first place and what it can do, and then trace how it was designed, developed and operated to reach where it is today.

## What Is e-Estonia?

Estonia is often introduced as "the most digitalized country in the world." But those introductions tend to be a list of examples like "government procedures take three minutes" or "you can even vote online," and what e-Estonia actually refers to often remains vague.

e-Estonia is in fact not the name of any particular system or service. It refers to the entire effort to digitalize the state that Estonia has pursued since 1990. It is also a brand name used for outreach abroad, and a public relations term of the government.
Since this series is about comparing it with e-Japan, in this article I use it to mean the government services Estonia provides in general.

### What You Can Do with e-Estonia

Before getting into the mechanisms, let's first look at what you can concretely do. The Estonian government provides about 600 e-services for citizens and about 2,400 for businesses. I can't list them all, so let's look at some representative ones along a few scenes of daily life.

The most familiar is probably taxes. An income tax return is shown with data already filled in from employers and banks, and citizens just check the contents and submit. The task of calculating amounts yourself and copying them over doesn't exist at all. Healthcare is digitized the same way: medical records are managed per person, so data isn't cut off when you move or change hospitals. E-prescriptions, introduced in 2010, sit on top of this, and at a pharmacy you can pick up prescription drugs just by identifying yourself.

Turning to business, even founding a company can be done entirely online. This ability to "create a company online" later became the foundation of [e-Residency](https://www.e-resident.gov.ee/), which opened the door to non-residents. And what really sets Estonia apart is that digitalization reaches all the way into political participation: since the 2005 local elections, voting over the internet has been possible. It can be used in national elections too.

Beyond these headline services, digitalization extends to checking school grades and attendance, obtaining various certificates, vehicle registration, and even police checking a driver's license during a stop. It's fair to say that almost every point where government and citizens meet is designed on the assumption of digital, not paper.

That said, not everything is done online. Estonia aims for 100% digitalization of government services, but for procedures such as marriage and divorce, some in-person steps remain. This isn't because it's technically impossible, but because of the view that decisions that shape your life should not be completed entirely inside a screen.

### The Overall Architecture of e-Estonia

The starting point for understanding Estonia's digital infrastructure is the principle that "information a citizen has submitted once will never be asked for again by any government office." This is called the [once-only principle](https://commission.europa.eu/news-and-media/news/once-only-principle-system-breakthrough-eus-digital-single-market-2020-11-05_en), and the EU also holds it up as a basic policy for digital government. If you register your address with office A, office B goes to office A to fetch that address itself. The idea is not to make citizens write the same information over and over.

There are two broad ways to make this principle work technically. You either build a central database that gathers every agency's data in one place, or you build a mechanism that lets agencies keep their data and refer to each other's. Estonia chose the latter. Each ministry and service keeps holding its own data, and only when needed does it fetch another agency's data through the data exchange platform X-Road. There is no giant database that gathers all citizens' data in one place. As a diagram, it looks like this.

{{< diagram src="x-road-overview-en.svg" >}}

Below, I explain the key concepts.

#### X-Road (X-tee)

A distributed platform for exchanging data between the systems of different agencies.

Looking at the diagram above, it seems as if the state has placed a single data exchange service in the middle, and each agency connects to that pipe. But the reality is different. X-Road is not a mechanism that routes data through some single point; the data exchange itself happens directly, P2P, between agencies.

The next diagram lays out this structure. The numbers ① to ⑥ follow the flow from agency A querying agency B for data to receiving the result. The dotted lines represent not data but the trust relationships that make the exchange possible. Let's look at the elements one by one.

{{< diagram src="x-road-architecture-en.svg" >}}

What makes this possible is the Security Server. Each agency joining X-Road puts a component called a Security Server in front of its own system, like a sidecar. When a service wants another agency's data, the request goes through its own Security Server and reaches the other agency's Security Server directly. Rather than the state providing one thick pipe, the reality of X-Road is a mesh of Security Servers that each agency runs itself.

This Security Server is not just a relay proxy. So that even agencies meeting for the first time can exchange data safely, it handles mutual TLS authentication, digital signatures on messages, timestamping, and a record of every exchange (the [message log](https://github.com/nordic-institute/X-Road/blob/develop/doc/Architecture/arc-ss_x-road_security_server_architecture.md)). The log keeps a signed record of "when, which agency fetched what from which agency." These records only accumulate locally on each Security Server and are never gathered in one place.

So is there nothing in the middle? Not quite. There is a component the state operates in one place, the [Central Server](https://docs.x-road.global/Architecture/arc-cs_x-road_central_server_architecture.html). But its role is not relaying data; it manages "whom to trust." Which agencies are official members, which Security Servers can be trusted, which CAs and timestamping authorities may issue certificates: it bundles this trust roster as the global configuration and distributes it, signed, to every Security Server. Each Security Server uses it to verify whether the party in front of it is a legitimate member. The distributed configuration is cached, so even if the Central Server goes down, data exchange itself keeps running. What suffers when it stops is registering new members and updating trust information, not day-to-day exchanges.

In short, X-Road is not "a data exchange service the state runs in the middle." It is the combination of a P2P network of Security Servers that each agency runs itself, and a Central Server that ties together their trust relationships.

{{< admonition note "How you can see \"who looked at my data\"" >}}
Whenever e-Estonia is introduced, there's a selling point that almost always comes up: "log in to the state portal and you can check which office looked at your data and when." That screen really does exist. But it doesn't show citizens the Security Server's message log as is. The message log mentioned above is evidence that lets agencies prove later that "we did receive this request," and it isn't built for citizens to look into directly.

The screen is actually a separate mechanism called [Andmejälgija](https://github.com/e-gov/AJ) (data tracker). Each register publishes the processing of personal data that happened inside its own system as a standard service called findUsage on X-Road, and the state portal [eesti.ee](https://www.eesti.ee/en) queries each of them when the person opens the page, then displays the returned results as is, without storing them. Here too, there is no giant log database collecting the viewing history of all citizens. X-Road's principle of "don't gather; fetch only when needed" is applied directly to the transparency mechanism as well. Access without a legitimate reason becomes a target for enforcement, with this screen as the trigger. In fact, a police officer who looked up the records of his future wife, and a medical worker who checked why an ambulance had been dispatched at a neighbor's request, were both found out and fined.

{{< diagram src="andmejalgija-en.svg" >}}

{{< /admonition >}}

#### Digital ID

An electronic identity issued to every citizen, in three forms: the physical ID card, Mobile-ID and Smart-ID.

The technology underneath is shared: all three are based on public key cryptography (PKI). Each person is assigned two key pairs, one for authentication and one for signing, and uses separate PINs: PIN1 for authentication and PIN2 for digital signatures. Think of it as logging in and "stamping your seal" on a document being cleanly separated at the key level.

The difference between the three forms is where the private key is kept. The physical ID card stores the key in the card's IC chip, so you need a dedicated card reader to use it. Mobile-ID puts the key on the SIM card, so you can authenticate and sign with just your phone number, without a card reader. Smart-ID doesn't even depend on the SIM. It splits the private key in two, keeping one part on the user's smartphone and the other on the server side, so that neither part alone can complete a signature (the split-key method). This method is based on threshold cryptography, and it is also certified under the EU's [eIDAS Regulation](https://digital-strategy.ec.europa.eu/en/policies/eidas-regulation) as a qualified signature creation device (QSCD), the highest level of signature means. The physical card still exists as an identity document, but as an everyday means of authentication, it has been replaced by the two later forms.

{{< diagram src="digital-id-forms-en.svg" >}}

There is also a scheme that issues digital IDs to non-residents, called e-Residency.

The body that operates this national infrastructure, X-Road included, is the Information System Authority ([RIA](https://www.ria.ee/en)). It's an organization equivalent to Japan's Digital Agency.

## The History of e-Estonia

Today, Estonia's e-government boasts high usage. According to EU statistics, 85% of people in Estonia said in 2025 that they had used electronic identification to access their country's public services. Given that the EU average is 46%, and some countries such as Germany and Slovakia stay at 15% or below, that figure stands out.

But this usage wasn't there from the start. When digital IDs began to be issued, the cards were handed out but went almost unused electronically for several years. What changed that situation is the central question of this series.

### 1991–2001: The Prehistory of e-Estonia

#### Starting from nothing

In 1991, Estonia restored its independence from the Soviet Union. With a population of 1.5 million, it had to rebuild the machinery of the state from scratch, and three factors made digitalization almost inevitable for Estonia at that time.

The first was an accumulation of digital talent. In 1960, the Institute of Cybernetics had been founded as part of a Soviet strategy, and research specializing in computer programming was carried out there. Finnish researchers also visited, bringing in Western technology. When the institute later closed, private companies and the government took in its researchers, so by the time Estonia restored independence, the people needed for digitalization were already in the country.

The second was that at this point, Estonia had no existing systems blocking digitalization. Right after restoring independence from the Soviet Union, it didn't inherit, in any coherent form, government organizations built around paper documents, workflows optimized for them, or stakeholders trying to protect them. In many countries, what makes digitalization hard is not technology but the cost of replacing existing systems, and Estonia had no such debt.

The third was that it couldn't afford to build physical infrastructure such as branch networks and service counters across the country. Delivering government services in analog form requires counters nationwide, but as I mentioned in "1. About Estonia as a Country," population density is low (picture the population of Nagasaki Prefecture living in an area the size of Kyushu), and right after independence there was no money either, so that wasn't realistic.

#### Each ministry built its own systems

So computerization went ahead, but at first there was neither the budget to design everything uniformly nor an organization with the authority to do so. Throughout the 1990s, each ministry built its own systems. For example, the Commercial Register (äriregister) under the Ministry of Justice went live in 1995, and registers and business systems like this were launched agency by agency, each with its own technology and design.

As a result, by the end of the 1990s Estonia had systems scattered everywhere, with different technologies and design philosophies. And because each system vendor used closed, non-standard software and databases developed to its own specifications, the agencies also suffered from vendor lock-in.

#### Banks had built the authentication infrastructure first

Banks are indispensable to e-Estonia's success. Like the government, banks faced shortages of people and money, and took up digitalization early.
Hansapank (now Swedbank) had already started electronic banking through dedicated software (called Telehansa) in 1993. Internet banking arrived in Estonia in 1996; the first in the country to offer it were Eesti Forekspank and Eesti Hoiupank, and Hansapank followed the same year. Considering that the world's first internet-only bank opened in 1995, the banks of a country only five years after independence were running almost neck and neck.

When you move services online, the question of how to verify someone who doesn't come to the counter always follows. But Estonia at the time had no system company big enough to maintain core banking systems. Each bank had no choice but to keep the needed talent in-house, and as a result the banks came to lead the development of the IT industry. Online identity verification was no exception: the banks developed their own mechanisms and ran them themselves.

What's interesting is that the state initially borrowed this mechanism. Online tax filing (e-Tax), launched in 2000, used login through the banks' internet banking authentication (bank-link). ID cards were issued from 2002, so the state launched e-government by borrowing the banks' identity verification before it had its own electronic ID. Bank-link remained an option for a long time afterward; it was removed from the state's authentication service in March 2021 and from e-Tax in January 2022.

But borrowed tools had a ceiling. Each bank had its own method, so only people with an account at that bank could use it. Above all, you could log in, but you couldn't produce a legally valid "signature." A common foundation covering all citizens and carrying legal force was something the banks couldn't provide on their own, no matter how much technical skill they built up.

{{< admonition note "Identity verification on a shoestring" false >}}
That said, there wasn't an impressive mechanism from the start. What the banks adopted early on was handing out paper cards printed with lists of one-time codes, a method that cost only the printing. Around the same time, major Swedish banks handed out dedicated hardware tokens to all their customers. Estonia didn't have the money to do the same, so it had to start with paper.
{{< /admonition >}}

#### The idea of giving every citizen an ID card

The idea of handing every citizen an ID card emerged around 1997.
In 1992, right after the restoration of independence, citizens all obtained Estonian passports at once. They were valid for ten years, so a wave of renewals in 2002 was certain.

The government aimed to guarantee the authenticity of people and documents through digital signatures made with this ID card.
Here, its interests meshed with those of the banks mentioned above. A common identity document that everyone holds and that can make legally valid signatures: the state was about to build exactly what the banks couldn't provide themselves.
For the government, too, setting up and running its own certificate authority (CA) and continuing to issue ID cards was hard on costs. Sharing this with the banks made the plan realistic.

The CA role was taken by AS Sertifitseerimiskeskus (SK), founded in 2001 jointly by the two largest banks (Hansapank and Ühispank) and the two largest telecoms (Eesti Telefon and EMT). The certificates on the ID card are issued by this joint bank–telecom company. The state passed a law giving digital signatures the same legal force as handwritten ones (the Digital Signatures Act of 2000), guaranteed universality by issuing cards to all citizens based on population registration, and covered part of the cost. Estonia's ID card was launched from the very beginning as public–private infrastructure.

#### X-Road was born as a platform to connect scattered systems

If the ID card guarantees "the authenticity of people," the other thing needed was a mechanism for "how to connect data." As described above, Estonia in the 1990s had systems scattered across ministries that each built their own. The information needed for a procedure was split across several offices, citizens had to write the same information at each counter, and offices couldn't refer to each other's data. By the end of the 1990s, "how to connect these scattered systems" had become a practical problem.

The straightforward solution is to build a central database that collects every ministry's data. But Estonia didn't choose this. Each agency had already built its systems with its own technology and design, so the cost of re-integrating them wasn't realistic, and gathering all citizens' data in one place also raised concerns on both security and privacy grounds.

What was adopted instead was the approach explained in the first half of this article (the overall architecture): agencies keep their data and exchange it safely only when needed. X-Road (X-tee) was built as the platform for this. It started in 2000 as a pilot connecting three databases and went into full operation in December 2001. It was developed by the private company [Cybernetica](https://cyber.ee/company/who-we-are/), which would go on to build many of e-Estonia's foundational technologies. Starting from connecting only a handful of databases, it kept adding connections and grew into the backbone of the nation's data exchange, now connecting more than 1,000 systems.

X-Road's distributed architecture wasn't chosen out of a superior design philosophy so much as born from constraints: "we can't afford to re-integrate" and "we don't want to gather data in one place."

### 2002 Onward: From Issuing ID Cards to Adoption

#### Handing them out wasn't enough

In 2002, issuing finally began. Citizens aged 15 and over are required to hold the card, and nationwide issuance was completed in 2006.

In Estonia, every citizen got a card, but they were hardly used electronically. The reason was simple: they were a hassle to use. Using the card required a dedicated card reader and dedicated software, and at first there weren't any government services people wanted badly enough to go to that trouble. In fact, the first digital signature was made in October 2002 on an agreement between the mayors of Tallinn and Tartu, but in 2003 there were only 14,317 digital signatures in the whole year (in recent years, more than 100 million a year).

{{< admonition note "Side note: what happened in a country that made the card optional" false >}}
The country that introduced an electronic ID card ahead of Estonia was Finland, in December 1999. But Finland's card was optional, and even in 2011 fewer than 300,000 cards had been issued for a population of 5.3 million. The reasons cited for its failure to spread include the cost of card readers and poor usability, plus the fact that TUPAS, the banks' own identity verification method, had already become the de facto standard. Japan's My Number Card has also remained optional, and as a result Japan ended up spending huge sums after the fact on adoption measures such as My Number Points. The budget for card adoption measures was about 2.1 trillion yen, with about 1.4 trillion yen spent in fiscal 2019–23 alone.
{{< /admonition >}}

#### Three factors behind electronic adoption

What broke this situation, where everyone had the card but nobody used it much, was mainly the following three factors.

The first was that banks accepted the ID card as a login method. As described in the prehistory, the means of authentication at banks changed from each bank's own method to the ID card. People use government services a few times a year, but they use their bank every day. The reason citizens came to use the ID card every day was, in fact, created by the private sector.

The second was the expansion of government services. Internet voting in 2005, electronic health records in 2008, e-prescriptions in 2010, and steadily more services after that, increasing the benefits for users.

The third was removing the physical hurdle of the card reader. Mobile-ID arrived in 2007 and Smart-ID in 2017, and as we saw in the digital ID section in the first half of this article, authentication and signing became possible with just a smartphone, without a card reader. The physical card remained as an identity document, but everyday authentication moved to these two later forms, and the biggest barrier, "it's a hassle to use," was removed.

### Key Events After Adoption

From here, I'll trace things briefly as a timeline.

#### 2005 - Internet voting

Voting over the internet was introduced in local elections. It was also used in the 2007 national election, said to be the world's first at the national level.

#### 2007 - Cyberattacks

Against the backdrop of a dispute over moving a Soviet-era monument, government agencies, banks, news outlets and others suffered large-scale cyberattacks. Within a year Estonia drew up a cybersecurity strategy, and the [NATO Cooperative Cyber Defence Centre of Excellence](https://ccdcoe.org/) was established in Tallinn.

This event is said to have changed the character of e-Estonia. I cover the details in the next article.

#### 2014 - e-Residency

A scheme issuing digital IDs to non-residents began. It opened the domestic mechanism to the outside world and greatly boosted e-Estonia's international profile.

#### 2017 - ID card vulnerability

Due to a flaw in the cryptographic library used in the chip ([ROCA](https://nvd.nist.gov/vuln/detail/CVE-2017-15361)), the certificates of 740,000 ID cards issued since autumn 2014 were suspended on November 3 of that year.

While Spain revoked 17 million cards and Slovakia 60,000 and switched to reissuing them at counters, Estonia didn't recall the cards and instead had users renew their certificates online themselves. In parallel, newly issued cards were switched to ECC-based chips, and by the April 1, 2018 deadline, 94% of the cards in electronic use had been renewed. Electronic use of ID cards didn't drop during the suspension, and use of Mobile-ID and Smart-ID actually increased.

#### 2018 - Data Embassy

In 2017 Estonia and Luxembourg signed an agreement, and in 2018 the "[Data Embassy](https://www.valitsus.ee/en/news/estonia-establish-worlds-first-data-embassy-luxembourg)" went live, keeping backups of the state's critical data abroad (in a data center in Luxembourg). Aimed at keeping the state's functions alive digitally even if its physical territory is occupied, it is said to be the world's first such attempt.

#### 2020 - Remote notarization

Many procedures that had to be done in front of a notary moved online, and real estate transactions can now be completed online too.

## Closing Thoughts

So far, I've traced what e-Estonia refers to, and how it was born and spread. But the road wasn't smooth; it was also a history of problems and solutions.
In the next article, I explain what problems e-Estonia faced and how it solved them.

## Sources

- eID usage (2025, Eurostat "E-government and electronic identification"): share using eID for public services: Estonia 85%, EU average 46%, Germany 15%, Slovakia 14%. Different from a separate indicator that includes private use (Estonia 91%). https://ec.europa.eu/eurostat/statistics-explained/index.php?title=E-government_and_electronic_identification
- X-Road: started in 2000 as a pilot connecting three databases, full operation in December 2001. Developed by Cybernetica. Now connects more than 1,000 systems. https://x-road.global/xroad-history
- Enforcement cases for unauthorized access: a police officer who looked up the records of his future wife, and a medical worker who checked why an ambulance was dispatched at a neighbor's request, were both fined. The source is the Estonian government's PR site; I couldn't corroborate it with news reports. https://e-estonia.com/i-spy-with-my-little-eyeprivacy/
- Smart-ID: split-key (threshold cryptography) method that splits the private key between the device and the server. Certified as a QSCD (qualified signature creation device) under eIDAS since November 2018. https://www.ria.ee/sites/default/files/documents/2024-12/Smart-ID-skeemi-kirjeldus-2024.pdf
- ROCA vulnerability (2017): certificates of 740,000 ID cards issued between October 2014 and October 2017 were suspended on November 3, 2017. Handled by online certificate renewal rather than physical reissue; issuance of new ECC-based cards began on October 16, 2017. As of April 1, 2018, 94% of cards in electronic use had been renewed. Electronic use of ID cards didn't drop after the suspension, and use of Mobile-ID and Smart-ID increased. https://www.ria.ee/en/media/742/download
- Other countries' responses: Spain revoked 17 million cards and Slovakia 60,000, reissuing them at counters. https://raulwalter.com/en/references/roca-incident
- Internet banking in Estonia: Telehansa in 1993 was an offline method via dedicated software, not internet banking. The first to offer it were Eesti Forekspank and Eesti Hoiupank in 1996, with Hansapank following the same year. https://www.praxis.ee/uploads/2014/03/2003-Internet-banking-in-estonia.pdf
- World's first internet-only bank: Security First Network Bank opened in October 1995. https://en.wikipedia.org/wiki/Security_First_Network_Bank (accessed 2026-09-17)
- Bank authentication and the state: the first identity verification the banks offered was code cards, followed by PIN calculators. This authentication was opened to the tax authority, and online tax filing, launched in 2000, began with bank-link login. https://cyber.ee/resources/news/the-history-of-digital-identity-in-estonia/
- End of bank-link (state authentication service): removed from TARA on March 1, 2021, because the banks' own authentication methods had not been assessed for the assurance level required by the eIDAS implementing act. https://ria.ee/en/news/1-march-it-will-no-longer-be-possible-access-certain-public-e-services-bank-link
- End of bank-link (tax authority): removed from e-MTA on January 5, 2022. https://www.emta.ee/uudised/5-jaanuarist-kaob-e-mtasse-pangalingi-kaudu-sisenemise-voimalus
- AS Sertifitseerimiskeskus (SK, now SK ID Solutions): founded March 26, 2001. Owned 25% each by Hansapank, Eesti Ühispank, Eesti Telefon and EMT (later Swedbank, SEB and Telia). https://www.skidsolutions.eu/news/as-sertifitseerimiskeskus-has-a-new-name/
- Commercial Register (äriregister): under the Ministry of Justice, went live in September 1995 (now operated by RIK). https://www.baltic-legal.com/commercial-register-of-estonia-eng.htm
- Early ID card use: the first digital signature on October 7, 2002 (an agreement between the mayors of Tallinn and Tartu). 14,317 digital signatures in 2003. https://e-estonia.com/a-digital-success-story-the-cornerstone-of-e-estonia-celebrates-its-jubilee/
- Digital signatures today: more than 800 million in total over 20 years since introduction (more than 100 million a year recently). https://www.ria.ee/en/news/20-years-more-800-million-digital-signatures-have-been-given-estonia
- Finland's FINEID: introduced December 1999, optional. Even in 2011, fewer than 300,000 cards issued for a population of 5.3 million. Factors cited include card reader cost and usability, plus the banks' own method TUPAS having already become the de facto standard. https://link.springer.com/article/10.1007/s12394-010-0044-0
- Cost of My Number Card adoption measures: according to the Board of Audit of Japan's report (May 15, 2026), the budget for the My Number Points program was about 2.1422 trillion yen, with 1.3905 trillion yen spent in fiscal 2019–23. https://www.jbaudit.go.jp/report/new/kobetsu07/r080515.html
- Number of e-services: 600 for citizens, 2,400 for businesses (Work in Estonia, a government site). https://workinestonia.com/everyday-life/digital-estonia/
- i-voting: legally binding internet voting since the 2005 local elections. Said to be the world's first use in national elections. https://www.valimised.ee/en/internet-voting/more-about-i-voting/introduction-i-voting
