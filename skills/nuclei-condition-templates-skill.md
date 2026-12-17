# Nuclei Condition Templates Skill

## 1. When to use

Use this skill when writing or adapting a Nuclei template for a new CVE or bug class where version alone is insufficient (directory must be web-accessible, specific header required, configuration flag present, etc.). Especially useful after a public advisory lands and before the official template library includes a condition-aware check.

## 2. Prerequisites

- Nuclei v3.x installed (`nuclei -version`).
- A local lab or Docker environment that can reproduce the vulnerable and protected states.
- Advisory or write-up that lists the exact conditions and fixed version ranges.
- Familiarity with basic YAML and the Nuclei template schema.

## 3. Workflow (numbered, commands)

1. Extract the conditions from the advisory (version ranges, required path, expected protected response).
2. Create a new template from the starter pattern in [[Nuclei-Condition-Templates]]:
   ```bash
   cp wiki/Nuclei-Condition-Templates.md /tmp/starter-ref.txt   # or copy the YAML block
   # Edit into templates/my-cve.yaml
   ```
3. Validate syntax:
   ```bash
   nuclei -validate -t templates/my-cve.yaml
   ```
4. Test against lab instances (exposed, protected, missing path):
   ```bash
   nuclei -t templates/my-cve.yaml -u http://lab-exposed -debug
   nuclei -t templates/my-cve.yaml -u http://lab-protected -debug
   ```
5. Confirm each matcher name appears exactly once per intended case and that control requests prevent catch-all false positives.
6. Document the template with the advisory URL and the lab results before using on authorized targets.

## 4. Quality gate (measurable)

- `nuclei -validate` exits 0 with no errors.
- Lab produces one distinct named result for each intended case (exposed / protected / undetermined) and zero results for non-vulnerable versions.
- Control path never returns 200 on a correctly configured protected instance.
- Template uses only safe methods (GET/HEAD) and contains no exploit payloads.

## 5. Common pitfalls

- Version-only matchers that ignore the reachability condition.
- Forgetting `req-condition: true` so status codes are not numbered.
- High severity on a template that also reports protected sites.
- Testing only the happy path and missing catch-all false positives.
- Committing templates that have not been validated.

## 6. Sources

- https://blog.cyberdesserts.com/write-nuclei-templates/
- https://docs.projectdiscovery.io/templates/reference/matchers
- https://github.com/projectdiscovery/nuclei-templates
- https://wiki/Nuclei-Condition-Templates.md (internal)
