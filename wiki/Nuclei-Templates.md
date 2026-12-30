---
title: Nuclei Templates
category: exploitation
tags:
- nuclei
- templates
- yaml
- scanning
order: 30
aliases:
- nuclei
---

# Nuclei Templates

Anatomy of a Nuclei template and three complete, self-contained examples. Always validate before use. See [[Recon-Methodology]] for target lists and [[Tooling-2026]] for the install command.

## Anatomy

```yaml
id: unique-template-id          # required, kebab-case
info:
  name: Human-readable name
  author: your-handle
  severity: info|low|medium|high|critical
  description: What it detects and why
  reference:
    - https://example.com/advisory
  tags: cve,exposure,takeover
  metadata:
    max-request: 1

http:                           # or dns:, tcp:, etc.
  - method: GET
    path:
      - "{{BaseURL}}/path"
    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: word
        words:
          - "indicator"
        part: body
    extractors:                 # optional
      - type: regex
        regex:
          - 'version["\s:]+([0-9.]+)'
```

Validate with:

```bash
nuclei -validate -t path/to/template.yaml
```

## Template 1 — CVE version + path matcher (example)

```yaml
id: example-apache-path-version
info:
  name: Example Apache Path and Version Indicator
  author: bug-bounty-wiki
  severity: info
  description: Detects a sample path and version string. Replace with real indicators after research.
  tags: cve,apache,example
  metadata:
    max-request: 1

http:
  - method: GET
    path:
      - "{{BaseURL}}/server-status"
    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200
      - type: word
        words:
          - "Apache Server Status"
          - "Server Version"
        condition: and
        part: body
    extractors:
      - type: regex
        name: version
        part: body
        regex:
          - 'Server Version: Apache/([0-9.]+)'
```

## Template 2 — Fuzzing template for API parameters

```yaml
id: example-api-param-fuzz
info:
  name: Example API Parameter Reflection Check
  author: bug-bounty-wiki
  severity: info
  description: Sends a canary value in common API parameters and checks for reflection. For authorized testing only.
  tags: api,fuzz,example
  metadata:
    max-request: 3

http:
  - method: GET
    path:
      - "{{BaseURL}}/api/v1/users?id={{fuzz}}"
      - "{{BaseURL}}/api/v1/search?q={{fuzz}}"
      - "{{BaseURL}}/api/v1/profile?user={{fuzz}}"
    payloads:
      fuzz:
        - "wiki-canary-12345"
    matchers:
      - type: word
        words:
          - "wiki-canary-12345"
        part: body
```

## Template 3 — Subdomain-takeover CNAME check

```yaml
id: example-subdomain-takeover-cname
info:
  name: Example Subdomain Takeover CNAME Indicator
  author: bug-bounty-wiki
  severity: info
  description: Looks for common unclaimed CNAME targets. Confirm with the provider before reporting.
  tags: takeover,dns,example
  metadata:
    max-request: 1

dns:
  - name: "{{FQDN}}"
    type: CNAME
    matchers-condition: or
    matchers:
      - type: word
        words:
          - "github.io"
          - "herokuapp.com"
          - "s3.amazonaws.com"
          - "azurewebsites.net"
        part: answer
```

These are teaching examples. Replace indicators with verified ones from advisories and re-run `nuclei -validate` before any scan.

Related pages: [[Recon-Methodology]], [[Tooling-2026]]

## HTTP Fuzzing Templates (additive 2026)

Nuclei supports rule-based fuzzing inside the HTTP request. Use for generic reflection or injection checks without prior knowledge of parameters. Always validate and respect rate limits.

```yaml
id: fuzz-reflection-xss
info:
  name: Basic Reflection Potential XSS Detection
  author: bug-bounty-wiki
  severity: info
  description: Teaching example only. Replace indicators and re-validate.
  tags: fuzz,xss,example

http:
  - method: GET
    path:
      - "{{BaseURL}}"
    payloads:
      reflection:
        - "6842'\"><9967"
    stop-at-first-match: true
    fuzzing:
      - part: query
        type: postfix
        mode: single
        fuzz:
          - "{{reflection}}"
    matchers-condition: and
    matchers:
      - type: word
        part: body
        words:
          - "{{reflection}}"
      - type: word
        part: header
        words:
          - "text/html"
```

