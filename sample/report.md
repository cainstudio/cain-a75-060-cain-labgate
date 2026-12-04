# Research Toolchain Review

**SKU:** CAIN-A75-060  
**Development:** #60 Composable web-research toolchains  
**Product status:** DELIVERABLE  
**Engine:** `research_boundary` (`cain_a75_engines/researchtool/engine.py`)  
**Profile:** `research_toolchain_boundary`  
**Generated:** 2026-12-04T11:26:24Z UTC

## Result

VERIFIED: research-toolchain boundary decisions replayed in time order: exact allowlist, shell denial, strict host limits and the call limit, with executed only for ALLOW; 12/12 failure cases as expected

- **research_toolchain_boundary**: VERIFIED
- **honest_boundary_log**: SOUND
- **denied_call_that_ran**: UNSOUND
- **allowed_call_marked_denied**: UNSOUND
- **wrong_deny_reason**: UNSOUND
- **shell_executed_by_another_agent**: UNSOUND
- **counts_understate_denials**: UNSOUND
- **unknown_tool_allowed**: UNSOUND
- **call_after_the_limit**: UNSOUND
- **operator_is_an_agent**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the boundary call log. It does not call any tool, cannot see a call that was never logged, and does not prove the downstream fetcher enforced the decision. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
