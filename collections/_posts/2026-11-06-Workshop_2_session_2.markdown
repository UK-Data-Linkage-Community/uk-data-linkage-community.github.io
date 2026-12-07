---
layout: post
title:  "Linkage Quality Workshop 2 Session 2 - Improving Linkage Quality Information"
date:   2026-11-06 11:25:00 +0000
event_id: "ukdlc-workshop-2-linked-data-users"
---

The second session showcased approaches to improving linkage quality information, following on from the [first session](/blog/2026/11/06/Workshop_2_session_1/). It included presentations from Silvia Brunetti (ONS), Jo Lam, Lena Kan (NHS England) and Mike Edwards (SeRP), followed by a group discussion.

<!--more-->

{% include figure-grid.html %}

### The Showcases - Approaches Already in Use

#### Silvia Brunetti for ONS: Communicating Linkage Quality

Silvia presented user research on how linkage quality should be communicated: what people expect to receive with linked data, and what happens when that information is not enough.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s2-ons-survey-accompanying-info.jpg' | relative_url }}" alt="Table of the information respondents expect to accompany linked data: metadata 100%, overview of pre-processing and linkage process 93.5%, match rate 89%, precision and recall estimates 78%, residual unlinked records 58.7%, row level confidence scores 37%." loading="lazy">
    <figcaption>Every respondent expected metadata to accompany linked data.</figcaption>
  </figure>

  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s2-ons-survey-consequences.jpg' | relative_url }}" alt="Four boxes summarising the reported consequences of insufficient quality information: usability of the data, impact on research outputs, impact on longitudinal studies and wasted time, and impact on real people." loading="lazy">
    <figcaption>Reported consequences of insufficient quality information.</figcaption>
  </figure>
</div>

#### Jo Lam: Strengthening Capability for Trustworthy and Inclusive Linkage

Jo set out three training needs (understanding uncertainty, making the GUILD guidance usable and recognising compounded exclusion) and called for a shared, resourced training offer.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s2-ucl-compounded-exclusion.png' | relative_url }}" alt="Slide contrasting 4.5% non-linkage overall with 15.8% for Black Caribbean pupils, noting that opt-out, missed links and no service contact are different mechanisms." loading="lazy">
    <figcaption>Non-linkage of 4.5% overall rises to 15.8% for Black Caribbean pupils.</figcaption>
  </figure>
</div>

#### Lena Kan for NHSE: Spotting Patterns Before We Link

Lena described work using synthetic NHS England data to assess quality before linkage, working towards an automated report and a benchmark for the likely effect on linkage performance.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s2-nhse-value-dominance.png' | relative_url }}" alt="Cumulative linkage-value concentration curves for given name, family name, postcode and date of birth, showing a small share of distinct values covers most records." loading="lazy">
    <figcaption>A small share of distinct values covers most records, so chance agreement varies by value.</figcaption>
  </figure>
</div>

#### Mike Edwards for SeRP: Assessing Linkage Quality

Mike introduced `linkage_metrics`, a reusable Python package for consistent evaluation, covering metrics beyond match rate, clerical review sampling and automated reports.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s2-serp-beyond-match-rate.png' | relative_url }}" alt="Three examples of metrics beyond match rate, precision and recall: blocking rule membership, CRL score curves, and comparison-level behaviour." loading="lazy">
    <figcaption>Going beyond match rate, precision and recall.</figcaption>
  </figure>

  <figure>
    <img src="{{ '/assets/images/workshop-2/w2s2-serp-who-reporting-serves.png' | relative_url }}" alt="Three columns showing what quality reporting offers data providers, linkers and analysts, with open questions about the baseline to expect and what should travel with the data." loading="lazy">
    <figcaption>Who quality reporting serves, and the open questions.</figcaption>
  </figure>
</div>

### What Works, What Doesn't, What Remains Difficult

