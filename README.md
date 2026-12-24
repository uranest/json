<p align="center">
  <img src="https://raw.githubusercontent.com/uranest/core/main/assets/logo.png" width="110" alt="Ura">
</p>

<h1 align="center">json</h1>

<p align="center">
  JSON values for <a href="https://github.com/uranest/ura">ura</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="version 0.0.1">
</p>

---

JSON values for Ura.

```ura
use "@/json"

body Json = Json::object()
body.put("Image", Json::text("postgres:16"))
body.put("AttachStdout", Json::flag(True))
io::out($"{body.encode()}\n")

match Json::parse(body.encode()):
    case ok(doc):
        io::out(doc.field("Image").asText().chars())
```

## API

| Call | Result |
|---|---|
| `Json::object()` / `Json::array()` | empty object or array |
| `Json::text/flag/num/nil` | scalar values |
| `Json::decimal(text)` | number that keeps its fraction, such as `12.50` |
| `Json::strings(items)` | array of strings |
| `node.put(key, value)` | object field |
| `node.add(value)` | array item |
| `node.encode()` / `node.write(&out)` | `String`, or append JSON into `out` |
| `Json::parse(raw)` | `Promise<Json>` |
| `node.field(key)` / `node.at(i)` | child, or `nil` |
| `node.asText()` / `asFlag()` / `asNum()` / `asDigits()` | scalar read; `asDigits` keeps the fraction |
| `node.asString()` | any value as text; `nil` is empty |
| `node.textAt(key)` / `node.numAt(key)` | text or number field, or empty / `0` |
| `node.has(key)` | true when that object field is present |
| `node.miss(keys)` | names from `keys` that are not on the object |

This package has no C library. `ura install json` is enough.

## Tests

```
ura tests && ./check
```

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

- [Atelier](https://github.com/mohammedhrima/ura-booking) — Open studios, held sessions, and notes.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
