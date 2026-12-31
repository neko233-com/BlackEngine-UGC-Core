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

## Optional catalog and moderation data profile

Additive separate commitments for authoring and provider catalog metadata. Existing `be.ugc.manifest/1` content digest, `UgcRevisionReference`, `UgcPublicationReference` and their validation remain unchanged. This is not an implementation of publishing, moderation, server auth or commerce.

- `UgcCatalogMetadata`, `CatalogMetadataSha256`: reusable offline/local display title, optional summary, category ID, optional display locale label and public pseudonym. No provider required. 标题、描述、分类、显示语言和公开作者标识可本地复用；独立元数据摘要不改变内容身份。
- `UgcCatalogReference`, `CatalogReferenceSha256`, `CatalogMatchesMetadata`: exact provider/package/content revision+SHA, positive independent catalog revision, metadata SHA and *requested* visibility (Private, Unlisted, Public). A change in metadata or desired visibility yields a different catalog commitment even with unchanged content. 用户请求的可见性和独立目录版本不是实际访问权限。
- `UgcModerationReference`, `ModerationReferenceSha256`, `ModerationMatchesCatalog`: external claimed decision reference binding the provider, exact catalog commitment, opaque authority namespace/policy ID and positive policy revision, opaque decision ID and positive sequence, state Pending/Approved/Rejected/Removed, evidence digest. The same scope may structurally match in **every** state. Never use any reference, state, equality or hash alone to publish/authorize access, moderation approval, or commercial entitlement. 审核决定引用只绑定目录范围和证据摘要，不证明审核真实、授权或仍然有效。

### Display-text contract

Title is required (not empty or ASCII-space-only), bounded to 128 Unicode scalars and 512 UTF-8 bytes; summary may be empty, bounded to 2,048 scalars and 8,192 bytes. Scalar length checked before conversion to bytes, so copies remain bounded. Preserve exact UTF-8: no Unicode normalization, case folding, trimming or replacement; combining forms that render similarly can have distinct metadata identities. Reject C0 controls and DEL, except LF (U+000A) permitted in summary, C1 controls U+0080..U+009F, and BOM U+FEFF. Title rejects newline; canonical summary rejects CR/CRLF, not silently converted. A trusted authoring adapter may explicitly canonicalize user-entered line endings before creating a new commitment; never normalize already committed metadata. This is not a Unicode sanitizer, PII scanner, policy filter, HTML/markup escaping or grapheme count; consumer treats metadata as text, safely renders it, independently screens moderation and derives public author pseudonyms. Optional locale is lowercase ASCII shape subset: 2..8 letters then optional hyphen-separated 1..8 alphanumeric subtags, max35 chars; not complete BCP47 validation/canonicalization/fallback. Empty unspecified. Category and author use Core opaque ID profile (author optional), no personal data, credentials, contact info or payment identifiers.

### Canonical catalog commitments

All formulas are SHA-256 lowercase hex over literal ASCII bytes, LF separators and **no extra** final LF. Hex(title/summary) is lowercase hexadecimal of exact UTF-8 bytes, not codepoints. Empty optional fields are still present; separators remain. Decimal fields are minimal positive decimal. Visibility tokens are `private`, `unlisted`, `public`; state tokens `pending`, `approved`, `rejected`, `removed`. Unknown enum states, malformed digest/ID and nonpositive revisions/sequences refuse with empty commitment.

```text
be.ugc.catalog-metadata/1\n<hex(title)>\n<hex(summary)>\n<category>\n<locale>\n<author>
be.ugc.catalog-reference/1\n<provider>\n<remote-package>\n<content-revision>\n<content-sha256>\n<catalog-revision>\n<metadata-sha256>\n<requested-visibility>
be.ugc.moderation-reference/1\n<provider>\n<catalog-sha256>\n<authority>\n<policy-id>\n<policy-revision>\n<decision-id>\n<decision-sequence>\n<state>\n<evidence-sha256>
```

Trusted server/adapter separately verifies provider/ownership, approved authority and policy, authenticated evidence/signature, sequence/rollback/revocation/freshness, current moderation/visibility and actual read authorization before any listing or access. This pure data layer intentionally has no authority or visibility transition method; arbitrary callers may construct structurally valid references, and hashes do not authenticate them. Locale localization bundles, dependency graph, actual moderation appeals/reports/store and signed publication envelopes remain separate future contracts.

**Scoped added catalog group qualification:** official Wang 1.1.0 macOS ARM64 compiler SHA256 `c91f029a0c06ccb59a06b695a1cb67923c8db8f04a6536876f4df45727f9c72c`, CWANG=0, empty PATH, one worker. Exact additive source SHA256 `8093c5489b6e4094dd02491d366e1e75ee51b71c7c541128cc66a09cb0736b8d`, new test SHA256 `dc9265bada9b9e87dc61988003f8a5561e572c35157705d37c6c4fa255ea5b83`. Original Core source is an exact unchanged byte prefix (previous source SHA256 `c8d4b5389d008cf73f2652d791f79dbf5602cac0902a5cf4fe879d2f8b608d8f`), manifest/toolchain unchanged. Strict ownership check 37 functions/1 module, zero diagnostics. Only five new synthetic tests passed Source 5/5, WBC 5/5, native 5/5 (15 actual selected executions), zero failures/skips/unsupported. Independent UTF-8/ASCII commitments and control/locale/size refusal, distinct catalog revision/visibility, stale scope, all-state structural equality and malformed references tested. All four stderr empty, owned scratch removed. Previous manifest test group was not staged or rerun; its historical qualification remains separate. No real user data or payload, actual moderation/publishing/access/authorization, normalization, all-platform or independent installed consumer claim.

