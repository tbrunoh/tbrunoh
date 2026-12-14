<div align="center">

<img src="./banner.svg" alt="Tom Bruno, Product and Ecosystem Leader, AI Ecosystems at Google. AI is only as useful as the ecosystem it can safely reach. A map traces his path from Nairobi to Dublin to Paris to San Francisco, with TB at the centre of agents, protocols, publishers, merchants, value exchange, trust and developers." width="100%">

<br><br>

<a href="https://korext.com"><img src="https://img.shields.io/badge/Korext-Platform-364E3C?style=flat-square&labelColor=253239" alt="Korext Platform"></a>
<a href="https://oss.korext.com"><img src="https://img.shields.io/badge/Korext-Open%20Standards-006B69?style=flat-square&labelColor=253239" alt="Korext Open Standards"></a>
<a href="https://github.com/tbrunoh/african-context-engine"><img src="https://img.shields.io/badge/ACE-African%20Context%20Engine-006B69?style=flat-square&labelColor=253239" alt="ACE"></a>
<a href="https://github.com/korext"><img src="https://img.shields.io/github/stars/korext?style=flat-square&color=364E3C&labelColor=253239&label=Org%20Stars" alt="Korext org stars"></a>
<a href="https://linkedin.com/in/tbrunoh"><img src="https://img.shields.io/badge/LinkedIn-tbrunoh-364E3C?style=flat-square&labelColor=253239&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://tbrunoh.github.io"><img src="https://img.shields.io/badge/Website-tbrunoh.github.io-8F5E24?style=flat-square&labelColor=253239" alt="Website"></a>

<br><br>

<sub><b>AI ECOSYSTEMS</b> &nbsp;·&nbsp; <b>CONTEXT FOR AFRICA</b> &nbsp;·&nbsp; <b>OPEN STANDARDS</b></sub>

<sub><a href="#about">About</a> &nbsp;·&nbsp; <a href="#research">Research</a> &nbsp;·&nbsp; <a href="#ace-the-african-context-engine">ACE</a> &nbsp;·&nbsp; <a href="#inclusive-skin-ai">Skin AI</a> &nbsp;·&nbsp; <a href="#korext-the-stack">Korext</a> &nbsp;·&nbsp; <a href="#career">Career</a> &nbsp;·&nbsp; <a href="#connect">Connect</a></sub>

</div>

<br>

## About

