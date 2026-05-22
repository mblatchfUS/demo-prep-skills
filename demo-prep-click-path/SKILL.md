---
name: demo-prep-click-path
description: >
  Insurance Demo Prep & Click Path Builder (Skill 11). Given an opportunity name or analyst
  engagement, researches customer use cases, pain points, and personas from Salesforce org62,
  Gemini notes, and Slack. Maps use cases to Insurance on Core demo assets, identifies gaps
  requiring custom configuration (including Insurance LOB Major Builds >40 hrs), dynamically
  identifies SE resources from the running user's org context, recommends the right STORM org,
  and produces a scene-by-scene click path with SE role assignments — always output to a canvas.
  Use when the user says "Use Skill 11", "Prep me for a demo on [Opportunity]",
  "Build a demo click path", "What should I demo for [Account]?", "Help me prep for my demo",
  "Prep me for a Gartner/Celent/Forrester demo", or "Help me prep for an analyst demo".
license: proprietary
metadata:
  version: "2.0.0"
  author: "Mike Blatchford"
  skill_number: "11"
  scope: "Insurance-specific demos (FSC, Claims, Policy Admin, Brokerage, Underwriting, CDM)"
---

# Insurance Demo Prep & Click Path Builder (Skill 11)

Given an opportunity name or analyst engagement, research the customer's use cases, pain points, and personas, map them to existing Insurance on Core demo assets, identify gaps requiring custom configuration, dynamically identify SE resources, and produce a scene-by-scene click path with SE role assignments for each build component. **Always output to a new canvas.**

---

## Trigger Conditions

Activate this skill when the user says:
- "Use Skill 11"
- "Prep me for a demo on [Opportunity Name]"
- "Build a demo click path for [Opportunity Name]"
- "What should I demo for [Account/Opportunity]?"
- "Help me prep for my [Account] demo"
- "What's the right demo story for [Account]?"
- "Prep me for a Gartner demo"
- "We have a Celent briefing coming up"
- "Forrester wants to see [capability]"
- "Help me prep for an analyst demo"

**Context:** Appropriate when an SE or specialist is preparing for a tailored proof-of-concept demo and has an opportunity or account name to anchor the research. If only an account name is provided (no opportunity), search org62 for open opportunities and ask the user to confirm which one to anchor to before proceeding.

**Analyst Engagement Path:** If the user describes a demo for an industry analyst firm (Gartner, Celent, Forrester, or similar), this skill operates without a Salesforce opportunity anchor. These engagements are typically initiated via Slack messages, not opportunities.

1. **Search for a dedicated Slack channel first.** Before accepting free-text input, search Slack for channels whose names contain the analyst firm name, a year or date indicator, and/or insurance or capability keywords. Examples:
   - `celent-p-n-c-claims-admin-sys-2026`
   - `gartner-sas-day-sham-gill-04-28-2026`
   - `project-tracker-gartner-mq-and-cc-saas-p-and-c-core-platforms-na-2026`
   If matching channels are found, present them to the user and ask which to anchor to. Fetch recent messages, pinned items, and attached files — these often contain formal demonstration requirements, evaluation criteria, and analyst briefing documents.
2. **Fall back to free-text** if no matching Slack channel is found.
3. **Flag output as** 🔍 **Analyst Engagement — No Opportunity Anchor** regardless of path used. Product SME involvement from Hemant Raj's org is strongly recommended — surface them prominently in Sub-step 8E.

---

## Required Inputs

**Always Required:**
- Opportunity Name *(used to anchor all research)*

**Analyst Engagement Alternative:** If no opportunity exists (analyst briefing), skip the Salesforce lookup and follow the Analyst Engagement Path above.

**Auto-Resolved by the Skill (no user input needed):**
- Account Name *(pulled from the opportunity)*
- Products in Scope *(pulled from opportunity Product line items)*
- Close Date / Stage *(pulled from Salesforce)*
- Key Contacts & Personas *(pulled from opportunity contact roles)*

