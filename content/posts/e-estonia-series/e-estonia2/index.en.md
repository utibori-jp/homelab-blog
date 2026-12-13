---
title: "Extra ~e-Estonia Series 3. Deep dive into e-Estonia ②~"
subtitle: ""
date: 2026-09-25T00:00:00+09:00
draft: false
author:
  name: "koki uchibori"
  link: ""
description: "The third article in the e-Estonia series. Checking three assumptions, \"its operations must be great too,\" \"it's protected by cutting-edge technology\" and \"it's the world's top digital nation,\" against what I saw and heard on the ground and primary sources."
keywords: ["roca", "ksi", "guardtime", "parsovs", "andmejalgija", "egdi", "e-estonia-briefing-centre", "ria", "halderman", "i-voting", "tara"]
license: ""
comment: false
weight: 0
tags:
  - e-estonia
  - estonia
  - security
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

This is the third article in the e-Estonia series.

Last time, I traced e-Estonia's architecture centered on X-Road and the history that led to it. A coherent system had emerged as a consequence of its constraints, and I was genuinely impressed as I looked into it. But as I listened to people on the ground and dug through documents, parts that are far from perfect also came into view.

There are tons of articles introducing e-Estonia, and most of them repeat the same selling points: "It's one of the world's leading cybersecurity powers." "It's protected by blockchain, and you can even see who looked at your data." "It's the world's top digital nation, where 100% of government services can be completed online." In fact, these are exactly what is presented at the e-Estonia Briefing Centre, a facility for visiting delegations. Visitors take that home and write articles about it, so you get the same story wherever you read. People squeezing a visit into their busy schedules almost never go out of their way to check whether what they heard is true, and it would be harsh to blame them for it. Normally, there are no engineers with so much time on their hands that they take two months off and start investigating another country's e-government on their own.

I, too, had picked up three assumptions from reading such articles: ① a digitally advanced country must run its operations well too, ② it's protected by cutting-edge technology, and ③ Estonia is the world's top digital nation. So I checked what is actually going on, based on what I saw and heard on the ground and on primary sources, and each one turned out to be a little off from reality.

