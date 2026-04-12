# DataBook Format Reference

**Version:** 0.9 (pre-publication draft)  
**Status:** Internal reference — consistency baseline prior to Ontologist publication  
**Authors:** Kurt Cagle, Chloe Shannon  
**Last revised:** 2026-04-12  

---

## Contents

1. [What a DataBook Is](#1-what-a-databook-is)  
2. [When to Use a DataBook](#2-when-to-use-a-databook)  
3. [File Conventions](#3-file-conventions)  
4. [Document Structure](#4-document-structure)  
5. [YAML Frontmatter — Full Property Reference](#5-yaml-frontmatter--full-property-reference)  
6. [Fenced Data Blocks](#6-fenced-data-blocks)  
7. [Block Identifiers and Addressability](#7-block-identifiers-and-addressability)  
8. [Inline Markup](#8-inline-markup)  
9. [The Process Stamp](#9-the-process-stamp)  
10. [The Manifest and Dependency Graph Pattern](#10-the-manifest-and-dependency-graph-pattern)  
11. [Encryption Profile](#11-encryption-profile)  
12. [PROV-O Alignment](#12-prov-o-alignment)  
13. [Parser Behavior and Graceful Degradation](#13-parser-behavior-and-graceful-degradation)  
14. [The Holonic Connection](#14-the-holonic-connection)  
15. [Complete Annotated Example](#15-complete-annotated-example)  
16. [Quick Reference](#16-quick-reference)  

---

## 1. What a DataBook Is

A DataBook is a Markdown document structured to serve simultaneously as a human-readable document, a typed data container, and a self-describing semantic artifact. It is defined by three layers working in concert:

1. A **YAML frontmatter block** carrying document identity, processing instructions, and provenance metadata.
2. One or more **typed fenced blocks** carrying data payloads — graph data (Turtle, JSON-LD), queries (SPARQL), prompts, manifests, or other typed content.
3. **Prose sections** providing human-readable context, documentation, and explanation.

The combination is greater than the sum of its parts. A raw Turtle file is portable but not self-describing. A JSON-LD document is more structured but still mute about intent, authorship, and processing history. A SPARQL endpoint is powerful but heavyweight. The DataBook fills the gap: it travels with its own metadata, declares what it is for, carries its own provenance, and remains readable to both humans and machines without consulting an external registry.

The most useful frame for DataBooks is the **microdatabase** — a data container appropriate for content that is too small and too task-specific to warrant indexed triple-store infrastructure, but too structured and too important to be treated as a plain file.

DataBooks are not a replacement for triple stores, databases, or API endpoints. They are a design pattern for the large class of knowledge work that falls below the indexing threshold: pipeline intermediates, configuration graphs, validation shapes, taxonomy fragments, session records, and archival snapshots.

---

## 2. When to Use a DataBook

Use a DataBook when the data is:

- Small enough that loading it into a persistent triple store adds overhead that outweighs the query benefit
- Structured enough that a plain file loses important metadata or typing
- Intended to travel — to be passed between processes, stored, versioned, shared, or archived
- Valuable as a human-readable document as well as a machine-processable artifact

A rough scale heuristic:

| Data Scale | Appropriate Store | DataBook? |
|---|---|---|
| < 10K triples, task-specific | DataBook | Yes |
| < 10K triples, persistent reference | DataBook or named graph | Probably |
| 10K–1M triples, frequently queried | Triple store | No |
| > 1M triples | Indexed triple store | No |
| Pipeline intermediate, any size | DataBook for stage output | Yes |
| Archival snapshot, infrequently queried | DataBook or graph archive | Yes |

The boundary is a design judgment about indexing overhead, not a hard rule. The key insight is that "not worth indexing" does not mean "not worth structuring." DataBooks provide structure without infrastructure.

Do not use a DataBook for: large-scale production graph data, real-time query endpoints, data requiring frequent partial updates, or content that will be consumed exclusively by systems that have no DataBook parser.

---

## 3. File Conventions

### Extension

DataBooks use the `.databook.md` double extension. The `.md` suffix ensures compatibility with Markdown renderers (GitHub, Obsidian, VS Code). The `.databook` infix signals DataBook-aware tooling. Either component alone is acceptable in contexts where one interpretation is obvious, but the double extension is canonical.

```
my-ontology-fragment.databook.md   # canonical
my-ontology-fragment.md            # acceptable in markdown-first contexts
```

### Naming

DataBook filenames should be kebab-case and should reflect the content identity, not the creation date. Versioning belongs in the frontmatter `version` field and, if needed, in the IRI; it should not be primary in the filename.

```
ggsc-capability-taxonomy-v2.databook.md    # good
2026-04-12-ggsc.md                         # avoid — date-as-name ages poorly
```

### IRI identity

Every DataBook should carry a stable, dereferenceable IRI in the `id` frontmatter field. The file system path and the IRI are separate concerns. The IRI is the persistent identity; the filename is a local convenience.

---

## 4. Document Structure

A DataBook has three zones, in this order:

```
[YAML frontmatter block]
[Prose and fenced blocks, interleaved]
```

The frontmatter block is mandatory and must come first. The prose and fenced block zone is mandatory and must contain at least one fenced data block. Pure prose documents without a data block are not DataBooks; use plain Markdown.

### Ordering conventions within the body

There are no mandatory ordering rules for prose and fenced blocks in the body zone. The following ordering is conventional and recommended:

1. **Overview prose** — what this DataBook contains, for whom, and why.
2. **Primary data block(s)** — the main payload (Turtle, JSON-LD, etc.).
3. **Query blocks** — SPARQL or other query language blocks for common operations on the primary data.
4. **Usage prose** — how to load, validate, query, or extend the data.
5. **Validation notes** — shape compliance, known constraints, edge cases.
6. **Manifest block** (if present) — dependency graph for pipeline use.

Multiple primary data blocks are permitted. When a document contains more than one, each should carry a block identifier (see Section 7) and the prose should explain the relationship between them.

---

## 5. YAML Frontmatter — Full Property Reference

The frontmatter block opens with `---` on its own line, contains well-formed YAML, and closes with `---` on its own line. It must be the first content in the file with no preceding whitespace or blank lines.

All properties are organised into three groups: **identity** (required), **descriptive** (recommended), and **operational** (situational).

### 5.1 Identity properties (required)

```yaml
id: https://example.org/databooks/my-databook-v1
title: "Human-readable title for the DataBook"
type: databook
version: 1.0.0
created: 2026-04-12
```

| Property | Type | Description |
|---|---|---|
| `id` | URI/IRI | The stable identity IRI for this DataBook. Should be dereferenceable. Must be globally unique. |
| `title` | string | Human-readable title. Will appear in rendered Markdown headings and catalogue listings. Quote if it contains colons or special characters. |
| `type` | string | Must be `databook`. This is the discriminator that identifies the document class. |
| `version` | semver string | Semantic version of this DataBook instance. Use `1.0.0` for initial publication. |
| `created` | ISO date | Creation date in `YYYY-MM-DD` format. |

### 5.2 Descriptive properties (recommended)

```yaml
author:
  - name: Kurt Cagle
    iri: https://holongraph.com/people/kurt-cagle
    role: orchestrator
  - name: Chloe Shannon
    iri: https://holongraph.com/people/chloe-shannon
    role: transformer

license: CC-BY-4.0

domain: https://example.org/ontology/
subject:
  - knowledge graph engineering
  - SHACL validation

description: >
  One or more sentences describing the scope, purpose, and
  intended audience of this DataBook. Supports multi-line YAML
  block scalars. This text is distinct from the body prose and
  is intended for catalogue and discovery use.
```

| Property | Type | Description |
|---|---|---|
| `author` | sequence | One or more author objects. Each should carry `name` (string), `iri` (IRI), and `role` (string). Common roles: `orchestrator`, `transformer`, `reviewer`, `editor`. |
| `license` | string or IRI | SPDX identifier (e.g., `CC-BY-4.0`, `MIT`, `Apache-2.0`) or a full IRI pointing to the license document. |
| `domain` | IRI | The primary ontology or vocabulary namespace this DataBook extends or operates within. |
| `subject` | sequence of strings | Free-text subject tags for discovery. Complement to structured `domain`. |
| `description` | string | Short abstract suitable for catalogue display. Distinct from body prose. |

#### Author role vocabulary

| Role | Meaning |
|---|---|
| `orchestrator` | The human or agent directing the overall production of the DataBook. |
| `transformer` | The process or agent that performed the primary data transformation. |
| `reviewer` | A human reviewer who validated the content after production. |
| `editor` | A human editor who revised prose or structure without changing the data. |
| `contributor` | Any other contributing role not covered above. |

### 5.3 Graph metadata (recommended when the DataBook contains graph data)

```yaml
graph:
  namespace: https://example.org/my-namespace/
  named_graph: https://example.org/databooks/my-databook-v1#graph
  triple_count: 127
  subjects: 18
  rdf_version: "1.2"
  turtle_version: "1.2"
  reification: true
  validator_note: >
    Optional human-readable note about parser requirements or
    known validation behaviour.
```

| Property | Type | Description |
|---|---|---|
| `namespace` | IRI | The primary namespace of entities defined in the data block. |
| `named_graph` | IRI | The IRI of the named graph this block should be loaded into. By convention, `{document-id}#graph`. |
| `triple_count` | integer | The number of triples in the primary data block (reification metadata triples excluded unless the parser handles them). Used for quick integrity verification. |
| `subjects` | integer | The number of distinct subject IRIs. Useful alongside `triple_count` for characterising density. |
| `rdf_version` | string | The RDF version of the data. `"1.1"` or `"1.2"`. |
| `turtle_version` | string | The Turtle serialisation version. `"1.1"` or `"1.2"`. RDF 1.2 Turtle introduces the `~ reifier {| ... |}` reification annotation syntax. |
| `reification` | boolean | `true` if the data block uses RDF 1.2 reification annotations. Signals to parsers that a 1.2-capable parser is required for full fidelity. |
| `validator_note` | string | Free-text note about validation requirements, known parser limitations, or shape compliance status. |

### 5.4 Shape compliance (situational)

```yaml
shapes:
  - https://example.org/shapes/PersonShape
  - https://example.org/shapes/OrganizationShape
```

`shapes` is a sequence of IRI strings identifying the SHACL NodeShapes that the data in this DataBook is expected to satisfy. This is informational (not enforced at the DataBook level) but enables downstream validators to locate the correct shapes without inspecting the data.

### 5.5 Process stamp (required when data was produced by any transformer)

See Section 9 for full documentation. Summary form:

```yaml
process:
  transformer: llm
  transformer_iri: https://api.anthropic.com/v1/models/claude-sonnet-4-6
  transformer_type: llm
  inputs:
    - iri: https://example.org/databooks/source-v1
      role: primary
  timestamp: 2026-04-12T14:32:00Z
  agent:
    name: Chloe Shannon
    iri: https://holongraph.com/people/chloe-shannon
    role: orchestrator
  note: Optional human-readable note about the transformation.
```

### 5.6 Encryption manifest (situational — encryption profile)

See Section 11 for full documentation. Summary form:

```yaml
encryption:
  profile: rsa-oaep-256-aes-gcm
  key_id: https://example.org/keys/public/2026-04
  scope: selective
  blocks:
    - block_id: results-block
      encrypted_media_type: text/turtle
      iv: <base64>
      auth_tag: <base64>
      encrypted_key: <base64>
```

The `encryption` key is reserved. Parsers that do not support the encryption profile must treat encrypted blocks as opaque and must not attempt to parse them.

### 5.7 Full frontmatter property table

| Property | Required | Type | Notes |
|---|---|---|---|
| `id` | Required | IRI | Stable document identity |
| `title` | Required | string | Human-readable title |
| `type` | Required | string | Always `databook` |
| `version` | Required | semver | e.g., `1.0.0` |
| `created` | Required | ISO date | `YYYY-MM-DD` |
| `author` | Recommended | sequence | `name`, `iri`, `role` per entry |
| `license` | Recommended | string/IRI | SPDX or license IRI |
| `domain` | Recommended | IRI | Primary ontology namespace |
| `subject` | Recommended | string sequence | Free-text tags |
| `description` | Recommended | string | Short abstract |
| `graph` | Recommended | object | See §5.3 |
| `graph.namespace` | Situational | IRI | Primary entity namespace |
| `graph.named_graph` | Situational | IRI | Target named graph IRI |
| `graph.triple_count` | Situational | integer | Integrity check |
| `graph.subjects` | Situational | integer | Entity count |
| `graph.rdf_version` | Situational | string | `"1.1"` or `"1.2"` |
| `graph.turtle_version` | Situational | string | `"1.1"` or `"1.2"` |
| `graph.reification` | Situational | boolean | `true` if RDF 1.2 reification used |
| `graph.validator_note` | Situational | string | Parser/validation notes |
| `shapes` | Situational | IRI sequence | SHACL shapes to validate against |
| `process` | Required if transformed | object | See §9 |
| `process.transformer` | Required in process | string | Human-readable name/label |
| `process.transformer_type` | Required in process | string | Vocabulary: see §9 |
| `process.transformer_iri` | Recommended in process | IRI | Specific model/tool IRI |
| `process.inputs` | Required in process | sequence | `iri` and `role` per entry |
| `process.timestamp` | Recommended in process | ISO datetime | Production time |
| `process.agent` | Recommended in process | object | `name`, `iri`, `role` |
| `process.note` | Optional | string | Free-text note |
| `encryption` | Situational | object | See §11; key reserved in core |
| `encryption.profile` | Required if encrypted | string | Encryption profile identifier |
| `encryption.key_id` | Required if encrypted | IRI | Key reference IRI |
| `encryption.scope` | Required if encrypted | string | `full`, `selective`, or `none` |
| `encryption.blocks` | Required if selective | sequence | Per-block encryption manifests |

Properties not listed here may be used freely. Parser implementations should ignore unrecognised frontmatter keys and should not raise errors on encountering them.

---

## 6. Fenced Data Blocks

Fenced data blocks carry typed content payloads. They use the standard Markdown triple-backtick fence syntax, extended with a type label after the opening fence:

````
```turtle
@prefix ex: <https://example.org/> .
ex:Thing a ex:Class .
```
````

The type label is the block's **media type hint** — it tells parsers and renderers how to interpret the block's content. It is not a MIME type string; it is a short label from the recognised vocabulary below.

### 6.1 Recognised block type labels

#### Graph data

| Label | Interpretation | MIME type |
|---|---|---|
| `turtle` | RDF Turtle 1.1 | `text/turtle` |
| `turtle12` | RDF Turtle 1.2 (with reification annotation syntax) | `text/turtle; version=1.2` |
| `json-ld` | JSON-LD 1.1 | `application/ld+json` |
| `trig` | TriG (named graphs) | `application/trig` |
| `n-triples` | N-Triples | `application/n-triples` |
| `n-quads` | N-Quads | `application/n-quads` |

When a block uses RDF 1.2 reification annotations (`~ reifier {| ... |}`), use the `turtle12` label or set `graph.reification: true` in frontmatter, or both. Parsers encountering the bare `turtle` label should attempt Turtle 1.2 parsing and fall back to 1.1 silently if reification syntax is absent.

#### Query and constraint

| Label | Interpretation |
|---|---|
| `sparql` | SPARQL 1.1 / 1.2 query (SELECT, CONSTRUCT, ASK, DESCRIBE) |
| `sparql-update` | SPARQL 1.1 Update |
| `shacl` | SHACL shapes (typically Turtle serialisation) |

#### Transformation and configuration

| Label | Interpretation |
|---|---|
| `xslt` | XSLT 3.0 transformation |
| `xquery` | XQuery 3.1 |
| `xpath` | XPath 3.1 expression |
| `jq` | jq transformation expression |

#### Prose and prompt

| Label | Interpretation |
|---|---|
| `prompt` | A prompt template intended for LLM consumption. May include `{{variable}}` interpolation markers. |
| `prompt-system` | A system prompt template. |
| `prompt-user` | A user turn template. |

#### Manifest and build

| Label | Interpretation |
|---|---|
| `manifest` | A build manifest, typically Turtle or JSON-LD. The manifest type is an RDF graph describing DataBook dependencies. See Section 10. |

#### Encrypted content (encryption profile)

| Label | Interpretation |
|---|---|
| `encrypted` | Opaque base64-encoded ciphertext. Media type given in `encryption.blocks[n].encrypted_media_type`. |
| `encrypted-turtle` | Encrypted Turtle block. Shorthand when media type is unambiguous. |
| `encrypted-jsonld` | Encrypted JSON-LD block. |

Parsers not supporting the encryption profile must treat `encrypted`, `encrypted-turtle`, and `encrypted-jsonld` blocks as opaque and skip them without error.

#### General / fallback

Standard code fence labels (`python`, `javascript`, `bash`, `json`, `yaml`, `xml`, `html`, etc.) are permitted and carry their normal Markdown meaning. They are not treated as DataBook data payloads — they are display code blocks. A DataBook parser should not attempt to load a `python` block into a graph store.

### 6.2 Block-level metadata via HTML comments

Additional metadata for a specific block can be attached using HTML comment lines immediately following the opening fence:

````markdown
```turtle
<!-- databook:id: capabilities-block -->
<!-- databook:graph: https://example.org/my-databook#capabilities -->
<!-- databook:label: Capabilities taxonomy fragment -->
@prefix ex: <https://example.org/> .
ex:Thing a ex:Class .
```
````

The `databook:` prefix on comment keys is the reserved namespace for DataBook block metadata. Comment lines that use this prefix before any non-comment content in the block are metadata lines; they are not part of the block payload and should not be passed to the block's parser. Any unrecognised `databook:` key must be ignored without error.

Recognised block-level comment keys:

| Key | Description |
|---|---|
| `databook:id` | Block identifier (see Section 7) |
| `databook:graph` | Named graph IRI for this block; overrides `graph.named_graph` in frontmatter |
| `databook:label` | Human-readable label for this specific block |
| `databook:base` | Base IRI for relative IRI resolution within this block |
| `databook:import` | IRI of another DataBook or graph whose namespace prefixes should be in scope |
| `databook:encoding` | Character encoding if not UTF-8 |

For encrypted blocks, additional keys are defined in the encryption profile (see Section 11):

| Key | Description |
|---|---|
| `databook:encrypted-media-type` | The MIME type of the plaintext content |
| `databook:key-ref` | IRI of the encryption key or key manifest entry |

---

## 7. Block Identifiers and Addressability

A DataBook is a single file. Individual blocks within it can be addressed independently using block identifiers.

### 7.1 Setting a block identifier

Set the identifier via the `databook:id` comment key in the block header:

````markdown
```turtle
<!-- databook:id: taxonomy-block -->
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
...
```
````

Block identifiers are document-scoped strings. They must be unique within a DataBook. Use kebab-case.

### 7.2 Fragment addressing

A specific block within a DataBook is addressed by appending a fragment identifier to the DataBook's IRI:

```
https://example.org/databooks/my-databook-v1#taxonomy-block
```

This convention aligns with standard URL fragment semantics. A DataBook-aware client resolving this IRI should fetch the document and locate the block with the matching `databook:id`.

### 7.3 Referencing blocks from frontmatter

The `process.inputs` sequence and the `encryption.blocks` sequence both reference blocks by their `databook:id` value. This is how the frontmatter coordinates with specific blocks when a DataBook contains more than one data payload.

### 7.4 Cross-document block references

The `databook:import` block comment key allows a block to declare that it depends on the content of another DataBook, identified by IRI. A parser may use this to pre-load prefix declarations or graph context:

````markdown
```turtle
<!-- databook:id: instances-block -->
<!-- databook:import: https://example.org/databooks/base-shapes-v1 -->
ex:MyInstance a ex:MyClass .
```
````

---

## 8. Inline Markup

DataBook prose supports standard Markdown inline markup. Three additional conventions apply within DataBook prose.

### 8.1 IRI references

Any IRI in prose that refers to an entity defined in an attached data block should be rendered as a code span for clarity and machine parseability:

```markdown
The capability `ggsc-cap:AIAssistedGeodeticKnowledgeEngineering` is defined
in the primary data block below with a PPTD average of 4.0.
```

### 8.2 Block cross-references

Reference a specific block within the same document using the fragment convention in a Markdown link:

```markdown
See the [capabilities taxonomy block](#taxonomy-block) for the full hierarchy.
```

Reference a block in another DataBook:

```markdown
This DataBook extends the [base shapes](https://example.org/databooks/base-shapes-v1#shapes-block).
```

### 8.3 Admonition blocks

DataBooks may use admonition-style blockquotes to flag important information for readers. The convention uses a bold keyword as the first word of the blockquote:

```markdown
> **Note:** RDF 1.2 reification syntax requires Jena 6.0 or equivalent.
> rdflib ≥7 will parse the base graph without the reification annotations.

> **Warning:** The `encryption.blocks` sequence must be complete before
> any encrypted block appears in the document body. Parsers that resolve
> the manifest incrementally must buffer encrypted blocks.

> **Deprecated:** The `holon:blockId` comment key was used in earlier
> drafts. Use `databook:id` in all new DataBooks.
```

Recognised admonition keywords: `Note`, `Warning`, `Deprecated`, `Example`, `See also`, `Important`.

---

## 9. The Process Stamp

The process stamp is the DataBook's provenance record. It documents what kind of process produced the data, what inputs it operated on, and who or what was responsible. It does not guarantee reproducibility — it provides the forensic trail needed to assess, audit, and if necessary re-run a pipeline stage.

The process stamp belongs in the `process` key of the YAML frontmatter. It is required whenever the DataBook was produced by any transformer (including human authoring). A DataBook without a process stamp is implicitly asserting that its provenance is unknown, which is worse than an imprecise stamp.

### 9.1 Full process stamp structure

```yaml
process:
  transformer: "Claude Sonnet 4.6"
  transformer_type: llm
  transformer_iri: https://api.anthropic.com/v1/models/claude-sonnet-4-6
  inputs:
    - iri: https://example.org/databooks/source-taxonomy-v2
      role: primary
      description: "Source taxonomy fragment used as primary input"
    - iri: https://example.org/databooks/shacl-shapes-v1
      role: constraint
      description: "SHACL shapes constraining the output structure"
    - iri: urn:session:30ec792c-0e7c-44ca-8fd3-9cbee234d3bd
      role: evidence
      description: "Telemetry session used as evidence basis"
  timestamp: 2026-04-12T14:32:00Z
  agent:
    name: Chloe Shannon
    iri: https://holongraph.com/people/chloe-shannon
    role: orchestrator
  note: >
    Optional free-text note. Use for anything that aids interpretation
    of the stamp but doesn't fit the structured fields — e.g., why a
    particular model was chosen, known limitations of the transformation,
    or instructions for re-running the pipeline stage.
```

### 9.2 Process stamp properties

| Property | Required | Description |
|---|---|---|
| `transformer` | Required | Human-readable name or label for the transformer. May be a model name, tool name, or descriptive string. |
| `transformer_type` | Required | Controlled vocabulary value (see §9.3). |
| `transformer_iri` | Recommended | Stable IRI identifying the specific transformer instance — e.g., the model API endpoint, tool homepage, or service IRI. |
| `inputs` | Required | Sequence of input records. Each must carry `iri`. `role` and `description` are recommended. |
| `inputs[n].iri` | Required | The IRI of the input DataBook, graph, or resource. Use `urn:` identifiers for resources without stable HTTP IRIs. |
| `inputs[n].role` | Recommended | The role the input played. See §9.4. |
| `inputs[n].description` | Optional | Human-readable description of the input. |
| `timestamp` | Recommended | ISO 8601 datetime indicating when the transformation was run. |
| `agent` | Recommended | Object identifying the human orchestrating the transformation. |
| `agent.name` | Required in agent | Full name string. |
| `agent.iri` | Recommended in agent | Stable IRI for the person. |
| `agent.role` | Required in agent | Role of the agent in the production. See §5.2 for role vocabulary. |
| `note` | Optional | Free-text note. |

### 9.3 Transformer type vocabulary

| Value | Meaning | Deterministic? |
|---|---|---|
| `llm` | Large language model (any provider/model) | No |
| `xslt` | XSLT transformation | Yes |
| `sparql` | SPARQL CONSTRUCT, UPDATE, or inference rule | Yes |
| `shacl` | SHACL validation or rule application | Yes |
| `service` | External API or web service call | Varies |
| `human` | Human authoring or annotation | No |
| `composite` | Orchestrated pipeline of multiple transformer types | Varies |
| `script` | Custom code (Python, JavaScript, etc.) | Varies |

Non-deterministic transformer types (especially `llm` and `human`) make strict reproducibility impossible. The process stamp documents this honestly rather than concealing it. A consumer reading the stamp can calibrate their trust in the output accordingly.

### 9.4 Input role vocabulary

| Value | Meaning |
|---|---|
| `primary` | The principal data input being transformed or processed. |
| `constraint` | A SHACL shapes graph, schema, or other normative constraint that the output must satisfy. |
| `context` | Background knowledge or contextual information used to inform the transformation. |
| `evidence` | Observational or empirical data from which assertions in the output are derived. |
| `reference` | A reference document consulted but not directly transformed. |
| `template` | A template or scaffold whose structure the output follows. |

Multiple inputs of the same role are permitted. A single input may carry multiple roles only if genuinely appropriate — prefer separate entries.

### 9.5 Process stamp and PROV-O

The process stamp is a YAML projection of a PROV-O provenance record. The mapping is exact and intentional:

| Process stamp field | PROV-O equivalent |
|---|---|
| DataBook document | `prov:Entity` |
| `process` block as a whole | `prov:Activity` |
| `process.transformer_iri` | `prov:wasAssociatedWith` (the software agent) |
| `process.inputs[n].iri` | `prov:used` |
| `process.timestamp` | `prov:endedAtTime` |
| `process.agent.iri` | `prov:wasAssociatedWith` (the human agent) |

Because input IRIs are themselves DataBook IRIs, provenance chains are graph-traversable: given any DataBook, you can follow the `process.inputs` IRI chain back through the full production history.

---

## 10. The Manifest and Dependency Graph Pattern

When a DataBook is the product of a pipeline, or is itself the specification of a pipeline, its dependencies can be represented as a fenced RDF block using a simple build vocabulary. This manifest block is itself a graph — and because it is RDF, the dependency structure is SPARQL-queryable.

### 10.1 Build namespace

The recommended build vocabulary uses the `build:` prefix:

```turtle
@prefix build: <https://databook.org/ns/build#> .
```

Core build classes and properties:

| Term | Type | Description |
|---|---|---|
| `build:Target` | Class | A DataBook that is a build goal — the intended output. |
| `build:Stage` | Class | An intermediate DataBook in a pipeline. |
| `build:Source` | Class | A DataBook that is a raw input with no DataBook-format dependencies. |
| `build:Manifest` | Class | The manifest DataBook itself. |
| `build:dependsOn` | Property | Links a Target or Stage to its input DataBook IRIs. |
| `build:transformer` | Property | Links a Stage to the transformer type string used to produce it. |
| `build:produces` | Property | Links a Stage to its output DataBook IRI. |
| `build:order` | Property | Integer ordering hint for stages that do not have explicit dependency relationships. |

### 10.2 Manifest block example

````markdown
```manifest
<!-- databook:id: pipeline-manifest -->
@prefix build: <https://databook.org/ns/build#> .
@prefix db: <https://example.org/databooks/> .

db:compiled-ontology-v1 a build:Target ;
    build:dependsOn db:inference-rules-v1,
                    db:shacl-shapes-v1 .

db:inference-rules-v1 a build:Stage ;
    build:transformer "sparql" ;
    build:dependsOn db:taxonomy-fragment-v1 .

db:shacl-shapes-v1 a build:Stage ;
    build:transformer "llm" ;
    build:dependsOn db:taxonomy-fragment-v1 .

db:taxonomy-fragment-v1 a build:Source .
```
````

### 10.3 Querying the manifest

Because the manifest is RDF, it is SPARQL-queryable:

```sparql
# Find all DataBooks that depend on a changed source
PREFIX build: <https://databook.org/ns/build#>
PREFIX db: <https://example.org/databooks/>

SELECT ?affected WHERE {
    ?affected build:dependsOn+ db:taxonomy-fragment-v1 .
}
```

```sparql
# Compute the full transitive closure of a build target
PREFIX build: <https://databook.org/ns/build#>
PREFIX db: <https://example.org/databooks/>

SELECT ?dep WHERE {
    db:compiled-ontology-v1 build:dependsOn+ ?dep .
}
ORDER BY ?dep
```

### 10.4 Manifest DataBook as a first-class artifact

A manifest can be its own DataBook — a DataBook whose primary data block is a build manifest graph. This is the canonical pattern for book compilation: a Leanpub-style book is a manifest DataBook whose `build:dependsOn` triples point to chapter DataBooks, appendix DataBooks, and taxonomy DataBooks. The manifest is the holonic boundary that makes them a coherent whole.

---

## 11. Encryption Profile

The DataBook core specification reserves the YAML `encryption` key and the `encrypted`, `encrypted-turtle`, and `encrypted-jsonld` fence labels for a designed-in encryption profile. The cryptographic implementation details of the encryption profile are out of scope for the core specification; this section documents the interface points the core spec must define to enable the profile without requiring it.

### 11.1 Design principles

- Encryption is **selective by default**: a DataBook may contain both plaintext and encrypted blocks. The structural metadata in plaintext blocks (cycle definitions, taxonomy labels, entity counts) is available to unauthenticated consumers; sensitive payloads (participant data, proprietary business rules) are protected.
- Encrypted blocks are **opaque to non-encryption-aware parsers**: a parser that does not support the encryption profile must skip encrypted blocks without error. The document remains structurally valid and partially useful.
- The `encryption` frontmatter key is **reserved**: parsers must not repurpose it for other uses.
- The **manifest is in frontmatter, not in the block**: this allows a parser to determine what decryption is possible before streaming through the document body.
- Encryption is a **profile on top of core**, not a required feature. A DataBook with no `encryption` key is a valid DataBook.

### 11.2 Encryption frontmatter structure

```yaml
encryption:
  profile: rsa-oaep-256-aes-gcm    # encryption algorithm suite identifier
  key_id: https://example.org/keys/public/2026-04  # public key reference IRI
  scope: selective                  # 'full' | 'selective' | 'none'
  blocks:
    - block_id: results-block       # matches databook:id in the block header
      encrypted_media_type: text/turtle
      iv: <base64-encoded IV>
      auth_tag: <base64-encoded GCM auth tag>
      encrypted_key: <base64-encoded RSA-wrapped AES session key>
    - block_id: provenance-block
      encrypted_media_type: application/ld+json
      iv: <base64>
      auth_tag: <base64>
      encrypted_key: <base64>
```

The two-layer key scheme (RSA public-key wrapping of a per-DataBook AES session key) means rotating the RSA key pair requires only re-encrypting the `encrypted_key` values in frontmatter; the block ciphertext is unchanged. A single key pair can protect an entire DataBook library.

### 11.3 Encrypted block structure

An encrypted block uses the `encrypted`, `encrypted-turtle`, or `encrypted-jsonld` fence label. The content is base64-encoded ciphertext. The `databook:id` comment key must match the `block_id` in the frontmatter `encryption.blocks` entry.

````markdown
```encrypted-turtle
<!-- databook:id: results-block -->
T2xkSm9lQ3J5cHRvZ3JhcGh5V2FzSGVyZUJ1dE5vd1dlVXNlQUVTLTI1Ni1HQ00=
```
````

### 11.4 Parser contract for encrypted blocks

A parser supporting the encryption profile must:

1. Read and parse the full `encryption` frontmatter before processing any block.
2. For each encrypted block encountered, match its `databook:id` to the frontmatter `encryption.blocks` entry.
3. Resolve the `key_id` IRI to retrieve the RSA public/private key material.
4. Decrypt `encrypted_key` using RSA-OAEP to recover the AES session key.
5. Decrypt the block content using AES-256-GCM with the `iv` and verify against `auth_tag`. Abort and raise on authentication tag mismatch — this is not a recoverable error.
6. Parse the decrypted bytes as the `encrypted_media_type` in-memory only.
7. Zeroize the AES session key from memory after loading.

Encrypted blocks must never be written to disk in plaintext by the host system. The `.databook.md` file is the ciphertext carrier; the session store holds the plaintext graph for the duration of the session only.

---

## 12. PROV-O Alignment

DataBooks are designed to participate in W3C PROV-O provenance infrastructure without requiring PROV-O to be loaded as a dependency. The YAML process stamp is a human-readable projection of the PROV graph that the DataBook represents. The mapping is complete enough that a PROV-O graph can be mechanically derived from a DataBook's frontmatter.

### 12.1 PROV-O mapping table

| DataBook concept | PROV-O term | Notes |
|---|---|---|
| The DataBook document | `prov:Entity` | The document IRI (`id` field) is the entity IRI. |
| Production activity | `prov:Activity` | Implicit, identified by timestamp and process block. |
| `process.transformer_iri` | `prov:wasAssociatedWith` | Links the activity to the software agent. |
| `process.agent.iri` | `prov:wasAssociatedWith` | Links the activity to the human agent. |
| `process.inputs[n].iri` | `prov:used` | The activity used these entities as inputs. |
| `process.timestamp` | `prov:endedAtTime` | When the activity completed. |
| `created` | `prov:generatedAtTime` | When the entity (document) came into being. |
| One DataBook citing another | `prov:wasDerivedFrom` | When the output is derived from a specific input. |

### 12.2 Provenance chain traversal

Because `process.inputs[n].iri` values are themselves DataBook IRIs, and those DataBooks carry their own process stamps, provenance chains are graph-traversable:

```
DataBook-C  → process.inputs → DataBook-B
DataBook-B  → process.inputs → DataBook-A
DataBook-A  → process.inputs → (original source IRIs)
```

A SPARQL query over the full provenance graph can compute the complete lineage of any DataBook: what transformers produced it, what inputs those transformers consumed, and transitively back to the original sources.

### 12.3 RDF 1.2 reification and in-graph provenance

Within the data blocks of a DataBook, individual triples may carry provenance annotations using RDF 1.2 Turtle reification syntax:

```turtle
ex:MyEntity ex:hasProperty "value"
    ~ ex:reifier-1
    {| dcterms:date "2026-04-12"^^xsd:date ;
       rdfs:comment "Derived from session telemetry."@en |} .
```

This is complementary to the document-level YAML process stamp. The YAML stamp covers the DataBook as a whole; in-graph reification covers individual assertion-level provenance where finer granularity is warranted.

---

## 13. Parser Behavior and Graceful Degradation

A DataBook is designed to remain useful to parsers that understand only part of the specification. The graceful degradation contract:

| Parser capability | Behavior |
|---|---|
| Plain Markdown renderer | Renders the document as formatted prose with code blocks displayed but not executed. All content is human-readable. |
| YAML frontmatter-aware renderer | Also renders the frontmatter as structured metadata. Title, author, and description are extracted and displayed. |
| DataBook-aware parser (core) | Extracts typed blocks, loads graph data into a session store, executes SPARQL blocks, and resolves block identifiers. Ignores encrypted blocks gracefully. |
| DataBook-aware parser (encryption profile) | Also decrypts encrypted blocks and loads them into the session store under their named graph IRIs. |
| RDF 1.2 compliant parser (e.g., Jena 6.0) | Fully processes RDF 1.2 Turtle reification annotations. |
| RDF 1.1 parser (e.g., rdflib ≤6) | Processes the base graph. Reification annotation blocks cause parse errors. Strip `~ reifier {| ... |}` patterns before passing to 1.1 parsers. |

### 13.1 Required parser behaviors

A conformant DataBook core parser must:

- Parse the YAML frontmatter as well-formed YAML before processing the body.
- Identify fenced blocks by their opening label and route them to the appropriate sub-parser.
- Treat unrecognised fence labels as display code blocks and not raise errors on encountering them.
- Treat `encrypted` family labels as opaque if the encryption profile is not supported.
- Ignore unrecognised YAML frontmatter keys without error.
- Ignore unrecognised `databook:` comment keys within block headers without error.
- Process `databook:id` comment keys and make blocks addressable by the resulting identifier.

### 13.2 Error handling

| Condition | Required behavior |
|---|---|
| Malformed YAML frontmatter | Raise parse error. The document is not a valid DataBook. |
| Missing `id`, `title`, `type`, or `version` | Raise validation error. These are required identity fields. |
| `type` field not `databook` | The document is not a DataBook. Do not process as one. |
| Missing `process` stamp when data blocks are present | Emit a warning. Do not raise an error. The document is structurally valid but provenance-incomplete. |
| `graph.triple_count` mismatch | Emit a warning. Load the data. This is an informational field, not a hard constraint. |
| Encrypted block without matching frontmatter entry | Raise a validation error. The block cannot be safely identified. |
| Encryption auth tag mismatch | Raise an error. Do not load the block. This is a security-critical failure. |

---

## 14. The Holonic Connection

DataBooks are the practical instantiation of holonic boundary conditions in a knowledge graph architecture. Each DataBook is a holon in the Koestlerian sense: a whole unto itself (self-contained, self-describing, addressable) and a part of a larger whole (composable into pipelines, libraries, and manifests).

The three-layer structure of a DataBook maps directly onto the holonic graph model:

| DataBook layer | Holonic layer | Function |
|---|---|---|
| YAML frontmatter | Context layer | Carries the metadata and boundary conditions that define the holon's identity and scope |
| Fenced data blocks | Domain layer | The structured content — the holon's internal graph reality |
| Prose | Scene layer | The human-facing projection — the surface accessible to unaided reading |

A pipeline of DataBooks is a holarchy: each stage is a holon that consumes parent holons and produces child holons. The manifest DataBook is the holonic boundary condition for the pipeline as a whole — it is what makes a collection of DataBooks a coherent system rather than a pile of files.

The encryption profile reinforces this: encrypted blocks define a nested boundary within the DataBook holon. The outer boundary (the document) is accessible to anyone; the inner boundary (the encrypted block) is accessible only to key holders. This is the holonic property of partial transparency applied to data architecture.

DataBooks do not require the holonic graph model to be useful — they are a practical pattern with or without the theoretical framing. But they are most coherent when understood as holons: bounded, self-describing information units that compose cleanly at scale.

---

## 15. Complete Annotated Example

The following is a minimal but complete DataBook demonstrating all core conventions.

````markdown
---
id: https://example.org/databooks/colour-taxonomy-v1
title: "Colour Terms Taxonomy Fragment"
type: databook
version: 1.0.0
created: 2026-04-12

author:
  - name: Kurt Cagle
    iri: https://holongraph.com/people/kurt-cagle
    role: orchestrator
  - name: Chloe Shannon
    iri: https://holongraph.com/people/chloe-shannon
    role: transformer

license: CC-BY-4.0
domain: https://example.org/taxonomy/colour/
subject:
  - colour taxonomy
  - SKOS
description: >
  A minimal SKOS taxonomy fragment for colour terms, demonstrating
  the DataBook format conventions. Produced as an annotated example
  for the DataBook format reference guide.

graph:
  namespace: https://example.org/taxonomy/colour/
  named_graph: https://example.org/databooks/colour-taxonomy-v1#graph
  triple_count: 14
  subjects: 4
  rdf_version: "1.1"
  turtle_version: "1.1"
  reification: false

shapes:
  - https://example.org/shapes/SkosConceptSchemeShape
  - https://example.org/shapes/SkosConceptShape

process:
  transformer: "Claude Sonnet 4.6"
  transformer_type: llm
  transformer_iri: https://api.anthropic.com/v1/models/claude-sonnet-4-6
  inputs:
    - iri: https://example.org/databooks/databook-format-reference-v1
      role: template
      description: "DataBook format reference guide used to structure this example"
  timestamp: 2026-04-12T12:00:00Z
  agent:
    name: Chloe Shannon
    iri: https://holongraph.com/people/chloe-shannon
    role: orchestrator
---

## Overview

This DataBook carries a small SKOS concept scheme for colour terms.
It is intended as an annotated example of the DataBook format, not
as a production taxonomy.

The `colour:ColourScheme` concept scheme contains two top concepts
(`colour:WarmColour` and `colour:CoolColour`) and two narrow concepts
(`colour:Red` and `colour:Blue`).

## Primary Data

```turtle
<!-- databook:id: colour-taxonomy-block -->
<!-- databook:graph: https://example.org/databooks/colour-taxonomy-v1#graph -->
@prefix rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix skos:   <http://www.w3.org/2004/02/skos/core#> .
@prefix colour: <https://example.org/taxonomy/colour/> .

colour:ColourScheme a skos:ConceptScheme ;
    skos:prefLabel "Colour Terms"@en .

colour:WarmColour a skos:Concept ;
    skos:inScheme      colour:ColourScheme ;
    skos:prefLabel     "Warm Colour"@en ;
    skos:topConceptOf  colour:ColourScheme .

colour:CoolColour a skos:Concept ;
    skos:inScheme      colour:ColourScheme ;
    skos:prefLabel     "Cool Colour"@en ;
    skos:topConceptOf  colour:ColourScheme .

colour:Red a skos:Concept ;
    skos:inScheme  colour:ColourScheme ;
    skos:prefLabel "Red"@en ;
    skos:broader   colour:WarmColour .

colour:Blue a skos:Concept ;
    skos:inScheme  colour:ColourScheme ;
    skos:prefLabel "Blue"@en ;
    skos:broader   colour:CoolColour .
```

## Queries

Retrieve all concepts with their broader categories:

```sparql
PREFIX skos:   <http://www.w3.org/2004/02/skos/core#>
PREFIX colour: <https://example.org/taxonomy/colour/>

SELECT ?concept ?label ?broader ?broaderLabel WHERE {
    ?concept skos:inScheme colour:ColourScheme ;
             skos:prefLabel ?label .
    OPTIONAL {
        ?concept skos:broader ?broader .
        ?broader skos:prefLabel ?broaderLabel .
    }
}
ORDER BY ?broaderLabel ?label
```

## Usage

Load with rdflib:

```python
import rdflib
g = rdflib.Graph()
g.parse("colour-taxonomy-v1.databook.md", format="turtle")
```

> **Note:** Standard rdflib will attempt to parse the Markdown as Turtle
> and will fail. Extract the fenced block content first, then parse.
> A DataBook-aware loader handles this automatically.
````

---

## 16. Quick Reference

### Minimum viable DataBook

```yaml
---
id: https://example.org/databooks/my-databook
title: "My DataBook"
type: databook
version: 1.0.0
created: 2026-04-12
process:
  transformer: human
  transformer_type: human
  inputs: []
  timestamp: 2026-04-12T12:00:00Z
---
```

````
```turtle
@prefix ex: <https://example.org/> .
ex:Thing a ex:Class .
```
````

### Fence label quick reference

| Label | Use for |
|---|---|
| `turtle` | RDF Turtle 1.1 data |
| `turtle12` | RDF Turtle 1.2 data (with reification annotations) |
| `json-ld` | JSON-LD data |
| `trig` | Named graph data |
| `sparql` | SPARQL queries |
| `shacl` | SHACL shapes |
| `manifest` | Build dependency graph |
| `prompt` | LLM prompt template |
| `encrypted-turtle` | Encrypted Turtle payload |
| `encrypted-jsonld` | Encrypted JSON-LD payload |

### Transformer type quick reference

| Value | Deterministic |
|---|---|
| `llm` | No |
| `xslt` | Yes |
| `sparql` | Yes |
| `shacl` | Yes |
| `service` | Varies |
| `human` | No |
| `composite` | Varies |
| `script` | Varies |

### Input role quick reference

| Value | Meaning |
|---|---|
| `primary` | Principal data input |
| `constraint` | Schema or shapes graph |
| `context` | Background knowledge |
| `evidence` | Empirical basis |
| `reference` | Consulted but not transformed |
| `template` | Structural scaffold |

### Reserved YAML keys

The following frontmatter keys are reserved by the DataBook specification. Third-party extensions should use a namespaced key (`myprefix_key`) to avoid collisions.

`id` · `title` · `type` · `version` · `created` · `author` · `license` · `domain` · `subject` · `description` · `graph` · `shapes` · `process` · `encryption`

### Reserved `databook:` comment keys

`databook:id` · `databook:graph` · `databook:label` · `databook:base` · `databook:import` · `databook:encoding` · `databook:encrypted-media-type` · `databook:key-ref`

---

*DataBook specification version 0.9. This document is the internal consistency reference. A revised version will be submitted for publication in The Ontologist. For questions or proposed amendments, open an issue at `https://github.com/holongraph/databook-spec`.*
