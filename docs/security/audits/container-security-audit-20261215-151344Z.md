# Local pipeline and security audit

## Metadata

- UTC: 20261215-151344Z
- Repository: diarraibrahimajr
- Branch: `main`; audited commit: `d6953ec186b22a4398696b2173c483a580db853e`
- Scanner: Trivy 0.76.2, database refreshed December 15, 2026.
- Mode: STANDARD, adapted to non-container repositories.

## Scope and container profile

Local existing workflow equivalents and source/dependency scans. No Dockerfile in this repository; image build, runtime user, ports and base-image scan: not applicable. Production host, KEV and EPSS: Not checked. No deployment, push or external service writes.

## Changes and triage

Pinned all four existing Pages actions to resolved full commit SHAs within their existing major version; disabled checkout credential persistence.

Files:  .github/workflows/static.yml. No suppression or waiver added. Dependency findings with compatible fixes were ACTION NOW; dependency-example locks in installed tooling are NOT APPLICABLE WITH EVIDENCE to application runtime.

## Verification and before/after

Source Trivy: 0 vulnerabilities, secrets or misconfigurations. Actionlint PASS. Zizmor initially 4 high unpinned-action findings and 1 medium credential persistence finding; final PASS with 0 findings. Gitleaks all 14 commits PASS. Pure static site: no dependency build or Dockerfile. Pages publication not executed.

## Commands

```text
trivy fs --scanners vuln,secret,misconfig --format json --output /private/tmp/<repo>-baseline.json .
trivy fs --skip-dirs node_modules,.expo,ios/Pods,build --scanners vuln,secret,misconfig --format json --output /private/tmp/<repo>-clean.json .
actionlint
uvx zizmor@1.30.1 --format=json-v1 .
Gitleaks pinned workflow image, git --log-opts=--all --redact=100
```

Package checks use Node 26.13.1 and pnpm 12.16.1. Full raw reports remain outside Git; secret values are never persisted here.

## Remaining risks

Passing source scanners does not establish application or production-host security. No new tests were added. Existing unrelated failures above remain explicit. Build artifacts are excluded from commits.

## References

- https://pnpm.io/settings/dependency-resolution (Context7)
- https://github.com/aquasecurity/trivy/blob/main/docs/guide/target/filesystem.md (Context7)
- https://docs.zizmor.sh/audits/#unpinned-uses
- https://docs.zizmor.sh/audits/#artipacked

## Conventional Commit

`fix(security): remediate local pipeline security findings` (patches) or `docs(security): record local pipeline audit` (report only).