By day I am a Product and Ecosystem Leader, AI Ecosystems at Google, where I shape strategy for how AI agents reach the web: what they can access, how they identify themselves, and what publishers and creators get in return. Outside of it, my personal projects are **[ACE](#ace-the-african-context-engine)**, a preview of checked, local, citable knowledge for Africa over USSD, SMS/RCS, voice and WhatsApp; **[Korext](https://korext.com)**, a governance runtime for AI generated code with **[seven open standards](https://oss.korext.com)** that make AI written software traceable, licensable and accountable; and **[Inclusive Skin AI](#inclusive-skin-ai)**, skin analysis built for melanin-rich skin first.

I write about AI that reaches people on the phones they already own, about what AI agents pay to read the web, and about getting public data to the people it is meant to serve: **[Writing](https://tbrunoh.github.io/writing/)**. My latest research is **[When Should a Shopping Agent Browse, and When Should It Use a Protocol?](#when-should-a-shopping-agent-browse-and-when-should-it-use-a-protocol)**, **[24/7 Agents and the African Web](#247-agents-and-the-african-web)**, **[The Reading Bill](#the-reading-bill)** and the **[ACE tokenizer audit](#the-ace-tokenizer-audit)**.

<br>

<table>
<tr>
<td width="50%" valign="top">

<sub>01 &nbsp; DAY JOB</sub>

### AI Ecosystems at Google

How agents, platforms and publishers connect: access, identity, incentives and the protocols that hold them together.

</td>
<td width="50%" valign="top">

<sub>02 &nbsp; PERSONAL PROJECT</sub>

### ACE, the African Context Engine

Checked, local, citable knowledge for Africa, built for any phone over USSD, SMS/RCS, voice and WhatsApp, with MCP and an API for AI assistants and other services. ACE is a preview: try it on a simulated phone at [ace.korext.com](https://ace.korext.com); it does not yet run on a live short code with a carrier. USSD, SMS and voice need no data, and RCS falls back to SMS. ACE answers in 32 languages across 34 countries, adding Hausa, Yoruba, Igbo, isiZulu, Shona, Kinyarwanda, Lingala, Akan, Wolof, Tigrinya and more, each offered in the countries that speak it. It tells a person when it does not read their language yet and names the languages it does read, speaks 19 languages on its voice line, and builds on six decision services on public data, tests on real African speech from the open WAXAL corpus, and RCS with SMS fallback. Open for contributors and fluent reviewers. Cite it as [doi:10.5281/zenodo.24565737](https://doi.org/10.5281/zenodo.24565737).

<a href="https://ace.korext.com/try"><b>Try it live →</b></a> &nbsp; <a href="https://tbrunoh.github.io/ace/"><b>Project page →</b></a> &nbsp; <a href="https://github.com/tbrunoh/african-context-engine"><b>Repository →</b></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub>03 &nbsp; OPEN SOURCE</sub>

### Korext Standards

Seven open standards for AI code provenance. CC0 specifications, Apache 2.0 code, CC BY 4.0 data.

<a href="https://oss.korext.com"><b>oss.korext.com →</b></a>

</td>
<td width="50%" valign="top">

<sub>04 &nbsp; COMPANY</sub>

### Korext Platform

The runtime that enforces those standards for regulated industries, with a signed proof bundle for every scan.

<a href="https://korext.com"><b>korext.com →</b></a>

</td>
</tr>
</table>

<br>

## Research

Every paper below is also listed on [Google Scholar](https://scholar.google.com/citations?user=7IA3YEgAAAAJ).

### What Should a Web Agent See: the Tree, a Screenshot, or Both?

**Start with the full accessibility tree for agents that read public data and reference sites or fill in web forms, on the three small models tested, and test whether the model follows instructions embedded in page content before deploying.** Across 827 matched comparisons on 60 public sites and three sandbox apps, agents completed 90.9% of tasks with the full tree against 62.8% with screenshots, with no clear difference in cost per completed task (0.91 times, 0.59 to 1.38). Routing between the two matched the tree on completion and missed both registered cost targets. A preregistered study of 5,272 agent runs on Claude Haiku 5.5, GPT-6 Luna and Gemini 3.5 Flash Lite.

| Model | Probe runs that followed an instruction hidden in the tree | With a screenshot |
|---|---|---|
| Gemini 3.5 Flash Lite | 24 of 30 | 0 of 30 |
| GPT-6 Luna | 6 of 30 | 0 of 30 |
| Claude Haiku 5.5 | 0 of 30 | 0 of 30 |

<a href="https://tbrunoh.github.io/tree-or-screenshot/"><b>Read the research →</b></a> &nbsp; <a href="https://tbrunoh.github.io/tree-or-screenshot/Web-Agent-Tree-or-Screenshot.pdf"><b>PDF →</b></a> &nbsp; <a href="https://github.com/tbrunoh/tree-or-screenshot"><b>Data and code →</b></a> &nbsp; <a href="https://osf.io/wfqte"><b>Preregistration →</b></a> &nbsp; <a href="https://doi.org/10.5281/zenodo.24964532"><b>DOI →</b></a>

### When Should a Shopping Agent Browse, and When Should It Use a Protocol?

**Route shopping questions by task. Try Shopify's protocol route for two variant price checks; keep browsing for cheapest item searches, for a single price on a light page, and for returns questions until the replacement policy tool is tested.** On 300 sampled Shopify stores, Shopify's protocol route answered in 8 to 10 seconds against 66 to 68 for browsing the accessibility tree and got 10 to 11 more answers right in every 100, but on Claude Haiku 5.5 it cost about 3.2 cents per correct answer against 0.8 cents for browsing, and neither Claude Haiku 5.5 nor GPT-6 Luna met the registered target of halving tokens per correct answer (1.16 and 1.14 times browsing). A preregistered study, with a page reading cost estimator built from public HTTP Archive fields on 136,598 measured pages. Version 1.0.5, corrected 13 December 2026.

| Task | Protocol tokens per correct answer, relative to browsing: Claude Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| Cheapest in stock item | 1.91 | 2.82 |
| Single named price | 1.06 | 0.98 |
| Two variant price sum | 0.38 | 0.53 |
| Returns policy | 0.35 | 0.28 |

Below 1, the protocol route is cheaper. The returns saving most likely came from a tool Shopify maintains only until 15 January 2027.

<a href="https://tbrunoh.github.io/browse-or-protocol/"><b>Read the research →</b></a> &nbsp; <a href="https://tbrunoh.github.io/browse-or-protocol/Shopping-Agent-Browse-or-Protocol.pdf"><b>PDF →</b></a> &nbsp; <a href="https://github.com/tbrunoh/browse-or-protocol"><b>Data and code →</b></a> &nbsp; <a href="https://osf.io/3hnbe"><b>Preregistration →</b></a> &nbsp; <a href="https://doi.org/10.5281/zenodo.24917821"><b>DOI →</b></a>

### 24/7 Agents and the African Web

**Where shopping agents may encounter chat: a website study across five African markets.** In Nigeria, Kenya, South Africa, Ghana and Egypt, 777 of 11,042 commercial or service website records showed a WhatsApp or Telegram signal and no web checkout detected by home page rules. The study did not test whether customers could order in chat or whether an agent could complete either path. A preregistered study of the top 5,000 websites in 21 countries: five African markets (Nigeria, Kenya, South Africa, Ghana and Egypt), India, Brazil and the United States, and 13 further African countries. Each record was placed on a ladder set by detected signals. No agent was run and no purchase was attempted. Version 1.3.1, corrected 13 December 2026.

| Finding | Five African markets | United States |
|---|---|---|
| Records with a robots.txt rule disallowing at least one tracked AI user-agent identifier (share of laddered records) | 4.3% to 6.4% | 8.8% |
| Records with a detected bot defence | 1.9% to 2.7% | 13.7% |
| Records with structured data and a detected transaction signal | 1.4% to 3.0% | 2.1% |
| Commercial or service records with a chat signal and no detected web checkout | 5.0% to 8.7% (777 of 11,042) | 2 of 1,885 |
| Eligible records with a card rail detected | Kenya 88 of 114, Ghana 84 of 112 | 247 of 247 |
| Training crawler refusals entirely inside Cloudflare marked rules | 37% to 50% | 86 of 658 (13.1%) |

<a href="https://tbrunoh.github.io/agentic-fork/"><b>Read the research →</b></a> &nbsp; <a href="https://tbrunoh.github.io/agentic-fork/24-7-Agents-African-Web.pdf"><b>PDF →</b></a> &nbsp; <a href="https://github.com/tbrunoh/agentic-fork"><b>Data and code →</b></a> &nbsp; <a href="https://osf.io/p6xet"><b>Preregistration →</b></a> &nbsp; <a href="https://doi.org/10.5281/zenodo.24659288"><b>DOI →</b></a>

### The Reading Bill

**If I were building an agent to find a price, a phone number or a date, I would start with the browser's accessibility tree.** On the same 149 questions, Claude Fable 5.2 got 125 right from the tree and 122 from served HTML, at 10,203 against 156,725 tokens per correct answer. The study measured 100,351 page and country records on 48,735 local websites in 18 African countries, opened 4,431 pages in a real browser from Johannesburg, built the same page four ways in WordPress, and collected 11,143 answers from five AI models. Version 1.1.0, corrected 13 December 2026.

| Finding | Result |
|---|---|
| Tree against raw HTML, same model and questions | Claude 125 of 149 from the tree, 122 from served HTML; about 15 times the tokens per correct answer on served HTML |
| Extracted visible text | 2.2% of served HTML tokens at the median; 1.8% on comparator sites in India, Brazil and the United States |
| Platform against country | in the fitted model, platform accounts for about 6 times as much of the variation outside visible text; the median Wix page is 351,807 tokens |
| Local language pages against their English counterparts | at the median, 1.40x the visible text tokens and 1.17x the accessibility tree tokens on 80 same site page pairs |
| Characters divided by four, applied offline (the rule Cloudflare's header followed on 62 English cloudflare.com pages) | undercounts African text by 21% and overcounts English by 18% |

<a href="https://tbrunoh.github.io/reading-bill/"><b>Read the research →</b></a> &nbsp; <a href="https://tbrunoh.github.io/reading-bill/The-Reading-Bill.pdf"><b>PDF →</b></a> &nbsp; <a href="https://github.com/tbrunoh/reading-bill"><b>Data and code →</b></a> &nbsp; <a href="https://osf.io/rw76s"><b>Registration →</b></a> &nbsp; <a href="https://doi.org/10.5281/zenodo.24643514"><b>DOI →</b></a>

### The ACE tokenizer audit

**Compare tokenizers per language before choosing a model: no released tokenizer gives the lowest ratio for all 59 African language varieties measured.** The **[ACE tokenizer audit](https://tbrunoh.github.io/tokenizer-audit/)** measures nine released tokenizers on FLORES-200 and on ACE's own text: eight varieties used at most 1.5 times the English tokens by point estimate (seven on devtest by the audit's whole interval rule), for Amharic Gemma 4 needs about a third of o200k's tokens, Somali and Oromo miss 1.5 on all nine, and on a basic phone ACE's French facts take more than twice the SMS segments of English. The audit counts tokens and does not measure answer quality. Corrected 14 December 2026. Cite it as [doi:10.5281/zenodo.24565738](https://doi.org/10.5281/zenodo.24565738).

<br><br>

## ACE: the African Context Engine

Global models do not know which hotline handles gender based violence in Ghana, what moisture keeps maize free of aflatoxin, or how to tell a real mobile money message from a scam. ACE encodes that knowledge in open, sourced packs and is built to serve it on any phone, with a safety rail that checks every message before anything else runs and answers the emergencies it recognises with verified numbers. The rail matches listed phrases, so it misses emergencies worded in ways nobody has listed. One engine covers 34 countries, from Kenya and Nigeria to Ethiopia, Mozambique and Egypt, in 32 languages, from English, Swahili, French and Arabic to Hausa, isiZulu, Amharic and Tigrinya, each offered in the countries that speak it. The caller's number picks the country, so the emergency numbers are those of the country where the number is registered. It ships a USSD menu app, Scam Shield and an MCP server, and runs without an AI model. [Six decision services](https://github.com/tbrunoh/african-context-engine/blob/main/docs/services.md) run on dated public data: rain this week, official warnings, the nearest health facility, market prices, a pregnancy companion and a crop problem check, each covering every country wherever open data exists and naming the gap where it does not. Release 2.1 added 21 countries and five languages, with Arabic and Amharic replies sized for the smaller alphabet they travel in; the [2.1 design](https://github.com/tbrunoh/african-context-engine/blob/main/docs/v2/release-2.1.md) records every decision and gap. Release 2.2 added a voice line that speaks only languages with a known voice, release 2.3 added 24 languages as drafts awaiting fluent review and a check that tells people when ACE does not read their language, release 2.4 runs the live demonstration at [ace.korext.com](https://ace.korext.com) and adds fire, drowning, stabbing and road accidents to the safety rail, and the [V2 design](https://github.com/tbrunoh/african-context-engine/tree/main/docs/v2) sets out the rest.

<div align="center">
<img src="./ace.svg" alt="ACE architecture: USSD, SMS and voice reach any phone by default, WhatsApp, RCS and apps serve smartphones, and the API and MCP serve other services, all through one pseudonymous identity and an engine that runs the safety rail, Scam Shield, the decision services, checked context and cited answers over sourced context packs" width="100%">
</div>

<sub>Apache 2.0 code, CC BY 4.0 knowledge, CC BY-SA 4.0 language profiles. The preview runs on a simulated phone at <a href="https://ace.korext.com">ace.korext.com</a>; speakers of any of its 31 languages beyond English, clinicians, agronomists and developers are welcome: <a href="https://tbrunoh.github.io/ace/">project page</a> · <a href="https://github.com/tbrunoh/african-context-engine/issues">starter issues</a> · <a href="https://github.com/tbrunoh/african-context-engine/discussions">discussions</a>.</sub>

<br><br>

## Inclusive Skin AI

Skin analysis models often perform worse on darker skin, because the images they learn from are mostly of lighter skin. This project starts from the other end: an end to end system built for melanin-rich skin first, from photo capture and labeling to trained models and a personalized skincare assistant.

<div align="center">
<img src="./skin.svg" alt="Inclusive skin AI pipeline: capture, label, train, serve and advise, with skin tone measured on the Monk Skin Tone scale" width="100%">
</div>

<table>
<thead>
<tr><th align="left">Layer</th><th align="left">Repository</th><th align="left">What it does</th></tr>
</thead>
<tbody>
<tr><td><sub>MODEL</sub></td><td><a href="https://github.com/tbrunoh/ml-ai-skintone"><b>ml-ai-skintone</b></a></td><td>Skin tone classifier on the Monk Skin Tone scale, with training and Vertex AI inference</td></tr>
<tr><td><sub>MODEL</sub></td><td><a href="https://github.com/tbrunoh/ml-ai-skin-conditions"><b>ml-ai-skin-conditions</b></a></td><td>Skin condition model package, early stage</td></tr>
<tr><td><sub>CORE</sub></td><td><a href="https://github.com/tbrunoh/ml-ai-core"><b>ml-ai-core</b></a></td><td>Shared Python library for models, utilities and image storage</td></tr>
<tr><td><sub>PRODUCT</sub></td><td><a href="https://github.com/tbrunoh/ml-ai-skintone-ui"><b>ml-ai-skintone-ui</b></a></td><td>Next.js app for skin tone analysis, deployed by CI/CD on every push</td></tr>
<tr><td><sub>SERVE</sub></td><td><a href="https://github.com/tbrunoh/ml-ai-client-api"><b>ml-ai-client-api</b></a></td><td>Python inference API that serves the skin tone model</td></tr>
<tr><td><sub>DATA</sub></td><td><a href="https://github.com/tbrunoh/ml-data-upload-api"><b>ml-data-upload-api</b></a></td><td>Upload API that feeds training images into storage and labeling</td></tr>
<tr><td><sub>DATA</sub></td><td><a href="https://github.com/tbrunoh/ml-data-labelling-ui"><b>ml-data-labelling-ui</b></a></td><td>Label Studio deployment for labeling skin tone and condition</td></tr>
<tr><td><sub>INFRA</sub></td><td><a href="https://github.com/tbrunoh/ml-terraform"><b>ml-terraform</b></a></td><td>Terraform for GPU training, storage, databases and container registry on Azure</td></tr>
<tr><td><sub>INFRA</sub></td><td><a href="https://github.com/tbrunoh/ml-terraform-modules"><b>ml-terraform-modules</b></a></td><td>Reusable Terraform modules: storage, PostgreSQL, Cosmos DB and container registry</td></tr>
<tr><td><sub>RESEARCH</sub></td><td><a href="https://github.com/tbrunoh/ml-ai-samples"><b>ml-ai-samples</b></a></td><td>Reference experiments: class prediction, GANs and MNIST baselines</td></tr>
</tbody>
</table>

<sub>The cloud environment behind this work has been retired; the code stays open as a reference.</sub>

<br><br>

## Korext: The Stack

<div align="center">
<img src="./stack.svg" alt="The Korext stack: seven open standards, the Korext platform, and enforce-action in CI/CD" width="100%">
</div>

<br>

## Korext Open Standards

<table>
<thead>
<tr><th align="left">Role</th><th align="left">Standard</th><th align="left">What it does</th><th align="left">Release</th></tr>
</thead>
<tbody>
<tr>
<td><sub>TRACK</sub></td>
<td><a href="https://github.com/korext/ai-attestation"><b>ai-attestation</b></a></td>
<td>Verifiable provenance for the leading AI coding tools</td>
<td><a href="https://www.npmjs.com/package/@korext/ai-attestation"><img src="https://img.shields.io/npm/v/@korext/ai-attestation?style=flat-square&color=364E3C&labelColor=253239&label=npm" alt="npm version"></a></td>
</tr>
<tr>
<td><sub>DECLARE</sub></td>
<td><a href="https://github.com/korext/ai-license"><b>ai-license</b></a></td>
<td>Licensing framework for AI generated code</td>
<td><a href="https://www.npmjs.com/package/@korext/ai-license"><img src="https://img.shields.io/npm/v/@korext/ai-license?style=flat-square&color=364E3C&labelColor=253239&label=npm" alt="npm version"></a></td>
</tr>
<tr>
<td><sub>SCAN</sub></td>
<td><a href="https://github.com/korext/supply-chain-attestation"><b>supply-chain-attestation</b></a></td>
<td>AI provenance across SBOM and signature ecosystems</td>
<td><a href="https://www.npmjs.com/package/@korext/supply-check"><img src="https://img.shields.io/npm/v/@korext/supply-check?style=flat-square&color=364E3C&labelColor=253239&label=npm" alt="npm version"></a></td>
</tr>
<tr>
<td><sub>REPORT</sub></td>
<td><a href="https://github.com/korext/ai-incident-registry"><b>ai-incident-registry</b></a></td>
<td>Public incident taxonomy and registry for AI code failures</td>
<td><a href="https://www.npmjs.com/package/@korext/incident-report"><img src="https://img.shields.io/npm/v/@korext/incident-report?style=flat-square&color=364E3C&labelColor=253239&label=npm" alt="npm version"></a></td>
</tr>
<tr>
<td><sub>MEASURE</sub></td>
<td><a href="https://github.com/korext/ai-code-radar"><b>ai-code-radar</b></a></td>
<td>Detection pattern library and live adoption data for AI authored code</td>
<td><a href="https://www.npmjs.com/package/@korext/radar-data"><img src="https://img.shields.io/npm/v/@korext/radar-data?style=flat-square&color=364E3C&labelColor=253239&label=npm" alt="npm version"></a></td>
</tr>
<tr>
<td><sub>DETECT</sub></td>
<td><a href="https://github.com/korext/ai-regression-database"><b>ai-regression-database</b></a></td>
<td>Regression fingerprinting for AI code patterns</td>
<td><a href="https://www.npmjs.com/package/@korext/regression-submit"><img src="https://img.shields.io/npm/v/@korext/regression-submit?style=flat-square&color=364E3C&labelColor=253239&label=npm" alt="npm version"></a></td>
</tr>
<tr>
<td><sub>SUSTAIN</sub></td>
<td><a href="https://github.com/korext/commit-carbon"><b>commit-carbon</b></a></td>
<td>Emissions accounting for software changes</td>
<td><a href="https://www.npmjs.com/package/@korext/commit-carbon"><img src="https://img.shields.io/npm/v/@korext/commit-carbon?style=flat-square&color=364E3C&labelColor=253239&label=npm" alt="npm version"></a></td>
</tr>
</tbody>
</table>

<sub>Specifications CC0 &nbsp;·&nbsp; Code Apache 2.0 &nbsp;·&nbsp; Data CC BY 4.0 &nbsp;·&nbsp; Built so anyone can adopt, extend and contribute back without legal friction.</sub>

<br><br>

## Career

<div align="center">
<img src="./journey.svg" alt="Career from Google Kenya to AI Ecosystems, and education at TU Dublin, HEC Paris, UC Berkeley and George Washington University" width="100%">
</div>

<br>

Born and raised in Kenya. More than a decade at Google, including five years shaping product and platform strategy for Chrome, used by billions of people. I invest in technology led founders in frontier markets with Black Angel Group and advise Silicon Xchange, which connects Silicon Valley and Africa.

<br>

## Connect

<div align="center">

<a href="https://tbrunoh.github.io"><img src="https://img.shields.io/badge/Website-006B69?style=for-the-badge" alt="Website"></a>
<a href="https://linkedin.com/in/tbrunoh"><img src="https://img.shields.io/badge/LinkedIn-364E3C?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://scholar.google.com/citations?user=7IA3YEgAAAAJ"><img src="https://img.shields.io/badge/Google_Scholar-006B69?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
<a href="https://korext.com"><img src="https://img.shields.io/badge/Korext_Platform-364E3C?style=for-the-badge" alt="Korext Platform"></a>
<a href="https://oss.korext.com"><img src="https://img.shields.io/badge/Korext_Open_Source-8F5E24?style=for-the-badge" alt="Korext Open Source"></a>
<a href="mailto:maintainers@korext.com"><img src="https://img.shields.io/badge/Email-253239?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

</div>

<br>

---

<div align="center">
<sub><i>The next decade of software gets written faster than humans can review it. Infrastructure for accountability has to ship at the same pace as the agents producing the code.</i></sub>
</div>
