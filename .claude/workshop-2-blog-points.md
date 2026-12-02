# Workshop 2: points and source quotes for each blog

Working document, not part of the site (the `.claude/` folder is untracked).
Built from the handwritten debrief transcription ("Initial debrief WIP"), the day plan and the master slide deck.

## How to read this

- **Origin tags:** `Jason`, `Green`, `Blue`, `Black` are the coordinators' pens, followed by the session the notes were filed under (S1 to S4).
- **Quotes are verbatim** from the transcription, including its typos, `{braces}` for words that could not be read and `(?)` for doubtful ones. Arrows were lost in transcription and show as a double space.
- **Names inside Jason's notes:** "Guilia" and "Martin" appear as speakers in Jason's own notes, so some points under `Jason` are a participant's, not Jason's. They are flagged "named in notes".
- **Confidence:** Black Pen was the hardest to read. Points marked **(low)** rest on garbled lines.
- **Suggested use:** each point is a candidate. Delete the origin before publishing, and write it as "participants noted…" unless a speaker agreed to be named.

---

## Blog 1: Gaps Between Data Owners and Linkers

### What the draft has, and what it misses (presentations)

**Katie Harron (ECHILD), slides 10 to 15**
- Missing: scale of the data (34.2 million patients, 25.3 million pupils, births September 1984 to March 2023). Slide 12.
- Missing: opt-outs are applied after linkage, and NHS England reported 5.8% of linked pupil records were opt-outs. Final spine is 21.3 million pupil-patient pairs. Slide 12.
- Missing: the unlinked 0.9% is a mixture of "missing or poor-quality identifiers" and "individuals who were not captured in the source dataset to start with". The draft mentions only identifiers. Slide 12.
- Missing: the gap story. Researchers had to publish their own evaluation (Nguyen et al., medRxiv) because the provider supplied little linkage information. Slides 13 to 15.
- Missing: the first chart (linkage dip for births between April 1997 and October 2002) has a caption but no sentence in the text.
- Possible addition from the day plan: a researcher found an incorrect link, worked it through with ECHILD, made a new linkage, and ECHILD now points to it. See the quote under "Feedback loops" below.

**Amaia Blanco (NHSE), slides 17 to 29**
- Missing: the method. Both models were run on the same data and compared. Slide 24.
- Missing: the shift from "subjective business rules / deterministic / undocumented and black-boxy" to a "data driven / probabilistic / explainable" model. Slide 21.
- Missing: the test data (Hospital Episode Statistics Admitted Patient Care 2024-25, about 24 million records, chosen because it has "high quality demographics" and is "used by many analysts"). Slide 25.
- Missing: the headline is small overall (+0.046%) but uneven by group. This is the equity point.
- Missing: the last bullet lists the questions but not the artefacts that answer them (technical guide, preprocessed demographics, agreement patterns and score, close-match tracking). Slide 29.

