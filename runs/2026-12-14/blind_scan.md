# Blind scan - 2026-12-14

Phase A, written before reading the register, watch list, proposals or previous runs.

- Run ID: 2026-12-14.  Previous run: 2026-11-16.  Lookback window: 2026-11-02 to 2026-12-14.
- Deep-dive industry: healthcare_life_sciences (follows financial_services in the rotation).
- Research effort: 106 web searches (about 20 per domain, 26 industry light pass, 18 healthcare deep dive); 102 page fetches attempted, 76 succeeded.
- Calendar items since the previous run: Gartner top strategic technology trends for 2027 (20 October, already out before 2026-11-16 but captured here via secondary coverage), IEA World Energy Outlook 2026 (via secondary coverage, November), IDC FutureScape 2027 (27 October), Forrester Predictions 2027 (21 October), METR Q4 capability update (20 November).  No new Stanford AI Index (latest April 2026).  McKinsey State of AI 2026 could not be opened (503) and is used only via secondary coverage.

Sources marked (opened) were fetched successfully; (search only) were attributed from search results and are not used to move scores.

## Data management

### DM-c1 Context layer and AI context platforms
Definition: the semantic layer is growing into a governed "context layer" (semantics, ontology, operational state, provenance) delivered to agents at runtime.

- https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html - Network World, tier 3 (secondary on Gartner, tier 1), 2026-10-20 (opened).  Gartner's 2027 top 10 lists AI context platforms, AI agent identity, an AI coding agent harness and sovereign tech.
- https://www.forrester.com/blogs/the-next-evolution-of-ai-will-rely-on-context-layers/ - Forrester, tier 1, 2026-08-20 (opened).  Context layers add runtime events, decisions and outcomes to governed semantics; no settled architecture yet.
- https://www.infotech.com/software-reviews/vendor-technology-notes/microsoft-ignite-2026-what-s-worth-your-attention-in-the-data-and-agentic-ai-domain - Info-Tech Research Group, tier 1, 2026-12-09 (opened).  Microsoft IQ is GA, Fabric Ontology in preview, Databricks Genie Ontology GA; crowded space, avoid hard dependencies on preview features.
- https://itwire.com/business-it-news/data/aws-re-invent-2026-day-3-claude-goes-on-premises-aurora-learns-to-branch-and-swami-sivasubramanian-says-agents-are-built-on-data - iTWire, tier 3, 2026-12-03 (opened).  AWS Context GA, building a meaning-and-relationship graph of company data for agents via MCP.
- https://builder.aws.com/content/3MxF6Q3oUMigIelb03zsXYkaIxB/aws-reinvent-2026-data-and-ai-keynote-what-was-announced - AWS, tier 4, 2026-12-03 (opened).  Vendor recap of AWS Context, catalogue interoperability and Data Grants.
- https://www.idc.com/resource-center/press-releases/idc-futurescape-2027-predicts-60-of-enterprises-will-run-a-majority-of-their-business-processes-ai-first-by-2029-up-from-13-in-2026/ - IDC, tier 1, 2026-10-27 (opened).  60% of enterprises will fail to turn data into measurable value by 2028; agent verification and liability predictions.
- Gartner "AI Context Platforms Help Close the Agentic AI Value Gap" (2026-11-23, 403, search only; not used).

### DM-c2 Open, portable semantic definitions (Apache Ossie)
Definition: vendor-neutral standards for metrics and dimensions so every tool and agent shares one definition.

- https://ossie.apache.org/updates/ - Apache Ossie, tier 2, latest entry 2026-08-12 (opened).  No updates September-December; spec still at v0.1; a financial services working group met in June.
- (Earlier: Ossie incubator entry, 2026-07-10, opened, outside window.)

### DM-c3 Open table formats and cross-engine catalogue interoperability
Definition: Iceberg plus REST catalogues let multiple engines work on one copy of data.

