---
layout: post
title:  "Linkage Quality Workshop 2 Session 1 - Gaps Between Data Owners and Linkers"
date:   2026-11-06 10:05:00 +0000
event_id: "ukdlc-workshop-2-linked-data-users"
#published: false # TODO: delete this line when the post is ready to publish
---

The first session for the collaboration workshop on linkage quality reporting focused on the state of communication and the impact of gaps between data owners, linkers and users. The session included presentations from ECHILD, NHS England and SAIL, followed by a group discussion on the challenges and opportunities for improving linkage quality reporting.

<!--more-->

{% include figure-grid.html %}

{% comment %}
TODO (after the materials branch is merged): uncomment to embed session videos.

{% assign event_videos = site.data.materials.items
  | where: "event_id", "ukdlc-workshop-2-linked-data-users"
  | where: "type", "video" %}
{% for item in event_videos %}
{% include material.html id=item.id display="window" %}
{% endfor %}

All slides are available [here](/resources/materials/?type=slides&event=ukdlc-workshop-2-linked-data-users).
{% endcomment %}

### Mutual Understanding of Process and Constraints

To start the day off we saw a series of short presentations from some of the participating organisations.

#### Katie Harron for ECHILD 

[ECHILD](https://www.echild.org.uk/) is an organisation linking educational and child health data, for which NHS England reported 99.1% of pupils linked. Katie highlighted the role of missing and **poor-quality identifiers** in the unlinked remainder. Evaluation showed that non-linkage was not random across the country, but rather highlighted a bias. Records for people living in London, in more deprived areas, or born at lower gestational age or birthweight were less likely to link. It was reported that the information received from NHS England was limited; Katie put forward a wishlist of the ideal quality information that could be provided to better understand the cause and effect of linkage errors:

- More detailed information about which step of the linkage process each record was linked on.
- Information about whether links were rejected due to having multiple candidates 
- Record-level information on the completeness and validity of identifiers, as an indicator of data quality prior to linkage.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-echild-hes-linkage-by-birth-year.png' | relative_url }}" alt="Line chart of the percentage of Hospital Episode Statistics records linked to a pupil record by year of birth: around 80% for most years, dipping to around 55% between April 1997 and October 2002, then rising to around 90% after NHS Numbers for Babies was introduced." loading="lazy">
    <figcaption>Share of hospital records linking to a pupil record by year of birth, with a dip between the first births captured in HES (April 1997) and the introduction of NHS Numbers for Babies (October 2002). (Slide: Katie Harron, ECHILD)</figcaption>
  </figure>

  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-echild-non-linkage-by-ethnicity.png' | relative_url }}" alt="Bar chart of the percentage of Hospital Episode Statistics records without a link to a pupil record, by ethnic group, with a note that people living in London, in more deprived areas, or born at lower gestational age or birthweight were less likely to link." loading="lazy">
    <figcaption>Non-linkage is not evenly spread: it varies by ethnic group, and by region, deprivation and birth characteristics. (Slide: Katie Harron, ECHILD)</figcaption>
  </figure>
</div>


{% if site.data.materials.items %}
{% include material.html id="ukdlc-w2s1-katie-slides" display="window" %}
{% else %}
[Katie's slides](/assets/materials/slides/UKDLC_W2S1_ECHILD.pdf)
{% endif %}

#### Amaia Blanco for NHSE

Amaia presented on behalf of NHS England and provided deeper information on the challenges they face regarding linkage quality reporting. Her talk focused on highlighting how linkage quality is not a static concept and the effect this can have on information transfer; methodology changes over time, and one person can become two under a different system, or vice versa.

- Even a small change can shift findings: in an illustrative example, a 15% increase in matched records changed the cohort's mean age and moved a "strong association" to a "modest" one.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-nhse-method-a-vs-b.png' | relative_url }}" alt="Timelines showing the same person linked to one master data ID by Method B, but split into two IDs (123 and 456) by Method A after a name and date of birth change." loading="lazy">
    <figcaption>The same records linked to a master data ID two ways: Method A splits one person into two, Method B keeps them together. (Slide: Amaia Imaz Blanco, NHS England)</figcaption>
  </figure>

  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-nhse-small-change-impact.png' | relative_url }}" alt="Table comparing Method A and Method B linkage: records matched rise 15%, mean age falls 3.6 years, hazard ratio falls from 1.32 to 1.14, and the conclusion moves from strong to modest association." loading="lazy">
    <figcaption>Illustrative example only: the numbers are from a made-up scenario, not a specific study. (Slide: Amaia Imaz Blanco, NHS England)</figcaption>
  </figure>
</div>

- Comparing old and new models on 24 million Hospital Episode Statistics records, 11,027 more records linked (+0.046%), with the biggest gains for "Other" and "Not known" ethnicity and for more deprived areas.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-nhse-match-rate-ethnicity.png' | relative_url }}" alt="Bar chart of the percentage improvement in match rate by ethnicity: Other 0.392%, Not known 0.129%, Mixed 0.082%, Black 0.065%, Asian 0.059%, White 0.033%." loading="lazy">
    <figcaption>Improvement in match rate by ethnicity: the groups the old model struggled with most gained the most. (Slide: Amaia Imaz Blanco, NHS England)</figcaption>
  </figure>

  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-nhse-match-rate-imd.png' | relative_url }}" alt="Bar chart of the percentage improvement in match rate by deprivation decile, rising from 0.028% in the least deprived decile to 0.061% in the most deprived." loading="lazy">
    <figcaption>Improvement in match rate by deprivation decile: the gain rises with deprivation (r = 0.86). (Slide: Amaia Imaz Blanco, NHS England)</figcaption>
  </figure>
