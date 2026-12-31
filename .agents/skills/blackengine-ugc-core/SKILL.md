---
name: blackengine-ugc-core
description: Build and validate data-only BlackEngine UGC manifests and immutable revision references with bounded checked chunks. Never access user files or online providers implicitly.
---

Read README.md and AGENTS.md first. Use the exact qualified Wang 1.1.0 target receipt with CWANG=0. Keep Core independent of Local, Network, Commerce and engine runtime.

For a new manifest, validate logical canonical portable relative paths, supply them in segment-first order, begin an asset with its logical length, hash each actual caller-owned bounded chunk, append its descriptor, end once complete, then seal. Never trust descriptor acceptance as payload evidence, and never trust a content/revision equality match as identity/permission/approval. Reject unknown schemas; recover or restart the builder from the trusted adapter journal rather than relaxing canonical order.

For changes, use a tiny synthetic fixture, independent golden digest, and negative cases with no effect. Run affected source, WBC and native tests on one qualified target first. Record actual scope and compiler provenance, and separate future platform/network/local/commerce functionality. Do not allocate multi-GiB files to test logical sizes. Clean only disposable outputs you own. No actual uploads, network accounts, transactions, untrusted code execution, secrets or user assets.

For catalog data, use bounded exact UTF-8 CatalogMetadataSha256 and independent CatalogReferenceSha256; keep content manifest identity unchanged. Create moderation reference only as a claim of exact external decision scope, with its separate commitment. Always verify metadata/visibility changes invalidate old decision scope; never treat Approved, successful equality, author IDs or hashes as authority, never process actual personal data. Server/provider owns actual authorization, moderation policy, evidence verification and stale decision refusal. Render display metadata as text; no implicit normalization of committed bytes.

For a resolved dependency graph, externally authenticate/version-resolve exact publications first, then feed unique provider/package scopes in strict ASCII tuple order. Add selected required/optional edges after all nodes with strict numeric pair order, seal the intended root, and use ActivationIndex to map dependency-first order to caller-owned nodes. Graph SHA commits exact revisions, edges and root, not capacity. Never infer authorization, fetch, version compatibility or serving ability from graph acceptance. Refused cycle requires corrected builder; unconnected roots can be completed with allowed additional sorted edges. Test tiny quotas, wrong scope/edge, cycles, disconnection and deterministic digest.
