---
name: blackengine-ugc-core
description: Build and validate data-only BlackEngine UGC manifests and immutable revision references with bounded checked chunks. Never access user files or online providers implicitly.
---

Read README.md and AGENTS.md first. Use the exact qualified Wang 1.1.0 target receipt with CWANG=0. Keep Core independent of Local, Network, Commerce and engine runtime.

For a new manifest, validate logical canonical portable relative paths, supply them in segment-first order, begin an asset with its logical length, hash each actual caller-owned bounded chunk, append its descriptor, end once complete, then seal. Never trust descriptor acceptance as payload evidence, and never trust a content/revision equality match as identity/permission/approval. Reject unknown schemas; recover or restart the builder from the trusted adapter journal rather than relaxing canonical order.

For changes, use a tiny synthetic fixture, independent golden digest, and negative cases with no effect. Run affected source, WBC and native tests on one qualified target first. Record actual scope and compiler provenance, and separate future platform/network/local/commerce functionality. Do not allocate multi-GiB files to test logical sizes. Clean only disposable outputs you own. No actual uploads, network accounts, transactions, untrusted code execution, secrets or user assets.
