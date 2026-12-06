# CLI Usage

The `pklx` CLI converts between formats and inspects imports.

## `pklx eval`

Evaluate a `.pkl` file to a Nix expression:

```bash
pklx eval <file.pkl>
```

Use `--module` to wrap the result in a NixOS module skeleton:

```bash
pklx eval --module <file.pkl>
```

Use `--output` to write to a file instead of stdout:

```bash
pklx eval <file.pkl> -o config.nix
```

### Examples

Simple values:

```pkl
name = "hello"
count = 42
enabled = true
```

```nix
{ name = "hello"; count = 42; enabled = true; }
```

Nested objects:

```pkl
server = new {
  host = "example.com"
  port = 443
  tls = true
}
```

```nix
{ server = { host = "example.com"; port = 443; tls = true; }; }
```

Class names are preserved:

```pkl
class User {
  name: String
  age: Int
}

users = new {
  alice = new User { name = "Alice"; age = 30 }
}
```

```nix
{ users = { alice = { __pkl_class = "User"; name = "Alice"; age = 30; }; }; }
```

## `pklx to-pkl`

Convert JSON, not general Nix syntax, to Pkl:

```bash
pklx to-pkl '{"host": "example.com", "port": 443}'
```

## `pklx analyze`

List transitive local imports of a `.pkl` file:

```bash
pklx analyze <file.pkl>
```
