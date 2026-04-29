<html>
<body>
<!--StartFragment--><html><head></head><body><h1>FAQ</h1>
<p>Common questions and objections about TERSE, answered directly.</p>
<hr>
<h2>General</h2>
<h3>Is TERSE just JSON with less syntax?</h3>
<p>No. JSON was designed for human-readable data interchange between systems. TERSE was designed for LLM context efficiency. The goals are different, which leads to different design decisions.</p>
<p>JSON prioritizes:</p>
<ul>
<li>Universal parser support</li>
<li>Human editability</li>
<li>Schema validation ecosystem</li>
</ul>
<p>TERSE prioritizes:</p>
<ul>
<li>Token density for LLM contexts</li>
<li>Deterministic output</li>
<li>Composability of structured blocks</li>
</ul>
<p>You would not replace JSON in your API contracts or config files with TERSE. You would use TERSE when injecting structured data into LLM prompts where token cost matters.</p>
<hr>
<h3>Why not just use YAML? It's also compact.</h3>
<p>YAML is more compact than JSON but introduces ambiguity that is problematic for LLM parsing:</p>
<pre><code class="language-yaml"># YAML — what type is this?
active: true      # boolean? string?
score: 1.0        # float? string?
id: 007           # integer? string with leading zero?
</code></pre>
<p>TERSE is unambiguous by design: <code>active:true</code> is always boolean, <code>score:1.0</code> is always float, <code>id:"007"</code> is always a quoted string. Determinism matters when an LLM needs to reason about the structure, not just read it.</p>
<p>YAML also has significant whitespace sensitivity and multiline edge cases that make it fragile in prompt contexts where indentation can be corrupted by token sampling.</p>
<hr>
<h3>Why not just minify JSON by removing whitespace?</h3>
<p>Minified JSON still carries structural tokens that add no reasoning signal:</p>
<pre><code># Minified JSON — 31 tokens
{"name":"rudson","role":"architect","active":true}

# TERSE — 18 tokens
name:rudson role:architect active:true
</code></pre>
<p>The quotes around keys, the colons after each key, and the braces are all tokens. TERSE eliminates them. The reduction is real, not cosmetic.</p>
<hr>
<h3>What is the actual token reduction?</h3>
<p>Benchmarked on representative structured data:</p>

Data type | JSON tokens | TERSE tokens | Reduction
-- | -- | -- | --
Flat object (5 fields) | ~47 | ~21 | 55%
Nested object (3 levels) | ~120 | ~58 | 52%
Array of objects (10 items) | ~380 | ~190 | 50%
MCP tool definition | ~195 | ~65 | 66%


<p>Caveat: this is a TF-IDF simulation, not an LLM benchmark. Directional evidence, not a production performance claim.</p>
<hr>
<h3>Does TTC support lossless round-trip conversion from MCP JSON Schema?</h3>
<p>Not fully. The reference converter generates sensible defaults for ERR, OUT, WHEN, and TAGS — but these four fields carry information that MCP JSON Schema does not contain. Full round-trip requires explicit server-side annotation.</p>
<p>TTC is an enriched reformulation of the tool contract, not a compression of MCP JSON Schema. The converter handles the mechanical transformation; the semantic enrichment (especially ERR and WHEN) requires authoring.</p>
<hr>
<h2>Design Decisions</h2>
<h3>Why does TERSE omit parameter descriptions?</h3>
<p>In MCP JSON Schema, parameter descriptions like <code>"description": "The recipient email address or comma-separated list of addresses"</code> consume 15–20 tokens per parameter. For a tool with 5 parameters, that is 75–100 tokens of prose that the LLM rarely needs to reason about tool selection or invocation.</p>
<p>TERSE replaces this with typed parameter names: <code>to:string</code>. The combination of a descriptive parameter name + the tool's PURPOSE and WHEN fields provides sufficient signal for the LLM to construct valid calls in the vast majority of cases.</p>
<p>Validation of inputs remains a server concern, not a context concern.</p>
<hr>
<h3>Who should use TERSE?</h3>
<p><strong>Good fit:</strong></p>
<ul>
<li>Developers building agentic systems with large tool catalogs</li>
<li>Teams running LLM inference on local or smaller models</li>
<li>Systems with multi-agent pipelines where context is passed between agents</li>
<li>Cost-sensitive production deployments</li>
</ul>
<p><strong>Not the right tool:</strong></p>
<ul>
<li>Replacing JSON in API contracts or persistent storage</li>
<li>Human-edited configuration files</li>
<li>Systems where JSON ecosystem tooling (validators, IDEs, schemas) is critical</li>
</ul>
<hr>
<h2>Contributing and Roadmap</h2>
<h3>Where is the roadmap?</h3>
<p>See the <a href="https://claude.ai/chat/Changelog">Changelog</a> page for version history and the <a href="https://claude.ai/chat/Home">Home</a> page for planned extensions.</p>
<p>Current roadmap highlights:</p>
<ul>
<li><strong>v1.1</strong> — WHEN normative verb annex + ALIAS field</li>
<li><strong>v1.2</strong> — EXAMPLE block for few-shot tool use</li>
<li><strong>v1.3</strong> — AUTH and CHAIN annotations</li>
</ul>
<hr>
<h3>How do I report an issue or suggest a change?</h3>
<p>Open an issue at <a href="https://github.com/RudsonCarvalho/terse-format/issues">github.com/RudsonCarvalho/terse-format/issues</a>.</p>
<p>For spec changes, describe the use case driving the change — not just the proposed syntax. Design decisions in TERSE are driven by concrete LLM context efficiency problems, not by syntactic preference.</p></body></html><!--EndFragment-->
</body>
</html># FAQ