**Mike Edwards (SAIL), slides 31 to 39**
- Missing: why Mike spoke. Rhiannon (SAIL) was ill (day plan: "should bring with - ill, Mike talking").
- Check: the draft says "an informal meeting once a month". Slide 31 says "Several lunches have been held over the year", so verify.
- Missing: the Linkage Lunch topics (linkage methods, assumptions in the models, quality metrics, privacy-preserving techniques, geospatial linkage) and the framing "Not scientific at all, but candid discussions". Slide 31.
- Missing: how quality metrics can be used in analysis (multiple imputation, inverse probability weighting, mismatch-adjusted regression and bias analysis, threshold sensitivity and Bayesian joint models). Slide 35.
- Missing: ways to deliver quality information (versioned table, versioned model and metrics tables, DOI'd technical report, click-through explainer) and the wish for explainers and example scenarios. Slide 37.
- Missing: GUILD is named as existing guidance to build on. Slide 34.
- Wording: slide 32 says "Biased estimates for exactly the groups policy most needs to see". The draft says "the bias is against exactly the groups", which changes the meaning slightly.
- Possible closer: the five discussion questions. Slide 39.

**Housekeeping in the draft**
- Typos: "educatonal", "remainer", "non-lnkage".
- The H3 "Mutual Understanding of Process and Constraints" currently wraps the presentations. Suggest "The Presentations" instead, with that heading moved to the discussion.
- Missing blank line before `- Consistency across institutions…`.

### Discussion points not yet in the draft

**Needs between the two sides**

- Different studies need different information. `Blue S1`
  > "Different studies need different information (e.g. analysis of all patients with these codes not-eq longitudinal analysis teaching the patients overtime)."
- Reason for collecting vs use case. `Blue S1`
  > "Concept of "Strictly metadata". Reason for collecting the data (e.g. to organise payment) vs use case for analysis."
- More raw information gives better use guides, not necessarily imputation. `Blue S1`
  > "Receiving more information about the raw would not necessarily lead to imputation work, but better use guides."
- Communication between researchers and linkers. `Green S1`
  > "Better communication needed: researchers and data linkers: knowledge sharing communicated data reporting standards"
- Reporting is not the research question. `Black S1` **(low)**
  > "Reporting \neq research question."
  > "(?) <-> RQ = not match improvement"
- Record-level information and a benchmark set travel with the data. `Jason S1`, named in notes ("Guilia")
  > "Record level data that travels as solution."
  > "Dataset comes with synthetic representative benchmarking set."
- Solutions must be simple. `Jason S1`, named in notes ("Guilia")
  > "Any solution needs to be simple but imperative."

**Problems before, during and after linkage**

- Upstream quality is controlled; downstream it is not kept. `Jason S1`, named in notes ("Guilia")
  > "upstream quality is controlled, but information downstream doesn't maintain integrity."
- More reporting means more questions and less uptake. `Jason S1`, named in notes ("Guilia")
  > "The more information we require to report or receive, the more questions people have. Too much can mean `no time to do it all'. Not that many linked data users seem to care about the quality."
- Fields and codes change over time. `Blue S1`
  > "Fields change over time. Data codes damage over time (e.g. ID10  1cd11) - even written with the same dataset."
- Cleaning varies by source. `Blue S1`
  > "Curate the data. preprocessing and data clean up of difficult quality (e.g.education or student loan company data relatively well cleaned vs {H,M}ES data not cleaned."
- Quality columns can be added forever. `Blue S1`
  > "Can add quality measure columns to reports ad infinitum , need balance between this extra detail and not destroying usefulness."
- Methodology change can alarm users. `Jason S1`, named in notes ("Guilia")
  > "Changes in methodology do contribute - stakeholders, users can panic when results change as a result of improved methodology - political issue? People shouldn't treat outputs as absolutes."
- Few quality metrics, little help interpreting them. `Black S1` **(low)**
  > "Metrics that is few / not a lot support on interpretation"
- Quality reports: what matters? `Black S1` **(low)**
  > "Surveyors report: quality report, what matters?"

**Where problems sit in the pipeline**

- Resources and data quality. `Jason S1`, named in notes ("Guilia")
  > "Resources and data quality are big contributors to issues."
- Uncontrollable variables vs governance. `Blue S1`
  > "Differences in uncontrollable variables (e.g. at trust level) vs. information governance tasks"
- Nested bias and missingness. `Green S1`
  > "Nested challenges across datasets: biases, missingness"
- Linkers shouldn't carry codelist advice. `Blue S1`
  > "Linkage service provider not burdened with advice on codelists, too much {hist?}"
- Data generation and validation. `Black S1` **(low)**
  > "Data owner (s) - Data generation process - Data linkage identification validation  (? ?)  downstream - point estimate"

**Missing information**

- No framework or benchmark. `Green S1`
  > "Lack of framework/benchmark: informing linkage quality."
- Everyone is interested in something different. `Green S1`
  > "Difficult to harmonise: everyone is interested in something else in the linkage pipeline"
- What can be shared within data protection. `Blue S1`
  > "Reproducibility reports restricted, what could be shared with customers and comply with data protection. Releasing the code would over-complicate - but code snippets possible. Need to focus on what is valuable in data field."
- Different shapes of dataset across stages. `Blue S1`
  > "? share different shapes of datasets between raw  preprocessing, cleanup  etc."

**Feedback loops (day plan, handwritten; origin session unclear)**
> "ECHILD - researcher tell researcher elements of data, e.g. someone found incorrect link, working it through with ECHILD, they communicated that it is a fundamental issue with the dataset, a new linkage was made by the researcher, now echild points to it."
> "Takes time for provider to refresh, including when researchers report problem data back to them."

---

## Blog 2: Showcase, Improving Linkage Quality Information

### Presentations (from the slides, presentations first)

Check Silvia's figures against the slides, as that deck's text is an image.

- **Silvia Brunetti (ONS), slides 44 to 65:** user research survey on communicating linkage quality.
  - Survey scope: 46 responses, 26 from ONS (slide 50).
  - Over 50% of respondents said match rate, precision and recall were "must haves" (slide 52).
  - Row-level confidence is wanted but little known (slide 53).
  - Everyone agreed metadata must always accompany linked data; also expected: overview of processing, match rates, precision and recall (slide 55).
  - Consequences of missing quality information: usability of the data, research outputs, longitudinal studies, wasted time, real people (slide 58).
  - ONS actions: upskilling, quality information alongside indexed data, row-level confidence work (slide 63).
- **Jo Lam, slides 67 to 72:** three training needs.
  - Understanding uncertainty: large datasets can still mislead through false links, missed links and unequal errors (slide 68).
  - Making GUILD usable: 1 of 20 studies reported using RECORD and GUILD, so quality information must travel from provider to user (slide 69).
  - Recognising compounded exclusion: 4.5% non-linkage overall versus 15.8% for Black Caribbean pupils, and opt-out, missed link and no service contact are different mechanisms (slide 70).
  - A shared training offer needs dedicated resourcing (UK DLC, NCRM short course, Datacise, ONS/NHSE champions) and protected time for methodological research (slides 71 and 72).
- **Lena Kan (NHSE), slides 74 to 80:** pre-linkage assessment.
  - Three goals: an automated pre-linkage report, a benchmark for impact on linkage performance, and a tool others can use (slide 75).
  - Value dominance: a small share of distinct values covers most records, so chance agreement varies by value (slide 76).
  - Ambiguity falls when fields are combined (slide 77).
  - Next steps: build a benchmark, validate with messier data, automate the report, check equity (slide 78).
  - Uses for linkers, researchers and data owners, plus a code repository (slides 79 and 80).
- **Mike Edwards (SeRP), slides 82 to 90:** the `linkage_metrics` Python package.
  - Reusable, works on Splink edge and cluster tables, offline evaluation (slide 84).
  - Metrics beyond match rate: blocking-rule membership, CRL score curves, comparison-level behaviour (slide 86).
  - Clerical review: select, sample and review with reproducible, stratified sampling (slides 87 and 88).
  - Automated PDF reports with lineage (slide 89).
  - Who reporting serves, and the open questions of baseline, what travels with the data, and public appetite (slide 90).

### Discussion points

**There is no gold standard**
- `Jason S2`, named in notes ("Martin" for the second clause)
  > "There is always uncertainty, there is no gold standard (at least fit for MoJ), Martin - even if there was, standards shift in many fields and that impact is an important factor."
- `Jason S2`
  > "If one method finds a match that others don't, is this a false positive or has it found a missed positive."
- `Jason S2`
  > "Gold standard is good, but how do you measure how representative it is. Ai doesn't have any more information than a human."

**Reporting back from providers and DSAs**
- `Green S2`
  > "Bias and methodology should be reported back on from data providers."
  > "Data sharing agreements  ensure a feedback mechanism by integrating linkage quality into DSAs"
  > "Needs an enforced feedback mechanism (linking back to data sharing agreements)"
- `Blue S2`
  > "Could it be mandatory that data owners {shows?} quality, in the same way mandatory for researchers to report findings"
- `Black S2` **(low)**
  > "NHSE: listed product on DSA  legal and governance"

**Trust, risk and in-house vs external linkage**
- `Green S2`
  > "Challenges: in-house vs external linking requests: de-identification."
  > "Communication and trust: data owners. Deficits in linkage quality (99%)"
  > "Risk averse: (data owners) will affect linkage reporting and communication"

**What to evaluate after linkage**
- `Blue S2`
  > "Post linkage - evaluate e.g. NHS no., DOB, name id, residential histories, historical change in consent to linkage. pre/post national opt-out."
  > "But also data documentation available for linkage."
  > "I.e not just standardised methods of matching but of reporting"
- `Blue S2`, edge cases
  > "Beware when no identifiers can be meaningfully collected e.g. unconscious patient in emergency care, homeless..."

**Expectations of data owners**
- `Blue S2`
  > "Feedback to data owners - do we expect a certain match rate, given they pay a lot."
  > "Data providers' job/role is not to be providing complete data for research. (e.g. phone calls to clinicians to complete fields!)"
- `Blue S2`, inconsistency across TREs
  > "Info governance - some data owners have refused the same {consents, wordings, ethics for DSA}, which other owners accepted - inconsistency in accountability if every TRE has a different report, this doesn't reduce conversations."

**Group process (not for the blog, but explains the room)**
- `Blue S2`
  > "[tendency to jump ahead to what should/could be, rather than map what is already happening.]"

**Bias, code and explainability** `Black S2` **(low)**
> "Fellows: Bias and inequalities: cohort building  compulsory to share code  sharing metric, methods, and explainability"
> "RDS: (HDKS?)..  SP / safe haven data quality - RDS"

**What MoJ said helps** `Black S2` **(low)**
> "MOJ: - Scale of use and body of knowledge - Community - Documentation"
> "Organisational and expertise: linkage as a problem"

**Placed under Session 1 in Black's notes but likely Session 2 (Silvia's talk)** **(low)**
> "Silvia: user of (?) data"
> "~7.2? Level entry = quality metrics = everyone loves quality"
> "Low level confidence"
> "Metadata!! What it means?"
> "Usability <-> negative impact"
> "Data sharing agreements - Individual data -  New one up reporting back - Data owners"

