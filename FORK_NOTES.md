# FORK_NOTES — info2511/iact

Fork date (UTC): 2026-06-09
Forked from: floatboatai/iact
Default branch: main
Upstream HEAD at fork: e76ffd6a2bff825d4a94f0828efb2aa026d126e9
Expected upstream HEAD (verified by chat-Claude via ls-remote, 2026-06-09): e76ffd6a2bff825d4a94f0828efb2aa026d126e9
Commit identity: Adrian J. Liu <242730805+info2511@users.noreply.github.com>

## What IACT is
IACT = Inline Action-Clicked Text. An open Markdown extension developed alongside Floatboat
that lets AI-generated output embed functional buttons and clickable links inline in natural
language. It is the interaction-SURFACE primitive that pairs with the Selfware trust layer.

## Why this fork exists (Permeo 深度二 / 立标准 line)
Surface-layer counterpart to the trust-layer work in info2511/selfware.md.
verify-claim (selfware.md, branch permeo/verify-claim) emits a structured JSON verdict
(unverified / require_attestation / standard-mapping / attestor). IACT is the candidate
rendering layer that turns that verdict into a reader-visible, clickable legibility surface:
view source, view standard mapping, view attestor, request attestation.

## Posture
- main: kept as a clean mirror of upstream. No commits on it.
- permeo/base: this branch — study + notes base, mirrors the selfware.md fork pattern.
- NO pull request opened upstream. Upstreaming is a PO (Jin) decision.
- Wiring verify-claim verdicts into IACT rendering is a separate product-window / PO decision,
  NOT done in this fork.

## Sibling fork
info2511/selfware.md (trust layer):
  permeo/base 8d1402a ; permeo/verify-claim 64b868f ; main pinned to upstream 4c4fddd.
