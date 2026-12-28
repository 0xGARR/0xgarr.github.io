---
layout: post
title: "I tested CTI Academy: an honest review from a CTI enthusiast"
lang: en
ref: cti-academy-review
date: 2026-12-28
categories: [CTI, Review]
description: "CTI Academy is a hands-on platform for learning Cyber Threat Intelligence. Here is what I liked, what could be better, and who it is for."
takeaways:
  - "CTI Academy focuses on what most CTI courses skip: practice, through missions, simulated underground forums and daily simulators."
  - "The free Cyber Threat Intelligence path is realistic and mature, but it assumes you already have the cybersecurity and networking basics."
  - "The main limit: some missions require the lab VPN, free for 30 minutes a day and unlimited only with a premium subscription."
permalink: /en/preview/cti-academy-review/
noindex: true
---
{% comment %} PREVIEW: hidden page (not listed, not in the RSS feed, not indexed by Google). {% endcomment %}
> **Transparency:** someone from the CTI Academy team offered me free premium access to test the platform. This review is not sponsored, and everything in it is my own opinion.

I work in Cyber Threat Intelligence, and for a while I had been looking for a platform that teaches CTI the way it is actually practiced. Most courses I came across give the definition of CTI, the intelligence lifecycle, a few models, the dark web and threat actors, and stop there. That is a start, but CTI is much deeper and much broader than that.

The real problem is the gap between theory and practice. As a newcomer, you learn the lifecycle by heart, and then what? A CISO asks you a question, you have limited time to produce intelligence, and you don't know where to start. CTI Academy is the first platform I have seen that really tries to bridge that gap. As of December 2026, I am ranked 1st in France and 18th globally on it, so here is my honest review.

## How I found it

One day, scrolling on LinkedIn, I came across a post about the best books to read on CTI. It recommended *Intelligence-Driven Incident Response* by Rebekah Brown and Scott J. Roberts, a book I have read and recommend to anyone on the defensive side of cybersecurity. That kind of recommendation usually means the author knows the field. The post came from [CTI Academy](https://www.linkedin.com/company/ctiacademy/posts/). I had never heard of them, so I created an account right away and started with the basics. A few days later, someone from their Business Development team contacted me and offered me premium access to test everything.

The platform was founded in 2025 and has evolved a lot in recent months. Here is how they describe themselves: "CTI Academy is a hands-on training platform that takes you from a beginner to a cybersecurity expert. We focus on practical, real-world skills rather than just theory." (<https://ctiacademy.io>)

<figure>
  <img src="/assets/img/articles/cti-academy/cti-academy-accueil.jpg" alt="CTI Academy home page: Practical Cyber Threat Intelligence Training" loading="lazy">
  <figcaption>Figure 1: CTI Academy home page</figcaption>
</figure>

## 1. Learning Paths

<figure>
  <img src="/assets/img/articles/cti-academy/cti-academy-learning-paths.jpg" alt="CTI Academy Learning Paths page with the Cyber Threat Intelligence, Phishing Investigation and CTI Reporting & Briefing paths" loading="lazy">
  <figcaption>Figure 2: The Learning Paths page</figcaption>
</figure>

I started with the Cyber Threat Intelligence path. It is a beginner path, but I wanted to consolidate my basics and see how the platform presents CTI, its frameworks and its models. Honestly, I would recommend it as a free course: it is realistic, and you can tell it was written and reviewed by CTI experts with years of field experience. What they teach is mature CTI, without the oversimplified definitions you often find elsewhere.

One warning, though: in my opinion, CTI analyst is rarely an entry-level role, in cybersecurity or in IT. You need the cybersecurity basics first. With them, this path gives you everything you need to start your analysis and intelligence journey.

I have not finished it yet, because I take my time reading and doing every exercise. There is an AI that summarizes lessons, but I would not use AI to summarize lessons or to solve exercises for you: that is not how you learn, especially in cybersecurity.

## 2. Missions, Nullbase and Leaklens

When I need a break from the lessons, I switch to the missions: investigations that simulate real cases. I cleared Floor 1, the Analyst pool. It was easy, but it is a good start for beginners.

<figure>
  <img src="/assets/img/articles/cti-academy/cti-academy-missions-floor-1.jpg" alt="Floor 1 of the CTI Academy missions, the Analyst pool, with all 8 cases closed" loading="lazy">
  <figcaption>Figure 3: Floor 1 of the missions (Analyst pool)</figcaption>
</figure>

With premium access, the lab VPN opens two simulated environments used in the missions:

- **CTI Nullbase**, a simulation of underground forums. It is realistic: these are situations you can run into during a normal day as a CTI analyst.
- **CTI Leaklens**, a simulated leak database.

## 3. Simulators

<figure>
  <img src="/assets/img/articles/cti-academy/cti-academy-phishing-simulator.jpg" alt="The CTI Academy Phishing Analysis simulator, with an inbox of reported messages to triage" loading="lazy">
  <figcaption>Figure 4: The Phishing Analysis simulator</figcaption>
</figure>

There are three simulators, with a new set every day: triaging an alert, giving a verdict on a message, and placing an attacker's action on the kill chain. It is not multiple choice for the sake of it, and a confident wrong answer costs you points.

I tried the phishing simulator. It reproduces a realistic email analysis: you inspect the body and the headers, check the sender domain for typosquatting, read SPF, DKIM and DMARC, then classify the message and extract the IOCs. And there is much more on the platform that I am still exploring.

## How it compares to what I tried before

| Platform | What it gives you | Limit for CTI |
|---|---|---|
| arcX (free course) | The theoretical basics of CTI, with a free certificate | No hands-on practice |
| LetsDefend | Hands-on blue team training | Oriented towards SOC and CSIRT jobs, little CTI to my knowledge |
| Hack The Box Academy | A Cyber Threat Intelligence module | CTI is one module among many |
| CTI Academy | CTI paths, missions, simulated environments and simulators | Some missions require the premium lab |

CTI Academy also publishes [its own comparison of CTI training platforms](https://ctiacademy.io/blog/best-cyber-threat-intelligence-training-platforms). It is worth a look, but keep in mind that it is written by one of the platforms being compared.

## Pros and cons

**What I liked**

- Mature, realistic CTI content, clearly built by practitioners.
- A real hands-on part: missions, simulated underground forums and daily simulators.
- A free Cyber Threat Intelligence path, with a free certificate.
- Its own style: I would describe it as Hack The Box Academy, but focused on CTI.

**What could be better**

- Some missions require the lab VPN: 30 free minutes a day, unlimited only with a premium subscription.
- Floor 1 is easy: experienced analysts will want to move quickly to the next floors.
- The platform is young and its catalogue is still growing: some paths are not built yet, and the community votes on the next ones.

## My verdict

I recommend CTI Academy to anyone who has the cybersecurity and networking fundamentals and wants to get into Cyber Threat Intelligence. The platform is comprehensive, covers the topics that matter and, above all, makes you practice. The VPN limit can block some missions on the free plan, but in my opinion the trial, and the subscription, are worth it.

I will keep using it and hope the platform keeps improving. If its policy allows it, I will publish write-ups of the most difficult and interesting missions.