For the session discussions, the groups lent, very tellingly, towards what doesn't work, and what remains difficult over what generally works. Participants discussed how many data owners often refused the same governance wording, so reports differed between different organisations and even pipeline stages.

Similarly to what was discovered in the first session, risk-averse owners were said to limit reporting.

One group identified edge cases where no identifiers can be collected, such as unconscious patients or homelessness, and how this can lead to a lack of reporting on these groups.

One of the contributing factors to this was said to be the disconnect between cleaning and completion of data, and the role of providing data. Knowing exactly what is missing from the data requires a robust understanding of the data which may require cleaning and even linkage. Cleaning data is an expensive procedure on its own and involves fine-tuning for specific research purposes, hence this role is left for later down the pipeline, rather than data providers.

Linkers were said to be treated as the experts and often left to their own devices, however, many wanted structured dialogue while models are developed as long as it doesn't become a bottleneck. It was acknowledged that this sort of in-depth insight was not possible in every organisation.

Participants noted the fragile nature of metrics: they depend on accurate labelling and good sampling, and precision and recall may be less informative than they seem when presented. For instance, a 99% figure may sound impressive on its own, but not only could it be misleading but perhaps even harmful if the 1% remaining represents different groups in biasing ways.



### What Can Be Reused Elsewhere, and How Ready Is It?

**Already in use.** Splink was a notable identified example of a tool already seeing a variety of reused context and cases, such as within SeRP, NHS England and the ONS. Scale of use, a community and good documentation were noted as helping an approach travel. Some ways of reporting quality are also already in use. Links can be grouped by stage of the model (a strict jurisdictional key, deterministic or probabilistic), for probabilistic links, they can sometimes be split into confidence tiers or given a score. Some services use a high threshold so that only very confident links are reported. Others offer tiers of linkage for different needs, with a looser model where high recall matters and a stricter one where high precision does, although this needs a structure to support the choice.

**Ready to build on.** SeRP's use of Splink to generate edge and cluster tables was highlighted as a promising approach, with the potential to be reused elsewhere. Notably, `linkage_metrics` facilitated offline evaluation, without a need for a live model, enabling it to be adapted to fit into existing workflows and automated reports. It also offers reproducible sampling for clerical review. Given the fragility of metrics noted above, it was also suggested that not all quality reporting needs to be a true metric. Counts of clusters that disagree on a key, or flags where a cluster is held together by a weak link, do not prove a false link, but they can guide the rules applied downstream. Automation and tooling for key baselines were wanted to support consistency, particularly to promote organisational uptake across every project.

**Proposed or in development.** NHS England's pre-linkage code, built around Splink in Python and PySpark, is another candidate for reuse, with testing on messier data still to come. The ONS identified that quality information should routinely accompany linked data, and that row-level confidence measures need further work. One group suggested a common post-linkage checklist, standardising reporting as well as matching and covering identifiers, residential history and changes in consent, including before and after the national opt-out. Another suggested writing linkage quality into data sharing agreements to create an enforced feedback mechanism. Participants also asked whether data owners could be required to report quality, as researchers must report findings. A shared training offer was proposed, which would need dedicated resourcing. One final proposal was to create adversarial examples showing where a model succeeds and fails; these would work best for users who are familiar with the dataset; a general caution being that if done poorly it could be disclosive.

### Uncertainty and the Absence of a Gold Standard

Participants noted that linkage always carries uncertainty, and that there is no gold standard to measure it against. Even where one exists, standards shift over time, with real effects. Disagreement between methods is hard to interpret: a match found by only one may be a false positive or a genuine link the others missed. A reference set also raises the question of how representative it is, and AI methods have no more information to work from than a person does. What is measured matters, whether individual links, clusters, within a dataset or against an existing curated spine, and each has different consequences.

*Summary to follow.*

> This post is part of the outputs for the <a href="#"
   data-open-event="ukdlc-workshop-2-linked-data-users">
   UK DLC Workshop 2</a>.