I have no intention of putting Estonia down. When I ask users here about eesti.ee (the portal at the core of e-Estonia's government services), they all say it's convenient and easy to use (though some engineers grumbled about its performance). But no service is perfect. What I want to write about in this article is the "actually, even in Estonia" part.

## Assumption ①: A Digitally Advanced Country Must Run Its Operations Well Too

Estonia is very famous in Japan as an e-government. So I had simply assumed that if the government was leading the charge and spending money to build systems, things on the ground would be at the same level. A digitally advanced country must have a high level of operations too, I thought.

To give the conclusion first: that wasn't the case. The government may set the direction, but it's people who actually do the work.

### Something goes wrong every month

Every month, RIA publishes a report called [Situation in cyberspace](https://www.ria.ee/en/cyber-security/cyberspace-analysis-and-prevention/situation-cyberspace) summarizing incidents in the country. I read through all twelve reports for 2025 and counted for myself the cases where systems run by the state or public bodies went down, excluding those caused by attacks.

Ten of the twelve reports had such cases, for a total of 23 (a rough count by my own tally). Nearly half were caused by misconfigurations, failed system updates, and expired certificates.

Here are a few. On January 2, the automated border gates at the Narva and Saatse border crossings and Tallinn Airport stopped for about two and a half hours. A certificate had expired. The same thing happened again on November 1, and that time they were down for four hours. On February 28, the eesti.ee mobile app went down because of a misconfiguration and took 27 hours to recover. RIA writes that it dragged on so long because monitoring was insufficient. On April 7, the Ministry of Education and Research's admissions information system was down for eight hours. It was human error: someone loaded the wrong file and it exhausted the memory.

Some are serious. On February 19, the emergency number 112 and the call handling system SOS2 stopped working for 37 minutes. A failed system change corrupted the database, and some emergency calls had to wait longer than usual. On October 14, network equipment also failed at the eastern site of the Emergency Response Centre, and it temporarily stopped taking 112 and 1247 calls and forwarded them to other sites. 1247 is the national helpline for situations where life, health or property is not in danger, answered 24/7 by the same Emergency Response Centre as 112. It takes everything from inquiries about the police, roads and the environment to election information, a kind of one-stop desk for the government.

And on December 17, eesti.ee, the state authentication service TARA, and X-tee all went down at the same time, for 17 minutes. The cause was a misconfiguration that came with a data center change.

Letting a certificate expire. Botching an update. Getting a setting wrong. Monitoring that isn't working. I think these are all scenes you've seen at any workplace.

{{< admonition note "Operational incidents in 2025 (my own tally)" false >}}
I read all twelve of RIA's monthly reports Situation in cyberspace for January to December 2025, and counted the cases where an information system run by the state or a public body, or the state's authentication infrastructure, stopped or malfunctioned for reasons other than attacks (DoS/DDoS, intrusion, ransomware). Ten of the twelve reports had such cases (the August and September issues had none), for a total of 23. This is a rough count. Mobile-ID and Smart-ID are run by private companies, but I counted them as state authentication infrastructure. I excluded two cases with unknown causes (Mobile-ID on February 24 and July 5) and the Elron ticket sales outages caused solely by a private contractor (September 16 and December 12).

| Date | Downtime | System affected | Cause (as described by RIA) |
| --- | --- | --- | --- |
| 1/2 | 2h 28m | ABC gates (Narva and Saatse border crossings, Tallinn Airport) | Expired certificate |
| 1/8 | 1h 57m | Police and Border Guard Board information exchange system SIRENE | Misconfiguration |
| 2/3 | 1h 7m | Mobile-ID (Elisa) | Error during a system change |
| 2/19 | 37m | Emergency number 112 and call handling system SOS2 | Database fault from a failed system change |
| 2/20 | 1h 10m | Border control system PIKO and ABC gates | Failed software update |
| 2/28–3/1 | 27h 32m | eesti.ee mobile app | Misconfiguration (prolonged by inadequate monitoring) |
| 3/3 | 1h 29m | AD login at the Ministry of the Interior's IT and Development Centre (SMIT) | AD failure |
| 3/10 | 21m | Smart-ID | Load balancer software fault |
| 4/7 | 8h 7m | Ministry of Education and Research admissions system sais.ee | Human error loading the wrong file, exhausting memory |
| 4/16 | 1h 10m | SMIT systems (PIKO, UUSIS, etc.) and automated passport control at Tallinn Airport | Network equipment failure |
| 5/17 | 2h 5m | ABC gates (Tallinn Airport) | Connection failure between web server and gates |
| 5/29 | about 2h 30m | All IT at East Tallinn Central Hospital | Failure during network maintenance |
| 6/2 | 28m | External connections of the Health and Welfare Information Systems Centre (TEHIK) | Network failure during maintenance |
| 6/10 | 1h 7m | SMIT services (Emergency Response Centre, border checks, Population Register self-service, etc.) | Service management system failure |
| 6/30 | 1h 5m | Emergency call handling system SOS2 | Chain of recalculations and cache exhaustion from a burst of simultaneous updates |
| 7/8 | 1h 5m | Eesti app | Misconfiguration exposed by increased load |
| 10/6 | 56m | Population Register and dependent services (emergency call handling, identity documents, etc.) | Technical database failure |
| 10/14 | 52m | Eastern site of the Emergency Response Centre (intermittent; 112 and 1247 forwarded to other sites) | Network equipment failure |
| 11/1 | 4h 2m | ABC gates | Expired server certificate (second time that year) |
| 11/9–10 | 14h 6m | Health Insurance Fund document register | Certificate chain problem |
| 12/5 | about 20m | Government, parliament and police websites and TARA | Fault from a Cloudflare virtual firewall change |
| 12/10 | 27m | Police and Border Guard Board identification and processing system UUSIS | Server overload |
| 12/17 | 17m | eesti.ee, TARA, X-tee | Misconfiguration after a data center change |
{.incident-table}

By cause: 4 misconfigurations (1/8, 2/28, 7/8, 12/17), 3 failed updates or system changes (2/3, 2/19, 2/20), and 3 expired certificates or broken chains (1/2, 11/1, 11/9). These three account for 10 cases.

List of issues: https://www.ria.ee/en/cyber-security/cyberspace-analysis-and-prevention/situation-cyberspace (January–April issues are PDFs, May–December issues are web pages. Each case appears in the issue for the month it occurred, except the 2/28 case in the March issue and the 6/30 case in the July issue. Accessed 2026-09-23)
{{< /admonition >}}

### Elections aren't perfect on the ground either

When you think of Estonia, you think of i-voting. It was introduced in the 2005 local elections and is now routinely used in national elections too. In the October 2013 local elections, there was a chance to peek from outside at how it actually runs. For transparency, the authorities published videos of the setup and counting work, about 20 hours in total. J. Alex Halderman of the University of Michigan and three colleagues analyzed them, together with on-site observation as officially accredited observers.

The government presumably turned the cameras on to show that electronic voting is secure. But what the footage captured was something a little different. During pre-election setup, workers typed the server's root password and the PIN of their own national ID card in front of the camera. The PC used to sign the i-voting client distributed to the public was, by any reading, a personal machine, with shortcuts for online poker and BitTorrent on the desktop. On counting day, there was trouble writing the results to DVD, and a staff member carried the results on their own USB stick to a laptop connected to the internet.

The election authority has rebutted this report. It says every attack pointed out had been anticipated at the design stage and that detection mechanisms are in place. That may well be true, and there's no sign that results were altered. But regardless of whether the countermeasures work, the fact remains that there was handling that looked quite precarious from the outside. It was the state that decided to roll cameras for transparency, but the people sitting in front of them are staff assigned to that day's work. For them, it's not a grand national project but just a job. And if it's just a job, and there's a familiar PC at hand, they'll use it.

### Problems around ID card flaws

In December 2011, a penetration test that RIA ran itself found ID cards that could be used without knowing the PIN. About 120,000 cards were affected. The state informed users nine months later, in September 2012, and the notice said: "Regular analysis showed that one of the 2011 security measures needs updating. ID card users have no reason to worry."

The following year, another problem was found. In 2013, an outside researcher analyzing a public certificate repository found pairs of cards belonging to different holders that contained the same private key. One could impersonate the other and make digital signatures. The next year the manufacturer also became aware of the anomaly, but it only told the affected people that "the update failed and the card can't be used" and recalled the cards, without tracing the cause. When the researcher reported it again in 2017, the manufacturer replied that the matter had already been investigated in 2014.

The cause became clear only in 2018, when additional investigation was triggered by the report of the ROCA vulnerability. It was announced that the private keys of 12,500 ID cards had been generated outside the chip, and the affected certificates were revoked. Five years had passed since the anomaly was first found.

Neither was a minor flaw. Even so, they were described modestly to the outside, and fixing them took time. That said, as long as people are running things, I think some of this is unavoidable. Nor is it something to blame one-sidedly. Publicizing a flaw at the core of identity documents and digital signatures in a big way would itself cause chaos.

### The reality of operations

People forget certificate expiry dates, skip tedious checks, and like to downplay inconvenient things. In that respect, the people on the ground in Estonia were no different from anywhere else. A state that wants to protect trust in e-government as a whole and a staff member who wants to get the task in front of them done have different incentives to begin with.

## Assumption ②: It's Protected by Cutting-Edge Technology

The second assumption is about the technology itself. e-Estonia is often talked about as a testbed for advanced technology, with blockchain at the top of the list. As a country, there's some truth to that. It actively attracts foreign startups and lets them use Estonia as a testbed for deploying things in society. Some companies also keep R&D in-house. Cybernetica, which built X-Road and i-voting, has spent more than ten years developing Sharemind, a secure computation platform based on secret sharing, and is now also in charge of drawing up the state's roadmap for migrating to post-quantum cryptography (PQC). That part, I think, is genuinely cutting-edge.

But there are some misunderstandings about the technologies touted as e-Estonia's selling points.

### KSI is not a blockchain

If you look into e-Estonia in a security context, you will almost certainly run into the term "KSI Blockchain." I suspect some people take this to mean that "Estonia stores government data on a blockchain," but Estonia does not store government data on a blockchain.

KSI (Keyless Signature Infrastructure) is a technology developed by the Estonian company Guardtime that chains hashes together so that tampering with data can be detected after the fact. What actually happened is that something originally described as a hash-linked timestamping technology was later rebranded as "KSI Blockchain." Unlike what is generally called blockchain, it neither keeps a distributed ledger nor reaches agreement through a consensus algorithm.

Its scope is limited too. It's used in the health, real estate, business and succession registers, the court system, and the official gazette, where it runs to guarantee data integrity. X-Road, which we looked at last time, has nothing to do with blockchain; it's simply an encrypted, secure data exchange layer. KSI and X-Road run independently, and the country as a whole is not sitting on top of a blockchain.

### "Who looked at my data" is only partly visible so far

The other selling point is the transparency mechanism: "log in to the state portal and you can check which office looked at your data and when." As we saw last time, this screen is actually Andmejälgija (data tracker), a distributed mechanism in which eesti.ee queries each register's findUsage service every time and displays the results as is, without storing them.

As a design, it's beautiful. But this structure has a price. Unless each agency implements findUsage itself, processing that happens in its register never appears on the screen at all.

As of early 2025, only 16 of several hundred registers were connected. In other words, the selling point "you can see who looked at your data" doesn't hold for most registers at present.

Incidentally, users didn't seem to care much about this either. When I talked about eesti.ee with people here, several showed me the screen, saying you can check who looked at your data, but few seemed to realize that it isn't everything.

Still, I think this is a case of the ideal coming first and the implementation catching up. Estonia is now amending its Public Information Act to make this connection mandatory, and in February 2026 phased application began, starting around the enforcement register (täitmisregister).

### Protecting things with mature technology

Written this way, it may sound like false advertising, but I actually see it positively.

What you need to detect tampering after the fact is a chain of hashes and a timestamp that fixes it in a form that can be verified externally, not a distributed ledger or a consensus algorithm. To begin with, which agency may write which data is determined by law. In a world where write permissions are uniquely defined by law, there's no need to bring in a mechanism for participants to agree on which ledger is correct. What KSI doesn't do is, from the standpoint of the requirements, "what it doesn't need to do."

X-Road has the same structure. Inside, it's merely a combination of mature technologies: mutual TLS authentication, digital signatures, timestamps, and signed logs. It's not flashy, but it has kept running for more than 20 years since going into full operation in 2001, connecting more than 1,000 systems.

Choosing technology that fits the requirements, no more and no less, is by no means easy. Not just engineers, but everyone has probably confused means with ends and ended up failing because they picked the newer, catchier option. Japan's Digital Agency's Government Cloud initiative is also full of catchy words like microservices and serverless, and for a while there was much talk that using the tools had become the goal, drifting away from reality. Someone knowledgeable has written it up in a [note article](https://note.com/kokumin_a/n/n51ea80c0661a) (in Japanese), so please take a look.

## Assumption ③: Estonia Is the World's Top Digital Nation

The third assumption is about the premise itself. Is Estonia really number one in the world? If 100% of government services can be completed online, you'd normally think it must be number one, since you can't do better than that.

But when you actually come here with the image of the world's top digital nation, you also see parts where that's surprisingly not the case.

### A cash economy and weak connections

There's still a fair amount of cash economy: markets, hair salons and sole-proprietor services (such as cleaning) often ask for cash (there's also an underlying reason: paying in cash makes it easier to dodge VAT). As for connectivity, even within Tallinn, some areas don't have fiber, and connections are very slow. Plenty of households have contracts for 30 Mbps down and 10 Mbps up. The connection at the Airbnb where I stayed seemed to get worse on rainy days, and at its worst it was 4 Mbps down and 0.1 Mbps up.

### Estonia in international rankings

Even by international indicators of e-government, it's actually not number one.

In the 2024 edition of the UN's [E-Government Development Index (EGDI)](https://publicadministration.un.org/egovkb/en-us/Data-Center), published every two years, first place went to Denmark with a score of 0.9847, second to Estonia with 0.9727, and third to Singapore. Denmark has been first four times in a row.

In the 2025 edition of the [eGovernment Benchmark](https://op.europa.eu/en/publication-detail/-/publication/147b28f5-4740-11f0-85ba-01aa75ed71a1/language-en), which the European Commission commissions from Capgemini and others, about 14,000 public websites in 37 countries were assessed. First was Malta with 97 points and second Estonia with 92, followed by Luxembourg 90, Iceland 89, Finland 88, Lithuania 86 and Latvia 85.

In both, Estonia is second. It's certainly in the top tier, but it's not number one.

Another thing that stands out is who sits at the top. Malta has a population of about 570,000, Luxembourg about 680,000, and Iceland about 390,000. These countries are even smaller than Estonia's roughly 1.37 million. Large countries, by contrast, are all in the middle to lower ranks: in the same 2025 edition, Germany scored 61, France 65 and Italy 68 (the EU27 average is 76). Not just in Estonia's case, it seems that being a small country works in your favor when it comes to driving digitalization.

### Why is Estonia's e-government so famous?

Even though it isn't number one by the indicators, Estonia is the first name that comes up when people talk about e-government.

One answer is probably marketing. As I touched on at the start, Tallinn has the e-Estonia Briefing Centre as a base for promoting its e-government. In 2019, 11,500 people visited, and over its first ten years the total number of visitors exceeded 63,000. The King of the Netherlands, the President of Austria and even German Chancellor Merkel have come to see it. The country's digitalization was turned directly into a tourist attraction. The mastermind was President Ilves, who took office in 2006. Throughout his ten years in office, he kept talking about e-government around the world as the face of e-Estonia. Forbes called him "the architect of the most digitally savvy country on earth."

Some point out that among the Baltic states, Estonia was the most active in promoting its digital governance abroad. Indeed, Lithuania scores 86 in the eGovernment Benchmark, close behind Estonia's 92, and even has its own organization, GovTech Lab, yet international articles describe it as "emerging from the shadow of its Baltic neighbor."

While I was staying in Estonia, I heard the phrase "Lithuania for substance, Estonia for marketing." I don't know how widely it's used, but after laying out all of this, it makes strange sense.

Here's a number that made me laugh a little. Looking at visitors to the e-Estonia Briefing Centre by country, first is Germany with 2,040 a year, second is Japan with 1,169, and third is the United States with 820.

Japan is second. 1,169 people a year.

I felt I understood why e-Estonia is so famous in Japan. Every year we send more than a thousand people to the showroom in Tallinn, and they bring back what they heard there to write articles or quote in reports. This very series is part of that flow too.

## Closing Thoughts

In this article, I examined three assumptions I had picked up on my own. In operations, human mistakes and procrastination happen. The technology in use is neither as innovative nor as widespread as the selling points suggest, but it fits the requirements, no more and no less. And in the rankings, it isn't even number one; a considerable part of that image was created by skillful promotion.

But I want to stress again that this article is by no means meant to put e-Estonia down. It is a fact that it has come far enough to officially declare 100% digitalization of government services, its design decisions are very practical, and above all, these selling points felt to me more like e-Estonia continually declaring what it wants to be.

And what about Japan? Next time, I'll look closely at the current state of e-Japan.

## Sources

- Observation of the 2013 local elections: analysis by Halderman et al. https://jhalderm.com/pub/papers/ivoting-ccs14.pdf
- The election authority's rebuttal and the research team's response. https://estoniaevoting.org/press-release/response-national-election-committees-statement/
- ID cards usable without a PIN: about 120,000 found in 2011, announced in 2012. https://news.err.ee/1608415676/declassified-documents-reveal-id-card-crisis-from-decade-ago
- ID cards with the same private key. https://www.usenix.org/system/files/sec20summer_parsovs_prepub.pdf
- Revocation of 12,500 cards (2018). https://www.ria.ee/en/news/police-and-border-guard-board-will-replace-nearly-12500-id-cards-which-do-not-meet-security
- The original KSI paper: the 2013 paper describes it as a timestamping and signature mechanism, and the word blockchain doesn't appear. https://eprint.iacr.org/2013/834
- Scope of KSI: e-Estonia FAQ. https://e-estonia.com/wp-content/uploads/faq_ksi_blockchain.pdf
- Andmejälgija connection status: 16 as of January 2025. https://www.err.ee/1609768860/andmejalgija-infot-naeb-vaid-16-andmekogu-kohta
- Making Andmejälgija mandatory. https://www.justdigi.ee/uudised/taitmisregistriga-liitunud-asutustele-muutub-andmejalgija-kohustuslikuks
- Visitors to the e-Estonia Briefing Centre by country (2019). https://eis.ee/en/a-total-of-11500-foreign-visitors-learned-the-e-estonia-story/
