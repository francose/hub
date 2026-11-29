---
layout: post
date: 2026-11-28 23:06:00 -0500
title: "Ten Years Ago I Built an AI Search Engine. Then I Missed the Train."
description: "Every time I use Perplexity, or see Google's AI answer at the top of a search, I recognize the design. I drew it on a slide in 2017."
tags: [ai-security, ai-search, career]
---

*Originally published on [Substack](https://jynx84999.substack.com/p/ten-years-ago-i-built-an-ai-search).*

The project was called Grace. I started it ten years ago at Bergen Community
College in New Jersey, with a group of students who met every week. It was a
good idea. I could have gone further, but I didn’t have the money. Then I
missed the train and took the cybersecurity road.

This week, something I was testing in my lab sent me back to my old Google
Drive. The whole story was still sitting there. This is it.

### It Was GRACE What We Developed;

Our first meeting was on October 22, 2016, in a library room at the college.
The name was not even decided. The meeting notes say “A.I = Grace?” with a
question mark.

By May 2017 I had written the design as lead developer, and in June we were
showing a search engine. Grace had a crawler that followed every link on a
page, scrapers that pulled fresh news every 15 minutes, an index, and a
ranking system that used TF-IDF and the machine learning models of that time.
The front end was good old Angular 2, the back end was Python, and everything
ran on IBM Bluemix. We were able to crawl 3.4 million webpages.

Here is what that number means, by my rough math. One crawler fetching one
page per second would need 39 days running nonstop. At about 50 KB of HTML per
page, that is around 170 GB to store. And if the average page had 500 words,
it is about 1.7 billion words of text, around half of what Google used to
train BERT in 2018.

Nobody crawls with one thread, and we didn’t plan to. The scrapers were
designed to be multithreaded, and Bluemix autoscaling could add crawler
machines when the queue grew. Downloading a page is mostly waiting on the
network for its 50 KB, so threads are enough for that part. Cleaning and
stemming the text is CPU work, so that part goes to separate processes, one
per core.

The math scales in a simple way. Sixteen threads on one machine is 16 pages a
second, which is less than 1 MB of traffic per second, and the 39 days become
about two and a half. Ten machines like that would finish in about six hours.
That is also where the bill comes from, because every one of those machines
costs money for every hour it runs.

We presented it at the Enterprise Computing Community Conference at Marist
College, in front of people from IBM. The
[slides](https://ecc.marist.edu/documents/745175/860856/Erisen.Sadik.+Grace+-+IBM+Presentation+2017-5%5B4%5D.pdf/4efdc75b-88fc-4156-99d8-86eb54cb97e3)
are still online.

Now look at how AI search works today. It fetches live pages, picks the parts
that matter for your question, and gives them to a language model that writes
the answer. The first two steps are what Grace did.

## What I didn’t have back then;

Two things.

The first was the model. My slides are dated June 15, 2017. Three days
earlier, researchers at Google had published a paper called [“Attention Is All
You Need.”](https://arxiv.org/abs/1706.03762) That paper introduced the
transformer, which is behind every large language model today. Grace could
match words and count them. It could not understand a question. Nobody could
build that part in 2017, and when it came, it cost billions.

The second was money. Crawling the web is a bill you pay every month. I was a
student. So Grace stayed a student project.

Perplexity was founded in 2022. Google’s AI Overviews and ChatGPT search came
in 2024. They had the model, and they had the money.

## The mainframe year

I didn’t stop there. In 2018 I took the same idea and made a chatbot, so
people could talk to Grace. Then my teammates and I put it on an IBM
mainframe. The challenge was to make it secure, and we used blockchain to
solve that problem. Hyperledger ran on the mainframe, DB2 stored the questions
and answers, and a Raspberry Pi with a microphone handled the voice.

We went back to Marist that June. We were nervous before our panel, because
the room was full of people from the industry. They asked us good questions:
old technology versus new technology, and why we were using a mainframe at
all.

That year Grace also helped me win an IBM scholarship for z/OS. z/OS was
always challenging. It is full of low-level concepts, and I had to learn them
one by one. I think those concepts made me a better hacker, and they are a big
part of the security knowledge I use today.

That is how I ended up on the cybersecurity road. Today I am a senior security
engineer at Comcast, on the Tenant Security Framework team. Most of my day is
finding what is reachable across our platforms and using that to tighten our
zero-trust model, where the network is split into small zones and nothing is
trusted by default. As an independent researcher, I also work on AI red
teaming and safety. For a long time I told myself I had missed the train.

## What I have been testing in my own lab this week

This week I was trying something new on it, only out of curiosity, with no
plan to write about it.

Google has a model called
[TimesFM](https://github.com/google-research/timesfm). It is not a chatbot. It
forecasts numbers: sales, temperatures, anything measured over time. But it is
built like a language model. It cuts a series into chunks of 32 values, treats
each chunk like a word, and predicts the next chunk.

I downloaded it and ran it on my desktop, on the CPU, with no cloud. I gave it
NOAA’s CO₂ readings since 1958, hid two years, and asked it to predict them.
Across five tests it was off by about half a part per million.

Then I gave it the sunspot record since 1749. From the solar minimum in
December 2019 it predicted a peak in mid-2024. The real peak was October 2024.
It got the height wrong, about 107 against 159, but nobody had told it that
solar cycles exist.

Each run took about a minute, and the model was free.

While I was learning how it works, something felt familiar almost like ‘yes i
know this type of thing’. Cut the input into tokens, work out which ones
matter, predict what comes next. I had built a simpler version of those steps
for Grace, with the tools we had in 2017. That feeling is what sent me back to
my old Google Drive.

In my old files I found the plan for Grace’s second summer in 2018: crawl
stock news and prices. That is the same kind of data TimesFM is made for. Back
then, work like that meant a cloud bill and money I didn’t have. Now it runs
in my own lab for free. That is why the old project came back to life for me.

## Did I miss the train?

I don’t think I missed the idea. My old files are the proof. I missed the
timing and the money, and a student could not fix either one.

But two things are different now. The models are free to download. And the new
AI systems browse the web, read whatever they find, and act on it. That makes
them a security problem as much as an AI problem, and security is what I have
been doing all these years.

That is what my research is about now. I study how AI agents fail under
attack, and what actually contains them once they can run code. Some of that
work is in the open-source tools AI red teams use: a Best-of-N jailbreak in
Microsoft’s PyRIT, and probes for NVIDIA’s Garak. My [paper on containing
agents at the system-call level](https://doi.org/10.5281/zenodo.23070685) is
public. So the cybersecurity road brought me back to AI after all.

Grace’s crawler, index and ranking still make sense. The part I couldn’t build
is now a download.

*Thank you to my mentors at Bergen, and to the teammates who gave their
weekends to Grace.*

*My research is listed under ORCID iD
[0009-0006-9637-6345](https://orcid.org/0009-0006-9637-6345).*
