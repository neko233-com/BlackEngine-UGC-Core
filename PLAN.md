# UGC ecosystem plan

## This core candidate

- [x] Design a separately optional dependency DAG without touching the language or duplicating AssetLibrary/CAS.
- [x] Implement schema-versioned manifest commitments, opaque local/public/remote references, portable paths, fixed chunk descriptors, logical multi-TiB budgets and explicit actual-byte verification.
- [x] Write small affected test cases with independent ASCII golden oracle; include exact invalid/rollback, portable path aliases, file-directory collisions, tampering and descriptor-only large bounds including a 2,049-descriptor sequence crossing signed 32-bit offset with no allocated payload. Test code is not execution evidence.
- [x] Qualified Wang 1.1.0 macOS ARM64 strict/source/WBC/native entrypoints; 5/5 each, and three actual private-state mutation/explicit and default construction compile refusals. Source/compiler/target evidence in README; independent installed-consumer and other targets remain separate.
- [x] Independent source review verified all 16 R4 file SHA256 values and constructor guards before actual scoped execution. Maintainer publication review remains separate.
- [ ] Bounded canonical manifest envelope codec/parser with malformed/duplicate field refusal, streaming callback/quota, canonical binary or defined UTF-8 wire profile; separately version and test cross-target interoperability. Current core operates on descriptors, not a wire parser.
- [x] Add independent pure catalog display metadata and exact catalog/claimed moderation references with requested visibility, separate catalog revision, bounded UTF-8 commitment and stale-scope checks; five tiny synthetic tests. No public listing/access/approval or authority. Actual new group only on official Wang 1.1.0 Mac ARM64: strict37/1/0 and five each Source/WBC/native (15 passes, no failed/skipped/unsupported), exact old source prefix unchanged, previous group not rerun. No authority or installed/other-target claim.
- [x] Add pure resolved exact UGC dependency closure: canonical unique scope/revision nodes, sorted required/selected-optional edges, bounded iterative root reachability/cycle verifier and deterministic dependency-first activation order/digest; six tiny tests and two private-state/default-construction negatives. Actual exact new group Mac ARM64 Wang1.1.0 strict51/1/0; six each Source/WBC/native (18 passes, no failed/skipped/unsupported) and two E_PRIVATE_FIELD_SCOPE negative checks. Prior source exact prefix, prior groups not rerun. Independent design-level 16,384 graph combinations against DFS, not Wang execution; allocation-panic guard static only.
- [x] Add exact sealed resolved-graph incremental dependency impact plan, reverse transitive dependents, deterministic filtered activation/deactivation indices and bound exact graph digest. Actual exact five tiny tests each Source/WBC/native and two E_PRIVATE_FIELD_SCOPE on official Wang1.1.0 Mac ARM64, strict58/1/0, old source exact prefix and previous groups not rerun. Independent 5,056 impact model queries separate, not Wang runtime. No actual cache mutation/resolver/authority.
- [ ] Signed publication envelope, unresolved version/engine compatibility requirements and authoritative resolution, provenance, verified server moderation decisions, signatures/key rotation, localized metadata bundles and actual policy enforcement in separate adapters, not in Core hash.

## Optional Local

- [ ] Separate `BlackEngine-UGC-Local` depends Core only plus explicit existing AssetLibrary adapter. Reuse asset IDs/GUIDs, whole-file SHA and CAS; bounded extraction, symlink/reparse-point boundaries, per-user local quotas, atomic transaction/rollback, crash recovery, index migration, immutable revisions, dependency lock graph and offline preview/import/export.
- [ ] Test tiny package writes and interrupted commit / path escapes / duplicate IDs / tampered bytes. No giant files or real user assets.

## Optional Network

- [ ] Separate `BlackEngine-UGC-Network` depends Core only; optional Local adapter. Authenticated provider-scoped upload sessions; resumable idempotent chunks; bounded in-flight concurrency, timeouts/cancel, retry and backpressure. Bind manifest commitments, exact payload SHA, provider namespace, package ID, authenticated principal, revision and server ownership. Server-side quotas, revalidation, typed data schema, decompression limits, safe build, signing and moderation gates; do not distribute arbitrary executable or raw binary engine bundles. Catalog/subscribe/version/dependency query, delta cache, download verification, tombstones/revocation, audit, reports and appeals; protect private drafts and public pseudonyms, minimize telemetry. No provider or CDN assumption in APIs.
- [ ] Test loopback/mock transport, isolated synthetic content, fake authorization, lost chunks, duplicate conflicting chunks, interrupted/resumed commit, expired token, replay, revoked references, malformed package, report state. Real upload requires explicit relevant authority.

## Optional Commerce

- [ ] Separate `BlackEngine-UGC-Commerce` depends Core only; optional network/platform SDK/Shop adapter. Provider-scoped catalog/product references and independent entitlement/receipt/revocation protocols with idempotent verified server authority. Keep sale, price/currency/tax/payout, real account binding, refunds and platform policy out of the data layer. No transaction in tests; use fake signed/unsigned/untrusted fixtures.
- [ ] Licensing/creator rights and revenue sharing as application/provider policy; no appearance of real payment support until actual reviewed integration.

## Optional Editor and engine integration

- [ ] Core + Local editor tools, CLI/agent schema discovery and structured diagnostics, sandbox validator and preview, optional network/catalog and commerce adapters. Include sample levels, skins, replay and resource pack schemas; define dependency closure and download-before-activation without mandatory online services. Integration uses existing BlackEngine engine asset manager, never mutates untrusted live game state before validation.
- [ ] Per-module version manifests, independent tags, exact dependency locks, English PR templates and agent skills, separate actual qualification evidence. Avoid new domain-specific Wang features.
