---
title: "Extra ~e-Estonia Series 5. Deep dive into e-Japan ②~"
subtitle: ""
date: 2026-09-27T00:00:00+09:00
draft: false
author:
  name: "koki uchibori"
  link: ""
description: "The fifth article in the e-Estonia series. Why did Japan end up handing out ID cards twice? It traces why the Juki Card never spread, the Juki-net lawsuits that shaped the design of My Number, how the My Number Card spread through points and the merger with health insurance cards, and the challenges ahead."
keywords: ["my-number", "my-number-card", "juki-net", "juki-card", "juki-net-lawsuit", "jpki", "myna-point", "my-number-insurance-card", "sim-swap"]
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

This is the fifth article in the e-Estonia series.

Today, more than 80% of the population has a My Number Card. But this isn't the first time Japan has handed out ID cards to its people. The Juki Card (Basic Resident Register Card), issued from 2003, had uses similar to the My Number Card, such as proving identity and filing taxes through e-Tax, yet it ended its run at an adoption rate of about 5%. Japan handed out ID cards twice. So why did the first go unused, and how did the second reach 80%? This article traces the story from the Juki Card to the My Number Card.

## Prehistory: Japan Already Had Counters

In the Estonia articles, I wrote that when Estonia restored independence, it had no existing systems blocking digitalization. Japan was the exact opposite.

The family register (koseki), the resident record and seal registration all functioned nationwide. There were municipal counters, mail got delivered, and the certificates you needed cost a few hundred yen. It may have been inconvenient, but it wasn't broken.

In other words, nobody in Japan needed digitalization. For users, there was no reason to buy a card reader to do online a procedure that took 30 minutes at the counter. Banks had established identity verification at their counters and had their own authentication for online banking, so they didn't need a state authentication infrastructure. In fact, the private sector couldn't use the digital certificates on the Juki Card until 2016. In Estonia, adoption advanced because banks jointly ran the CA for the ID card and adopted it as a login method; Japanese banks were barely involved in this mechanism. The only ones with a reason to push digitalization were on the state side, which wanted to streamline its paperwork.

## The First Time: Juki-net and the Juki Card

### How the system got started

In 1999, the Basic Resident Register Act was amended to provide the legal basis for the Basic Resident Register Network System (Juki-net). It went live in August 2002, and issuance of the Basic Resident Register Card (Juki Card) began on August 25, 2003.

The Juki Card could do surprisingly many things. The version with a photo worked as an identity document, and if you added a public individual authentication certificate, you could file your tax return through e-Tax. Depending on the municipality, it also worked with automatic certificate issuing machines or as a library card. You could call it the prototype of the My Number Card.

### The Juki Card that never spread

Even so, the Juki Card didn't spread. MIC had expected to issue about 3 million cards in the first year, but by December of the first year it had revised its forecast down to about 840,000. In reality, as of the end of March 2004 only 250,000 had been issued, an adoption rate of 0.2%, and it barely grew after that, finally ending at about 5%. At the end of 2015, issuance ended with the move to the My Number Card.

Why didn't it spread at all? Ultimately, because most people didn't need to have it. The Juki Card's most obvious use was as a photo ID, but most people already had a driver's license or health insurance card. It could be used for tax returns and getting certificates, but those are errands that come up a few times a year at most. Everyday uses like library cards or automatic issuing machines were limited to the few municipalities that worked on multi-purpose use through ordinances, and not many people knew what the card could do. On top of that, getting one meant a fee of a few hundred yen and a trip to the counter, and there were constant worries about personal information leaking or the card being misused if lost.

In fact, in a 2006 study group report compiled by MIC, in an online survey, the answers "I don't feel a need to get one," "I feel uneasy about getting and using one," and "I don't want one because issuing takes money and time" each accounted for 60 to 70%. In a 2011 survey by Adachi Ward in Tokyo, too, the top reason for not wanting the card was "because I have other identity documents" (81.6%).

### The Juki-net lawsuits that shaped the design of My Number

Juki-net faced strong opposition even before it went live. A mechanism that assigns a number to every citizen and has the state manage them over a network was perceived as a "national numbering system for all citizens." The concern was that, using the number as a key, the state could match up personal information scattered here and there and grasp the whole picture of a single person. Residents filed lawsuits across the country, and some municipalities even refused to connect to Juki-net at all.

What settled this dispute was the Supreme Court ruling of March 6, 2008. The conclusion was that it was constitutional. But what matters is the reasoning more than the conclusion. The ruling recognized that Article 13 of the Constitution guarantees the freedom not to have one's personal information disclosed or published to third parties without good reason, and then held that Juki-net did not violate it. The reasons were that the information handled was limited to things that aren't highly confidential, such as name and address, and above all, that there was no concrete danger of information leaking or being used beyond its purpose due to flaws in the system or the legal framework.

