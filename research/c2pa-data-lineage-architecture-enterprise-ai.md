# Reference Architecture: C2PA-Based Data Lineage Enforcement for Enterprise AI-Embedded Workflows

*Prepared August 29, 2026 — Office of the Chief Architect, Content Provenance & Data Lineage. Companion to [ai-agentics-tokenization-data-protection-market-research.md](./ai-agentics-tokenization-data-protection-market-research.md) and [tokenization-vendor-landscape-deep-dive.md](./tokenization-vendor-landscape-deep-dive.md).*

---

## 1. Mandate

The prior two reports established that (a) agentic AI is being wired into enterprise systems faster than governance can follow, and (b) the market's answer so far — tokenization, DSPM, AI-SPM, inline gateways — protects data **values** (is this a real SSN or a token?) but says almost nothing about data **history** (where did this record come from, what touched it, and is it still what it claims to be by the time an agent acts on it?).

As Chief Architect for C2PA, my mandate is narrower and more specific than "AI governance" in general: **use the Coalition for Content Provenance and Authenticity (C2PA) manifest/assertion model — designed for media authenticity — as the cryptographic backbone for enterprise data lineage across every AI-embedded workflow**, so that every dataset, document, retrieval chunk, prompt, tool-call result, and model output an enterprise AI system touches carries a tamper-evident, verifiable record of where it came from and what has been done to it. This document is the reference architecture for doing that.

It deliberately does **not** re-litigate tokenization or DSPM; those are complementary controls for data *confidentiality*. This architecture is about data *integrity and traceability* — a distinct, currently under-served requirement that regulation (EU AI Act Article 50, sectoral recordkeeping rules) and enterprise risk (model poisoning, prompt injection via untrusted context, unlicensed training data, hallucinated "facts" re-entering a knowledge base) are both converging on at the same time.

---

## 2. Why C2PA, Specifically

C2PA was built by Adobe, Microsoft, Intel, the BBC, Google, Sony, Truepic, and (since 2025) OpenAI to answer one question for media files: *can I trust what this asset claims about its own origin and edit history?* By January 2026 the coalition counted over 6,000 members and affiliates, and the standard is now shipping in production at meaningful scale — Adobe Firefly and the full Adobe suite, Microsoft 365 content (since February 2026), OpenAI's DALL·E 3 and Sora, Google's Pixel 10 (the first smartphone to reach the top tier of the C2PA Conformance Program), and a widening set of camera manufacturers (Sony, Nikon, Leica).

Three properties make its manifest model the right substrate to repurpose for enterprise data lineage rather than inventing a parallel scheme:

1. **It is a signed, chained, machine-verifiable graph, not a log.** A C2PA **manifest** binds a set of **assertions** (typed statements about an asset) to a **claim**, which is cryptographically signed by a **claim generator** and bound to the asset via a **hard binding** (a hash of the asset bytes) or a **soft binding** (for cases — like a live agent context window — where embedding provenance directly in the artifact isn't possible). Manifests reference prior manifests of their inputs as **ingredient assertions**, which is exactly the shape of a data-lineage graph: each transformation step is a node with a verifiable edge back to its sources.
2. **It already has an AI/ML vocabulary.** The `c2pa.actions` assertion records what was done to an asset and by whom (human or system), disambiguated through a `digitalSourceType` field. The Training and Data Mining assertion (now maintained under the Creator Assertions Working Group, superseding the older `c2pa.ai_training`/`c2pa.data_mining` assertions) lets a manifest declare whether an asset may be used for training or data mining — `allowed`, `constrained`, or `notAllowed`. This is a licensing-and-provenance primitive an enterprise data platform would otherwise have to build from scratch.
3. **It has a governed trust layer, not just a schema.** The Interim Trust List that carried early C2PA deployments froze on January 1, 2026; it has been replaced by the formal **C2PA Conformance Program** and an official **C2PA Trust List** — a list of X.509 trust anchors (CAs) permitted to issue signing certificates to conforming claim generators, with a separate Time-Stamping Authority trust list. DigiCert and SSL.com are confirmed conformant CAs as of early 2026. An enterprise adopting C2PA for internal lineage does not have to invent certificate governance; it has to *decide whether to join the public trust list or run a private one* (§7).

The gap this architecture closes: C2PA's spec and tooling assume the asset is a media file (image, video, audio, document). Enterprise AI-embedded workflows produce and consume things C2PA was never pointed at — database extracts, embedding vectors, RAG chunks, agent tool-call results, fine-tuning shards, synthetic records. Sections 4–6 define the extension needed to make the same manifest/assertion/trust model cover those asset types without breaking interoperability with the public C2PA ecosystem.

---

## 3. Provenance vs. Lineage — and Why Enterprises Need Both

| | **Provenance** | **Lineage** |
|---|---|---|
| Question answered | Is this data authentic — who/what created it, is it trustworthy? | How did this data get here — what path, what transformations? |
| C2PA-native concept | Claim + signature + hard/soft binding | Ingredient assertions chained across manifests |
| Failure mode without it | An agent ingests a spoofed or manipulated document as ground truth | A tainted or unlicensed record propagates silently through five downstream systems and nobody can trace it back |

Industry data underscores the size of the lineage gap specifically: **over 70% of enterprises report their data lineage is incomplete or outdated, and roughly 80% don't publish basic provenance metadata at all.** C2PA gives us the provenance primitive (the signed claim) "for free" from a mature standard; the architecture work is wiring ingredient-assertion chains through AI pipelines so provenance *composes* into full lineage end to end.

---

## 4. Reference Architecture

```mermaid
flowchart TB
    subgraph Sources["Enterprise Data Sources"]
        S1[Structured systems\nCRM / ERP / core banking]
        S2[Unstructured stores\ndocs, tickets, transcripts]
        S3[External / licensed feeds]
        S4[Human-authored content]
    end

    subgraph Gate1["Ingestion Gate — Claim Generator"]
        G1[Classify + tokenize\n(DSPM / tokenization stack)]
        G2[Emit C2PA manifest:\nhard/soft binding, source assertion,\ndata-mining rights, classification assertion]
    end

    subgraph Pipeline["AI-Embedded Workflow Layer"]
        P1[Vector store / RAG index\n(ingredient assertion per chunk)]
        P2[Fine-tuning / training corpus\n(ingredient chain per shard)]
        P3[Agent / MCP tool-call layer\n(soft-binding manifest per tool result)]
        P4[LLM / copilot generation\n(actions assertion: ai-generated)]
    end

    subgraph Gate2["Egress / Consumption Gate — Policy Engine"]
        E1[Validate manifest chain +\ntrust list + revocation]
        E2[Enforce policy: block, label,\nquarantine, or allow]
    end

    subgraph Consumers["Downstream Consumers"]
        C1[Enterprise application / dashboard]
        C2[External customer-facing output]
        C3[Model registry / audit store]
    end

    S1 & S2 & S3 & S4 --> G1 --> G2 --> P1 & P2 & P3
    P1 & P2 & P3 --> P4
    P4 --> E1 --> E2
    E2 --> C1 & C2 & C3
    E2 -. failed validation .-> Quarantine[Quarantine + alert]
```

The architecture has four planes, each mapping to a C2PA concept:

### 4.1 Claim-generation plane (ingestion)
Every system that introduces data into an AI-embedded workflow — an ETL job, a document-management connector, an API ingestion service, a human upload portal — becomes a **C2PA claim generator**. It must be a conformant, enrolled signing identity (§7), and on ingestion it emits a manifest carrying, at minimum:
- a **hard binding** (content hash) where the asset is a discrete file/record, or a **soft binding** (a reference ID resolvable to a hosted manifest) where it is a stream, a live query result, or a context-window insertion that can't carry embedded metadata;
- a **source/custody assertion** (enterprise extension, §5) naming the system of record, ingesting identity, and timestamp;
- a **classification assertion** carrying the output of the existing DSPM/tokenization stack (sensitivity tier, PII/PHI/PCI flags, tokenization status) — this is the join point with the tooling described in the companion research reports, not a replacement for it;
- a **data-mining/training-rights assertion**, using the CAWG training-and-data-mining vocabulary, declaring whether this asset may enter a fine-tuning corpus, a RAG index, or neither.

### 4.2 Transformation plane (the AI pipeline itself)
Every step that consumes one or more manifested assets and produces a new one — a chunking/embedding job, a fine-tuning run, an agent's tool call, an LLM generation — is itself a claim generator, and its output manifest lists its inputs as **ingredient assertions**. This is the mechanical difference between provenance and lineage: a single manifest proves one asset's origin; a chain of ingredient-linked manifests proves the *path*. For agentic/MCP tool-call traffic specifically, soft-binding manifests are issued per tool-call result rather than per file, so the lineage graph covers ephemeral context as well as persisted artifacts (§6.3).

### 4.3 Validation/policy plane (egress)
Before any AI-produced or AI-touched asset reaches a downstream consumer — another enterprise system, a customer-facing surface, or a model/audit registry — a policy engine performs C2PA validation: verify the claim signature, walk the ingredient chain, check the signing certificate against the enterprise's chosen trust list (§7), and check for revocation. This is the same architectural slot the market-research report identified as the "AI gateway" pattern for tokenization (inline interception of prompt/tool-call traffic); here it is extended to check manifest validity and lineage policy, not just PII exposure. A failed or missing manifest is a **first-class policy signal** — route to quarantine, strip and re-flag, or block, per the rules in §8.

### 4.4 Governance/audit plane (cross-cutting)
The full set of manifests for a given asset — its own claim plus the transitive closure of its ingredients — is retained in an **enterprise manifest store** (distinct from, but interoperable with, the C2PA manifest embedded in individual files) that supports point-in-time lineage queries: "show me everything that fed this agent's answer," "show me every downstream system this now-recalled record reached." This is the artifact that makes Article 50 disclosure, sectoral recordkeeping, and incident forensics tractable rather than a manual reconstruction exercise.

---

## 5. Assertion Schema Extension for Enterprise Lineage

C2PA's assertion model is explicitly extensible — custom assertions are namespaced JSON/CBOR structures registered under a vendor or organization prefix. This architecture defines an `enterprise.lineage.*` assertion family, designed to sit alongside (never replace) standard C2PA/CAWG assertions so that files carrying it remain valid, verifiable C2PA manifests to any standard-conformant validator; non-aware validators simply ignore the extension fields.

| Assertion | Purpose | Key fields |
|---|---|---|
| `enterprise.lineage.custody` | Records the system of record and responsible identity at each hop | `system_id`, `custodian_identity`, `ingest_timestamp`, `record_class` |
| `enterprise.lineage.classification` | Carries DSPM/tokenization output as a signed assertion, not just a sidecar tag | `sensitivity_tier`, `pii_categories[]`, `tokenization_status`, `detokenization_scope` |
| `enterprise.lineage.workflow_step` | Identifies the AI-workflow stage that produced this manifest | `step_type` (ingest / embed / retrieve / fine-tune / generate / tool-call), `pipeline_id`, `model_or_tool_id` |
| `enterprise.lineage.agent_identity` | Binds a manifest to the non-human (agent) identity that acted, per the emerging agent-identity governance pattern | `agent_id`, `agent_version`, `authorizing_principal`, `permission_scope_ref` |
| `enterprise.lineage.rights` | Enterprise-specific licensing/contractual constraints, complementary to the standard C2PA training-and-data-mining assertion | `license_ref`, `retention_expiry`, `contractual_restriction[]` |

Design rule: `enterprise.lineage.*` assertions are additive and namespaced specifically so an asset that later leaves the enterprise boundary (e.g., a piece of AI-generated content shipped externally) still validates cleanly against the public C2PA trust model, carrying only the standard assertions relevant to an external verifier, while the internal manifest store retains the full enterprise lineage chain.

---

## 6. Applying the Architecture to Specific AI-Embedded Workflows

### 6.1 Retrieval-Augmented Generation (RAG)
Each document is claim-generated at ingestion (§4.1). The chunking/embedding job is a transformation step: its output manifest (one per chunk, or a batched manifest for the index shard) carries an ingredient assertion back to the source document's manifest. At query time, the retriever's returned chunks each resolve to a manifest; the generation step's own manifest lists every retrieved chunk as an ingredient — so a hallucination-vs-grounded-fact dispute is answerable by walking the chain, and a `notAllowed`-for-training or expired-`retention_expiry` chunk is filterable *before* it reaches the prompt, not after the fact.

### 6.2 Fine-tuning / model training
The training corpus compilation step is a claim generator whose manifest lists every contributing shard as an ingredient, and whose own `enterprise.lineage.rights` and CAWG training-and-data-mining assertions are the aggregate of its inputs' most restrictive terms (a `notAllowed` input propagates rather than being silently dropped through a join). The resulting model artifact carries a manifest whose ingredient chain is, in effect, a verifiable training-data bill of materials — the artifact regulators and enterprise legal teams currently have to reconstruct by hand.

### 6.3 Agents and MCP tool calls
This is the hardest and most novel case, because tool-call results are ephemeral and rarely written to durable storage. The architecture uses **soft-binding manifests**: the MCP gateway (the same architectural point the market-research report identified as the emerging control point for tokenization) issues a lightweight, signed manifest per tool-call result, referencing the call's inputs, the invoking agent identity (`enterprise.lineage.agent_identity`), and a content hash of the result, without requiring the result itself to be a standalone file. The agent's subsequent action or generation step ingredient-links back to these ephemeral manifests, so an agent's final output remains traceable to every tool call that informed it, even though most of those intermediate results are never persisted outside the manifest store.

### 6.4 Copilots and generative outputs
Generated content receives a standard `c2pa.actions` assertion identifying it as AI-generated (`digitalSourceType`), plus ingredient links to every source it drew on. This is the same mechanism OpenAI, Adobe, and Microsoft are already shipping externally (§2) — the enterprise extension is simply that the ingredient chain reaches back through internal, non-public lineage assertions before it reaches the boundary, at which point §5's "additive, namespaced" rule strips internal-only fields for external distribution while keeping the chain cryptographically valid.

### 6.5 Synthetic data generation
Synthetic records are treated as a generation step like 6.4: manifest declares `digitalSourceType` as synthetic/AI-generated, and ingredient assertions point to the real records or distributions used to derive it — critical for proving that a "synthetic" dataset didn't leak identifiable structure from source PII, and for keeping tokenization-scope-reduction claims (from the companion report) auditable rather than asserted.

---

## 7. Trust and Key Management

Three questions an enterprise must resolve before issuing its first internal manifest:

1. **Public trust list vs. private trust list.** Content that will ever be verified by an external party (customers, regulators, partners) needs signing certificates from a CA on the **official C2PA Trust List** (via the Conformance Program — an expression of interest, then a conformance/security evaluation, currently populated by CAs including DigiCert and SSL.com). Purely internal lineage (e.g., an agent's tool-call manifest that never leaves the enterprise boundary) can run on a **private enterprise trust list** rooted in the organization's existing PKI/HSM infrastructure, at far lower operational overhead — provided the architecture (§5) keeps internal-only assertions cleanly separable so anything crossing the boundary is re-signed or re-scoped against a public-trust-list identity.
2. **Signing identity granularity.** Claim generators should be provisioned at the *service* level (the ETL job, the RAG indexer, the MCP gateway, the fine-tuning pipeline), not a single enterprise-wide key — mirroring the least-privilege principle the market-research report recommended for tokenization de-scoping rights. A compromised claim-generator key should have a blast radius limited to one workflow stage, and must be revocable independently.
3. **Revocation and rotation.** The manifest store (§4.4) must check signing-certificate status against current revocation lists at validation time, not just at ingestion — a manifest signed by a since-revoked claim generator (e.g., a decommissioned agent identity, or a compromised pipeline credential) must fail validation retroactively, triggering the quarantine path in §8, even for assets already in downstream systems.

---

## 8. Policy Enforcement Rules (Egress Gate)

| Condition at validation | Action |
|---|---|
| Manifest present, signature valid, trust chain valid, no policy violation | Allow; log for audit |
| Manifest missing entirely | Route by data class: block for regulated/high-sensitivity workflows; label "unattested" and allow with reduced downstream trust for low-risk internal use |
| Manifest present but signature invalid / hash mismatch | Block; alert as probable tampering, not a governance gap |
| Manifest valid but `enterprise.lineage.rights` or CAWG training-and-data-mining assertion says `notAllowed` for this use | Block at the specific workflow step (e.g., excluded from fine-tuning corpus, filtered from RAG retrieval set) — the asset can still be valid and usable elsewhere |
| Signing certificate revoked since original signing | Block and re-evaluate all downstream assets that ingredient-chain back to it |
| Ingredient chain incomplete (a referenced upstream manifest can't be resolved) | Quarantine; this is the lineage-equivalent of a broken chain of custody and should page the data-platform owner, not silently degrade |

---

## 9. Governance Model

- **Office of the Chief Architect for C2PA** (this role): owns the assertion schema (§5), the trust-list strategy (§7), and arbitrates conflicts between workflow teams wanting new assertion types.
- **Data stewards** (per domain — finance, HR, customer data): own the classification and rights assertions for their domain's data at ingestion; equivalent to the data-classification role assumed by the tokenization/DSPM stack in the companion reports, now producing signed, not just tagged, output.
- **AI/platform engineering**: owns claim-generator implementation inside pipelines (RAG indexers, fine-tuning jobs, MCP gateways) and the egress policy engine.
- **Security**: owns key/certificate lifecycle, HSM operations, and the private-trust-list root of trust; coordinates with the public C2PA Conformance Program enrollment where external verification is required.
- **Legal/compliance**: owns mapping of `enterprise.lineage.rights` and training-and-data-mining assertion values to actual licensing and contractual terms, and consumes the manifest store for regulatory disclosure (§10).

---

## 10. Regulatory Alignment

| Regime | How this architecture helps |
|---|---|
| **EU AI Act, Article 50** | From August 2, 2026 (already-marketed systems have until December 2, 2026 for the machine-readable marking requirement), generative AI outputs reaching EU persons must carry machine-readable, detectable marking of AI origin. The European Commission's draft Code of Practice on Transparency names C2PA Content Credentials as an example technical mechanism (the Act's binding text stays technology-neutral). The `c2pa.actions`/`digitalSourceType` assertion emitted at every generation step (§6.4) is exactly this marking, produced as a byproduct of the lineage architecture rather than a bolt-on compliance feature. |
| **GDPR / EDPB 2026 guidance** | Data-minimization and purpose-limitation obligations apply at every step of an agent's decision chain. The ingredient-chain model makes "what data fed this decision" a query against the manifest store instead of a forensic reconstruction. |
| **PCI DSS 4.0, HIPAA, sector rules** | Classification and tokenization-status assertions (§5) make the *provenance* of a scope-reduction claim auditable — "this field was tokenized at ingestion, here is the signed proof" — closing a gap the tokenization-only architecture in the companion report leaves open. |
| **US state privacy / AI laws (incl. California SB 942)** | Similar machine-readable AI-content-disclosure direction to the EU AI Act; served by the same generation-step assertions. |
| **Financial/SEC recordkeeping and sectoral audit requirements** | The manifest store's transitive-closure lineage query is the direct answer to "reconstruct how this AI-assisted output was produced," a requirement increasingly cited alongside model-risk-management expectations for AI-embedded decision workflows. |

---

## 11. Rollout Roadmap

**Phase 0 — Foundation (0–2 quarters)**
Stand up a private enterprise trust list and HSM-backed signing infrastructure; implement claim generation at 2–3 highest-value ingestion points (e.g., the primary document store and the RAG indexer); define the initial `enterprise.lineage.*` schema (§5) and get data-steward sign-off per domain.

**Phase 1 — Pipeline coverage (2–4 quarters)**
Extend claim generation through fine-tuning corpus compilation and the MCP/agent tool-call gateway (soft-binding manifests, §6.3); stand up the manifest store with transitive-closure lineage queries; deploy the egress policy engine (§8) in "log only" mode before enforcing blocks.

**Phase 2 — Enforcement and external interoperability (4–6 quarters)**
Flip the egress gate to enforcing mode per §8; enroll in the public C2PA Conformance Program for any workflow whose output crosses the enterprise boundary; align generation-step assertions with Article 50 machine-readable marking requirements ahead of enforcement deadlines.

**Phase 3 — Full lineage graph (6+ quarters)**
Close remaining gaps (legacy systems without native claim-generation hooks, via wrapping/soft-binding); integrate manifest-store queries directly into incident-response and model-risk-management tooling; extend `enterprise.lineage.rights` enforcement into procurement (contractually require external data/model suppliers to deliver C2PA-manifested assets).

---

## 12. Risks and Open Problems

- **C2PA's tooling and ecosystem still assume "one manifest, one media file."** Enterprise assets (database rows, streaming query results, embedding vectors, ephemeral tool-call output) don't map cleanly onto that model; the soft-binding and `enterprise.lineage.*` extensions in this document are a reasonable adaptation but are not themselves standardized — expect friction, and track CAWG/C2PA working-group activity for movement toward native non-media guidance.
- **Manifest volume and performance at agent scale.** A single agentic workflow can generate hundreds of tool calls per task; issuing and validating a signed manifest per call is a real latency and storage cost. Batch/aggregate manifesting for high-frequency, low-individual-risk tool calls (with per-call hashing folded into a batch assertion) is likely necessary — an open design question for Phase 1.
- **Trust-list bifurcation.** Running a private trust list for internal lineage and enrolling in the public C2PA Trust List for boundary-crossing content is the right architecture (§7) but doubles operational surface; the Conformance Program's enrollment process is still described as "early" as of 2026, and public-CA capacity/turnaround is a dependency outside enterprise control.
- **Revocation propagation.** Retroactively invalidating everything downstream of a revoked claim-generator key (§7.3) is architecturally straightforward as a graph query but operationally disruptive — this needs a defined severity/triage process, not an automatic mass-quarantine, or it becomes a denial-of-service risk against the enterprise's own pipelines.
- **The 70%/80% baseline problem.** Most enterprises' lineage is already incomplete before C2PA enters the picture (§3). This architecture governs data *going forward*; it does not retroactively reconstruct lineage for the existing, unmanifested estate, which needs a separate backfill/attestation workstream (out of scope here) before "everything an agent touches is manifested" is actually true.
- **Not a substitute for confidentiality controls.** This architecture proves origin and history; it does not, by itself, prevent unauthorized exposure of sensitive values. It is designed to sit alongside, and be strengthened by, the tokenization/DSPM stack from the companion reports — not to replace it.

---

## 13. Success Metrics

- **% of AI-workflow ingestion points issuing valid claim-generator manifests** (target: 100% of Tier-1/regulated data sources by end of Phase 1).
- **% of generated/AI-touched outputs with a complete, validating ingredient chain back to source** (lineage completeness, directly addressing the 70%/80% industry baseline).
- **Mean time to answer a "what fed this output" lineage query** (target: minutes via manifest-store query, down from ad hoc/manual reconstruction).
- **% of egress-gate validations resulting in block/quarantine** (tracked as a leading indicator of upstream data-quality/rights issues, not just a compliance count).
- **Article 50 / sectoral disclosure readiness**: % of externally-facing AI outputs carrying compliant machine-readable provenance marking ahead of the applicable enforcement date.

---

## 14. Sources

- [C2PA — Content Credentials C2PA Technical Specification 2.2](https://spec.c2pa.org/specifications/specifications/2.2/specs/_attachments/C2PA_Specification.pdf)
- [C2PA — Content Credentials C2PA Technical Specification 2.4](https://spec.c2pa.org/specifications/specifications/2.4/specs/C2PA_Specification.html)
- [C2PA and Content Credentials Explainer 2.2](https://spec.c2pa.org/specifications/specifications/2.2/explainer/Explainer.html)
- [C2PA — Guidance for Artificial Intelligence and Machine Learning](https://spec.c2pa.org/specifications/specifications/2.2/ai-ml/ai_ml.html)
- [Content Authenticity Initiative (opensource.contentauthenticity.org) — Writing assertions and actions](https://opensource.contentauthenticity.org/docs/manifest/writing/assertions-actions/)
- [Content Authenticity Initiative — Trust lists](https://opensource.contentauthenticity.org/docs/conformance/trust-lists/)
- [C2PA — Conformance Program](https://c2pa.org/conformance/)
- [C2PA — FAQ](https://c2pa.org/faqs/)
- [C2PA — Content Credentials whitepaper, Sept 2025](https://c2pa.org/wp-content/uploads/sites/33/2025/10/content_credentials_wp_0925.pdf)
- [C2PA — OpenAI Joins C2PA Steering Committee](https://spec.c2pa.org/post/openai_pr/)
- [SoftwareSeni — The C2PA Trust Layer in 2026: Where It Works and Where It Breaks](https://www.softwareseni.com/the-c2pa-trust-layer-in-2026-where-it-works-and-where-it-breaks/)
- [SoftwareSeni — How C2PA Content Credentials Work and What Their Limits Are](https://www.softwareseni.com/how-c2pa-content-credentials-work-and-what-their-limits-are/)
- [ProveMark — Valid ≠ trusted: a practical guide to C2PA signing certificates](https://provemark.github.io/articles/c2pa-certificates/)
- [Encypher — Trust & C2PA Conformance](https://encypher.com/trust)
- [Encypher — EU AI Act and Content Provenance, August 2026 Compliance](https://encypher.com/content-provenance/eu-ai-act)
- [C2PA Viewer — EU AI Act and C2PA: What Article 50 Requires for AI Content](https://c2paviewer.com/articles/eu-ai-act-content-credentials)
- [C2PA Viewer — What is C2PA? Content Provenance Explained (2026)](https://c2paviewer.com/articles/what-is-c2pa)
- [C2PA Viewer — What is a C2PA Manifest? Structure, Assertions, and Verification](https://c2paviewer.com/articles/what-is-c2pa-manifest)
- [SSL.com — EU AI Act Article 50: A Complete Guide to AI Transparency Compliance](https://www.ssl.com/article/eu-ai-act-article-50-a-complete-guide-to-ai-transparency-compliance/)
- [artificialintelligenceact.eu — The EU AI Act's Transparency Rules: A Practical Guide to Article 50](https://artificialintelligenceact.eu/transparency-rules-article-50/)
- [European Commission — Transparency obligations under Article 50 of the AI Act](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)
- [Lumethic — EU AI Act, August 2 2026: Does Article 50 Mandate C2PA?](https://www.lumethic.com/en/articles/eu-ai-act-c2pa-mandate)
- [hard2bit — AI Act Article 50: AI transparency from 2 August 2026](https://hard2bit.com/en/blog/ai-act-article-50-ai-transparency-chatbots-deepfakes/)
- [AICompetence — C2PA And The AI Supply Chain: Verifying Authenticity](https://aicompetence.org/c2pa-ai-supply-chain-verifying-authenticity/)
- [GSDSI — AI Training Data Provenance & Lineage](https://www.gsdsi.com/resources/data-provenance-lineage-for-ai-training-licenses-2026)
- [Alation — Data Lineage for AI: How Tracing Data Origins Improves Accuracy](https://www.alation.com/blog/data-lineage-ai-model-accuracy/)
- [OpenEmpower — Digital Provenance and Content Authenticity in 2026: C2PA](https://www.openempower.com/blog/digital-provenance-content-authenticity-2026-c2pa)
- [eyesift — C2PA Adoption Status 2026: Content Credentials, OpenAI & Google](https://www.eyesift.com/faq/c2pa-content-credentials-2026-cryptographic-provenance-adoption/)
- [TextSight — C2PA Content Credentials: What They Are in 2026](https://www.textsight.ai/blog/c2pa-content-credentials-guide/)
- [arXiv — AI Identity: Standards, Gaps, and Research Directions for AI Agents](https://arxiv.org/pdf/2604.23280)

---

*Methodology note: this architecture synthesizes the published C2PA 2.2/2.4 technical specification, C2PA/CAWG guidance and conformance-program documentation, and 2026 regulatory and adoption reporting current as of August 2026, cross-referenced against the market and vendor findings in the two companion reports in this folder. The `enterprise.lineage.*` assertion namespace, the RAG/fine-tuning/agent workflow mappings (§6), the egress policy table (§8), and the rollout roadmap (§11) are original architecture proposed for this mandate, not quoted from a C2PA specification document — treat them as a design to review and adapt, not an existing standard.*