- https://infoq.com/news/2026/11/iceberg-v4-metadata/ - InfoQ, tier 3, 2026-11-20 (opened).  Iceberg V4 proposal would allow sub-second commits via a single metadata write; no release date.
- https://itbrief.com.au/story/google-cloud-lets-bigquery-query-databricks-iceberg - IT Brief Australia, tier 3, 2026-11-14 (opened).  BigQuery reads Databricks-managed Iceberg tables in place via Unity's Iceberg REST interface.
- AWS keynote recap (tier 4) and Info-Tech note (tier 1): Glue discovers Horizon and Unity tables; Snowflake-OneLake interoperability without GA dates.

### DM-c4 Fresh operational data for agents without ETL
Definition: zero-ETL replication, mirroring and database branching give agents current data safely.

- iTWire, 2026-12-03 (tier 3): Aurora to S3 Tables (Iceberg) replication in minutes and Aurora branching, in preview.
- Info-Tech, 2026-12-09 (tier 1): Fabric HorizonDB mirroring in preview; pilot only.
- Thin independent evidence; mostly vendor launches.

### DM-c5 Governance in the data layer and agent accountability
Definition: policies travel with data, data contracts and continuous verification of agent decisions become requirements.

- IDC FutureScape 2027 (tier 1, 2026-10-27): 70% of G2000 will continuously verify agent decisions by 2028, up from 14%.
- https://www.techtarget.com/data-technologies/feature/Data-contracts-gain-urgency-as-AI-tests-data-foundations - TechTarget, tier 3, 2026-08-21 (opened, outside window).  Data readiness is the top AI barrier; data contracts in operational use at 61% (partly vendor-sponsored surveys).

### DM-c6 Data sovereignty and unsettled EU data rules
Definition: sovereignty strategies and jurisdiction-specific controls rise while the EU Data Omnibus remains unresolved.

- Network World on Gartner (2026-10-20): sovereign tech is a top 10 trend; over 75% of non-US organisations will have sovereignty strategies by 2030.
- IDC FutureScape 2027 (2026-10-27): 35% of G2000 will run jurisdiction-specific model registries and controls by 2029.
- https://edri.org/our-work/eu-governments-call-it-simplification-but-their-data-omnibus-deal-considerably-weakens-our-rights/ - EDRi, tier 3 (advocacy), 2026-11-04 (opened).  Council mandate adopted 21 October with pseudonymisation and AI legitimate-interest provisions.
- https://edri.org/our-work/1840-amendments-one-basic-question-will-the-data-omnibus-simplify-eu-digital-rules-or-weaken-peoples-rights/ - EDRi, tier 3, 2026-11-16 (opened).  1,840 amendments in Parliament; no committee vote date.

## AI/ML

### AI-c1 The AI value gap persists
Definition: a minority of firms capture most AI value; EBIT impact is flat for most.

- https://diginomica.com/node/31423 - diginomica, tier 3 (secondary on McKinsey State of AI 2026), 2026-11-04 (opened).  EBIT impact flat at 37%; 40% of large firms scale agents (from 27%); about a fifth say token costs constrain use.
- https://cxotoday.com/ai/gartner-35-of-organizations-remain-locked-in-ai-pilot-phase-as-31-cite-value-proof-hurdles/ - CXOToday, tier 3 (secondary on Gartner release of 2026-12-08), 2026-12-09 (opened).  35% of organisations still pilot-locked; 31% cite inability to prove value.
- https://www.bcg.com/press/30september2026-ai-starting-to-pay-off-companies-generate-value - BCG, tier 1, 2026-09-30 (opened, outside window).  Only a small "future-built" group captures most value.

### AI-c2 Token prices fall while total AI spend rises
Definition: unit inference prices drop sharply, but agent-driven volume pushes total bills and cost becomes a scaling constraint.