Put the other way around, the basis for constitutionality rested on the fact that "there is no danger now." If the uses of the number expanded so that name matching became possible, or information came to be gathered in one place, that premise could collapse. Remaining a design that creates no such danger became the condition for the system to survive.

The My Number system was created five years after this ruling. The new number was designed from the start to satisfy this condition. Its uses were limited by law to three fields: tax, social security and disaster response. Data stays with each agency and isn't gathered in one place, and exchanges between agencies use not the number itself but codes that differ by agency. All of these are mechanisms that preemptively crush, on the system side, the "concrete danger" of name matching.

The reason e-Japan's systems take the seemingly roundabout approach of not using the common number for exchange and deliberately converting codes was to satisfy the conditions of this ruling.

## The Second Time: The My Number System

In May 2013, the My Number Act was passed. Notification of numbers began in 2015, and operation of the system and issuance of cards began in January 2016.

But adoption of the My Number Card didn't grow at first either. Here's how the adoption rate changed.

| As of | Adoption rate | Notes |
|---|---|---|
| March 2017 | 8.4% | |
| March 2018 | 10.7% | |
| March 2020 | 15.5% | |
| March 2021 | 28.7% | July 2020: My Number Points phase 1 begins |
| March 2022 | 43.9% | January 2022: My Number Points phase 2 begins |
| March 2023 | 67.6% | |
| March 2024 | 73.5% | |
| March 2025 | 78.2% | December 2024: new issuance of health insurance cards ends |
| March 2026 | 82.1% | December 2025: health insurance cards expire |

*Up to March 2023, the issuance rate based on cumulative cards issued; from March 2024, the holding rate based on cards held

Even in March 2020, four years after issuance began, it was at 15.5%, flat at a level short of 20%. For ID, a driver's license was enough, and the procedures the card made more convenient came up only a few times a year. It was repeating exactly the same structure as the Juki Card. What changed the flow were the adoption measures that started in 2020.

### Adoption measures: My Number Points and merging with health insurance cards

The means the government took to spread the stagnating card were the My Number Points program and merging the card with health insurance cards.

Phase 1 of the My Number Points program began in July 2020: if you got a card and used cashless payments, you received up to 5,000 yen in points. In phase 2, from January 2022, getting a card earned 5,000 yen in points, and registering it for use as a health insurance card and registering a bank account for receiving public funds each added 7,500 yen, for up to 20,000 yen in total. Applications closed at the end of September 2023. The program's budget came to 2.1422 trillion yen, with 1.3905 trillion yen spent.

As for the other measure, merging with health insurance cards, new issuance of conventional health insurance cards ended on December 2, 2024. People without the card receive an eligibility certificate, so a choice remains on paper, but in practice it became a strong motive to get one.

{{< admonition note "Merging health insurance cards and eligibility certificates" false >}}
Even after new issuance ended, there was a transition period of up to one year during which the insurance card in hand could still be used. People who gained eligibility on or after December 2, 2024 either use the Myna health insurance card or receive an eligibility certificate.

To use the Myna health insurance card, the person must bring the card and either pass face recognition or enter a PIN. For older people, people with dementia, people with disabilities and residents of care facilities, this procedure is often a high hurdle. With a paper insurance card, you "just handed it over." So the eligibility certificate can be requested even by people who have a Myna health insurance card, for example when operating the card reader is difficult. As a result, medical sites end up running both the Myna health insurance card and the eligibility certificate.
{{< /admonition >}}

### The price of rushed adoption

In 2023, errors in linking My Numbers with various information surfaced one after another. There were cases of other people's information being linked to health insurance cards, accounts other than the person's own being registered as the account for receiving public funds, and other people's information being viewable on the Myna Portal.

Some of these happened in the rush of registrations the adoption measures created. The mistaken registrations of public fund accounts are said to have happened while account registration was being pushed in phase 2 of My Number Points: at municipal support counters, people failed to log out of the Myna Portal on shared terminals, and the next person registered their own account on the previous person's account. The health insurance errors, too, came from matching mistakes when insurers registered their members' My Numbers ahead of the merger.

In June 2023, the government set up the My Number Information General Inspection Headquarters and carried out a general inspection, targeting completion by the end of November that year. It covered 82.08 million records, of which linking errors were reportedly found in 0.01%. As a share, that's small, but in absolute numbers it's by no means few. Linking errors related to health insurance cards alone totaled 9,240 as of April 2024. The faster the adoption numbers were piled up, the more registration accuracy was left behind.

### Challenges ahead

In this way, the card reached more than 80% of the population. But having it and using it every day are different things. The government recognizes that there are still few situations to use it, and the focus of policy is now shifting from handing it out to increasing the situations where it's used. In March 2025, the Myna driver's license, combined with the driver's license, began, and the Priority Policy Program for Realizing a Digital Society, approved by the Cabinet in June 2025, set out a nationwide rollout in fiscal 2026 of using the card as a recipient certificate for medical expense subsidies. In autumn 2026, a service is also scheduled to start that puts the "My Number Card" itself on Android smartphones, so you can verify your identity without the physical card. The move toward making it usable without carrying the card is the same path Estonia took with Mobile-ID.