Validate with `nuclei -validate -t template.yaml`. When to use: after you have a live host list and want low-noise reflection checks. Why it works: the fuzzing section injects payloads into query, header, or body according to the declared rules.

Source: https://nuclei.projectdiscovery.io/templating-guide/protocols/http/http-fuzzing/

Related: [[MCP-Security|MCP security]]

## Nuclei Templates v10.5.3 and Community Fuzzing (additive 2026)

projectdiscovery/nuclei-templates v10.5.3 (released 27 November 2026) expanded KEV coverage: 454 CISA KEV templates and 1449 VulnCheck KEV templates, with 407 covering both catalogs. Prefer the official templates for known vulnerabilities; use community collections only after review.

Community fuzzing templates (e.g., projectdiscovery/fuzzing-templates and reewardius/nuclei-fast-templates) supply rule-based injection templates for XSS, SQLi, SSRF, SSTI, LFI, and open redirects. Run them with rate limits after you already have a live host or URL list.

```bash
# Example: after katana or gau has produced URLs
nuclei -l live_urls.txt -tags fuzzing-req -dast -t /path/to/fuzzing-templates/ -rl 50 -c 20
```

Why it works: the fuzzing section of a template injects payloads according to declared parts (query, header, body) without requiring prior parameter knowledge. When to use: low-noise reflection or injection checks on an already-scoped live list. Always run `nuclei -validate` on any template you add or modify.

Sources:
- https://github.com/projectdiscovery/nuclei-templates/releases/tag/v10.5.3
- https://github.com/projectdiscovery/fuzzing-templates
- https://github.com/reewardius/nuclei-fast-templates

Related: [[Access-Control-Playbook|access control]]


## Related
- [[Platform-Rules-2026|platform rules]]



## Nuclei Templates v10.5.4 Highlights (additive 2026)

projectdiscovery/nuclei-templates v10.5.4 (released 4 December 2026) added 149 templates and 108 CVEs. Highlights include critical path traversal in WP Media WP Rocket (CVE-2026-125812), authentication bypass in VMware vCenter (CVE-2026-123903), and remote code execution in WordPress Core < 7.1.4 (CVE-2026-119977). Prefer official templates for KEV coverage; always re-validate community or custom templates before use.

```bash
# Update official templates and run high-severity KEV checks on a scoped list
nuclei -update-templates
nuclei -l live_hosts.txt -tags kev -severity critical,high -rl 20
```

Why it works: the release expands coverage of actively exploited vulnerabilities. When to use: after updating templates on a freshly enumerated live-host list that is confirmed in scope.

Source: https://github.com/projectdiscovery/nuclei-templates/releases/tag/v10.5.4

Related: [[Tooling-2026|tooling]]

## Condition-Based Templates (additive 2026)

Version-only checks miss cases where the vulnerable path is not web-accessible or a deny rule already protects the asset. Condition-based templates use `req-condition: true`, extractors, and DSL matchers to combine version ranges with status codes from multiple paths. See the full pattern and starter in [[Nuclei-Condition-Templates|condition templates]].

Why it works: it reports only when both the version is affected and the required condition is present, reducing false positives that platforms close. When to use: for new CVEs whose exploitability depends on a reachable path or configuration.

Sources:
- https://blog.cyberdesserts.com/write-nuclei-templates/

Related: [[Nuclei-Condition-Templates|condition templates]]


## Community Fast Fuzzing Collections (additive 2026)

reewardius/nuclei-fast-templates provides a curated set of nuclei templates optimized for both passive and active fuzzing. Typical pipeline:

```bash
# Passive
katana -u root.txt -ps -f qurl -o passive.txt && \
uro -i passive.txt -o dedupe.txt && \
nuclei -l dedupe.txt -tags fuzzing-req -dast -t nuclei-fast-templates/ -fuzz-param-frequency 10000

# Active
katana -u alive_http_services.txt -ct 3m -ef js,png,css,jpeg,jpg,woff2 -c 50 -p 50 -rl 300 -d 5 -iqp -o katana.txt && \
nuclei -l katana.txt -tags fuzzing-req -dast -t nuclei-fast-templates/ -fuzz-param-frequency 10000
```