Common questions and objections about TERSE, answered directly.

---

## General

### Is TERSE just JSON with less syntax?

No. JSON was designed for human-readable data interchange between systems. TERSE was designed for LLM context efficiency. The goals are different, which leads to different design decisions.

JSON prioritizes:
- Universal parser support
- Human editability
- Schema validation ecosystem

TERSE prioritizes:
- Token density for LLM contexts
- Deterministic output
- Composability of structured blocks

You would not replace JSON in your API contracts or config files with TERSE. You would use TERSE when injecting structured data into LLM prompts where token cost matters.

---

### Why not just use YAML? It's also compact.

YAML is more compact than JSON but introduces ambiguity that is problematic for LLM parsing:

```yaml
# YAML — what type is this?
active: true      # boolean? string?
score: 1.0        # float? string?
id: 007           # integer? string with leading zero?
```

TERSE is unambiguous by design: `active:true` is always boolean, `score:1.0` is always float, `id:"007"` is always a quoted string. Determinism matters when an LLM needs to reason about the structure, not just read it.

YAML also has significant whitespace sensitivity and multiline edge cases that make it fragile in prompt contexts where indentation can be corrupted by token sampling.

---

### Why not just minify JSON by removing whitespace?

Minified JSON still carries structural tokens that add no reasoning signal:

```
# Minified JSON — 31 tokens
{"name":"rudson","role":"architect","active":true}

# TERSE — 18 tokens
name:rudson role:architect active:true
```

The quotes around keys, the colons after each key, and the braces are all tokens. TERSE eliminates them. The reduction is real, not cosmetic.

---

### What is the actual token reduction?

Benchmarked on representative structured data:

| Data type | JSON tokens | TERSE tokens | Reduction |
|-----------|------------|--------------|-----------|
| Flat object (5 fields) | ~47 | ~21 | 55% |
| Nested object (3 levels) | ~120 | ~58 | 52% |
| Array of objects (10 items) | ~380 | ~190 | 50% |
| MCP tool definition | ~195 | ~65 | 66% |

Reduction varies with data shape. Deeply nested structures with long string values show smaller gains. Flat objects with short values show the largest gains.

---

## Token Cost and Caching

### LLM APIs have prompt caching. Doesn't that solve the cost problem?

Partially. Prompt caching reduces the **financial cost** of static context blocks to approximately 10% of the base rate. It does not reduce the **attention cost**.

Cached tokens still occupy the context window and are processed by the attention mechanism on every request. A 13,500-token tool catalog consumes:
- 6.75% of a 200k context window
- 84% of a 16k context window

...cached or not.

Additionally, prompt caching requires a static block to produce cache hits. If you use dynamic tool retrieval (selecting different tools per request based on user intent), the cache breaks on every different selection. TERSE's compact format makes dynamic retrieval practical at lower cost.

**Summary: caching and TERSE are complementary. Caching reduces financial cost of static catalogs. TERSE reduces attention cost and enables dynamic patterns that caching cannot serve.**

---

### Does TERSE matter if I use a model with a large context window?

Less for large-context models on simple tasks. More for:

- **Local and smaller models** (Qwen 7B, Llama 3, Mistral) — no caching, narrow windows, where every token is critical
- **Long conversations** — context pressure accumulates over turns regardless of window size
- **Multi-agent pipelines** — context is passed between agents; overhead compounds
- **Cost-sensitive production systems** — even at 10% cached price, 13,500 tokens × millions of requests adds up

---

## [TTC Extension](https://claude.ai/chat/TTC-Extension)