But the more situations it's used in, the greater the damage when the card is misused. In 2024, there were a series of cases where people impersonated others with forged My Number Cards and hijacked SIMs through phone model changes. Because in-store identity checks relied on visually inspecting the card face, forgeries that reading the IC chip would have caught got through. In response, the government shifted toward making IC chip reading mandatory in principle for in-person identity verification, such as mobile phone contracts and opening accounts at financial institutions. It will apply to mobile phone contracts from April 2027, and financial institutions are also scheduled to apply it around the same time. The card itself is being redesigned too. The next-generation My Number Card, targeted for introduction during fiscal 2029, is set to switch to stronger cryptography and strengthen anti-forgery measures on the card face.

## Closing Thoughts

Tracing the history, you can see under what conditions Japan has been moving forward. Japan already had counters to replace, and it needed to create a reason on the users' side to use the card. The first time ended without creating that reason; the second time, with more than 1 trillion yen of public money and the strong motivation of merging the health insurance card, it finally got the cards handed out. The stage of handing them out is over, and now the question is whether it can increase the situations where the card is used and keep it safe to use.

With this, we've looked at what e-Estonia and e-Japan each aim for and the history each has followed. Next time, I'll finally put the two side by side and think about why two countries that started similar things at the same time are now in different places.

## Sources

- History of the Juki Card and the downward revision of the first-year forecast: https://ja.wikipedia.org/wiki/住民基本台帳カード (accessed 2026-10-03)
- Number of Juki Cards issued (251,551 at the end of March 2004; 0.2% is a rough estimate relative to population): https://www.soumu.go.jp/main_sosiki/jichi_gyousei/c-gyousei/daityo/old/pdf/090202_1_s4.pdf
- Final adoption rate of the Juki Card (about 5%): https://www.j-cast.com/2015/10/07247225.html
- Opening public individual authentication to the private sector (January 2016): https://www.soumu.go.jp/main_content/000984531.pdf
- Reasons for not getting a Juki Card (MIC, 2006): https://www.soumu.go.jp/main_sosiki/kenkyu/daityo_card_rikatu/pdf/060224_1_01.pdf
- Reasons for not getting a Juki Card (Adachi Ward, 2011): https://www.city.adachi.tokyo.jp/documents/20831/23-1.pdf
- Municipalities not connected to Juki-net: https://www.soumu.go.jp/s-news/2009/pdf/090213_7_bs.pdf
- Supreme Court ruling in the Juki-net lawsuits (March 6, 2008): https://www.courts.go.jp/app/hanrei_jp/detail2?id=35933
- My Number Card adoption rates (2017–2020, 2024–2026): https://www.soumu.go.jp/kojinbango_card/kofujokyo.html
- My Number Card adoption rates (2021–2023, Liaison Conference of Relevant Ministries, 8th meeting, Document 3): https://www.digital.go.jp/councils/mynumbercard-promotion/18e0dbef-510b-43f9-882f-3e09d811dde9
- Budget and spending of the My Number Points program (Board of Audit): https://www.jbaudit.go.jp/report/new/kobetsu07/r080515.html
- End of new issuance of health insurance cards and transitional measures: https://www.gov-online.go.jp/article/202407/entry-6238.html
- Mistaken registration of public fund accounts (748 cases): https://www.watch.impress.co.jp/docs/news/1506850.html
- General inspection of My Number information (82.08 million records, 0.01%): https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/ba532a32-e47a-45f4-a2e6-937d456c69f5/33ea0432/20240116_meeting_councilsmynumber_all_check_outline_02.pdf
- Linking errors in health insurance cards (9,240 in total): https://hodanren.doc-net.or.jp/info/news/2024-04-25/
- Using the card for medical expense subsidies (Priority Policy Program 2025): https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/5ecac8cc-50f1-4168-b989-2bcaabffe870/cd4e0324/20250613_policies_priority_outline_03.pdf
- My Number Card on Android: https://www.watch.impress.co.jp/docs/news/2048624.html
- SIM hijacking with forged My Number Cards: https://www.j-cast.com/2024/05/03482881.html?p=all
- Making IC chip reading the rule for mobile phone contracts (summary of the amendment): https://www.soumu.go.jp/menu_news/s-news/01kiban18_01000276.html
- Promulgation and effective date of that amendment (effective April 1, 2027): https://www.soumu.go.jp/menu_news/s-news/01kiban18_01000284.html
- Policy to mandate IC chip reading at financial institutions: https://www.watch.impress.co.jp/docs/news/2068693.html
- Next-generation My Number Card (during fiscal 2029): https://www.watch.impress.co.jp/docs/news/2126624.html
