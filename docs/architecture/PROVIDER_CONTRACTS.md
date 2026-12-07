# Provider contracts — native first
Status: approved direction; concrete shapes require spike and ADR approval.

## Boundary
Common resource envelope: source-scoped opaque external ID, parent ID, display name, kind, capabilities, versioned namespaced metadata. Unity assigns internal UUIDs; never infer identity from display name alone. Native identity may be uncertain after recreation: preserve metadata but mark stale, require reconciliation. No cross-project identity reuse. Providers own native configuration, authentication, discovery, types and query semantics; core owns policies and persistence. No driver types in public DTOs.

## Capability contracts
- Discovery: bounded child pages; distinguish complete, partial, denied and failed discovery. S3 prefixes are virtual, keys are exact strings, not filesystem paths.
- Relational: columns, native types, nullability, keys and ordered row values; no assumed primary key. SQL Server and PostgreSQL may share renderer.
- Document: nested BSON-preserving document values; optional sampled field descriptors with observed type sets, sample size, presence and null distinct from missing. No flattening required.
- Object: bucket/prefix listings, key, size, optional version and metadata; content type may require separate lookup. Bounded content preview; no generic download or executable HTML rendering.
- Reference lookup: optional capability, exact typed lookup only; see RELATIONSHIP_RESOLUTION.md.

Common pagination envelope carries retrieval time, bounded items and opaque continuation token; payload shapes remain separate. Tokens authenticated, expiring, scoped to project, source, resource, operation, query, user, credential/version and configuration. No snapshot guarantee. Never expose raw driver cursors as trusted client input.

## Encoding
Use explicit discriminated typed value nodes for values requiring native fidelity; encode arbitrary document objects as explicit object nodes (ordered key/value entries where necessary), so user keys cannot collide with encoding markers. Preserve integer/decimal precision as strings, UUID/ObjectId native identity, temporal offset/precision, binary subtype and bounded bytes, nonfinite floats and native arrays. Distinguish null, missing, unsupported and truncated; never silently coerce. Provider-specific extension types versioned and validated, not arbitrary serialized driver objects. Unsupported values produce safe explicit representation or error. Define exact wire format and golden fixtures in spike ADR before parallel coding. Common types are descriptive, not proof of semantic compatibility.

## Tests and evolution
Shared capability tests: limits, cancellation, safe errors, token tampering, identity scope, lossless fixtures, unsupported capability, denied discovery. Provider tests cover composite keys, no-key tables, mixed BSON, unusual keys, virtual prefixes, pagination and native permissions. Use synthetic Compose fixtures; prototype PostgreSQL, MongoDB and MinIO in parallel within two days. Main agent owns shared contracts and tests. Solve provider-specific issues locally first; shared changes need evidence, compatibility review and approval. No dynamic plugins or universal query language.


## Minimal interoperability contract (Grafana-inspired)
Grafana's plugin boundaries and producer/consumer contracts are research inspiration, not a dependency. Unity does not adopt Data Frames as its native representation. Separate native payloads from shared identity, capabilities and reference descriptors; these are conceptual boundaries in the existing monolith, not extra services. Optional analytical projections are future work.

Proposed spike shapes (not final API DTOs):
```csharp
public sealed record ReferenceSelector(Guid ResourceId, string SelectorKind,
    string SelectorId, string NativeType);
public sealed record ReferenceValue(string Encoding, string CanonicalValue);
```
SelectorId is an opaque provider-issued selector validated against the resource, not a query or arbitrary path. SelectorKind is a versioned capability vocabulary (e.g. relational-column, document-field, object-key), not a closed list of providers. ReferenceValue is a bounded scalar with a documented encoding; native types remain on descriptors. Start with exact strings, exact integers and explicitly supported identifier encodings. No implicit casts, case folding, Unicode normalization, path normalization or floating-point equality. Target provider must enforce the declared equality semantics or reject the mapping (including database collation differences). A shared encoding alone does not establish semantic equivalence; the relationship author explicitly defines the mapping. Optional approved lossless conversions are mapping-specific, not global. Null, missing, unsupported or truncated values cannot resolve. Do not send complete source records to target adapters.

Providers expose selector discovery/validation, extraction from a server-read native item and optional bounded target lookup; core orchestrates these via capability interfaces. Resource-only graph edges need no selectors. A provider can support native exploration without supporting reference resolution. Common contract tests verify compatible and incompatible mappings, exact equality, native fidelity and no dependency on another provider's assembly. Main agent approves concrete shapes after the spike, not before.

Research links: https://grafana.com/developers/plugin-tools/key-concepts/data-frames ; https://grafana.com/developers/dataplane/ ; https://grafana.com/developers/plugin-tools/tutorials/build-a-data-source-plugin . Study patterns only; no Grafana runtime, SDK or code reuse required.
