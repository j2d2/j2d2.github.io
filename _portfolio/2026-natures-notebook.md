---
title: "Nature's Notebook"
excerpt: "One offline-first app for iPhone, Android and the web that turns backyard observations into national climate and ecology data<br/><img src='/images/portfolio/NN-hero.webp' alt='Three screens from the new Nature&#39;s Notebook app'>"
collection: portfolio
og_image: portfolio/NN-card.jpg
date: 2026-12-02
---

*Role:* Lead Frontend Developer, with the CCT team at the University of Arizona  
*Partner:* USA National Phenology Network (USA-NPN)  
*Tech:* Angular, Ionic, Capacitor, TypeScript, SQLite, AWS Amplify, Playwright  
*Timeline:* 2025 to present  
*Status:* In beta testing, with public release planned for early 2027

<img src="/images/portfolio/NN-hero.webp" alt="Home, site and observation screens from the new Nature's Notebook app" class="portfolio_img">

When did the first leaves open? Is anything flowering yet? Thousands of small answers like these, recorded by volunteers over many years, help scientists forecast allergies, manage invasive species and understand how nature is responding to a changing climate.

Nature's Notebook is how those answers get collected. We're building its next generation with USA-NPN.

### The hard part: rigorous science, friendly app

The program covers nearly 2,000 plant and animal species, each with its own set of life-cycle stages. Researchers need that detail. A ten-year-old looking at their first oak tree does not.

The new app has three observation levels. Beginners start with simple questions about leaves, flowers and fruit. Experienced observers can go as deep as the protocol allows, and anyone can switch at any time. Follow-up questions open up only when an earlier answer makes them relevant.

<figure class="half">
  <img src="/images/portfolio/NN-level1.webp" alt="Level 1: three simple questions about leaves, flowers and fruits">
  <img src="/images/portfolio/NN-level3.webp" alt="Level 3: the same oak tree with nested life-cycle stages and a percentage estimate">
  <figcaption>The same oak tree at Level 1 and Level 3.</figcaption>
</figure>

### No signal? No problem

Good observing spots often have terrible reception. The app stores everything in a database on the device first, so a full visit can be recorded offline. It syncs to the national database when a connection returns.

That one requirement shaped most of the engineering: what happens when a sync is interrupted, when a record changes in two places, or when the app updates while there are still unsent observations.

### Before and after

<figure class="half">
  <img src="/images/portfolio/NN-observe-before.webp" alt="Observation screen in the original app, a dense grid of Y, N and question mark buttons">
  <img src="/images/portfolio/NN-observe-after.webp" alt="Observation screen in the new app, with grouped questions and clear Yes, No and Not Sure buttons">
  <figcaption>Recording a yellow paloverde in the original app, and in the new one.</figcaption>
</figure>

Observers used to collect on a phone and work in a separate tool on the web. Now a single codebase serves both, with precise plant mapping, photos, past observations and shared sites for schools and nature centers.

<img src="/images/portfolio/NN-site-map.webp" alt="Desktop view of a site, with each plant mapped on satellite imagery" class="portfolio_img">

### Shipping it with the people who use it

Frequent beta releases go to USA-NPN staff and volunteers, and their feedback often becomes a fix within days. Every reported bug gets an automated test that reproduces it before it's fixed. More than 1,200 automated checks run against each release across iPhone, Android and desktop browsers.

### Who did what

USA-NPN leads the project, ran the participant research and is building the data services behind the app. CCT is the design and development partner: app design, brand refresh, development, and advice on the architecture of the new data services.

<a href="https://cct.arizona.edu/portfolio/natures-notebook" target="_blank">Read the full CCT case study</a>

`Angular` · `Ionic` · `Capacitor` · `TypeScript` · `SQLite` · `Offline-First` · `AWS Amplify` · `Playwright` · `iOS` · `Android` · `PWA`
