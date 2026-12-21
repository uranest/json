# json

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
| `Json::strings(items)` | array of strings |
| `node.put(key, value)` | object field |
| `node.add(value)` | array item |
| `node.encode()` | `String` |
| `Json::parse(raw)` | `Promise<Json>` |
| `node.field(key)` / `node.at(i)` | child, or `nil` |
| `node.asText()` / `asFlag()` / `asNum()` | scalar read |

## Examples

This is a reusable library. It stays in [uranest](https://github.com/uranest).
Apps and demos that use it live on [mohammedhrima](https://github.com/mohammedhrima).
