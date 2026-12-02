---
layout: post
title:  "UK DLC Workshop 2 Session 3 - Designing an Empowered Linkage System"
date:   2026-11-06 13:30:00 +0000
event_id: "ukdlc-workshop-2-linked-data-users"
---

The third session asked what an empowered linkage system would look like.

<!--more-->

{% include figure-grid.html %}

*This write-up is in progress.*

### Framing the Exercise


- Three public workshops (April and June 2026, 14 participants sampled for diversity): what is data, what is linkage, and what happens when things go wrong. <!-- slides 98-99 -->
- Pizza analogies and scenarios were used to explain linkage and linkage bias. <!-- slide 102 -->
- Participants were concerned that people with the most complex circumstances could be excluded if records are not linked correctly, and that false links could mislead policy and services. <!-- slide 103 -->
- They engaged readily with methods and bias when these were presented accessibly, so such topics should not be dismissed as too technical for the public. <!-- slide 104 -->
- Same spine, different linkage quality: two providers at 60% and 80% link rates (illustrative, based on a real example). Why the difference, and what should researchers do? <!-- slide 108; check whether this was the UK LLC case study from the day plan -->

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s3-sprint-pizza-and-bias.jpg' | relative_url }}" alt="Two explainers from the public workshop on what happens when things go wrong: a pizza analogy for how linkage compares records, and scenarios showing how differential linkage bias introduces inequality through missed and false matches." loading="lazy">
    <figcaption>Materials used in the SPRINT public workshops to explain linkage and linkage bias.</figcaption>
  </figure>

  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s3-same-spine-different-quality.png' | relative_url }}" alt="Two providers linked to the same spine with different link rates, 60% and 80%, raising the questions of why the difference arises and what researchers should do." loading="lazy">
    <figcaption>The design challenge: two providers linked to the same spine with different link rates (illustrative figures).</figcaption>
  </figure>
</div>

### Information That Should Travel With a Dataset

The group gave a wide range of example information that would be useful to work with as the dataset travels:
- Which variables were used to link, with a match rank for each link.
- Record counts, column-level missingness, and a table of which identifier combinations are filled.
- A cohort diagram showing when records linked, or why they could not.
- Specific detail on how key fields, such as date of birth, were matched.
- Estimated opt-outs, reported without being disclosive, and cross-border proportions.
- A few safe example records showing typical problems.
- Routine information that lets the linkage approach be replicated: the data source, cleaning and preparation, model definitions, post-linkage transforms and versioning; as organisation-agnostic as possible.
- Expected quality and coverage reported before linkage begins, through pre-linkage ("pre-flight") checks.




### A Shared Language and Benchmark

- A benchmark or scale showing when there are, or are not, issues and risks. <!-- yours; Green -->
- A benchmark built on clear governance, transparency, repeatable methods and reporting. <!-- Green -->
- A common way of talking about linkage, perhaps a minimum information framework. <!-- Green -->
- A familiar standard visualisation, so teams stop reinventing one. <!-- yours -->
- Reports that explain why two sources differ, and translate better into research questions. <!-- yours -->
- Quality information that can feed into papers and studies on missingness and bias. <!-- Mike -->
- A minimum framework or standard promoted by a higher authority, supported by training in how to use the quality information. <!-- Mike -->

### Feedback and Iteration

- A mechanism for feedback on linkage, working alongside a subject or dataset expert, and perhaps a minimum "sanity check" analysis that could be automated. <!-- Mike -->
- Feedback often combines information from different teams and sources with different ways of working, so it should not be purely methodological. <!-- Mike -->
- Some feedback arrives after a linked dataset has been provided. Versioning could show improvement, but how is that costed and handled? <!-- Mike -->
- Acting on feedback can be slow, because linkage teams juggle many things and are under-resourced. <!-- Mike -->
- An audit mechanism for transforms, model definitions and quality, such as a report that other organisations could review and suggest improvements to. <!-- Mike -->

### People, Trust and Training

- Accessible information about linkage for the public, with someone responsible for keeping people informed. <!-- Green -->
- Training from undergraduate to postgraduate level, including practical tutorials, perhaps online. <!-- Green -->
- Trust in data owners matters as much as trust in linkage. <!-- Green -->
- Map the whole life cycle, from data collection to informing policy. <!-- Green -->
- Idea: linkers, users and data owners swap jobs for a day. <!-- Blue -->

### Unresolved Tensions

- **Automation and judgement:** one view was that what can be automated already has been, and interpretation is what matters. <!-- yours -->
- **Assumed expertise:** end users may rely on linkers' domain knowledge to spot implausible combinations, and effort on what cannot be automated needs to be proportionate. <!-- Blue -->
- **Unexplained differences:** do differences between sources on the same spine have a cause, or are they accidental? <!-- Blue -->
- **Consistency:** access routes, values and definitions of quality differ between providers, and changes in project scope require agreements to be updated. <!-- Green -->
- **Incentives:** priorities useful to one party may not help another. <!-- yours -->
- **Baseline or bespoke:** is there a baseline standard that would help most datasets, or should a report depend on the dataset or study purpose? Should it be quantitative or qualitative? <!-- Mike -->
- **Agreements or authority:** quality reporting could go into governance or data processing agreements, but one group preferred a higher authority pushing adoption of a minimum standard. <!-- Mike; compare Green on agreements -->

> This post is part of the outputs for the <a href="#"
   data-open-event="ukdlc-workshop-2-linked-data-users">
   UK DLC Workshop 2</a>.
