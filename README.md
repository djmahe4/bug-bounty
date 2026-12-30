# bug-bounty
Bug hunting tools — evolved into a structured learning & automation hub (2026).

## What's New (2026)
- Structured 5-stage learning path with detailed stages and practice outcomes: [docs/LEARNING_PATH.md](docs/LEARNING_PATH.md)
- Expanded AI-assisted recon, agentic workflows, and specific MCP servers (h1-brain, HexStrike AI): [docs/AI_ASSISTED_RECON.md](docs/AI_ASSISTED_RECON.md)
- Updated modern tooling table (ProjectDiscovery + more from 2026 methodologies): [docs/TOOLING_2026.md](docs/TOOLING_2026.md)
- New synthesized master checklist: [docs/MASTER_CHECKLIST.md](docs/MASTER_CHECKLIST.md)
- Improved scripts: [scripts/ai_recon.py](scripts/ai_recon.py) (GitHub secret/endpoint search with better error handling) and [scripts/agentic_pipeline.sh](scripts/agentic_pipeline.sh) (robust tool chaining + LLM prep)

Synthesized from public 2025-2026 sources (e.g. su6osec/Bug-Bounty-Hunting-Methodology-2026 HuntBook, alham-rizvi/Bug-Bounty-Roadmap, Raunaksplanet/bug-hunter-toolkit, MCP servers). Existing init/proced pipelines and Python tools remain available for classic workflows.

