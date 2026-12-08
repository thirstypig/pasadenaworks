---
title: Using AI to answer patient messages without sounding like a robot
description: 'The tone is the easy part. The hard part is deciding which patient messages a machine may answer at all, getting the vendor paperwork signed first, and making sure anything urgent reaches a person.'
pubDate: 2027-04-12T00:00:00.000Z
pillar: digitize
targetKeyword: ai for answering patient messages
author: Pasadena Works
tags:
  - digitize the office
  - ai
draft: false
locale: en
translationKey: ai-customer-enquiries
slug: using-ai-to-answer-patient-messages
---

> **TL;DR** — Before automating anything, sort your practice's calls, portal messages and web enquiries into three groups: questions with a single correct answer, questions that need someone on staff to check, and anything clinical, urgent or upset. Only the first group is safe for a machine, and it is usually a larger share of the total than owners expect. Any tool that receives patient messages needs a vendor that signs a business associate agreement before it goes live, the bot gives no clinical advice at all, and anything that might be urgent goes to a person by a route you have tested.

The complaint about automated replies is almost always described as a problem of tone, and tone is genuinely the least consequential part of it. A reply that sounds slightly stiff but answers the question is perfectly acceptable, whereas a reply that sounds warm and gives a patient the wrong hours, or tells them their plan is accepted when it is not, has cost you an appointment and quite possibly a review as well.

The useful work therefore happens before any vendor demonstration, in deciding what a machine is permitted to say to your patients at all. If you have not yet settled where AI belongs in the office more generally, [what AI is genuinely good at in a practice's office](/blog/what-ai-is-good-at-in-a-medical-office/) covers that ground; this post concerns the narrower case of a system that answers patients directly.

## Sort the messages first

Spend an hour with your front desk going through the last hundred calls, portal messages and website enquiries, and place each one in one of three groups, because that initial sorting determines everything that follows.

**Group one: a single correct answer exists.** Are you open Saturday, where do I park, do you see children, where do I find the new-patient forms, how do I send you my records from my last dentist. These questions have an answer that is either right or wrong, your staff already know which, and in many offices they make up most of what interrupts the front desk.

**Group two: someone on staff has to check.** Can you fit me in this week, does my plan cover this procedure, why did I receive this bill, has my referral come through. Each requires somebody who can look at the schedule, the patient's benefits or the account, and an assistant attempting to answer them will produce something that is plausible and owned by nobody. A coverage question is the clearest case, since the honest answer depends on the patient's specific plan rather than on the list of carriers you accept.

**Group three: clinical, urgent or upset.** This covers symptoms, medications, test results, a question about whether something needs to be seen today, and any patient who is already unhappy with you. A bot gives no clinical advice whatsoever, not even advice that sounds cautious, because a reassuring sentence delivered to the wrong patient is precisely the error that a practice cannot take back.

Automate the first group, route the second to the person who can check, and put the third in front of a person immediately.

## Build an escalation path before anything else

The part of the design that deserves the most care is not the answering but the handoff, because a system that cannot reliably pass a message to a human should not be answering patients in the first place.

Decide in writing who receives escalated messages during office hours, who receives them after hours, and how quickly each must respond. Have the system hand over whenever a message mentions symptoms, pain, medication, a result or anything resembling an emergency, and err heavily toward handing over, since the cost of a person reading a message that turned out to be routine is a minute, while the cost of the opposite mistake has no ceiling. Anything that sounds like an emergency should get a fixed, pre-written reply telling the patient to call 911 or go to the nearest emergency room, written by a clinician rather than generated afresh each time.

Then test it. Send the system a dozen messages your staff have actually received, including the awkward ones, and confirm that each lands where the written plan says it should. Repeat the test whenever the vendor ships an update, because the routing is the part a vendor is least likely to mention having changed.

## The vendor signs first

Any service that receives patient messages on your behalf, whether that is an answering service, a web chat widget, a texting platform or the AI model behind any of them, is handling patient information for the practice. Under HIPAA, a vendor in that position is a [business associate](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html), and the practice needs a signed business associate agreement before the service goes live, not after the pilot has gone well.

Assume from the first day that the tool handles patient information, even if you only intend it to answer questions about parking, since the message asking about parking arrives with a name and a phone number attached and the next one describes a symptom. Ask the vendor directly whether it will sign, and ask too which underlying AI provider processes the messages and whether that arrangement is covered as well. A general-purpose assistant on an ordinary plan is not a substitute; OpenAI's help center, for example, [says it does not offer a BAA for ChatGPT Business](https://help.openai.com/en/articles/8660679).

## Build the answers from your own words

The single most important implementation decision concerns where the answers themselves come from, and the common mistake consists of letting them come from the model's general knowledge of medical offices.

Write your genuine answers to the group-one questions into a single document, covering your actual hours, your actual address and parking, the plans you currently accept, what new patients should bring, and the services you do not offer at all. Then have the assistant answer *from that document* rather than from what it knows about practices like yours. This is the difference between a system that says what your front desk says and a system that says something merely reasonable about dentistry, and only the first of those is safe to put in front of patients.

Keep that document as the single place where those facts live, and update it the day anything changes, particularly the list of accepted plans. It doubles as the source for your website's own copy, which is a useful side effect rather than an accident.

## Tone, briefly

Once the content is correct, the tone problem becomes a comparatively small one, and it is mostly solved by three straightforward instructions.

Give it two or three real examples of how your front desk actually writes, since imitation from concrete samples works considerably better than an abstract adjective such as "caring". Ban the vocabulary nobody in your office would use, whatever particular words make your staff wince. And keep replies short, because length is what makes automated writing recognizable more than any individual word does.

## Say that it is automated

An automated reply should say so plainly, in a single clause, together with an indication of when a person will follow up.

The argument for this is not merely an ethical one, since a patient who knows they are reading an automated acknowledgment reads it charitably and waits; a patient who believes a person wrote it, and then notices the seams, concludes that the practice is careless or evasive. The disclosure costs you nothing, and it buys the reply a degree of patience that it would not otherwise have received.

Bear in mind too that anything the system asserts is a statement by your practice, held to the same standard as your website. If it promises a callback within the hour, that is a promise; if it quotes a self-pay price, that is a price. The FTC's [advertising guidance](https://www.ftc.gov/business-guidance/advertising-marketing) requires claims to be truthful and evidence-based, and that standard does not soften because a machine produced the sentence.

## Where the honest limits are

Do not automate anything whose output you will not subsequently examine, because if a system replies to patients and nobody reads the transcripts, you have effectively handed your front desk to something nobody supervises, and the first sign of trouble will be a complaint or a review.

Have someone read a sample every week for the first month, and thereafter whenever the practice changes anything a patient might ask about, whether that is hours, providers, accepted plans or services. The characteristic failure of these systems is not that they sound robotic, but that they confidently repeat something which stopped being true in March.

If you would rather have someone set this up with the paperwork, the routing and the testing done in the right order, that is part of what [digitizing the office](/services/practice-digitization/) covers, and sometimes the honest finding is that a better phone tree would serve your patients just as well.

**Sources:** [U.S. Department of Health and Human Services, Business Associates](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html) · [OpenAI Help Center, Getting a Business Associate Agreement for the OpenAI API](https://help.openai.com/en/articles/8660679) · [Federal Trade Commission, Advertising and Marketing guidance](https://www.ftc.gov/business-guidance/advertising-marketing)
