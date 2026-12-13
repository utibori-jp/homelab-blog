---
title: "Extra ~e-Estonia Series 6. e-Estonia vs e-Japan~"
subtitle: ""
date: 2026-09-28T00:00:00+09:00
draft: false
author:
  name: "koki uchibori"
  link: ""
description: "The sixth article in the e-Estonia series. Estonia and Japan started e-government at the same time, so why are they in different places now? Comparing the origins of the laws that decided how the number is treated, and the role of the private sector in creating reasons to use the card, it considers the path ahead for e-Japan."
keywords: ["my-number", "my-number-card", "juki-net", "juki-card", "jpki", "ssn", "sk-id-solutions", "my-number-insurance-card"]
license: ""
comment: false
weight: 0
tags:
  - e-estonia
  - e-japan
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

This is the sixth article in the e-Estonia series.

So far, I've traced the overview and history of e-Estonia and e-Japan separately. Even though the two countries started e-government at the same time, they're now in completely different places. This time, I'll put the two stories side by side, sort out what they shared and where they differed, and then think about the path e-Japan might take from here.

A common explanation for the difference is that Estonia is a small country and, having just restored independence, had little technical debt. That's certainly a big factor. With fewer people, there are fewer layers of decision-making and failure costs less, and in the international rankings we saw in e-Estonia ②, the countries at the top were all small. But Japan can neither shrink its population nor throw away the government systems it has built up. So, while acknowledging that Estonia's starting conditions were favorable, I want to focus on what each chose afterward.

Let me say up front that I don't intend to talk about which one is better. Nor do I want to say "Japan's digitalization isn't going well because of X." You can find any number of disappointing stories about Japan's digitalization if you look, but this time I'd like to talk about something a bit more forward-looking.

## What's the Same and What's Different

First, let me lay out on one page how the two architectures correspond. The details are as covered in the e-Estonia and e-Japan articles.

| Role | e-Estonia | e-Japan |
| --- | --- | --- |
| National ID number | Personal identification code | My Number |
| Authentication and digital signatures | Digital ID (PIN1/PIN2) | Public individual authentication (JPKI, user authentication / signing) |
| Authentication media | ID card / Mobile-ID, Smart-ID | My Number Card / certificates on smartphones |
| Data exchange platform | X-Road | Information Provision Network System |
| Each agency's connection point | Security Server | Intermediate server |
| Network assumption | Any line (internet OK) + mutual TLS and signatures | LGWAN (closed network) |
| Citizen portal | eesti.ee | Myna Portal |
| Operator / control tower | RIA (since 1996, including its predecessor) | Digital Agency (since 2021) / J-LIS / MIC |
| Who holds the data | State agencies (registers) | Municipalities and each agency |
| How the ID is used | Used openly as a common key for all systems | Per-agency codes for exchange; the number itself isn't used |
| Private use of the number | Allowed | Not allowed (statutory tasks only) |
| Private use of authentication | From the start | Since 2016 |
| Private participation in data exchange | Allowed (with vetting) | Not allowed |

You can see that both countries have parts playing the same roles. And yet, in the lower half of the table, their basic assumptions about how to treat the number and how far to let the private sector in are opposites.

### Looking at the same problem at the same time

The legal groundwork for digital signatures and the issuing of ID cards are very similar in both order and timing.

