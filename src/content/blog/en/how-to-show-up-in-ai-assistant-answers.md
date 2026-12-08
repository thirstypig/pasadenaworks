---
title: How to get your practice into ChatGPT, Claude, Gemini and Perplexity answers
description: 'There is no form to submit and no placement to buy. What there is: four crawler settings to check, the facts a patient asks about written as plain text, and a monthly test you can run yourself.'
pubDate: 2027-03-22T00:00:00.000Z
pillar: websites
targetKeyword: get my practice recommended by ai assistants
author: Pasadena Works
tags:
  - ai search
  - local seo
draft: false
locale: en
translationKey: show-up-in-ai-answers
slug: how-to-show-up-in-ai-assistant-answers
---

> **TL;DR** — Nobody can submit a practice to an assistant and nobody can buy a place in its answers, so any proposal implying otherwise describes a product that does not exist. The practical work comes in three parts. First, confirm that each assistant's search crawler is allowed to read your site, because each company documents a different one. Second, write the facts a patient actually asks about, such as the plans you accept and whether you are taking new patients, as text on a public page rather than inside a PDF or the patient portal. Third, ask the assistants your patients' questions once a month, because the sources they cite tell you what to fix next.

Earlier posts here covered [why a practice goes missing from an assistant's answer](/blog/why-chatgpt-doesnt-show-your-practice/), [what Google's AI Overviews changed](/blog/what-ai-overviews-changed-for-local-practices/), and [which searches were ever worth a visit](/blog/answers-without-clicking-what-it-means/). This one is the checklist that follows from them, written for whoever in the practice will actually sit down and do it, whether that is the owner, the office manager, or the person who looks after the website.

## Check the four crawler settings, one company at a time

Each of the four assistants reads the web through a crawler with its own name, and each company separates the crawler that finds pages for answers from the one that collects material for training. The distinction matters because a rule written to keep your site out of training can, if it is written carelessly, keep you out of the answers as well.

**OpenAI** documents that `OAI-SearchBot` surfaces websites in ChatGPT's search features, and that sites which opt out of it "will not be shown in ChatGPT search answers," whereas its training crawler, `GPTBot`, is controlled by a separate rule.

**Anthropic** documents `Claude-SearchBot` as the crawler that improves Claude's search results, and warns that blocking it may make a site appear less often and less accurately in them; `ClaudeBot`, which collects material that may be used for training, is again a separate setting.

**Perplexity** documents `PerplexityBot` as the crawler that surfaces and links websites in its results, and states that it is not used to collect material for training AI models.

**Google** is the exception, and the most commonly misunderstood. Blocking `Google-Extended` in `robots.txt` limits how your content is used for certain Google AI products, but Google states that it "doesn't affect a site's inclusion in Search," which includes AI Overviews and AI Mode. Those two are governed instead by a setting in Search Console called the Search generative AI control, which includes every site by default; it is worth opening once to confirm that nobody switched it off.

Open `yourdomain.com/robots.txt`, find each of those names, and decide deliberately which ones you permit; for most practices the sensible answer is to allow every search crawler, and to decide about the training crawlers separately, on whatever grounds you prefer.

## Write down what a patient actually asks

An assistant asked for "a pediatric dentist in Arcadia that takes Delta Dental" can answer only from pages it can read, and the information patients ask about most is precisely what practices tend to keep somewhere an assistant cannot reach.

The list of insurance plans you accept is often a logo graphic or a line in a downloadable intake packet, and new-patient instructions frequently sit behind the patient portal's login, while a clinician's specialty and hospital affiliation may appear only in a photo caption. Because an assistant can quote none of that, put each of these facts on a public page as a plain sentence:

- **The plans you accept**, by name, along with what a patient should do if theirs is not listed.
- **Whether each clinician is accepting new patients**, and how a new patient books, because this is the question that most often ends in a telephone call.
- **Each clinician's specialty and credentials**, written the way a patient would phrase them, such as "board-certified pediatric dentist," and not only as an abbreviation after a name.
- **The languages your clinicians and front-desk staff actually speak**, stated only if it is true and current, since a patient who relies on it will arrive expecting it.
- **Your hours, address, parking, and the cities you draw patients from**, written as sentences rather than conveyed only by a map embed.

Then check those facts against the other places an assistant can read about you: your Google Business Profile, the provider directory of each insurer you contract with, and your clinicians' records in the public [NPI Registry](https://npiregistry.cms.hhs.gov/). An insurer's directory that still lists a clinician who left two years ago contradicts your website, and an assistant that finds two versions of the truth has no good reason to repeat either.

## Skip what Google says you do not need

Google's guidance on its AI features was last updated in December 2026, and it now includes a list of things site owners can ignore. It states that "you don't need to create new machine readable files, AI text files, markup, or Markdown to appear in Google Search," that "structured data isn't required for generative AI search," and that there is "no requirement to break your content into tiny pieces" for AI systems to understand it.

That guidance covers Google rather than every assistant, because Google documents only Google. It is nonetheless the clearest published position available, and it contradicts a good share of what is currently sold to practices under the label of AI optimization. If a vendor tells you a special file is required, ask where the requirement is written, and notice whether the answer is a documentation page or a confident tone.

## Run the same test every month

None of this can be verified by looking at your own site, because the result depends on what an assistant does with it, which leaves asking as the only reliable check.

Write down five questions a real patient might ask, in a patient's own words: "dentist near Pasadena that takes Cigna," "eye doctor in Alhambra accepting new patients," and so on. Ask each assistant those same questions on the first Monday of every month, and record which practices it names and, more usefully, which pages it cites. A citation pointing at an outdated insurer directory tells you exactly which correction to request, and a competitor named every month tells you whose pages to read.

Expect the results to vary, since the same question asked twice can produce different answers drawing on different sources. Nobody can guarantee you a place in those answers, and anyone offering a guarantee either misunderstands the mechanism or is counting on you to. The realistic goal is to be one of the practices an assistant could reasonably name, and then to be named some of the time.

## What to do this week

Check `robots.txt` for the crawler names above, and confirm in Search Console that the generative AI control is set to include your site. Put the plans you accept and your new-patient status into plain sentences on a public page, and ask for a correction to whichever insurer directory is most out of date. Then write your five questions down and ask them, which costs nothing and will tell you more than most reports on the subject.

If you would rather have somebody check all of this for you and tell you honestly what is worth fixing, that is part of what [getting more patients](/services/websites/) covers.

**Sources:** [Google Search Central, Optimizing your website for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide?hl=en) · [Google Search Central, Controlling how your content is used for generative AI at Google](https://developers.google.com/search/docs/fundamentals/gen-ai-controls?hl=en) · [Search Console Help, Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en) · [OpenAI, Overview of OpenAI crawlers](https://developers.openai.com/api/docs/bots) · [Anthropic, Does Anthropic crawl data from the web?](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) · [Perplexity, Perplexity crawlers](https://docs.perplexity.ai/guides/bots) · [CMS, NPI Registry](https://npiregistry.cms.hhs.gov/)