Useful tags include `fuzzing-req`, `fuzzing-rce`, `fuzzing-redirect`, `fuzzing-xxe`, `cache`, `logs`, `backup`. Run cache/logs/backup templates separately because they increase scan time.

Why it works: high-frequency parameter fuzzing combined with katana/uro deduplication surfaces injection points that version-only templates miss, while the tag system lets you limit impact. When to use: after passive recon has produced a live URL list and you need targeted fuzzing inside program rate limits. Always validate hits with the seven-question gate; fuzzing templates are not proof.

Sources:
- https://github.com/reewardius/nuclei-fast-templates
- https://github.com/projectdiscovery/nuclei-templates

Related: [[Nuclei-Condition-Templates|condition templates]], [[Recon-Methodology|recon methodology]]



## KEV Coverage Update (additive December 2026)

Purpose: Keep the known-exploited surface current. ProjectDiscovery nuclei-templates now covers a large fraction of CISA and VulnCheck KEVs.

| Source | Templates | Command |
|--------|-----------|---------|
| CISA KEV | 454 | `nuclei -tags kev` |
| VulnCheck KEV | 1449 | `nuclei -tags vkev` |
| Both (unique) | 1496 | `nuclei -tags kev,vkev` |

Why it works: Actively exploited vulnerabilities remain the highest-signal starting point for many programs. When to use: After you have a live host list from recon, before broad dast/fuzzing runs. Prefer the official templates over third-party aggregators when the same CVE exists in both.

Pitfall: KEV templates still require the vulnerable software to be present and reachable; a hit is a candidate, not a confirmed finding. Always validate with the seven-question gate.

Sources:
- https://github.com/projectdiscovery/nuclei-templates (README KEV table, fetched Dec 2026)
- https://nuclei.projectdiscovery.io (official docs)


## Nuclei 3.11.1 Notes (additive 2026)

ProjectDiscovery released Nuclei 3.11.1 on 8 August 2026. The README continues to warn of breaking changes between releases. Templates remain in the separate nuclei-templates repository; a first run with update checks installs them into `~/nuclei-templates` if the directory is missing. Code templates require signing and the `-code` flag.

Why it works: knowing the current stable release and the separation of binary vs templates avoids version skew when validating custom or community templates. When to use: before any template scan or when writing new templates.

Sources:
- https://www.darknet.org.uk/2026/12/nuclei-template-vulnerability-scanner-projectdiscovery/

Related: [[Nuclei-Condition-Templates|condition templates]]


## Nuclei Templates v10.5.5 Year-End Notes (additive December 2026)

ProjectDiscovery published nuclei-templates v10.5.5 (year-end release). Highlights include 302 new templates and 136 new CVEs, 52 first-time contributions, and several reliability fixes: CVE-2020-36333 tagged intrusive; pre-condition guards added for FreeSWITCH and similar; 16 templates that contact fixed third-party hosts now tagged third-party (excludable with -etags); nine templates updated so every check in a follow-up matcher must succeed.

Why it works: the release improves signal on actively maintained templates and reduces false positives from missing preconditions. When to use: after updating templates (`nuclei -update-templates`) and before large scans; prefer official templates for CVE coverage.

Sources:
- https://newreleases.io/project/github/projectdiscovery/nuclei-templates/release/v10.5.5
- https://github.com/projectdiscovery/nuclei-templates

Related: [[Nuclei-Condition-Templates|condition templates]], [HTTP fuzzing skill](../skills/nuclei-http-fuzzing-skill.md)

<!-- backlinks:auto-start -->

## Backlinks

- [[access-control-playbook\|Access Control Playbook]]
- [[dorking-arsenal\|Dorking Arsenal]]
- [[home\|Home]]
- [[learning-path\|Learning Path]]
- [[nuclei-condition-templates\|Nuclei Condition Templates]]
- [[web3-smart-contract-playbook\|Web3 Smart Contract Playbook]]

<!-- backlinks:auto-end -->
