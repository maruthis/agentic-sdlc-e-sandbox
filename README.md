# agentic-sdlc E sandbox

Public sandbox for the agentic-sdlc Workstream E trust-chain tests:
- E02: GitHub OIDC workload identity;
- E03: artifact attestations;
- E06: protected merge gates.

The app is a toy. Nothing here is production code.

| Workflow | What it does |
|---|---|
| `ci.yml` | The required `test` check |
| `gate.yml` | The required `sdlc-gate` status (see below) |
| `release.yml` | On `main`, builds a source tarball and signs it with a GitHub artifact attestation (Sigstore) |
| `oidc-export.yml` | Requests an OIDC token for a custom audience, encrypts it with `.github/oidc-export.pub.pem`, and uploads only the ciphertext for an offline verifier |

**How `sdlc-gate` works:**
- It always runs the base branch's gate code, triggered by `pull_request_target`, `issue_comment` and `workflow_run`.
- It passes only when `test` succeeded on the PR head, reported by GitHub Actions, and an allow-listed maintainer commented `APPROVE <head sha>`.
- A new commit makes an earlier approval stale.

Branch-only change for the E03 untrusted-ref attestation test.