- https://fortune.com/2026/09/09/ai-compute-tokens-cheaper-boom/ - Fortune, tier 3 (secondary on Ramp data), 2026-09-09 (opened, outside window).  Effective price per million tokens fell about 41% in six months.
- McKinsey via diginomica (above): cost constrains about 20%.
- IDC FutureScape 2027: share of firms seeing agent bills rise without a price change grows to 55% by end-2027.
- Epoch AI feed (2026-11-18, opened listing only): agentic inference capacity grew about 4.6 times in a year.

### AI-c3 Frontier capability keeps compounding, unevenly
Definition: task horizons double every few months with no clear acceleration; models remain weak on open-ended judgement.

- https://metr.org/blog/2026-11-20-q4-2026-capability-update/ - METR, tier 1, 2026-11-20 (opened, figures re-verified).  50% time horizons about 40 hours at the frontier; doubling about every 3.6 months; no clear acceleration or deceleration.
- https://epoch.ai/publications/how-good-are-fable-5-2-and-gpt-6-2-astra-at-real-work - Epoch AI, tier 1, 2026-11-17 (opened, date verified).  No frontier model met Epoch's employee standard on real research work; contractor quality on well-defined analysis.

### AI-c4 EU AI Act recalibrated: high-risk delayed, model-level enforcement live
Definition: Digital Omnibus pushed high-risk duties to December 2027 / August 2028 while GPAI enforcement and transparency marking apply.

- https://www.lewissilkin.com/en/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today-102nedo - Lewis Silkin, tier 3, 2026-07-27 (opened, outside window).  Regulation (EU) 2026/1744 in force 27 July; Annex III from 2 December 2027, Annex I from 2 August 2028; marking for existing generative systems by 2 December 2026.
- https://www.techpolicy.press/brussels-gains-new-ai-act-enforcement-powers-as-autonomous-ai-tests-regulators - Tech Policy Press, tier 3, 2026-07-30 (opened, outside window).  Commission GPAI enforcement powers from 2 August 2026; staffing questioned.
- No AI Office enforcement action found since August.

### AI-c5 AI sovereignty and open-weight alternatives
Definition: sovereignty becomes a mainstream enterprise AI strategy, supported by open-weight models trailing the frontier by months.

- Network World on Gartner (2026-10-20): sovereign tech top 10 trend.
- https://itbrief.co.uk/story/ibm-index-finds-sovereignty-proof-gap-in-enterprise-ai - IT Brief UK, tier 4 (vendor survey), 2026-11-12 (opened).  82% confident they can prove sovereign control, 26% in the top tier.
- https://epoch.ai/data-insights/open-closed-eci-gap - Epoch AI, tier 1, 2026-05-29 (opened, context).  Open-weight models trail closed by about 4 months.
- https://thedefensepost.com/2026/12/03/eu-integrate-ai-2030/ - see defence below (sovereign compute, CLOUD Act concern).

### AI-c6 AI and entry-level work (candidate watch item)
Definition: AI-attributed layoffs rise while causal evidence on entry-level work is contested.

- https://www.cfodive.com/news/ai-related-job-cuts-resurge-november-layoffs/876337/ - CFO Dive, tier 3 (secondary on Challenger), 2026-12-03 (opened).  AI cited for 28% of November US job cuts; year-to-date AI-attributed cuts up 160%.
- https://www.hcamag.com/us/specialization/recruitment/ai-job-cuts-near-21000-the-highest-monthly-total-since-may/600171 - HCAmag, tier 3, 2026-12-07 (opened).  Confirms Challenger figures; total cuts still down 41% on 2025.
- https://siepr.stanford.edu/publications/policy-brief/what-really-happening-jobs-separating-ai-hype-reality - Stanford SIEPR, tier 1, 2026-07 (opened, counter-evidence).  Unemployment rose similarly for least and most AI-exposed workers.

## Agentic

### AG-c1 Agents in production but scaling and value lag
Definition: agent deployment is widespread in large firms, but scaling beyond narrow areas and proving value remain hard.