## Optional resolved UGC dependency graph profile 1

This is a pure exact **resolved content closure**. It neither resolves Wang Git package versions nor fetches UGC content, resolves semver ranges or authorizes providers. The caller independently resolves compatibility constraints and authenticated immutable publication references first. Existing content/catalog/moderation identities remain unchanged.

- `CreateResolvedDependencyGraphBuilder(maximumNodes, maximumEdges)` accepts an instance cap ≤65,536 nodes and ≤262,144 edges; at least one node, zero edges allowed. Allocations grow only with admitted metadata. Invalid instances refuse. 已解析内容依赖图，限制节点/边数且不按逻辑资源体量分配。
- `AddNode(UgcPublicationReference)`: canonical **ASCII provider then remote package** tuple order, one immutable selected revision/content per scope. Duplicate scope (including different revision or content) and out-of-order refuse. Same package ID under different providers remains distinct. Nodes are indexed by their canonical insertion position; caller retains its own node references. 一个命名空间和包标识只能选择一个精确内容版本。
- `AddDependency(dependent, dependency, kind)`: node declarations complete before first edge; both indices already in bounds, no self-edge. Strict ascending (dependent, dependency) numeric pair order, no duplicate pair even if kind differs. Required or SelectedOptional means the caller explicitly included the optional dependency in the resolved closure; unselected optional requirements are not present and no fetching or constraint solving is implied.
- `Seal(rootIndex)`: all nodes must be exactly reachable from the root following dependent-to-dependency edges, and acyclic. Iterative adjacency lists and traversal O(V+E), no unstable Map iteration or recursion. Kahn dependency-first activation means every dependency precedes its consumer; initial ready nodes in ascending index and reverse adjacency visited in deterministic constructed order. Not necessarily lexicographically smallest topological order. `ActivationIndex(position)` returns the caller's canonical node index, or -1 before seal/out of range. `GraphSha256` remains empty until seal. Refused seal publishes no partial order/digest; if graph is cyclic, restart with corrected graph. A disconnected graph may still accept additional sorted edges until valid. 单一根的完整依赖闭包检查、环检测和确定性激活顺序；不做任意版本选择或网络访问。
- Ordinary false has no state effects. Single-owner, no concurrent mutation. Commit of multi-list updates uses private mutation guard: caught panic interrupting owner mutation leaves it inadmissible, not partially reusable. No recovery guarantee for allocation failure or arbitrary concurrent mutation. Hard bounds are graph metadata limits, not claims about TB size or selected files.

Canonical profile: lowercase SHA-256 over ASCII/LF, no trailing newline except the initial domain separator. Identifiers/digests use Core profile. Numeric index/count/revision decimal minimal nonnegative (revision positive). All records have exact tab-separated fields and no newline terminator. Capacity choices do not affect the graph identity. The graph commitment includes exact immutable content references, selected edge kind and root, independent of the content manifest and catalog digests.

```text
D0 = SHA256("be.ugc.dependency-graph/1\n")
Dnext = SHA256("be.ugc.dependency-step/1\n" + Dprevious + "\n" + record)
N\t<provider>\t<remote-package>\t<content-revision>\t<content-sha256>
E\t<dependent-node-index>\t<dependency-node-index>\t<required|selected-optional>
Z\t<root-index>\t<node-count>\t<edge-count>
```

**Scoped added resolved-graph qualification:** official Wang 1.1.0 macOS ARM64 compiler SHA256 `c91f029a0c06ccb59a06b695a1cb67923c8db8f04a6536876f4df45727f9c72c`, CWANG=0, empty PATH, one worker. Exact additive source SHA256 `2d06c9eab2ebd9f31368f36aa24a42e449a293b7050a2bbea713d151eefe9837`, new test SHA256 `edb80f474133de126ea093ca128682b3b4db1b2bba3d6ce7130f2ed0a6ac41f9`; prior source SHA256 `8093c5489b6e4094dd02491d366e1e75ee51b71c7c541128cc66a09cb0736b8d` exact unchanged prefix, manifests unchanged. Strict ownership 51 functions/1 module, zero diagnostics. Only six new tiny deterministic metadata cases passed Source 6/6, WBC 6/6, native 6/6 (18 actual executions, zero failed/skipped/unsupported); two external private mutation and default constructor strict checks refused with `E_PRIVATE_FIELD_SCOPE`. Independent golden graph SHA256 `3be04ebdaed7c717221b0be82134a16345170885e0aac7eec5702090308ce7a8`, cycle/root closure, tiny quotas, duplicate scope/edge, dependency order, optional selection and independent revision binding exercised. A separate design-level oracle compared all 16,384 four-node directed edge-subset/root combinations (316 valid resolved closures) against independent DFS reach/cycle classification and checked dependency-first ordering; this is not Wang execution. Mutation interruption guard reviewed statically only; allocation panic not injected. All six command stderr empty, owned scratch removed. Prior manifest/catalog tests not staged or rerun. No actual version resolution, signature/authority, network, real user data, giant payload, installed-consumer or other-target claim.