In e-Estonia ①, I wrote that "Estonia made laws before technology." The Digital Signatures Act, which gave digital signatures the same force as handwritten ones, came in 2000, and ID card issuance began in 2002. Japan, too, passed its [Act on Electronic Signatures](https://laws.e-gov.go.jp/law/412AC0000000102) in the same year 2000, put it into effect in 2001, and then started issuing Juki Cards in 2003. Lay the legal groundwork first, then hand out cards two to three years later. Up to this point, the two countries were almost neck and neck.

At this time, the Social Security Number (SSN) was becoming a problem in the United States. A number originally meant for pension records expanded its uses to banks, insurance, credit information, universities and employers, until knowing the number passed as proof of identity. As a result, identity theft had become a social problem. Japan and Estonia were surely both designing their systems with this example in view.

Interestingly, though, even though they had presumably been looking at the same precedent, the laws defining how the number is treated came out in contrast. Estonia treated the personal identification code like public information, as a common key for all systems, and assumed private use. Japan, on the other hand, with both the resident record code of Juki-net and the later My Number, prohibited asking others for the number and collecting it, and didn't allow it to be used outside statutory tasks.

## Why Did Japan and Estonia End Up with Opposite Laws?

### Estonia: it couldn't work unless the private sector could use it

As we saw in e-Estonia ①, Estonia's government wasn't in a position to build a functioning eID on its own. It was the banks that had the technology to identify customers online and users accustomed to it, and the state even borrowed the banks' authentication for e-Tax in 2000. The CA that issued certificates for the ID card (SK) was also a company founded jointly by the two largest banks and the two largest telecoms.

For the Estonian government, banks were indispensable actors without whose cooperation the eID itself couldn't be built. So letting banks use the card in their own business became a precondition for the card to work at all.

Once you open it up to the private sector, you can't keep the number secret. The number had to circulate openly as an ID, and security could only be ensured outside the number: through authentication and signatures, and after-the-fact detection through access logs.

### Japan: it worked without letting the private sector use it

In Japan, on the other hand, what the state was trying to achieve with Juki-net was efficiency in government paperwork, a goal it could reach without opening up to the private sector. As we saw in e-Japan ②, banks had established identity verification at their counters and had their own authentication for online banking, so they didn't need a state authentication infrastructure. For the Japanese government, there was no private actor whose cooperation was indispensable.

But that doesn't mean there were no opponents. Juki-net met strong opposition as a "national numbering system for all citizens," lawsuits were filed across the country, and some municipalities even refused to connect. In a survey in Suginami Ward, about 80% wanted it frozen or postponed, and more than 70 local assemblies adopted resolutions calling for postponement. Given the SSN precedent, the concern that opening the number to the private sector would lead down the same road was persuasive.

Given this situation, prohibiting private use looks unavoidable. No private party wanted to use it in the first place, so it's understandable to think that if this would satisfy the opponents and get it through, so be it. And so it was designed to enumerate the permitted uses in law, impose penalties, and make it so that nothing can be done even if someone knows your number.

### The stakeholders' demands became law as they were

Sorted out, it looks like this.

| | Estonia | Japan |
| --- | --- | --- |
| Stakeholders | Banks | Opposing residents and municipalities |
| Stakeholders' demand | Be able to use it in their own business | Don't let it be combined with the private sector |
| How the number is treated | Published and circulated | Prohibit asking for it and collecting it; no use outside statutory tasks |
| How security is ensured | Outside the number (authentication, signatures, access logs) | Neutralizing the number (enumerated uses, penalties, per-agency codes) |

For the Estonian government, private use was a precondition; for the Japanese government, not letting the private sector use it was a necessary condition.

The Basic Resident Register Act prohibits private businesses from even asking the other party in a transaction for their resident record code.

> No person other than a mayor of a municipality, etc. shall, in connection with acts that the person performs as a business, request a third party who intends to apply for, or applies for, a sale, lease, employment or other contract (hereinafter referred to as a "contract" in this paragraph) with that person, or a third party who has concluded a contract with that person, to disclose the resident record code entered in the resident record pertaining to that third party or to a person other than that third party.
>
> —[Basic Resident Register Act](https://laws.e-gov.go.jp/law/342AC0000000081), Article 30-38, paragraph 2 (my translation)

Whether a sale or employment, you violate it the moment you ask a business counterparty for their number. The opponents' demand not to combine it with the private sector became the text of the law almost as is.

{{< admonition note "Aside: is the number a secret?" true >}}
People tend to think the number is secret, but the law doesn't say it's secret. What it says is that asking others for the number and collecting it are prohibited. In fact, My Number is printed on the back of the card and appears on withholding tax slips. It works without being secret because knowing the number alone lets you do nothing, and collecting and linking numbers is also prohibited.
{{< /admonition >}}

## Where Things Stand After the Cards Were Issued

### Estonia: life stopped working without the card

In Estonia, everyone aged 15 and over was required to hold the ID card, and everyone did, but as we saw in e-Estonia ①, making it mandatory alone didn't get it used electronically. It needed a card reader, there were few places to use it, and there was no particular benefit to using it.

What changed this was three things: banks accepting the ID card as a login method, government services expanding, and Mobile-ID and Smart-ID removing the need for a card reader.

As a result, without the card (or a way to verify your identity on your phone), you'd run into trouble all over daily life.

### Japan: it remains something you can take or leave

The Juki Card was issued only to those who wanted one, so the base of holders was never built in the first place, and it ended at an adoption rate of about 5%.

The My Number Card succeeded in building that base through an economic incentive, My Number Points, and through making things less convenient, by abolishing paper health insurance cards. More than 80% hold it, and the usage rate of the Myna health insurance card has reached 64.62% as of January 2026.

Looking only at the numbers, it's being used. But I don't think the usage rate is the question to ask here. From the citizens' point of view, they're using the Myna health insurance card only because the paper one can no longer be used; either would have been fine. What's more, even without the card, with an eligibility certificate you can see a doctor without My Number. This is a replacement, not something new you can now do.

Admittedly, in terms of replacement, bank logins in Estonia were the same. From the citizens' point of view, as long as they could log in, the old method or the ID card should have been equally fine. But in Estonia, there was more beyond that. After the banks, the same card came to cover government services, signing contracts and picking up prescriptions, and not having the card became inconvenient in every situation. As the situations for using the card gradually increased, the card eventually became something you can't do without. Seen this way, isn't it necessary in Japan, too, to involve the private sector in order to make My Number something people can't do without?

### The door to the private sector is already open

Involving the private sector may sound hard, since, as we've seen, Japan has prohibited private use of the number by law. It looks as if the private sector has no role to play. But in fact, what the law prohibits is asking for and collecting the number, not verifying identity with the card. As mentioned in e-Japan ①, public individual authentication (JPKI) was opened to the private sector in 2016, and institutionally, the My Number Card can be used as an authentication method for private services. The route Estonia started with the banks is legally already open in Japan.

According to MIC, 1,306 private businesses use public individual authentication as of August 2026. But looking at the list, most uses are identity verification when opening an account. Whereas Estonian banks used the ID card for daily logins, in Japan it's used only that first time.

Private businesses using the My Number Card even for everyday authentication are still not prominent. Each business surely has its reasons, but I tried thinking about them in my own way.

{{< admonition note "Why don't private businesses adopt JPKI? (my guess)" true >}}
I think the main reasons JPKI hasn't spread in the private sector are the following three.

1. eKYC is more mature: in the private sector, eKYC, which matches an image of an ID document against your face, has already spread widely, and engineers with implementation experience and know-how are easy to access. Authentication premised on the card or an app costs a lot to integrate, there are few examples, and the gain from replacing eKYC that already works is hard to see.
2. The specs keep changing: the specs keep changing, with certificates loaded onto smartphones and the switch to the next-generation card in fiscal 2029 mentioned in e-Japan ②.
3. The burden of running it alongside others: getting the card isn't mandatory, so card authentication alone can't cover all customers, and other authentication methods may have to be offered alongside it.

Personally, I think that when choosing technology, as soon as eKYC is an option, it gets chosen first. Authentication isn't a core domain for most companies, and on top of that, when outages and bugs have a big impact, a mature, widespread technology will be chosen first.
{{< /admonition >}}

## Can Citizens' Trust Explain the Difference in Adoption?

So far, I've looked at the difference in adoption through practical benefits and private use. Meanwhile, when you research why e-Estonia succeeded, you also often see an entirely different explanation: "it succeeded because the government is highly transparent and won citizens' trust." The storyline is that disclosing information properly and responding when outages happen led to trust. But it's hard to explain the difference in adoption with this.

The Juki Card and the My Number Card tried to do almost the same thing. Even so, their adoption rates split into about 5% and over 80%. Rather than thinking that citizens' trust changed dramatically in the ten-odd years between, it's more natural to think that the practical benefit of My Number Points and the inconvenience of abolishing insurance cards were what mattered. In Estonia, too, until the card could be used at banks and government services expanded, people kept holding it without using it.

Also, in terms of government transparency, there isn't enough of a difference to explain the gap in digitalization between Japan and Estonia. Comparing rankings on indicators of government integrity and the soundness of institutions, Estonia is indeed near the top, but Japan's position is by no means bad either.

| Indicator | Estonia | Japan |
| --- | --- | --- |
| [Corruption Perceptions Index (CPI)](https://www.transparency.org/en/cpi/2024) | 12th | 18th |
| [WJP Rule of Law Index](https://worldjusticeproject.org/rule-of-law-index/global/2024) | 10th | 14th |

In addition, Estonia hasn't always disclosed all information accurately either. As we saw in e-Estonia ②, while RIA publishes incidents every month, when ID cards usable without a PIN were found, it announced nine months later that there was "no reason to worry," and the problem of cards containing the same private key took five years before its cause was clear. Japan isn't hiding outages either; if anything, looking at recent news, it publishes the facts of data leaks almost admirably frankly.

To begin with, if trust determined adoption, usage should drop every time an outage happens. But among the people I talked to while staying in Estonia, the reaction was always something like: "small outages happen all the time, and there's a fair amount of dissatisfaction, but not enough to give up the practical benefits, so we keep using it." It felt less like trust and more like a simple judgment based on practical benefit.

In Japan, too, there have been more conspicuous incidents with the My Number Card than with the Juki Card. In 2023, linking errors and certificates wrongly issued at convenience stores came one after another, yet adoption didn't stop. Of course, there were also factors on the Juki Card side, such as fees and few uses, so not all of the difference can be explained by practical benefits and inconvenience. At least in that it keeps being used even as incidents increase, it's no different from what I heard in Estonia.

This is by no means to say that citizens' trust is meaningless. Not just digitalization, but no government initiative can move forward without citizens' trust. But in the context of digitalization, I think reasons to use it and practical benefits matter more than citizens' trust or government transparency.

## What Japan Needs Is a Private Sector That Needs the My Number Card

So how do you get the private sector to use it? Estonian banks, as parties that jointly built the CA, asked the system for a form that was easy for them to use. What Japan needs, too, is private actors whose business can't run without the My Number Card.

There are already signs of this. As mentioned in e-Japan ②, in response to impersonation with forged cards, IC chip reading will in principle become mandatory for in-person identity verification. Non-face-to-face, too, eKYC being defeated by deepfakes has become a problem, and regulation is moving in the direction of shifting toward authentication with the My Number Card. Regulation is the trigger, but banks and mobile carriers are becoming, for the first time in Japan, parties for whom "identity verification doesn't work without the My Number Card."

For this trend not to end as a mere substitute for eKYC, it needs to be a mechanism the private sector wants to use of its own accord, even for everyday authentication. What private businesses look at when deciding whether to adopt it is whether the requirements are clear, whether they're saddled with extra risks or management obligations, whether the specs keep changing, and whether it stays up.

Ultimately, aren't these all about whether businesses can trust this infrastructure? And to earn that trust, I think it's important to treat them, like Estonia's banks, as parties to the design, and to shape the system so that it's easy for the private sector to use. When the My Number Card becomes an authentication infrastructure trusted by the private sector, the situations where it's used in daily life will increase, and it should be able to go from "something you can take or leave" to "something you can't do without."

## Closing Thoughts

Laying 20 years of Estonia and Japan side by side, I think that apart from starting conditions, what made the difference was the government's institutional design. Estonia couldn't build the card without the banks' cooperation, so it made it usable by the private sector from the start. Japan didn't need private cooperation, so it shaped it to satisfy the opponents. Whether reasons to use the card would emerge was almost decided at that point. In Estonia, life stopped working without the card, while in Japan the card still remains "something you can take or leave."

To make Japan's card part of everyday life, there's no choice but to get the private sector to use it. For that, the system needs to be sound enough that businesses can entrust identity verification to it with peace of mind.

Challenges remain. Reading the card and entering PINs is still a hassle, and the reason to switch from eKYC is weak. On the other hand, there are tailwinds too. Merging the health insurance card created a point of contact with citizens, and with stricter identity verification rules, banks and mobile carriers have started moving toward using the My Number Card.

Population and administrative history can't be changed, but institutional design can be changed, even in Japan. Historically, the My Number Card is now the most successful national ID Japan has ever had. The Juki Card ended at about 5%, but more than 80% of people hold the My Number Card, and more than 1,300 private businesses have started using it.

Honestly, before starting this series I was pessimistic about Japan's digitalization, and wondered why it was going so badly. But comparing it like this with a country where things are going well, my view changed: within the constraints it was given, Japan is actually doing rather well. There are still many problems, but as one engineer, I want to have hope for a future that is gradually getting better.

That's it for the institutional side. Next time, as a bonus, I'd like to write, in a more relaxed way, about what I saw and felt walking around Estonia for two months.

## Sources

- Expanding uses of the US SSN and identity theft: https://www.ssa.gov/policy/docs/ssb/v69n2/v69n2p55.html
- Suginami Ward resident survey (2002; about 82.5% wanted it frozen or postponed): https://xtech.nikkei.com/it/free/NGT/govtech/20050721/165033/
- Local assemblies that adopted resolutions calling for postponement (70+): https://dl.ndl.go.jp/view/download/digidepo_1000754_po_0432.pdf?contentNo=1
- My Number Act, Articles 15 and 20 (restrictions on requests for provision and collection): https://laws.e-gov.go.jp/law/425AC0000000027
- Final adoption rate of the Juki Card (about 5%): https://www.j-cast.com/2015/10/07247225.html
- My Number Card holding rate: https://www.soumu.go.jp/kojinbango_card/kofujokyo.html
- Usage rate of the Myna health insurance card (January 2026, 64.62%): https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/18e0dbef-510b-43f9-882f-3e09d811dde9/791ed8fb/20260430_mynumbercard-promotion_outline_04.pdf
- Number of private businesses using public individual authentication (as of August 1, 2026, 1,306): https://www.soumu.go.jp/main_content/000807546.pdf
- Certificates wrongly issued at convenience stores (2023): https://www.soumu.go.jp/main_content/000907085.pdf
