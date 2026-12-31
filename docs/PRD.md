# Product requirements

## Existing product

A generated static catalog documents public projects and upstream recognition.
Python scripts build the site and collect public dependency attribution.
GitHub Actions deploys the generated `site/` directory to GitHub Pages.

## Project catalog additions

- FR-010: Document Selenium MCP. (Sources: CR-20261104-1541, CR-20261104-1622; D-20261104-1541, D-20261104-1546, D-20261104-1623)
  Add the released Selenium MCP project to the catalog with a project guide,
  use case, Rust setup information, and upstream recognition record. Describe
  Taylor's local browser testing MCP server and reported low idle memory use.

- FR-011: Publish the Athena Loop update. (Sources: CR-20261230-1724; D-20261230-1724)
  Publish the approved Why, How, and What copy and Claude Plugin Directory link
  in the existing Athena guide. Identify Athena Loop as an agent framework,
  preserve its project URL, and verify that it has one live catalog entry.

## Security and lint remediation

- FR-001: HTTPS fetching. (Sources: CR-20261020-1231; D-20261020-1231)
  Restrict requests and redirects to HTTPS URLs with a host. Reject unsafe URLs
  before cache access or network use.
- FR-002: Harden XML. (Sources: CR-20261020-1231; D-20261020-1231)
  Parse downloaded and source Maven XML with entity protection. Declare and
  document the required parser dependency.
- FR-003: Correct lint. (Sources: CR-20261020-1231; D-20261020-1231)
  Resolve reported Python, YAML, and Markdown findings and provide browser
  ESLint configuration while preserving rendered site content.
- FR-004: Verify fixes. (Sources: CR-20261020-1231; D-20261020-1231)
  Check unsafe URL and XML rejection, normal Maven parsing, site rendering,
  and the requested security and lint scans.

## Backlog

- Shipped: `20261230-athena-loop`, implementing FR-011.
  Sources: CR-20261230-1724; D-20261230-1724.
  Evidence: Pages run 52878536481 and `https://taylorparsons.github.io/projects/athena-skill.html`.

- Shipped: `20261104-selenium-mcp`, implementing FR-010 with Taylor's Rust project.
  Sources: CR-20261104-1541, CR-20261104-1622; D-20261104-1541, D-20261104-1546, D-20261104-1623. Evidence: `scripts/build.py`, `data/credits/overview.json`, and the generated Rust project guide.
- Shipped: `20261020-publish`, implementing FR-008 and FR-009.
  Sources: CR-20261020-1312; D-20261020-1313; D-20261020-1331.
  Evidence: PR #1 merge df12c6b and Pages run 39492784638; feature notes.
- Shipped: `20261020-git-hardening`, implementing FR-005 through FR-007.
  Sources: CR-20261020-1242; D-20261020-1242. Evidence: feature session notes and
  `.github/main-protection.json`. Weekly update configuration merged in PR #1.
- Shipped: `20261020-security-lint`, implementing FR-001 through FR-004.
  Sources: CR-20261020-1231; D-20261020-1231. Evidence:
  `tests/test_collect_credits.py` and PR #1 merge df12c6b.

## Execution plan

1. Record the supplied scan report and remediation scope through Owl.
2. Harden collector networking and XML parsing; fix syntax and lint findings.
3. Add targeted security regression tests and ESLint configuration.
4. Run Bandit, Ruff, ESLint, yamllint, markdownlint, and the site build.
5. Record evidence and create the local traceable commit.

## Git workflow hardening

- FR-005: Protect main. (Sources: CR-20261020-1242; D-20261020-1242)
  Require pull requests, block force pushes and deletion, and apply protection
  to administrators. Require zero approvals so the owner can merge alone.
  Do not require the existing deployment job as a pull request status check.
- FR-006: Enable updates. (Sources: CR-20261020-1242; D-20261020-1242)
  Enable GitHub vulnerability alerts and Dependabot security updates. Prepare
  weekly version updates for GitHub Actions and root Python requirements.
- FR-007: Verify settings. (Sources: CR-20261020-1242; D-20261020-1242)
  Read back applied settings, validate YAML and JSON, and document the PR
  workflow. Keep local configuration activation distinct from live settings.

## Publication

- FR-008: Publish changes. (Sources: CR-20261020-1312; D-20261020-1313)
  Push the reviewed changes through a branch and PR into protected main,
  preserving implementation commits. Exclude Finder metadata from versioning.
- FR-009: Verify release. (Sources: CR-20261020-1312; D-20261020-1331)
  Confirm remote main, synchronize local main, and check Pages deployment and
  the published homepage. Use Actions as the Pages publishing source so legacy
  root builds do not replace the generated artifact. Record release evidence.
