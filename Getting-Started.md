<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<p>Get up and running with TERSE in 5 minutes.</p>
<hr>
<h2>1. Understand the format in 60 seconds</h2>
<p>TERSE represents structured data as a flat sequence of <code>key:value</code> pairs. No braces. No quotes. No nesting overhead.</p>
<pre><code># JSON — 47 tokens
{
  "name": "rudson",
  "role": "architect",
  "active": true,
  "score": 9.5,
  "tags": ["ai", "governance", "systems"]
}

# TERSE — 21 tokens
name:rudson role:architect active:true score:9.5 tags:[ai,governance,systems]
</code></pre>
<p>Nested objects use <code>{ }</code> only when structure requires it — not as boilerplate:</p>
<pre><code># Nested
user:{name:rudson role:architect} project:{name:terse status:stable}
</code></pre>
<p>Arrays use <code>[ ]</code> with comma-separated values:</p>
<pre><code>tags:[ai,governance,systems]
matrix:[[1,2,3],[4,5,6]]
</code></pre>
<p>Null and empty:</p>
<pre><code>value:null
list:[]
</code></pre>
<hr>
<h2>2. Install a reference implementation</h2>
<h3>TypeScript / Node.js</h3>
<pre><code class="language-bash">npm install terse-format
</code></pre>
<pre><code class="language-typescript">import { parse, serialize } from 'terse-format';

const data = { name: 'rudson', role: 'architect', active: true };
const terse = serialize(data);
// → "name:rudson role:architect active:true"

const parsed = parse('name:rudson role:architect active:true');
// → { name: 'rudson', role: 'architect', active: 'true' }
</code></pre>
<h3>Python</h3>
<pre><code class="language-bash">pip install terse-format
</code></pre>
<pre><code class="language-python">from terse_format import parse, serialize

data = {"name": "rudson", "role": "architect", "active": True}
terse = serialize(data)
# → "name:rudson role:architect active:true"

parsed = parse("name:rudson role:architect active:true")
# → {"name": "rudson", "role": "architect", "active": "true"}
</code></pre>
<h3>Go</h3>
<pre><code class="language-bash">go get github.com/RudsonCarvalho/terse-format/go
</code></pre>
<pre><code class="language-go">import "github.com/RudsonCarvalho/terse-format/go/terse"

data := map[string]interface{}{
    "name": "rudson",
    "role": "architect",
    "active": true,
}
result := terse.Serialize(data)
// → "name:rudson role:architect active:true"
</code></pre>
<h3>Java</h3>
<pre><code class="language-xml">&lt;dependency&gt;
    &lt;groupId&gt;io.github.rudsoncarvalho&lt;/groupId&gt;
    &lt;artifactId&gt;terse-format&lt;/artifactId&gt;
    &lt;version&gt;0.7.0&lt;/version&gt;
&lt;/dependency&gt;
</code></pre>
<pre><code class="language-java">import io.github.rudsoncarvalho.terse.Terse;

Map&lt;String, Object&gt; data = Map.of("name", "rudson", "role", "architect");
String result = Terse.serialize(data);
// → "name:rudson role:architect"
</code></pre>
<hr>
<h2>3. Use TERSE in an LLM context</h2>
<p>The primary use case is injecting structured data into LLM prompts. Instead of:</p>
<pre><code class="language-python"># JSON — expensive
context = json.dumps({
    "user": {"name": "rudson", "role": "architect"},
    "session": {"id": "abc123", "active": True},
    "preferences": {"language": "pt", "format": "concise"}
})
# → 89 tokens
</code></pre>
<p>Use:</p>
<pre><code class="language-python"># TERSE — dense
context = "user:{name:rudson role:architect} session:{id:abc123 active:true} preferences:{language:pt format:concise}"
# → 38 tokens  (-57%)
</code></pre>
<p>Then reference in your prompt:</p>
<pre><code class="language-python">prompt = f"""
Given this context:
{context}

Answer the user's question concisely.
"""
</code></pre>
<hr>
<h2>4. Use the TTC Extension for tool catalogs</h2>
<p>If you are building an agentic system with MCP tools, the <strong>TTC extension</strong> reduces tool catalog overhead by 66.6%:</p>
<pre><code># MCP JSON Schema — ~195 tokens per tool
{
  "name": "gmail_send_email",
  "description": "Sends an email...",
  "input_schema": { ... }
}