## Step1: Download
- Use ```git clone https://github.com/djmahe4/bug-bounty/ ```
- Go to bug-bounty folder using```cd bug-bounty ```
- Give execute permissions ```chmod +x * ```
### Windows
- Windows users go to ```Python ``` directory and create a virtual environment.
## Step2: Initialize
- Execute shellcodes that begins with 'init' to initialize the 'proced' shell code
- Wait for download to complete
### Windows
- Run ```pip install requirements.txt ```
## Step3: Run
- Run the 'proced' shell code to start using ```./ ```
- Enter the domain name to scan
- Wait for the execution to complete
### Windows 
- Run the programs by following the [tutorials](#Python)
## Step4: Analyze
- Click on the urls which seems diverse and look for vulnerabilities (while taking the scope into consideration!)
- Use ai chatbots like grok.com and chat.deepseek.com if necessary
## Step5: Report
- Report the vulnerabilities through bug bounty platforms or direct contact

## Traces

Note!: Please run ```rm *.txt``` after the 'proced' file is executed so that 'tee' commands wont be affected..
--
```init1.sh ``` > ```proced1.sh ``` 
:OSINT-driven reconnaissance with active probing for asset enumeration and vulnerability discovery
### Step 1: Use subfinder, assetfinder, amass, and curl with crt.sh to gather subdomains (passive recon).
### Step 2: Filter and deduplicate with jq, sed, sort, and tee.
### Step 3: Verify live subdomains with httpx (active recon).
### Step 4: Enumerate endpoints with katana and waybackurls (mixed recon).
### Step 5: Manually or automatically analyze the results for vulnerabilities (e.g., exposed reset tokens).
This process is often called a "reconnaissance pipeline" or "attack surface mapping" in security contexts, as it systematically builds a picture of the target’s exposed assets and potential weaknesses.
***
```init2.sh ``` > ```proced2.sh ```
:Used to Build a comprehensive map of the target domain’s attack surface focusing on javascript and secrets 

### Step 1: Enumerate subdomains (subfinder, assetfinder).
### Step 2: Identify live hosts (httpx-pd).
### Step 3: Crawl for endpoints (katana, gospider, waybackurls).
### Step 4: Consolidate and deduplicate URLs (anew).
### Step 5: Focus on JavaScript files (grep, mantra) for deeper analysis.
Outcome: A set of files (subdomains.txt, httpx.txt, allurls.txt, js.txt, mantra.txt) containing potential targets for manual or automated exploitation.
***
```init3.sh ``` > ```proced3.sh``` 
:Bug hunting methodology devoloped by [Zlatan H](https://www.linkedin.com/in/zlatanh).
```
'"><svg/onload=prompt(5);>{{7*7}}" ==> for Sql injection

"><svg/onload=prompt(5);> ==> for XSS

{{7*7}} ==> for SSTI/CSTI
```
---
```init4.sh ``` > ```proced4.sh ```
: Makes use of Prototype Pollution vulnerability in JavaScript that allows an attacker to manipulate an object's prototype and change the behavior of the entire application. Since JavaScript objects inherit properties from their prototype, modifying the prototype affects all instances of that object type.
### Step 1: Enumerates subdomains using subfinder.

### Step 2: Extracts JavaScript URLs using gau.

### Step 3: Downloads JavaScript files for analysis.

### Step 4: Beautifies JavaScript for easier readability.

### Step 5: Extracts sensitive data like API keys and endpoints.

### Step 6: Performs dynamic testing for vulnerabilities like Prototype Pollution.
[Blog link](https://kongsec.medium.com/js-for-bug-bounties-2-0-extreme-edition-2024-f167fa48276a)
***
```./ip.sh```: Used to find the ip address of the domain 
***
## Python
1. ```wapp_vuln.py ``` => Enter the url to perform fingerprinting and vulnerability lookup using exploit-db.com
2. ```dorking.py ``` => Enter the url to perform dorking using bing
3. ```github_dorking.py ``` => Makes use of [github api](https://github.com/settings/tokens) to perform dorking (Edit the TOKEN variable to the token created from github "with repo permissions only" or manually enter when prompted)
4. ```xss_check.py``` => Performs a basic xss scan using BeautifulSoup, requests and suggest xss payloads
5. ```403_bypass.py``` => Executes  403 (Forbidden) bypass techniques using requests module
---

# Getting Started 
- [Getting Started in Bug Bounty](https://infosecwriteups.com/1-how-to-start-bug-bounty-with-zero-knowledge-5178f12f6529)
- [Free Bug Bounty Course](https://ajakcyberacademy.com/courses/certified-bug-bounty-recon-english/)
- [Free bug Bounty course 2](https://github.com/KrazePlanet/KrazePlanetTraining)
- [Bug bounty guide](https://aituglo.com/guide/bug-bounty/)
- [first bounty](https://github.com/BehiSecc/First-Bounty)
# OSINT
- [ODIN](https://odin.io/): Find exposed buckets and files
- [Webscout](https://webscout.io/): IP address scanner
- [jimpl](https://jimpl.com): Image metadata extractor (upload profile pic and copypaste url)
- [creepyCrawler](https://github.com/chm0dx/creepyCrawler): Web crawler which carries out active reconnaissance.
- [Websift](https://github.com/s-r-e-e-r-a-j/WebSift): Extract contact details and other urls.
# Other Usefull Links
- [Getting Started in Bug Bounty](https://infosecwriteups.com/1-how-to-start-bug-bounty-with-zero-knowledge-5178f12f6529)
- [Free Bug Bounty Course](https://ajakcyberacademy.com/courses/certified-bug-bounty-recon-english/)
- [Recon like a boss](https://github.com/djmahe4/bug-bounty/blob/main/Recon%20like%20a%20Boss.pdf) by [Brut security](https://t.me/brutsecurity)
- [Workflow](https://www.linkedin.com/posts/deepmarketer_bug-bounty-recon-masterflow-activity-7345659744717611008-cM0v)
- [Browser Extensions](https://omarora1603.medium.com/top-11-bug-bounty-extensions-that-will-save-you-hours-bea31a368529)
- [Url Scanner](https://cyscan.io/)
- [Time Machine](https://anmolksachan.medium.com/the-time-machine-weaponizing-waybackurls-for-recon-bugbounties-osint-sensitive-endpoints-and-40889a03feeb)
- [Web3 Block Explorer](https://dashboard.tenderly.co/explorer)
- [Web Vulnerabilities](https://github.com/KathanP19/HowToHunt/tree/master)
- [Nuclei ai prompts](https://nucleiprompts.com/how-to-use.php)
- [API Vulnerabilities](https://github.com/Az0x7/vulnerability-Checklist/tree/main)
- [Bug Bounty](https://bbradar.io/)
- [Security+](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/)
- [NahamSec](https://www.youtube.com/@NahamSec)
- **[NullSecX](https://x.com/NullSecurityX): Get walkthroughs and latest vulns**
- [Cyber X List](https://x.com/i/lists/201875823)
- [shodan cleansheet](https://github.com/Ignitetechnologies/Mindmap/blob/main/Shodan/Shodan%20UHD.png)
- [Bugbounty targets](https://github.com/shivangmauryaa/BugBountyTargets)
- [worldlists](https://github.com/trickest/wordlists)
- [Recon dorks](https://claude.ai/public/artifacts/854f3634-3edd-48bb-9f30-53edee35f705)
- [More resources](https://github.com/djmahe4/Programming-Aptitude-Interview-Prep/blob/main/Job_Roles/Red_Teaming/README.md#resources)
# Other tools
- [Admin Buster](https://github.com/blackhatethicalhacking/AdminPBuster)
- [Dorker](https://github.com/RevoltSecurities/GoogleDorker)
- [gf pattern loader](https://github.com/thecybertix/GF-Patterns)
- [cariddi](https://github.com/edoardottt/cariddi): Useful for endpoint extraction, parameter discovery, API path collection, JS analysis, response-based recon.
## Medium[.]com Topics
- [Bug Bounty](https://medium.com/tag/bug-bounty)
- [Infosec Writeups](https://infosecwriteups.com/)
# SQL Injection -> [More](https://github.com/djmahe4/bug-bounty/tree/main/SQL#introduction)
- **Basic SQL Injection**: Explains simple payloads like ```' OR '1'='1``` to bypass login forms by making the query always return true.
- **Union-Based SQL Injection**: Shows how to use UNION to extract data from other tables, e.g., ```' UNION SELECT database(), user(), version() --```.
- **Error-Based SQL Injection**: Demonstrates using errors to reveal database info, like ```' OR 1=CONVERT(int, (SELECT @@version)) --```.
- **Blind SQL Injection**: Covers cases where no direct output is shown, using techniques like ```IF(1=1, SLEEP(5), 0)``` to infer data via delays.
- **Common Payloads**: Lists examples such as ```' DROP TABLE users --``` or ```' AND SUBSTRING((SELECT database()),1,1)='a'```.
# Career Preps
- [Red Teaming](https://github.com/djmahe4/Programming-Aptitude-Interview-Prep/tree/main/Job_Roles/Red_Teaming)
- [SOC Analyst](https://github.com/djmahe4/Programming-Aptitude-Interview-Prep/tree/main/Job_Roles/SOC_Analyst)
# Other methodologies 
- [Tuhin Bose](https://github.com/tuhin1729/Bug-Bounty-Methodology)
# My Main Source 😜 -> [ref](https://github.com/rix4uni/medium-writeups)

## Evolving Knowledge Base (2026)

Additive wiki and skills generated from 2025–2026 public methodologies. Indexes are regenerated by `scripts/wiki_indexer.py`; do not edit `wiki/_index.md` or `wiki/_graph.json` by hand.

- Start here: [wiki/Home.md](wiki/Home.md)
- Learning path: [wiki/Learning-Path.md](wiki/Learning-Path.md)
- Recon methodology: [wiki/Recon-Methodology.md](wiki/Recon-Methodology.md)
- Dorking arsenal: [wiki/Dorking-Arsenal.md](wiki/Dorking-Arsenal.md)
- Nuclei templates: [wiki/Nuclei-Templates.md](wiki/Nuclei-Templates.md)
- Tooling 2026: [wiki/Tooling-2026.md](wiki/Tooling-2026.md)
- AI agentic workflows: [wiki/AI-Agentic-Workflows.md](wiki/AI-Agentic-Workflows.md)
- Validation summary: [wiki/Validation-Skill.md](wiki/Validation-Skill.md)
- Skills directory: [skills/](skills/)
  - [skills/recon-skill.md](skills/recon-skill.md)
  - [skills/validation-skill.md](skills/validation-skill.md)
  - [skills/report-writing-skill.md](skills/report-writing-skill.md)

## 2026 Additions (auto-curated)
- [Cloud IAM Playbook](wiki/Cloud-IAM-Playbook.md) — metadata, storage, and IAM checks for cloud programs
- [MCP Security](wiki/MCP-Security.md) — OWASP MCP Top 10 and OAuth failure modes
- [Web3 Smart Contract Playbook](wiki/Web3-Smart-Contract-Playbook.md) — platforms and common high-impact classes
- [MCP Security Skill](skills/mcp-security-skill.md) — operational review workflow before connecting servers
- [Access Control Playbook](wiki/Access-Control-Playbook.md) — IDOR/BOLA testing matrix and 2026 disclosed patterns
- [Access Control Skill](skills/access-control-skill.md) — operational two-account workflow for object-level authorization

## 2026 Additions (auto-curated)
- [AI Chatbot and LLM Attack Surface](wiki/AI-Chatbot-And-LLM-Surface.md) — practical checks for integrated AI assistants and cross-tenant leakage
- [AI Chatbot Testing Skill](skills/ai-chatbot-testing-skill.md) — operational workflow for testing in-scope chatbots
- Identity matrix and BFLA notes appended to Access-Control-Playbook
- AWS re:Invent 2026 agent controls and IMDSv2 notes appended to Cloud-IAM-Playbook
- 2026 platform AI report policies appended to AI-Agentic-Workflows
- AI-assisted candidate handling appended to Validation-Skill
- Immunefi volume and AI triage notes appended to Web3-Smart-Contract-Playbook

## 2026 Additions (auto-curated)
- [AI Agent Exposure Playbook](wiki/AI-Agent-Exposure-Playbook.md) — passive discovery and assessment of exposed AI agents and MCP servers
- [AI Agent Exposure Skill](skills/ai-agent-exposure-skill.md) — operational workflow for in-scope agent and MCP discovery
- Salt Labs one-click ATO and recent MCP incidents appended to MCP-Security
- Google Cloud Root-in-Cloud $250k tier appended to Cloud-IAM-Playbook
- Exposed AI agents notes appended to AI-Agentic-Workflows, Recon-Methodology and Web3 playbook


## 2026 Additions (auto-curated)
- [Platform Rules 2026](wiki/Platform-Rules-2026.md) — consolidated HackerOne/Bugcrowd severity and AI-report rules
- [Platform Rules Skill](skills/platform-rules-skill.md) — operational pre-submit checklist for 2026 platform requirements
- Nuclei Templates v10.5.4 highlights (149 new templates, 108 CVEs) appended to Nuclei-Templates
- Autonomous Reconnaissance (MITRE ATLAS AML.T0116) notes appended to AI-Agent-Exposure-Playbook
- Forensic visibility and tool-poisoning notes appended to MCP-Security

## 2026 Additions (auto-curated)
- [AI Report Hygiene 2026](wiki/AI-Report-Hygiene-2026.md) — verification, disclosure template, and checklist for AI-assisted reports that survive platform triage
- [AI Report Hygiene Skill](skills/ai-report-hygiene-skill.md) — operational pre-submit workflow for AI-assisted findings

## 2026 Additions (auto-curated)
- [Agentic Threat Landscape 2026](wiki/Agentic-Threat-Landscape-2026.md) — ARTEX, GTIG autonomous recon, and discovery signals for bug-bounty hunters
- [Agentic Threat Awareness Skill](skills/agentic-threat-skill.md) — operational workflow for spotting exposed agents and MCP surfaces
- [Nuclei Condition Templates](wiki/Nuclei-Condition-Templates.md) — starter pattern for condition-based (not version-only) Nuclei checks
- [Nuclei Condition Templates Skill](skills/nuclei-condition-templates-skill.md) — workflow to write and lab-validate condition templates
- Iframe/backlink discovery refinement appended to AI-Agent-Exposure-Playbook
- MIOU supply-chain notes appended to MCP-Security
- Condition-based template notes and v10.5.4 cross-reference appended to Nuclei-Templates
- Severity-required and AI-policy updates appended to Platform-Rules-2026
- ARTEX/GTIG notes appended to AI-Agentic-Workflows

## 2026 Additions (auto-curated)
- Bugcrowd Signal quality score (December 2026) appended to Platform-Rules-2026 — private 0–100 impact-weighted score that drives submission throttling
- MCP reference server v2.8.0 patches (fetch decompression, filesystem TOCTOU, Git trust model) appended to MCP-Security

## 2026 Additions (auto-curated)
- AWS MadPot MCP observations (94-action autonomous agent in 12.7 min, ~800% AI exploit growth) and PostHog MCP chain (329 AI keys) appended to MCP-Security
- Empirical BOLA taxonomy (Action-Level dominant in 2021–2026 HackerOne sample) appended to Access-Control-Playbook
- CDN media URL authentication gaps appended to Cloud-IAM-Playbook
- GitHub bounty volume ($967k YTD) and AI validation gate appended to Platform-Rules-2026
- Machine-speed agentic intrusion note appended to AI-Agentic-Workflows


## 2026 Additions (auto-curated)
- [Agentic Scope Enforcement](wiki/Agentic-Scope-Enforcement.md) — deterministic scope gates for agentic recon and MCP workflows
- [Agentic Scope Enforcement Skill](skills/agentic-scope-enforcement-skill.md) — deterministic scope gates (huntleash and equivalents) for agentic recon and MCP workflows
- Google MCP Toolbox CVE-2026-115487 (authRequired ignored on 25 tools) and additional December 2026 MCP auth/promise failures appended to MCP-Security
- Scope enforcement tools (huntleash, forkgap, patchsiblings) appended to AI-Agentic-Workflows
- Community fast fuzzing collections (reewardius/nuclei-fast-templates) appended to Nuclei-Templates
- 2026 BOLA header-bypass cases and arXiv taxonomy follow-up appended to Access-Control-Playbook

## 2026 Additions (auto-curated)
- [Bugbounty.fyi MCP](wiki/Bugbounty-Fyi-MCP.md) — free read-only MCP for live program scope, rewards, and policy lookup
- [Bugbounty.fyi MCP Skill](skills/bugbounty-fyi-mcp-skill.md) — operational workflow for Phase-0 scope checks via the MCP
- Skill rotsquatting and agent skill supply-chain notes appended to MCP-Security and Agentic-Threat-Landscape-2026
- Bug slop volume study and HackerOne Code of Conduct AI enforcement appended to Platform-Rules-2026

## 2026 Additions (auto-curated)
- [Origin IP and Cloud Takeover Skill](skills/origin-ip-takeover-skill.md) — operational workflow for dangling CNAME / origin IP discovery after recon
- Origin IP discovery and S3 takeover pipeline appended to Recon-Methodology
- Unauthenticated IDOR leading to account takeover patterns appended to Access-Control-Playbook
- MCP agent security lab (tool poisoning → IDOR chain) and checklist appended to MCP-Security
- KEV coverage update (454 CISA / 1449 VulnCheck / 1496 unique) appended to Nuclei-Templates
- Adaptive agentic recon pipelines (ReconNinja, Reconator, Outtake) appended to AI-Agentic-Workflows

## 2026 Additions (auto-curated)
- [Target Triage Skill](skills/target-triage-skill.md) — 30-minute go/no-go filter (scope + cheap gaps: DMARC, dangling CNAMEs, version leaks) before full recon
- 30-Minute Target Filter section appended to Recon-Methodology
- State of MCP Security 2026 audit (99 % no externalized auth, lethal trifecta) appended to MCP-Security
- CyberStrikeAI / AOF lessons appended to AI-Agentic-Workflows
- Nuclei 3.11.1 notes appended to Nuclei-Templates

## 2026 Additions (auto-curated)
- Nuclei Templates v10.5.5 year-end notes (302 new templates, 136 CVEs, precondition and third-party tag fixes) appended to Nuclei-Templates
- December 2026 MCP credential/auth failures (GHSA-wmqp-mjqx-wrvr git stderr leak, CVE-2026-157275 mcp-memory-service OAuth, FastMCP schema RCE) appended to MCP-Security
- ExtraHop AOF co-location with classic tools (ARTEX 551, CyberStrikeAI 176, Nmap/ffuf/Nuclei) appended to Agentic-Threat-Landscape-2026
- Adaptive recon pipelines (ReconNinja, Reconator, Outtake, Microsoft Perception) appended to AI-Agentic-Workflows
- 2026 platform validation and severity-required rules appended to Platform-Rules-2026
- [Nuclei HTTP Fuzzing Skill](skills/nuclei-http-fuzzing-skill.md) — operational workflow for condition-style HTTP fuzzing templates

## 2026 Additions (auto-curated)
- Year-end December 2026 MCP unauthenticated RCE wave (UI-TARS CVE-2026-81735 CVSS 10 KEV no npm fix, Pulumi CVE-2026-82515) appended to MCP-Security
- Two-account IDOR/BOLA method refinement appended to Access-Control-Playbook
- pathbreak-audit AWS IAM escalation CLI notes appended to Cloud-IAM-Playbook
- Immunefi high-ceiling ($5M–$10M) and bugbounty.fyi tracking notes appended to Web3-Smart-Contract-Playbook
- [MCP Year-End RCE Audit Skill](skills/mcp-year-end-rce-audit-skill.md) — operational checklist for late-Dec 2026 unauthenticated RCE/auth failures before connecting MCP servers