### What is TTC?

TERSE Tool Catalog — an extension that defines a compact format for MCP (Model Context Protocol) tool definitions. Instead of injecting verbose JSON Schema tool definitions into the LLM context, you inject TTC blocks.

→ See the [TTC Extension](TTC-Extension) page for full documentation.

---

### TTC adds new fields (ERR, WHEN, TAGS). Doesn't that reduce the savings?

Yes, and this is the right question to ask.

TTC is not pure compression. It is **context-budget reallocation**:

```
MCP JSON Schema:     ~195 tokens per tool
  (nesting, quotes, verbose param descriptions,
   JSON Schema constraints)

TTC without new fields:  ~35 tokens
TTC with all fields:     ~65 tokens

The 30-token reinvestment buys:
  ERR  → failure contract (absent from MCP JSON Schema)
  WHEN → selection trigger (absent from MCP JSON Schema)
  TAGS → retrieval taxonomy (absent from MCP JSON Schema)
```

Net result: 195 → 65 tokens. Still 66.6% reduction. But the 65 tokens carry higher **reasoning signal** than the original 195 — because the removed content (verbose parameter descriptions, JSON Schema constraints) serves human documentation, not LLM reasoning.

---

### The WHEN field is just the description rewritten. Is it really useful?

Partially correct — and worth being honest about.

For small curated catalogs with a capable LLM, the WHEN field adds marginal value. The LLM can infer trigger intent from a well-written description.

For large catalogs (20+ tools) or RAG-over-tools systems, WHEN adds real value because:

1. **Structured field = better retrieval** — semantic search over a dedicated trigger field outperforms parsing trigger intent from a free-form description blob
2. **Normative vocabulary** — TTC v1.0 defines a controlled pattern (`user [wants|requests|asks|needs|intends] to [action] [object]`) that enforces inter-server consistency

Simulation (TF-IDF cosine similarity proxy, 12 tools, 36 queries):

| Condition | Accuracy |
|-----------|----------|
| MCP free-form description | 63.9% |
| TTC WHEN controlled vocabulary | 72.2% |
| Delta | +8.3 pp |

Caveat: this is a TF-IDF simulation, not an LLM benchmark. Directional evidence, not a production performance claim.

---

### Does TTC support lossless round-trip conversion from MCP JSON Schema?

Not fully. The reference converter generates sensible defaults for ERR, OUT, WHEN, and TAGS — but these four fields carry information that MCP JSON Schema does not contain. Full round-trip requires explicit server-side annotation.

TTC is an enriched reformulation of the tool contract, not a compression of MCP JSON Schema. The converter handles the mechanical transformation; the semantic enrichment (especially ERR and WHEN) requires authoring.

---

## Design Decisions

### Why does TERSE omit parameter descriptions?

In MCP JSON Schema, parameter descriptions like `"description": "The recipient email address or comma-separated list of addresses"` consume 15–20 tokens per parameter. For a tool with 5 parameters, that is 75–100 tokens of prose that the LLM rarely needs to reason about tool selection or invocation.

TERSE replaces this with typed parameter names: `to:string`. The combination of a descriptive parameter name + the tool's PURPOSE and WHEN fields provides sufficient signal for the LLM to construct valid calls in the vast majority of cases.

Validation of inputs remains a server concern, not a context concern.

---

### Who should use TERSE?

**Good fit:**
- Developers building agentic systems with large tool catalogs
- Teams running LLM inference on local or smaller models
- Systems with multi-agent pipelines where context is passed between agents
- Cost-sensitive production deployments

**Not the right tool:**
- Replacing JSON in API contracts or persistent storage
- Human-edited configuration files
- Systems where JSON ecosystem tooling (validators, IDEs, schemas) is critical

---

## Contributing and Roadmap

### Where is the roadmap?

See the [[Changelog](https://claude.ai/chat/Changelog)](Changelog) page for version history and the [[Home](https://claude.ai/chat/Home)](Home) page for planned extensions.

Current roadmap highlights:
- **v1.1** — WHEN normative verb annex + ALIAS field
- **v1.2** — EXAMPLE block for few-shot tool use
- **v1.3** — AUTH and CHAIN annotations

---

### How do I report an issue or suggest a change?

Open an issue at [[github.com/RudsonCarvalho/terse-format/issues](https://github.com/RudsonCarvalho/terse-format/issues)](https://github.com/RudsonCarvalho/terse-format/issues).

For spec changes, describe the use case driving the change — not just the proposed syntax. Design decisions in TERSE are driven by concrete LLM context efficiency problems, not by syntactic preference.