# TTC — ~65 tokens per tool
TOOL gmail_send_email
  PURPOSE: send email via Gmail
  IN: to:string, subject:string, body:string, cc:string?
  OUT: message_id:string
  ERR: auth_failed | quota_exceeded | invalid_recipient
  WHEN: user wants to send or compose an email
  TAGS: gmail, email, communication
</code></pre>
<p>→ See the <a href="https://claude.ai/chat/TTC-Extension">TTC Extension</a> page for full documentation.</p>
<hr>
<h2>5. Type reference</h2>

Value | TERSE syntax | Example
-- | -- | --
String | key:value | name:rudson
String with spaces | key:"value with spaces" | title:"my project"
Integer | key:N | count:42
Float | key:N.N | score:9.5
Boolean | key:true / key:false | active:true
Null | key:null | value:null
Array | key:[v1,v2,v3] | tags:[ai,go,terse]
Nested object | key:{k:v k:v} | user:{name:r role:a}
Empty array | key:[] | list:[]
Empty object | key:{} | meta:{}


<hr>
<h2>6. ABNF grammar (quick reference)</h2>
<p>Full grammar in <a href="https://claude.ai/chat/Core-Spec">Core Spec</a>. Essential rules:</p>
<pre><code class="language-abnf">document    = *( pair SP ) pair
pair        = key ":" value
key         = 1*ALPHA *( ALPHA / DIGIT / "_" / "-" )
value       = scalar / array / object
scalar      = string / number / boolean / null
string      = bare-string / quoted-string
array       = "[" [ value *( "," value ) ] "]"
object      = "{" document "}"
</code></pre>
<p>SP is a separator between pairs, not a terminator. The last pair in a document has no trailing space.</p>
<hr>
<h2>Next steps</h2>
<ul>
<li><a href="https://claude.ai/chat/Core-Spec">Core Spec</a> — full specification and ABNF grammar</li>
<li><a href="https://claude.ai/chat/TTC-Extension">TTC Extension</a> — tool catalog format for agentic systems</li>
<li><a href="https://claude.ai/chat/Cookbook">Cookbook</a> — practical recipes for common use cases</li>
<li><a href="https://claude.ai/chat/FAQ">FAQ</a> — common questions and objections answered</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Getting Started

Get up and running with TERSE in 5 minutes.

---

## 1. Understand the format in 60 seconds

TERSE represents structured data as a flat sequence of `key:value` pairs. No braces. No quotes. No nesting overhead.

```
# JSON — 47 tokens
{
  "name": "rudson",
  "role": "architect",
  "active": true,
  "score": 9.5,
  "tags": ["ai", "governance", "systems"]
}

# TERSE — 21 tokens
name:rudson role:architect active:true score:9.5 tags:[ai,governance,systems]
```

Nested objects use `{ }` only when structure requires it — not as boilerplate:

```
# Nested
user:{name:rudson role:architect} project:{name:terse status:stable}
```

Arrays use `[ ]` with comma-separated values:

```
tags:[ai,governance,systems]
matrix:[[1,2,3],[4,5,6]]
```

Null and empty:

```
value:null
list:[]
```

---

## 2. Install a reference implementation

### TypeScript / Node.js

```bash
npm install terse-format
```

```typescript
import { parse, serialize } from 'terse-format';

const data = { name: 'rudson', role: 'architect', active: true };
const terse = serialize(data);
// → "name:rudson role:architect active:true"

const parsed = parse('name:rudson role:architect active:true');
// → { name: 'rudson', role: 'architect', active: 'true' }
```

### Python

```bash
pip install terse-format
```

```python
from terse_format import parse, serialize

data = {"name": "rudson", "role": "architect", "active": True}
terse = serialize(data)
# → "name:rudson role:architect active:true"

parsed = parse("name:rudson role:architect active:true")
# → {"name": "rudson", "role": "architect", "active": "true"}
```

