<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TERSE Format — Wiki</h1>
<blockquote>
<p><strong>Token-Efficient Recursive Serialization Encoding</strong><br>
A compact, LLM-native format designed for maximum information density with minimum token cost.</p>
</blockquote>
<hr>
<h2>What is TERSE?</h2>
<p>TERSE is a structured serialization format built for LLM contexts. Where JSON uses structural tokens — braces, quotes, colons, nesting — to represent data, TERSE uses a dense, deterministic notation that carries the same information in 30–55% fewer tokens.</p>
<p>It is not a compression algorithm. It is a format redesigned from first principles for the way LLMs read and reason about structured data.</p>
<p><strong>DOI (Core Spec):</strong> <a href="https://doi.org/10.5281/zenodo.19058364">10.5281/zenodo.19058364</a><br>
<strong>License:</strong> CC BY 4.0<br>
<strong>Repository:</strong> <a href="https://github.com/RudsonCarvalho/terse-format">github.com/RudsonCarvalho/terse-format</a></p>
<hr>
<h2>Core Principles</h2>

Principle | Description
-- | --
Density | Maximum information per token
Determinism | Identical input always produces identical output
Human-readability | Parseable by humans and machines alike
Composability | Blocks compose into larger structures without ambiguity
LLM-native | Designed for how LLMs attend to structured context, not for how humans write config files


<hr>
<p><em>Authored by <a href="https://github.com/RudsonCarvalho">Rudson Kiyoshi Souza Carvalho</a></em><br>
<em>Published under CC BY 4.0</em></p></body></html><!--EndFragment-->
</body>
</html># TERSE Format — Wiki

> **Token-Efficient Recursive Serialization Encoding**  
> A compact, LLM-native format designed for maximum information density with minimum token cost.

---

## What is TERSE?

TERSE is a structured serialization format built for LLM contexts. Where JSON uses structural tokens — braces, quotes, colons, nesting — to represent data, TERSE uses a dense, deterministic notation that carries the same information in 30–55% fewer tokens.

It is not a compression algorithm. It is a format redesigned from first principles for the way LLMs read and reason about structured data.

**DOI (Core Spec):** [[10.5281/zenodo.19058364](https://doi.org/10.5281/zenodo.19058364)](https://doi.org/10.5281/zenodo.19058364)  
**License:** CC BY 4.0  
**Repository:** [[github.com/RudsonCarvalho/terse-format](https://github.com/RudsonCarvalho/terse-format)](https://github.com/RudsonCarvalho/terse-format)

---

## Core Principles

| Principle | Description |
|-----------|-------------|
| **Density** | Maximum information per token |
| **Determinism** | Identical input always produces identical output |
| **Human-readability** | Parseable by humans and machines alike |
| **Composability** | Blocks compose into larger structures without ambiguity |
| **LLM-native** | Designed for how LLMs attend to structured context, not for how humans write config files |

---

## Quick Comparison

```
JSON (47 tokens):
{
  "user": "rudson",
  "role": "architect",
  "active": true,
  "tags": ["ai", "governance"]
}

TERSE (21 tokens):
user:rudson role:architect active:true tags:[ai,governance]
```

---

## Extensions

| Extension | Version | Status | Description |
|-----------|---------|--------|-------------|
| [[TTC — TERSE Tool Catalog](https://claude.ai/chat/TTC-Extension)](TTC-Extension) | v1.0 | Stable | Compact MCP tool catalog format for LLM agents. 66.6% token reduction + ERR, WHEN, TAGS fields absent from MCP JSON Schema. |
| TERSE-SCHEMA | planned | Roadmap | Schema validation for TERSE documents |

---

## Reference Implementations

| Language | Location | Status |
|----------|----------|--------|
| TypeScript | `/implementations/typescript` | Available |
| Python | `/implementations/python` | Available |
| Java | `/implementations/java` | Available |
| Go | `/implementations/go` | Available |

---

## Documentation

| Page | Description |
|------|-------------|
| [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) | Use TERSE in 5 minutes |
| [[Core Spec](https://claude.ai/chat/Core-Spec)](Core-Spec) | Full specification with ABNF grammar |
| [[TTC Extension](https://claude.ai/chat/TTC-Extension)](TTC-Extension) | TERSE Tool Catalog — tool contracts for agentic systems |
| [[Cookbook](https://claude.ai/chat/Cookbook)](Cookbook) | Practical recipes: MCP conversion, RAG integration, agent setup |
| [[Benchmark](https://claude.ai/chat/Benchmark)](Benchmark) | Token reduction data, methodology, reproduction instructions |
| [[FAQ](https://claude.ai/chat/FAQ)](FAQ) | Common objections answered: caching, YAML, information loss |
| [[Changelog](https://claude.ai/chat/Changelog)](Changelog) | Version history for core spec and extensions |

---

## Why TERSE?

LLM context windows are finite and expensive. Every token spent on structural syntax — braces, quotes, nesting — is a token not spent on reasoning. TERSE eliminates that overhead.

For **agentic systems** specifically, the TTC extension addresses a compounding problem: tool catalogs injected as MCP JSON Schema can consume 5,000–13,500 tokens before a single user instruction is processed. TTC reduces that by 66.6% while adding semantic fields — ERR, WHEN, TAGS — that MCP JSON Schema does not carry.

> *TERSE does not remove information. It removes the scaffolding around information.*

---

## Publications

| Title | DOI | Type |
|-------|-----|------|
| TERSE Format Specification | [[10.5281/zenodo.19058364](https://doi.org/10.5281/zenodo.19058364)](https://doi.org/10.5281/zenodo.19058364) | Specification |
| TTC — TERSE Tool Catalog Extension v1.0 | [[10.5281/zenodo.19869007](https://doi.org/10.5281/zenodo.19869007)](https://zenodo.org/records/19869008) | Standard |

---

## Status

| Component | Version | Stability |
|-----------|---------|-----------|
| Core spec | v0.7 | Stable |
| ABNF grammar | v0.7 | Stable — bug fixed (SP as separator, not terminator) |
| TTC extension | v1.0 | Stable |
| Reference implementations | v0.7 | Available |

---

*Authored by [[Rudson Kiyoshi Souza Carvalho](https://github.com/RudsonCarvalho)](https://github.com/RudsonCarvalho)*  
*Published under CC BY 4.0*