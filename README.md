# BlackEngine-UGC-Core

A data-only foundation for user-created levels, skins, replays and resource packs. Core is an independently versioned Wang module and does not require a BlackEngine runtime import, providers, online account, file system, network or commerce. The associated BlackEngine compatibility declaration is >=0.5.0; the stable Wang requirement is 1.1.0, CWANG=0. Use exact qualified target/compiler receipts when consuming it; declaration sidecars alone do not prove qualification.

**Scoped pure-data qualification:** official Wang 1.1.0 macOS ARM64 compiler SHA256 `c91f029a0c06ccb59a06b695a1cb67923c8db8f04a6536876f4df45727f9c72c`, CWANG=0, empty PATH, one test worker; exact `src/UgcCore.wang` SHA256 `c8d4b5389d008cf73f2652d791f79dbf5602cac0902a5cf4fe879d2f8b608d8f`, exact `tests/UgcCore.test.wang` SHA256 `c9fdcd0b289c00db82be361fff588b202bee66b043433cedb2ec60765707b38a`. Strict check 25 functions/1 module, zero diagnostics. Source 5/5, WBC 5/5, native 5/5: 15 actual selected executions, zero failures, skips or unsupported. A 2,049-descriptor sequence crossed 2^31 at offset 2,148,532,224 without allocating asset bytes. External mutation, explicit private construction and default construction each returned `E_PRIVATE_FIELD_SCOPE` (three independent negative strict checks). An isolated exact-file project was used, not an independent installed-consumer or all-platform test. No real user data, files, network, commerce, physical device or throughput claim. Owned temporary output was removed. See PLAN.md. Existing BlackEngine AssetLibrary remains the content-addressed asset store, not a competing store in this project.

## API / 接口

- `UgcRevisionReference`: local opaque package identifier, optional public pseudonymous author identifier, positive revision and SHA-256 manifest digest. 本地标识、可选公开作者标识、版本和内容摘要；本地与云端身份分离。
- `UgcPublicationReference`: opaque provider namespace + remote ID, positive revision and digest. `MatchesRevisionContent` compares only revision and digest, **not** author/account identity, local-to-remote mapping or authority; provider must verify mapping. 仅验证版本和内容匹配，不能充当身份或授权凭证。
- `ContentManifestBuilder`: begin one asset, append canonical fixed-size chunk descriptors, end, seal. `ContentSha256` stays empty until seal; each false result has no state effect. Use the validated factory; default/uninitialized owner state cannot admit descriptors or finalize. The builder's mutable fields are private. 严格按顺序流式录入清单，失败不修改状态。不是物理文件/网络操作。
- `VerifyChunkBytes`: explicitly verify a caller-owned, non-concurrently-mutated actual chunk (1 B to 1 MiB) and exact length. Descriptor admission itself does not verify content. 实际载荷单独逐块校验；不能只信描述符。
- `IsPortableAssetPath` / `IsOpaqueIdentifier` / `IsSha256Digest`: closed canonical profile. 路径采用可移植的小写 ASCII 逻辑路径；展示名称与本地文件名由适配器单独处理。

## Manifest profile 1

All hash inputs are exact ASCII bytes with no BOM, no CRLF replacement, no trailing newline except the explicit domain separator below. Identifiers use 1..128 ASCII lower-case alphanumeric/period/underscore/hyphen, with alphanumeric first and last bytes. These are logical IDs, not paths, emails or credentials; callers must supply opaque non-personal values.

Asset paths are 1..240 lower ASCII chars, relative slash-separated segments (1..120 chars, at most 16); allowed letters/digits/dot/hyphen/underscore, no leading or trailing dots, no Windows CON/PRN/AUX/NUL/COM1..9/LPT1..9 stem. Reject duplicate paths, path/file collisions and out-of-order input. Sort by bytes with end of path before slash, and slash before all other permitted bytes. Paths are logical only, never a substitute for safe extraction. Unicode display labels are intentionally outside this profile.

Asset count <=1,000,000; sum of declared asset bytes <=8 TiB (8,796,093,022,208), signed int64, no reservation or allocation proportional to those limits. An empty asset has no chunk; an empty package is refused. Every nonterminal chunk must be exactly 1,048,576 bytes; final chunk is the remaining positive bytes. Offsets are contiguous, zero-based per asset. Lowercase raw SHA-256 chunk checksum is required. Builder stores only one active path, last completed path and rolling fixed-size digest/counters. Feed descriptor metadata in sorted order from a bounded adapter.

Independent interoperability recipe, `SHA256` returns lowercase hex:

```text
D0 = SHA256("be.ugc.manifest/1\n")
Dnext = SHA256("be.ugc.step/1\n" + Dprevious + "\n" + record)
A\t<path>\t<decimal-byte-count>
C\t<decimal-asset-offset>\t<decimal-chunk-bytes>\t<sha256>
E
Z\t<decimal-asset-count>\t<decimal-total-bytes>
```

Decimal values have no sign or leading zero other than zero itself. Each record starts with its ASCII type, tab-separated fields shown, no newline terminator. Replay asset begin then zero/more chunks then end; finalize once with Z. For bytes `abc` at `assets/demo.bin` and an empty `manifest.txt` the expected root is `ecfb9e45c1a2b654296b90728d4695bd450887e542e3934af8d5fb5e3b27bd10`. This domain-separated manifest commitment is not the SHA-256 of a concatenated file, and does not replace AssetLibrary's whole-file byte checksum.

## Independent optional modules

- **Core**: this reusable content/revision data and validation only. No mandatory adapters.
- **Local**: atomic import/export, revision snapshots, bounded parsers, source asset/GUID mapping and existing AssetLibrary CAS integration. No networking required.
- **Network**: independently optional transport/catalog/upload/download/distribution, authenticated namespace/owner mapping and moderation/reporting/appeal. Depends Core; local persistence adapter is optional. Server revalidates allowed types, byte integrity and decoded quotas, rebuilds or sandbox-processes validated data; no raw executable or trusted binary bundle uploads.
- **Commerce**: independently optional catalog, verified entitlements, revocation and scoped receipt/idempotence contracts; depends Core, optional Network/BlackEngine-Shop and platform SDK adapters. No processing of money by Core, offline loading requires no commerce.
- **Editor** (optional future): Core + Local for authoring and preview; Network/Commerce only when explicitly configured.

Inspiration for boundaries, not copied code: [Microsoft .NET dependency guidance](https://learn.microsoft.com/en-gb/dotnet/standard/library-guidance/dependencies), [Unity Addressables catalog hash API](https://docs.unity3d.com/ja/Packages/com.unity.addressables%401.20/api/UnityEngine.AddressableAssets.Addressables.LoadContentCatalogAsync.html), [Unity UGC integrity guidance](https://docs.unity.com/en-us/engine/6000.5/manual/assets-and-media/assets-managing-runtime/assetbundles-section/asset-bundles-integrity), [Unity access control](https://docs.unity.com/en-us/services/access-control). Existing engine: [AssetLibrary](https://github.com/neko233-com/BlackEngine/blob/main/docs/asset-library.md), [asset manager](https://github.com/neko233-com/BlackEngine/blob/main/docs/asset-manager.md).