### Go

```bash
go get github.com/RudsonCarvalho/terse-format/go
```

```go
import "github.com/RudsonCarvalho/terse-format/go/terse"

data := map[string]interface{}{
    "name": "rudson",
    "role": "architect",
    "active": true,
}
result := terse.Serialize(data)
// → "name:rudson role:architect active:true"
```

### Java

```xml
<dependency>
    <groupId>io.github.rudsoncarvalho</groupId>
    <artifactId>terse-format</artifactId>
    <version>0.7.0</version>
</dependency>
```

```java
import io.github.rudsoncarvalho.terse.Terse;

Map<String, Object> data = Map.of("name", "rudson", "role", "architect");
String result = Terse.serialize(data);
// → "name:rudson role:architect"
```

---

## 3. Use TERSE in an LLM context

The primary use case is injecting structured data into LLM prompts. Instead of:

```python
# JSON — expensive
context = json.dumps({
    "user": {"name": "rudson", "role": "architect"},
    "session": {"id": "abc123", "active": True},
    "preferences": {"language": "pt", "format": "concise"}
})
# → 89 tokens
```

Use:

```python
# TERSE — dense
context = "user:{name:rudson role:architect} session:{id:abc123 active:true} preferences:{language:pt format:concise}"
# → 38 tokens  (-57%)
```

Then reference in your prompt:

```python
prompt = f"""
Given this context:
{context}

Answer the user's question concisely.
"""
```

---

## 4. Use the TTC Extension for tool catalogs

If you are building an agentic system with MCP tools, the **TTC extension** reduces tool catalog overhead by 66.6%:

```
# MCP JSON Schema — ~195 tokens per tool
{
  "name": "gmail_send_email",
  "description": "Sends an email...",
  "input_schema": { ... }
}

# TTC — ~65 tokens per tool
TOOL gmail_send_email
  PURPOSE: send email via Gmail
  IN: to:string, subject:string, body:string, cc:string?
  OUT: message_id:string
  ERR: auth_failed | quota_exceeded | invalid_recipient
  WHEN: user wants to send or compose an email
  TAGS: gmail, email, communication
```

→ See the [[TTC Extension](https://claude.ai/chat/TTC-Extension)](TTC-Extension) page for full documentation.

---

## 5. Type reference

| Value | TERSE syntax | Example |
|-------|-------------|---------|
| String | `key:value` | `name:rudson` |
| String with spaces | `key:"value with spaces"` | `title:"my project"` |
| Integer | `key:N` | `count:42` |
| Float | `key:N.N` | `score:9.5` |
| Boolean | `key:true` / `key:false` | `active:true` |
| Null | `key:null` | `value:null` |
| Array | `key:[v1,v2,v3]` | `tags:[ai,go,terse]` |
| Nested object | `key:{k:v k:v}` | `user:{name:r role:a}` |
| Empty array | `key:[]` | `list:[]` |
| Empty object | `key:{}` | `meta:{}` |

---

## 6. ABNF grammar (quick reference)

Full grammar in [[Core Spec](https://claude.ai/chat/Core-Spec)](Core-Spec). Essential rules:

```abnf
document    = *( pair SP ) pair
pair        = key ":" value
key         = 1*ALPHA *( ALPHA / DIGIT / "_" / "-" )
value       = scalar / array / object
scalar      = string / number / boolean / null
string      = bare-string / quoted-string
array       = "[" [ value *( "," value ) ] "]"
object      = "{" document "}"
```

SP is a separator between pairs, not a terminator. The last pair in a document has no trailing space.

---

## Next steps

- [[Core Spec](https://claude.ai/chat/Core-Spec)](Core-Spec) — full specification and ABNF grammar
- [[TTC Extension](https://claude.ai/chat/TTC-Extension)](TTC-Extension) — tool catalog format for agentic systems
- [[Cookbook](https://claude.ai/chat/Cookbook)](Cookbook) — practical recipes for common use cases
- [[FAQ](https://claude.ai/chat/FAQ)](FAQ) — common questions and objections answered