</div>

- Analysts need to know how the model works, what information it received, the reasons for a score, the other candidates, and why a record did not match.

{% if site.data.materials.items %}
{% include material.html id="ukdlc-w2s1-amaia-slides" display="window" %}
{% else %}
[Amaia's slides](/assets/materials/slides/UKDLC_W2S1_NHSE.pdf)
{% endif %}

#### Mike Edwards for SAIL

Mike outlined the efforts within SAIL to improve communication between linkers and analysts: namely an informal meeting once a month called "Linkage Lunch", where groups can discuss linkage issues and share experiences. From these discussions, Mike highlighted several key points:

- Missed links, false links and differential error each add bias to the analysis stage, and often the bias is against exactly the groups policy needs to see most.
- Analysts usually receive only an overall match rate. They would benefit from match rates by subgroup and period, record-level match probabilities, an estimated false-match rate, and a change log when algorithms change.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-sail-linkage-error-effects.png' | relative_url }}" alt="Table linking three kinds of linkage error (missed links, false links and differential error) to their effect on the analysis and on findings, ending with biased estimates for exactly the groups policy most needs to see." loading="lazy">
    <figcaption>Why linkage error matters downstream: missed links, false links and differential error each distort findings. (Slide: Mike Edwards, SAIL)</figcaption>
  </figure>

  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-sail-received-vs-needed.png' | relative_url }}" alt="Two panels comparing what analysts usually receive (an overall match rate, a short method description, sometimes a per-record flag) with what they might benefit from (subgroup match rates, record-level probabilities, rejected-link flags, identifier completeness, a false-match estimate and a change log)." loading="lazy">
    <figcaption>What analysts usually receive versus what they might benefit from. (Slide: Mike Edwards, SAIL)</figcaption>
  </figure>
</div>

Some more direct routes to improvement were also suggested:

- A standard summary that travels with every extract, using match weights in analysis (including sensitivity analysis), reporting quality in outputs, and a feedback loop back to linkers and providers.
- Report in layers: a short core summary, detailed metrics on demand, and heuristic warning signs.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s1-sail-layered-reporting.png' | relative_url }}" alt="Three columns: a core summary for every user of the extract, detailed metrics for analysts modelling linkage error, and heuristic signals that prompt investigation rather than measure error." loading="lazy">
    <figcaption>Reporting in layers: a core summary everyone reads, detail on demand, and heuristic warning signs. (Slide: Mike Edwards, SAIL)</figcaption>
  </figure>
</div>

- Consistency across institutions needs common metric definitions, a minimum reporting set, shared benchmarks and method and version metadata.

{% if site.data.materials.items %}
{% include material.html id="ukdlc-w2s1-mike-slides" display="window" %}
{% else %}
[Mike's slides](/assets/materials/slides/UKDLC_W2S1_SAIL.pdf)
{% endif %}

### What Each Side Needs From the Other

There were a number of realities the group first had to acknowledge that will always impact communication and understanding between linkers and analysts: Unfortunately, every study is different in the data it requires and the questions it asks, so there is no complete one-size-fits-all solution; similarly, often it is the case that the purpose of collection differs from that of the research. These issues combined mean that any guidelines or standards will always need to be adaptable to the context of the study.

Initial ideas among groups included ideas such as records, benchmark sets, and preliminary metrics travelling with the data to help analysts understand the journey the data has been through.

### Problems Before, During and After Linkage

Specific issues identified included how codes and metrics may degrade over time, cleaning can vary between sources, and methodology changes have the capacity to cause confusion as outputs change. For instance, a change in methodology may cause what might be technically better results, but in the context of something like governmental data might have a negative impact on optics, and consequently, policy implementation and trust in the process; as a result there may be pressures to prioritise consistency over accuracy. Another group highlighted that communicating with data controllers about openness and interpretability of linked data needs care, as trust is easily damaged and hard to recover.

Finally, groups discussed the impact of governance and the limit to reporting detail before rule uptake becomes negatively impacted. Pushing for heavier reporting under tight budgets and limited resources can foster a sense of 'no time to do it all', and can lead to teams choosing their own priorities, adding potential for inconsistencies and miscommunication.

<!-- data quality / linkage methodology / communication / responsibility -->

### Takeaways

- Pockets of expertise and hubs exist, but need wider exposure and a network to encourage common standards.
- Capability needs higher-level signposting, support and funding, both for producing quality reporting and for understanding its nuance.
- Linkage is rarely discussed in study results, so the positives and its effect on outcomes need communicating.
- Themed datasets, flagships and cohort studies tend to communicate this better, which is a model to build on.

> This post is part of the outputs for the <a href="#"
   data-open-event="ukdlc-workshop-2-linked-data-users">
   UK DLC Workshop 2</a>.