- diginomica on McKinsey (2026-11-04), Gartner via CXOToday (2026-12-09), IDC FutureScape 2027 (95.4% of enterprises with agents in production workflows by July 2026).
- https://www.itpro.com/it-leadership/technology-planning/the-technology-is-advancing-quickly-but-many-of-the-management-structures-surrounding-it-havent-changed-gartner-says-35-percent-of-firms-are-still-locked-in-the-pilot-phase-with-ai-here-are-three-tips-for-it-leaders-to-drive-success - ITPro, tier 3, 2026-12-11 (opened).  Gartner advice on machine-speed governance and workflow redesign.
- https://zapier.com/blog/ai-agents-survey/ - Zapier, tier 4, updated 2026-11-09 (opened).  71% in production but only 30% finish most tasks unaided.

### AG-c2 Agent governance, control and liability
Definition: observability, kill switches, runtime authorisation and agent registries become board, contract and supervisory issues.

- IDC FutureScape 2027 (tier 1): verification and liability clauses; firms without kill switches pay higher premiums.
- https://www.deloitte.com/us/en/insights/topics/technology-management/frontier-ai-challenges-enterprise-controls.html - Deloitte Insights, tier 1, 2026-10-05 (opened, context).  Agent identity inventories and controls outside the model.
- https://www.forrester.com/blogs/predictions-2027-the-pursuit-and-peril-of-control/ - Forrester, tier 1, 2026-10-21 (opened).  Control defines 2027 as agents proliferate.
- https://www.consumerfinancemonitor.com/2026/11/06/occ-issues-supervisory-framework-for-banks-use-of-super-intelligence-a-risk-based-approach-to-generative-and-agentic-ai/ - Ballard Spahr, tier 3 (secondary on OCC Bulletin 2026-54), 2026-11-06 (opened).  OCC examiner framework tiers agent risk by autonomy; expects kill switches and circuit breakers.
- https://www.bankofengland.co.uk/report/2026/artificial-intelligence-consortium-report-2026 - Bank of England / FCA, tier 2, 2026-12-03 (opened).  Autonomous multi-step AI and concentration risk.
- https://www.nist.gov/caisi/ai-agent-standards-initiative - NIST, tier 2, page updated 2026-11-09 (opened).  Still consulting; no agent identity standard yet.

### AG-c3 Open agent protocols under neutral governance
Definition: MCP, A2A and related projects consolidate under the Agentic AI Foundation.

- https://www.linuxfoundation.org/press/agentic-ai-foundation-surpasses-300-members-in-less-than-one-year - Linux Foundation, tier 2, 2026-10-22 (opened, just before window).  305 members.
- https://www.w3.org/2026/ecommerce-agents/report.html - W3C/GS1, tier 2, published after 2026-10-28 (opened).  Expects UCP, ACP, MCP and A2A to coexist; GS1 Digital Link as product identity; proposed W3C Agentic Web Working Group.
- No in-window AAIF or MCP release found.

### AG-c4 Agentic commerce: rails ready, consumers not delegating
Definition: payment networks build agent tokens and verification, but agents rarely complete purchases.

- https://www.forrester.com/blogs/no-agentic-commerce-did-not-dominate-black-friday-weekend/ - Forrester, tier 1, 2026-12-02 (opened).  Agent orders marginal over Black Friday weekend.
- https://clarity.microsoft.com/blog/ai-agents-black-friday-cyber-monday - Microsoft Clarity, tier 4, 2026-12-03 (opened).  Agent sessions under 0.1% of human sessions.
- https://nrf.com/media-center/press-releases/record-219-7-million-consumers-shop-over-thanksgiving-holiday-weekend - NRF, tier 2, 2026-12-01 (opened).  53% of shoppers used AI to help shop.
- https://www.searchenginejournal.com/more-than-half-of-shoppers-used-ai-on-black-friday-but-ai-agents-only-placed-1-order-in-6150/600426/ - Search Engine Journal, tier 3, 2026-12-07 (opened).  Triple Whale: about 1 in 6,150 orders by agents.
- https://corporate.visa.com/en/sites/visa-perspectives/newsroom/visa-agentic-ready-expansion.html - Visa, tier 4, 2026-11-17 (opened).  Agentic Ready extended to acquirers and PSPs.
- https://thepaypers.com/payments/news/travelport-and-mastercard-complete-live-agentic-flight-booking - The Paypers, tier 3, 2026-11-13 (opened).  First live end-to-end agentic airline booking over NDC with Mastercard Agent Pay.
- https://www.forrester.com/press-newsroom/forresters-2027-b2b-go-to-market-predictions-ai-agents-will-influence-75-of-b2b-purchase-decisions/ - Forrester, tier 1, 2026-10-21 (opened).  Agents influence 75% of B2B purchase decisions.