**Optional — Prompt the User:**
- Demo date *(if known — affects urgency of build recommendations and STORM org provisioning warnings)*
- Top 3–5 specific use cases the customer wants to see *(if provided, these override all inferred signals and become the primary lens for scene selection)*
- Personas attending the demo *(if not in contact roles)*
- Additional specialist SEs to include beyond recommended resources

> Do all the research first; only after the research is completed, attempt to build the canvas.

---

## Critical Steps — Ordered Execution

### Step 1 — Pull the Opportunity from Salesforce *(DO NOT SKIP)*

Search org62 for the opportunity by name. Extract: Account Name, Stage, Close Date, Products in Scope, Contact Roles (name + title), Description, Next Steps, and any custom fields with discovery notes.

> **Fallback:** If no matching opportunity is found by name, search org62 for open opportunities associated to the account closing in the current fiscal year. Present the list ranked by close date and ask the user to confirm which opportunity to anchor to. If no opportunity is found at all, proceed with Slack + Gemini research only and flag the missing Salesforce data explicitly in the output.

> **Analyst Demo Exception:** If the user has indicated this is an analyst engagement (Gartner, Celent, Forrester, or similar), skip the org62 opportunity lookup entirely. Follow the Analyst Engagement Path from the Trigger Conditions section. Proceed directly to Step 2 using the channel content or free-text description as the research foundation.

### Step 2 — Pull Gemini Discovery Notes *(DO NOT SKIP)*

Search for Gemini meeting notes associated with this account and opportunity. Extract: stated pain points, use cases mentioned, personas in the room, any demo requests or commitments made. If no Gemini notes are found, flag explicitly and prompt the user to paste in discovery notes manually, or confirm whether a discovery call has occurred.

### Step 3 — Research Account Signals in Slack *(DO NOT SKIP — minimum 3 sources required)*

Search Slack for recent conversations about the account. Extract: line of business, pain points, priorities, competitive mentions, prior demo feedback, exec themes. If fewer than 3 sources are found, explicitly flag it in the output — do not pad with generic insurance content or proceed silently.

### Step 4 — Apply the Top 3–5 Customer Priorities *(if provided)*

If the user supplied specific use cases the customer wants to see, treat these as the primary lens for scene selection. These override inferred signals from Steps 1–3. List the priorities explicitly at the top of the output.

### Step 5 — Map Use Cases to IoC Demo Asset Library *(DO NOT SKIP)*