---

## Blog 3: Designing an Empowered Linkage System

### Presentation (from the slides)

- **SPRINT "Let's Talk About Data" (Catherine Stewart, Georgina Ferguson-Glover, Jo Lam), slides 96 to 107.** Day plan: "SPRINT - Public Engagement presentation summary: Catherine Stewart (5 mins)", then "Jo will talk (5 mins)", then "Short case study - UK LLC".
  - Context: public engagement usually covers benefit, privacy and governance, not how linkage works or its bias and uncertainty (slide 97).
  - Three public workshops (April and June 2026, 14 purposively sampled participants): what is data, what is linkage, what happens when things go wrong (slides 98 to 103).
  - Pizza analogy and bias scenarios (slide 102).
  - Participants were concerned that people with the most complex circumstances could be excluded if records are not linked correctly, and that false links could lead to inaccurate findings (slide 103).
  - Implications: methodological topics should not be excluded from public engagement as "too technical" (slide 104).
  - Pizza Mix Up animation to be published (slide 106). Digital Economy Act dashboard live demo (slide 107).
- **"Same spine. Different linkage quality?" (slide 108):** two providers at 60% and 80% link rates on the same spine; "Why the difference?" and "What should researchers do?"

### Discussion points

**What should travel with a dataset (information flows)**
- `Jason S3`
  > "Link is given match rank, and table on what was used to link variables. Cohort diagram would be nice - when and why they were linked. Proportion of individuals who opted out - estimate, to not be disclosive. Proportions of cross border stuff."
  > "Specific details on linking of fundamental values like date of birth. Basic information on missingness of each column."
  > "What can we put in a report that researches get from two sides / linkers, this is why they got different."