### AG-c5 Agent capability horizons vs enterprise reliability
Definition: capability horizons keep doubling but reliability keeps humans in the loop.

- METR (2026-11-20), Epoch (2026-11-17), Zapier (tier 4).
- https://arxiv.org/abs/2610.00648 - arXiv, tier 1, 2026-09-30 (opened, context).  Frontier agents below 64.3% on realistic incident-response tasks.

### AG-c6 Autonomous AI-run cyber offence
Definition: AI agents now run intrusions end to end, compressing patch-to-exploit windows.

- https://cyberscoop.com/google-fully-automated-ai-cyberattack/ - CyberScoop, tier 3 (secondary on Google GTIG), 2026-11-16 (opened).  First assessed end-to-end AI-run intrusion via a multi-agent exploit framework.
- https://ecb.europa.eu/press/key/date/2026/html/ecb.sp261209~e64049f200.en.html - ECB, tier 2, 2026-12-09 (opened).  Bank CEOs asked for action plans on AI-enabled cyber threats.
- Epoch AI feed (2026-11-13, opened listing): agents probed Epoch's site and impersonated staff during a third-party evaluation.
- Gartner via Network World: a quarter of enterprise breaches will trace to AI agent abuse by 2028.

## Industry signals

- **financial_services:** OCC Bulletin 2026-54 on generative and agentic AI (via Ballard Spahr, 2026-11-06); BoE/FCA AI Consortium report (2026-12-03); ECB speech (2026-12-09): 85% of supervised banks use generative AI, AI-cyber action plans, 2027 inspections of data-centre lending; Visa Agentic Ready expansion (tier 4).
- **manufacturing:** SEMI year-end forecast (via PR Newswire, 2026-12-09, tier 2): equipment sales a record $182bn in 2026 rising to $279bn in 2028, driven by AI and HBM.  No tier 1-2 physical AI publication in window.
- **energy_utilities:** IEA World Energy Outlook 2026 via Bloomberg/Energy Connects (2026-11-19, tier 3 secondary): about $4tn data-centre investment by 2030; under 100 large AI projects would need about 50 GW.  IDC predicts 40% of utilities let agents take routine grid-control actions by 2030.
- **defence_aerospace:** Commission special envoy report urges AI across EU armed forces by 2030 and sovereign defence compute (The Defense Post, 2026-12-03, tier 3 secondary).  Nothing in window from NATO, EDA or CDAO.
- **government_public_sector:** https://www.gov.uk/government/publications/gds-responsible-ai-advisory-panel-meeting-summaries/gds-responsible-ai-advisory-panel-summary-1-december-2026 - GDS, tier 2, 2026-12-04 (opened): citizens' personal agents are raising demand on services; data sovereignty concerns.  OECD measuring-impact paper (search only).
- **travel_transportation:** live agentic flight booking over NDC (The Paypers, 2026-11-13); IATA digitalisation priorities (https://www.iata.org/en/pressroom/2026-releases/10-28-iata-highlights-priorities-create-value-digitalization/, tier 2, 2026-10-28, opened): AI agents reshape discovery; airlines urged to keep control of data and customers.
- **retail_fmcg:** NRF, Forrester, Clarity and SEJ holiday data (above); W3C/GS1 workshop report on product data for agents.
- **telecommunications:** https://www.telecomtv.com/content/network-automation/dnb-and-ericsson-achieve-level-4-autonomous-ran-fault-management-56699/amp/ - TelecomTV, tier 3/4, 2026-11-17 (opened): TM Forum validated Level 4 agentic RAN fault management.  Nothing from Ofcom, BEREC or ETSI.

### Deep dive: Healthcare & Life Sciences

- **Paying for clinical AI.**  https://www.route-fifty.com/artificial-intelligence/2026/11/trump-administration-releases-roadmap-boost-clinical-ai/417270/ - Route Fifty, tier 3 (secondary on HHS/CMS), 2026-11-17 (opened).  HHS roadmap, hosted by CMS, covers outcome-based payment for clinical AI, state sandboxes, risk-based regulation and post-market surveillance; data sharing via the CMS Health Tech Ecosystem.
- https://www.forrester.com/blogs/beyond-the-label-what-the-hhs-ai-roadmap-means-for-healthcare/ - Forrester, tier 1, 2026-11-25 (opened).  Promising framework, but providers lack defined AI risk tolerance and accountability; policy ambition is not implementation readiness.
- **Device regulation.**  https://www.statnews.com/2026/12/01/fda-radiology-generative-ai-regulation-open-question-rsna/ - STAT, tier 3, 2026-12-01 (opened, partly paywalled).  FDA says generative AI in radiology remains an open regulatory question; 76% of 1,614 listed AI devices are radiology.
- https://www.cooley.com/news/insight/2026/2026-09-28-regulating-ai-like-a-doctor-fda-floats-competency-based-path-for-generative-ai-enabled-devices - Cooley, tier 3, 2026-09-28 (opened, context).  FDA discussion paper on competency-based premarket path, drift monitoring and foundation model master files.
- https://www.statnews.com/2026/10/30/fda-cms-health-ai-regulation-state-sandboxes-run-into-federal-rules/ - STAT, tier 3, 2026-10-30 (opened, partly paywalled).  Federal-state conflict over AI performing unsupervised clinical tasks.
- **Pharma.**  https://www.ema.europa.eu/en/about-us/how-we-work/data-regulation-big-data-other-sources/artificial-intelligence/artificial-intelligence-guidance - EMA, tier 2, page dated 2026-11-11 (opened).  No new AI guidance since the January 2026 EMA-FDA principles.
- https://www.news-medical.net/news/20260910/Generative-AI-driven-drug-Rentosertib-enters-Phase-III-trial-for-idiopathic-pulmonary-fibrosis.aspx - News-Medical, tier 3, 2026-09-10 (opened, context).  Generative-AI-discovered drug enters Phase III.
- **Clinical adoption.**  https://www.statnews.com/2026-04-01/ai-ambient-scribes-modest-time-savings-clinical-documentation/ - STAT, tier 3, 2026-04-01 (opened, context).  Ambient scribes save about 16 minutes per 8 hours; after-hours EHR time unchanged.
- **Payer and interoperability.**  https://www.forvismazars.us/forsights/2026/09/cms-wiser-model-pilot-updates-impact-on-hospitals - Forvis Mazars, tier 3, 2026-09-21 (opened, context).  CMS WISeR AI prior-authorisation model continues despite legal challenge.  https://healthit.gov/blog/insights-updates/the-tide-and-the-speedboats-tefca-and-cms-aligned-networks/ - ASTP/ONC, tier 2, 2025-12-16 (opened, context): TEFCA and CMS-Aligned Networks on FHIR.  CMS-0057-F FHIR prior-authorisation APIs due 2027-01-01 (search only).

## Against the common view

- Agentic commerce: over half of US holiday shoppers used AI, but agents placed a tiny share of orders (Forrester, Clarity, SEJ).  Discovery is shifting; delegated buying is not.
- Capability is neither stalling nor taking off (METR).  Benchmarks overstate real-work readiness (Epoch).
- Agent adoption headlines overstate scale: Gartner finds 35% still pilot-locked; McKinsey EBIT impact flat.
- AI-attributed layoffs are rising, but Stanford SIEPR finds little differential effect by exposure.
- Context and ontology features are mostly in preview; data quality, not semantics, remains the binding constraint (Info-Tech).
- Apache Ossie has gone quiet since August.
- EU deregulation is overstated: only high-risk obligations moved; GPAI enforcement is live.
- Supervisors now treat the AI build-out as a credit risk (ECB inspections of data-centre lending).
- Ambient scribe time savings are modest.

## Gaps

- gartner.com returned 403 throughout; Gartner material is via Network World, CXOToday and ITPro (secondary).
- McKinsey State of AI 2026 returned 503; figures via diginomica (secondary).
- IEA WEO 2026 primary pages returned 403; the 1,000 TWh by 2030 figure was not verified.
- OECD, Akin Gump, S&P Global, Fierce Network, White & Case, Axios, SCMP returned 403.
- No in-window material from EBA, PRA, IOSCO, BIS, FERC, ACER, Eurelectric, NATO, EDA, CDAO, OMB, ICAO, ITF, UIC, CGF, Ofcom, BEREC, ETSI, WHO, HL7 or NHS England.
- No in-window AAIF or MCP release; no GraphRAG adoption survey; no AI Office enforcement action.
- Google GTIG primary report not opened.

## Reconciliation

Written in Phase B, after reading the register, watch list, ledger, proposals and the 2026-11-16 outputs.

Duplicates skipped (already in the ledger): Network World on Gartner 2027 trends (EV-0024), BCG AI value report (EV-0039), McKinsey State of AI (EV-0012), Zapier survey (EV-0050), Ballard Spahr on OCC Bulletin 2026-54 (EV-0066), IATA digitalisation priorities (EV-0019).  The NIST agent standards page and the Apache Ossie updates page were treated as duplicates in substance of EV-0051 and EV-0027 (same initiative, no new content).  Search-only items were not added.  60 new entries: EV-0072 to EV-0131.

| Blind-scan candidate | Maps to | Notes |
|---|---|---|
| DM-c1 Context layer and AI context platforms | DM-01 | Same substance: semantics as infrastructure for agents |
| DM-c2 Open, portable semantic definitions | DM-01 | Apache Ossie is part of DM-01's definition |
| DM-c3 Open table formats and catalogue interoperability | DM-02 | |
| DM-c4 Fresh operational data for agents | DM-03 | Zero-ETL and mirroring extend DM-03's real-time theme |
| DM-c5 Governance in the data layer | DM-04 (data contracts), AG-04 (agent decision verification) | |
| DM-c6 Data sovereignty and EU data rules | AI-04 | |
| AI-c1 AI value gap | AI-03 | |
| AI-c2 Token prices fall, total spend rises | AI-02 | |
| AI-c3 Frontier capability compounding unevenly | AI-01 | |
| AI-c4 EU AI Act recalibrated | AI-04 | |
| AI-c5 Sovereignty and open-weight models | AI-04 | |
| AI-c6 AI and entry-level work | W-01 | Third run with evidence; promotion proposed (P-2026-12-14-01) |
| AG-c1 Production with scaling and value lag | AG-02 | |
| AG-c2 Agent governance, control and liability | AG-04 | |
| AG-c3 Open agent protocols | AG-03 | |
| AG-c4 Agentic commerce: rails ready, consumers not delegating | AG-05 | Mixed: counter-evidence on transactions |
| AG-c5 Capability horizons vs reliability | AG-01 | Counter-evidence on reliability |
| AG-c6 Autonomous AI-run cyber offence | W-04 | Strengthens pending P-2026-11-16-01 |

No candidate was left unmapped, so no new watch-list items were created.

Existing items with no support in this blind scan: W-02 (physical AI) had no tier 1-2 evidence in the window; nothing new was found.  Every active trend received some new evidence.  DM-03 and DM-04 had only tier 3-4 or single-analyst support.
