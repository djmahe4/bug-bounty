---
title: Nuclei Condition Templates
category: exploitation
tags:
- nuclei
- templates
- yaml
- conditions
- cve
order: 28
---

# Nuclei Condition Templates

Purpose: Show how to write Nuclei templates that check the actual conditions a vulnerability needs (not only a version string). This reduces false positives and surfaces higher-confidence findings that programs accept. The pattern is taken from public 2026 guidance and lab-tested examples.

## Why conditions beat version-only checks

A version number tells you what to patch. It does not tell you whether the vulnerable code path is reachable, whether a required directory is web-accessible, or whether a deny rule already protects the asset. Condition-based templates combine version extraction with status-code or body checks across multiple requests.

Nuclei supports this with `req-condition: true` (numbers responses so matchers can reference `status_code_3`), YAML anchors for reuse, and DSL matchers that combine several facts.

## Starter template pattern

```yaml
id: product-cve-yyyy-nnnnn

info:
  name: Product - Condition Check (CVE-YYYY-NNNNN)
  author: you
  severity: info
  description: |
    Checks affected version ranges and the specific condition the flaw requires.
  tags: cve,passive

http:
  - method: GET
    req-condition: true
    path:
      - "{{BaseURL}}/version-source-1"
      - "{{BaseURL}}/version-source-2"
      - "{{BaseURL}}/required-condition-path/"
      - "{{BaseURL}}/required-condition-path/control-file.txt"

    extractors:
      - type: regex
        name: found_version
        internal: true
        part: body
        group: 1
        regex:
          - 'version ([0-9]+\.[0-9]+\.[0-9]+)'

    matchers-condition: or
    matchers:
      - type: dsl
        name: exposed
        condition: and
        dsl:
          - &affected >-
            compare_versions(found_version, '>= 2.0.0', '< 2.0.9')
          - "status_code_3 == 200 && status_code_4 != 200"
      - type: dsl
        name: protected
        condition: and
        dsl:
          - *affected
          - "status_code_3 == 403 && status_code_4 == 403"
```

Validate before use:

```bash
nuclei -validate -t condition-template.yaml
```

## Workflow

1. Read the advisory and identify the exact conditions (version ranges per branch, required path, expected status when protected).
2. Copy the starter and fill the four paths and the version ranges.
3. Add a control request that a real protected path never answers with 200.
4. Name every possible result (exposed, protected, undetermined).
5. Run `nuclei -validate` then test against a local lab that implements each case.
6. Only then use against authorized targets. Prefer info/low severity when any result can mean “safe”.

## Pitfalls

- Templates that only check version still fire on patched or non-vulnerable configurations.
- Missing control requests cause false positives on catch-all servers.
- Using high severity when the template can also report protected sites.
- Running unsigned `code` protocol templates (Nuclei blocks them by default).
- Forgetting that one severity applies to every matcher; use matcher names to distinguish results.

## Sources

- https://blog.cyberdesserts.com/write-nuclei-templates/
- https://docs.projectdiscovery.io/templates/introduction
- https://github.com/projectdiscovery/nuclei-templates (v10.5.4 and later)

Related: [[Nuclei-Templates|Nuclei templates]], [[Tooling-2026|tooling]], [[Validation-Skill|validation]]


Related: [HTTP fuzzing skill](../skills/nuclei-http-fuzzing-skill.md)

<!-- backlinks:auto-start -->

## Backlinks

- [[nuclei-templates\|Nuclei Templates]]
- [[tooling-2026\|Tooling 2026]]

<!-- backlinks:auto-end -->