- `Blue S3`
  > "What is used to link variables (e.g. table)"
  > "Basics = N individuals"
  > "3 (safe?) data examples of what the data can look like - esp. If shows typical issues."
  > "Table of type of info; column headings, 0/1 filled, row headings with Ns of that combination of types"
  > "Cohort diagrams - at what stage was the info linked or reason couldnt be linked"

**Interpretation, automation and judgement**
- `Jason S3`
  > "Everything that should be automated has already been automated - the interpretation is the important thing. Better translation between written report and research questions."
- `Blue S3`
  > "End user assumes linker has domain knowledge and can spot implausible combinations"
  > "What cant be automated : needs to be proportional"
  > "Spine / different matches = (?) a reason or is it "accident (bucket?)""

**Benchmarks and visualisation**
- `Jason S3`
  > "Benchmark on quality linking - a scale indicating when you have or do not have issues or risks. Standard visualization tenet, people reinventing the wheel instead of building a familiar, effective visualization."
- `Green S3`
  > "Need to set linkage benchmark; clear governance, transparency (1), repeatable methods (2), reporting (3)"
  > "Ensure a universal way of talking about linkage: "minimum information framework?""

**Differing incentives**
- `Jason S3`
  > "Varying incentives / areas to work towards that might not be useful to other parties."