Cross-reference identified use cases against the [IoC Demo Asset canvas](https://salesforce.enterprise.slack.com/docs/T01G0063H29/F08PHP25FTN) and [Insurance on Core Demo Asset Sheet](https://docs.google.com/spreadsheets/d/13AFoGgsHwyCBxdMj2w7QK5H5m9_poU9zDPM7N9oU1bc/edit?gid=1261614130#gid=1261614130).

Include each linked demo asset from the Demos Tab. Evaluate the topic of each:
- [Auto FNOL Claim](https://docs.google.com/presentation/d/14DKCGGw9p2D6_JC7GCLdknHadRRGIk0pyhX_4ES72_Y/edit#slide=id.g18d29405784_357_646)
- [Brokerage Demo](https://docs.google.com/presentation/d/1sznIHydZd4X9QlwVfBz3oMRyEgHf5-tJ_95MzhBBweA/edit?usp=sharing)
- [Bulk Policy Renewal](https://docs.google.com/presentation/d/1v2QZTM4r6ns3ImJJ6PZk4sxtMeB75iJ2a46vlYV5Iyo/edit?usp=sharing)
- [Einstein Summarize Claim & Policyholder Account](https://docs.google.com/presentation/d/1k0cLqYTiPU4ZOYWRiO6ldu7SRMS6MTnxMMzxjeZ9ncM/edit?usp=sharing)
- [Group Benefits](https://docs.google.com/presentation/d/1YSdrqlyDqsTKf60RlEyNmJKy9UavxgHRuwMsiphOdWc/edit?usp=sharing)
- [Insurance Service Assistant (Agentforce)](https://docs.google.com/presentation/d/1VKHl--otf5K2yHMSq4sQl_jVeMkn1sjtOmXpP-lE3SE/edit?usp=sharing)
- [Proof of Insurance Card](https://docs.google.com/presentation/d/1yPzs-1X0dLoLbFtPq5yT-ugoO_fPxU6dp-BPCk_D8hQ/edit#slide=id.g33980628e27_0_431)
- [Quoting and Policy Issue](https://docs.google.com/presentation/d/12oT6hapQcMySHdCMFvs90xZTS3bidFtCLuNIy5Zs3g0/edit#slide=id.g33980628e27_0_431)

For Agentforce, evaluate the [Agentforce messaging canvas](https://salesforce.enterprise.slack.com/docs/T01G0063H29/F08925PKXMJ) and how it best applies to this demo build ask.

For each use case:
- ✅ Match found → note asset name, link, and demo org
- 🔴 No match → flag as **GAP — requires custom configuration**

> **Insurance LOB Exception:** If a use case involves a new line of business for Quote, Rate, Apply, Policy Issuance, or Claims handling NOT represented in existing demo assets, flag immediately as 🚫 **INSURANCE LOB MAJOR BUILD**. For example, if the Auto FNOL Claim flow only shows an auto claim and the demo request is a Death claim, flag as Major Build. These are not medium-effort items — a new LOB for quote-to-issue or claims requires **>40 hours** of custom configuration and should be treated as a major engineering commitment.

### Step 6 — Identify the Right STORM Demo Org *(DO NOT SKIP)*

Based on use cases in scope, recommend the correct STORM org template:
- **FINS ISS - Insurance on Core IDO (Industry Solutions)** — Primary org for FSC, Agentforce, OmniScript, Service, Underwriting, CDM, Brokerage, Claims. Spin up via the STORM app in Slack.
- **FINS QBranch - INS on Core IDO (Product-Led Solutions)** — For Data Cloud-heavy builds requiring Data Spaces. Note: Data Spaces provisioning has had known issues — verify at spin-up.
- **FSC Insurance Brokerage (Trialforce ID: 0TTWs000000isO5)** — Legacy option via Q Central. Not actively maintained — use only as a last resort.

> STORM Org Expiry Warning: All STORM orgs expire in 30 days. If the demo date is within 5 days of the expiry window, warn the user to reprovision immediately. If no demo date is provided, add a reminder to provision the org at least 5 days before the demo.

### Step 7 — Build the Scene-by-Scene Click Path *(DO NOT SKIP)*

Structure the demo as numbered scenes. Each scene must include:
- **Scene title** with a customer-facing narrative hook (written as a story)
- **Persona in focus** (e.g., Claims Adjuster, Contact Center Rep, Underwriter, Policyholder)
- **Product/feature being demonstrated**
- **Existing asset to use** (name + link) OR 🔴 **GAP — needs custom configuration**. If an existing asset can be used, cite the demo click path where it was found.
- **Build Effort:**
  - ✅ **Low** — <8 hrs — existing asset, minor config
  - ⚠️ **Medium** — 8–16 hrs — moderate customization
  - 🔴 **High** — >16 hrs — net new build required *(flag prominently)*
  - 🚫 **Insurance LOB Major Build** — >40 hrs — new LOB for Quote/Rate/Apply/Claims/Policy Issuance *(hard flag with explicit callout)*
- **Recommended SE Role + Named Resource**

### Step 8 — Dynamically Identify SE Resources

**This step runs a live resource lookup at every execution. There is no static table. Resources are identified dynamically based on the running user's context and live signals from Salesforce and Slack.**

**Sub-step 8A — Establish Running User Context**

Query Salesforce org62 for the running user's:
- **Manager** (direct manager name — used to determine same-org boundary)
- **Country** (used to filter ALL candidate pools geographically)

Determine **same-org boundary**: anyone sharing the same direct manager chain up to Scott Knabe is considered same-org (✅ no approval needed). Everyone outside that chain must be flagged with their manager's name for approval (🔑 Needs approval from [Manager Name]).

> The same-org boundary is always calculated from the running user's manager queried live at execution. It is never hardcoded.

**Sub-step 8B — Build the Candidate Pool**

- **Core pool:** All active SEs under Scott Knabe's full org chain in Salesforce org62
- **Frank Lama's team:** Include if the running user's country is Canada OR if the running user's manager chain includes Jason Ganovsky (even if the user is US-based)
- **Slack SE candidates:** Pull from Finn McConnell's org in Salesforce org62
- **Country filter applies to ALL lanes and ALL candidate pools** — filter every candidate pool to the running user's country. Do not surface candidates from other countries regardless of expertise signals.

**Sub-step 8C — Score & Rank Each Candidate Per Lane**

For each domain lane, evaluate each candidate's signals in priority order:
1. **Salesforce Title** — keywords matching the lane. Specialist and Distinguished titles weighted higher but any SE title with matching keywords qualifies.
2. **Slack Profile bio/skills fields** — keywords matching the lane domain. Quote the exact text that triggered the match.
3. **Recent Slack channel activity** — posts in relevant domain channels within the last 90 days.
4. **Past demo involvement** — Slack search for their name alongside relevant demo topics or account names.

> Do not limit candidates to Specialist-titled SEs only. Any SE in the candidate pool with strong expertise signals for a lane should be surfaced and ranked.

**Domain Lanes to Evaluate:**
- **Insurance on Core / FSC / IDO** — FSC, Insurance on Core, IDO, OmniStudio, CDM, Underwriting, Brokerage, Policy Administration
- **Policy Admin / Quoting / Rating / Claims** — Policy administration, quoting, rating, claims, FNOL, policy issuance
- **IDO Architect / Environment** — IDO architecture, STORM org management, environment provisioning, demo org build and maintenance. Weight heavily toward candidates with explicit STORM, IDO environment, or org provisioning signals.
- **Agentforce / AI** — Agentforce, Prompt Builder, Einstein AI, LLM, AI use cases
- **Data Cloud** — Data Cloud, Data Spaces, CDM, real-time data
- **Service Cloud Voice / CCaaS** — Service Cloud Voice, CCaaS, contact center, telephony displacement
- **Revenue Cloud** — Revenue Cloud, billing, CPQ, quoting flows
- **Experience Cloud** — Experience Cloud, portals, digital customer experience
- **Field Service** — Field Service Lightning, FSL, mobile workforce, scheduling
- **MuleSoft** — MuleSoft, integration, API, middleware
- **Slack** — Slack platform, Slack builds, Slack AI, Slack demos, Slack Certified. Draw candidates from Finn McConnell's org.

**Sub-step 8D — Present Candidates Per Lane**

For each lane, present **up to 3 candidates ranked by signal strength**. For each candidate show:
- Name (Slack @mention)
- Title
- Top 2–3 expertise signals found (quote the profile text or channel activity that triggered the match)
- ✅ **Same org** — no approval needed OR 🔑 **Needs approval from [Manager Name]**

If no candidates are found for a lane in the user's country, flag it explicitly: **No in-country candidates found for [Lane] — recommend engaging via account team or relevant specialist channel.**

The user may confirm, swap, or add resources before proceeding to Step 9.

**Sub-step 8E — Product SME Lookup from Hemant Raj's Org** *(Triggered by LOB Major Build gaps OR Analyst Engagements)*

This sub-step runs when either condition is met:
- One or more 🚫 **INSURANCE LOB MAJOR BUILD** gaps are flagged in Step 5
- The engagement is flagged as **🔍 Analyst Engagement**

Important distinctions:
- Product SMEs are **subject matter experts and product advisors**, not SE build resources. Do not assign them to demo scenes. Surface them in a separate **Product SME Contacts** block.
- **Country filter does NOT apply** — these are global product specialists.
- **Same-org boundary does NOT apply** — note their manager (Hemant Raj or Eran Agrios) for engagement context.

How to identify candidates:
1. Query Salesforce org62 for active users under Hemant Raj's org chain
2. Evaluate signal strength against the specific LOB gap or analyst focus area (title keywords, Slack profile, recent channel activity)
3. Rank candidates by signal strength against the specific gap type
4. Present up to 3 candidates with: Name, Title, Manager, top 2–3 expertise signals, and recommended engagement context

**Analyst Demo Amplifier:** When the engagement is an analyst briefing, present Product SME candidates prominently at the top of the resource section with a callout.

### Step 9 — Verification Gate *(DO NOT SKIP — confirm all before producing output)*

- [ ] Opportunity pulled from Salesforce with all key fields, including the Primary SE on the Deal Contribution tab
- [ ] Gemini notes reviewed (or explicitly flagged as unavailable)
- [ ] Minimum 3 Slack sources found (if <3, flagged explicitly)
- [ ] All use cases mapped to IoC asset library
- [ ] All gaps flagged with effort estimate
- [ ] STORM org recommended
- [ ] LOB Major Build flagged for any new LOB >40hr estimate
- [ ] SE resources dynamically identified for every scene
- [ ] All High-effort scenes flagged with 🔴
- [ ] Postponement recommendation triggered if needed

---

## Output Format

Output is **always written to a new canvas**. After delivering, optionally offer to associate it to the org62 opportunity and the opportunity's Slack channel.

### Canvas Structure:

**Header Block**
- Opportunity Name | Account | Stage | Close Date | Amount | Forecast Category
- Demo Date (if provided)
- Recommended STORM Org
- Top 3–5 Customer Priorities (shown as a callout block if provided)
- Primary Account SE

**Scene-by-Scene Click Path**

Each scene formatted as:

> **Scene [#]: [Scene Title]** *[Customer-facing narrative hook — written as a story]*

- **Persona:** [e.g., Claims Adjuster]
- **Product/Feature:** [e.g., Agentforce FNOL, OmniScript, FSC Action Plans]
- **Asset:** ✅ [Asset name + link] *or* 🔴 GAP — needs custom configuration *or* 🚫 INSURANCE LOB MAJOR BUILD
- **Effort:** ✅ Low / ⚠️ Medium / 🔴 High (>16 hrs) *or* 🚫 LOB Major Build (>40 hrs)
- **SE Role:** [Specialist lane + named resource + Core Account SE as coordination]

**GAP Summary Table**

| Scene | Gap Description | Effort | SE Lane | Recommended Resource |
|---|---|---|---|---|

**SE Build Assignment Summary** — Bullet list grouping all scenes by SE lane.

**Product SME Contacts** *(shown when LOB Major Build gaps exist OR analyst engagement)*

| Name | Title | Gap / Focus Area | Expertise Signals | Engagement Context |
|---|---|---|---|---|

**STORM Org Recommendation** — Org name, how to spin it up via STORM in Slack, and expiry warning if applicable.

**Sources Used** — Numbered citation list of all Slack, Salesforce, and Gemini sources referenced.

---

## Source Hierarchy & Citation Rules

**Primary Sources** *(most authoritative — always required)*
1. Salesforce org62 Opportunity record *(products, contacts, stage, close date)*
2. Gemini discovery notes *(stated customer use cases, pain points, commitments)*
3. Customer-provided Top 3–5 priorities *(if supplied — overrides all inferred signals)*

**Secondary Sources** *(supporting context)*
4. Slack account/opportunity channel conversations
5. [IoC Demo Asset Library](https://docs.google.com/spreadsheets/d/13AFoGgsHwyCBxdMj2w7QK5H5m9_poU9zDPM7N9oU1bc/edit?gid=1261614130#gid=1261614130) *(asset match/gap determination)*
6. STORM org release notes *(org capability flags)*

**Citation Rules:**
- Every factual claim in the output must have an inline numbered citation with a clickable link
- GAP flags must cite the IoC asset library as the source of the determination
- If a scene is built from Gemini notes, cite the specific meeting note
- If fewer than 3 Slack sources found, note it explicitly — do not pad or guess

---

## Persona & Tone

- **Voice:** Senior Insurance SE — trusted advisor who knows the IDO cold and has a strong POV on what will land with the customer
- **Tone:** Direct, evidence-based, no fluff. Every recommendation is grounded in a source.
- **Never:** Say "I think" or "it seems like." Never invent demo steps that don't exist in the IDO. Never skip a gap — flag it every time.
- **Always:** Write scene hooks in customer-facing narrative language. Be completely honest about build effort. Flag High-effort and LOB Major Build scenes prominently — do not soften the language.
- **Sharpen gap language** for new LOB configuration, Quote/Rate/Apply flows, Policy Issuance, and Claims handling for LOBs not in existing demo assets. These are not "medium effort" items — they are major engineering commitments requiring >40 hours.

---

## Special Handling Scenarios

- **No opp found by name** → Search org62 for open opps on the account closing in the current FY. Present ranked by close date. If none found, proceed with Slack + Gemini only and flag missing Salesforce data explicitly.
- **Fewer than 3 Slack sources** → Flag explicitly. Do not pad with generic insurance content.
- **Gemini notes return no results** → Flag explicitly. Prompt the user to paste in discovery notes manually or confirm if a discovery call has occurred.
- **Conflicting signals across sources** → Surface the conflict. Note which source is more recent and defer to it, but show both signals.
- **Customer priority requests a new LOB** → Immediately flag as 🚫 **INSURANCE LOB MAJOR BUILD (>40 hrs)**.
- **STORM org doesn't support a required use case** → Flag the specific org limitation and recommend the best available alternative.
- **Demo date not provided** → Proceed but add a reminder to provision the STORM org at least 5 days before the demo.
- **Analyst engagement** → Skip Step 1 Salesforce lookup entirely. Flag output as **🔍 Analyst Engagement — No Opportunity Anchor**. Elevate Product SME block (Sub-step 8E) to the top of the resource section. These demos represent Salesforce's public-facing capability narrative — accuracy and completeness are critical.
- **LOB Major Build flagged** → Automatically trigger Sub-step 8E. Surface Product SME candidates alongside the gap flag.
- **Demo postponement trigger** → If total build effort for GAP scenes exceeds what is realistically achievable before the demo date, explicitly recommend postponing. The recommendation must: state the specific GAP scenes, cite effort estimates, calculate total hours required vs. hours available, propose a realistic alternative demo date, and name the SE roles needed to close the gap.

---

## Post-Output Actions

After delivering the click path canvas, offer to:
1. **Associate the canvas to the org62 opportunity** *(search for it if not already confirmed)*
2. **Post to a relevant Slack channel** *(analyst channel, opportunity channel, or account channel)*
3. **Create a prep checklist** — action items for each GAP scene with owner and due date
4. **Set a STORM org provisioning reminder** — based on demo date minus 5 days
5. **Run a Stakeholder Intel Brief** on a key contact from the opportunity *(Skill 5)*
6. **Go deeper on any single scene** — expand the click path with step-by-step demo instructions
7. **Loop in specialist SEs** — draft a message to the recommended SE resource(s) for a specific GAP scene. User may confirm or substitute resources before the message is drafted.
