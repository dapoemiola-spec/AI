# API Documentation (project template)

This document is a **template** you can follow once the repository contains source code.

Right now, the repo does not include any code, so there are no exported/public APIs to enumerate.

## Definition: “public API”

Document anything that is intended for external users, including:

- **Exported functions/classes/types** from the package entrypoint
- **Public methods** on exported classes
- **Public React/Vue components** (or similar UI components)
- **Public configuration objects / constants** that are supported
- **CLI commands** (if any)

## Required sections for each API item

For every public function/class/component, include:

- **Signature**
- **What it does** (one paragraph)
- **Parameters** (types, constraints, defaults)
- **Returns** (type + semantics)
- **Errors / edge cases**
- **Examples** (at least one minimal, one realistic)
- **Versioning / stability** (stable/experimental/deprecated)

## Recommended repo layout for docs

- `README.md`
  - Quick start
  - 1–2 minimal examples
  - Links to deeper docs
- `docs/`
  - `api.md` (or auto-generated reference)
  - `guides/` (how-to guides)
  - `examples/` (copy/paste runnable samples)

## Auto-generation options by ecosystem

Choose one:

- **TypeScript**: TypeDoc (API), plus hand-written guides in `docs/`
- **Python**: Sphinx (API + guides) or MkDocs + mkdocstrings
- **Go**: `godoc` style comments + README examples
- **Rust**: `rustdoc` + `cargo doc`

## Example documentation template

Copy this block for each exported symbol:

## `nameHere`

**Signature**

```text
nameHere(arg1: Type, arg2?: Type) -> ReturnType
```

**Description**

Explain what it does, including what it does *not* do.

**Parameters**

- `arg1` (Type): …
- `arg2` (Type, optional): …

**Returns**

- `ReturnType`: …

**Errors / edge cases**

- …

**Examples**

```text
// minimal example here
```

```text
// realistic example here
```

## Next step

Add your project source code to this repository (and a package manifest like `package.json`, `pyproject.toml`, `go.mod`, etc.). Once it exists, I can generate a full, symbol-by-symbol reference by scanning exported/public declarations and producing examples based on real types and behavior.