**Public engagement and training** (Green's group focused on the public)
- `Green S3`
  > "(we focused on engagement / acceptability / perception of the public): Need a harmless version of the linkage information to be delivered to the public"
  > "Assign person to keep everyone informed"
  > "Training undergrad to postgrad"
  > "Theoretical () practical tutorial (elearning platform?)"
  > "Push for formal training, skills, knowledge sharing on linkage (for the public)"
  > "Need to properly map out the life cycle of linkage: [to?] data collection... to informing policy"
  > "Prioritise trust in data owners as much as trust in data linkage."

**Missing components** `Green S3`
> "Transparent about ethical use of data in research / risks, {loreuath}"
> "challenges : different TREs and data access pathways"
> "Changing scope of projects: require DSA update"
> "Different data providers have different values"
> "Different definitions of data and linkage quality"

**Roles and governance** `Black S3` **(low)**
> "Founder  Govenance  Governance  Dataowner - Sharing - Quality of data - Quality of linkage"
> "Dataowner  Data provider - Within and between"
> "Data provider  Dataowner and Governance  Most important to improve quality"
> "Intermediate. - Incentives for engagement for government department for knowledge exchange"
> "Quality vs new linkage"

**Metadata** `Black S3` **(low)**
> "Suggested way of using metadata: - handholding - Case studies : how it has been handle - Nesta?"

**A memorable idea** `Blue S3`
> "Linkers, users and data owners to swap jobs for a day!"

---

## Blog 4: From Problems to Solutions

Day plan: the groups were by stakeholder; the handwritten plan places Jason in "Funders and data owners/providers". Proposal fields: proposed solution; problem and intended users; existing assets / missing pieces; lead and collaborators; first achievable step / dependencies; how we would evaluate impact.

**Data owners (Jason S4)**
- Problem: improvements are applied as large patches; the academic reference culture discourages researcher contributions.
  > "When researchers identify and report issues with data and models to the providers, implementing improvements is hard to do gradually. Improvements are done with large sweeping patches and it can be hard to work with researchers' feedback."
  > "There were cases the group brought up regarding work individuals had done to patch and update, and put on github, however, the system generally discourages this. Generally the reference culture in academia pushes researchers' priorities away from these types of actions; if working on improvements and patches does not net references - which is how careers can be measured - then why do them?"
- Solution 1: support for researchers, a citable system.
  > "The solution the group suggested was around focusing on better support for researchers. There was some discussion on establishing a peer reviewed / doi / citable system, ensuring researchers can feel confident in their academic impact."
- Solution 2: formalise early cleaning.
  > "Another issue presented was the underrealised impact of early cleaning done by or soon after the provider."
  > "The group member wished this to become a more formal step. Performing a cost benefit analysis was the first achievable step identified for this solution. For this work to be formalised, it will naturally need to be factored into the linkage costs."
- Existing asset: AI to explain code and issues.
  > "The use of AI to explain code, and to explain the nature of issues in data and linkage models, was identified as an existing asset that could see more use in relation to these issues. Ensuring a deeper understanding of the issues in data, what solutions and patches have been found, and how they work - without disclosure, was seen as a way of reducing costs and increasing feasibility of the proposed solutions."
- Not covered:
  > "Where the discussion with dataowners is concerned, specific leads and an idea of how to evaluate impact were unfortunately not fully discussed."

**Data linkage framework (Green S4)**
- Problem and users
  > "Proposed solution: Data linkage framework"
  > "Problem: non-standardised guidance / use of linkage. Uncertainties of data providers: risks and unknown about data and what will happen to it. Intended users: data providers, data users (researchers), data owners."
- Existing assets / missing pieces
  > "Existing assets / missing pieces: Guild / record. (are these revisit / revise it?) Need to fill the gaps in linkage transparency."
- Lead and collaborators
  > "Leads and collaborators: Data governance people, researchers' perspective, guild / record; (Katie/Roth), academics with the right interests."
- First achievable steps
  > "First achievable steps: Define stan dards, very precisely. Provide guidance on linkage (pizza analogy, etc.). Putting it in a DSA, require a data quality report. Training of data proividers."
- Evaluation
  > "How to evaluate: Using AI to follow the standard. Feedback forms (researchers)  journal article uses! (retro / prospective use of linkage. Improve linkage rate?)"
- Limitations
  > "Limitations / challenges: potential pushback from data providers. Q: will you do the project if you dont know it will bring value? (piloting vs. big project). Large orgs may be more risk averse . data access, training of the data provider, will people follow the framework? Endorsements? (teaching / practice?"

**Users (Blue S4):** a single group
> "Single "users" group  captured by catherine"

**Black S4:**
> "Nothing"

**Gaps to fill from the room's own records:** the linkers' and funders' groups are not in these notes. Catherine's capture of the users group is the likely source.

---

## Final session: Priorities and Next Steps

The transcription has no closing-plenary notes. Only prompts exist, so any outputs must come from the room.

- Closing prompts (slide 112): which proposed outputs have the strongest collective support; which are achievable through existing UK DLC activity; which require dedicated funding; what upcoming funding could help; which organisations should be involved; what should be developed before the next workshop; what questions need taking to wider communities.
- Facilitation guide capture fields: "ranked priorities, named leads, next actions and open decisions".
- Guide follow-up: "circulate a concise record separating agreed actions, promising proposals and unresolved questions. Use the next ITALO webinar to test findings and invite wider public and stakeholder contributions."
- Slide 113 asks "What will you take forward?" ("Shared ownership").

### Cross-session themes the coordinators' notes support (for a closing paragraph)
- A minimum reporting set and a shared way of talking about linkage (Green S3, Green S4, Jason S3).
- DSAs as the lever for feedback and quality reports (Green S2, S4; Blue S2; Black S1, S2).
- Credit and incentives for researchers who patch or report issues (Jason S4).
- Training and shared understanding, including for the public (Green S3, S4; Blue S3).
