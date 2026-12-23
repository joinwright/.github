<h1>
  <a href="https://github.com/joinwright/joinwright">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/joinwright/joinwright/HEAD/docs/assets/logo-dark.png">
      <img alt="joinwright" width="420" src="https://raw.githubusercontent.com/joinwright/joinwright/HEAD/docs/assets/logo-light.png">
    </picture>
  </a>
</h1>

**Write code generators that can safely change code you already have.**

[joinwright](https://github.com/joinwright/joinwright) is a Python library and CLI. You write a
small function that says what should change in a project, and joinwright makes the edits. The
heart of a generator looks like this:

```python
@generator("route", options=Options)
def generate(opts: Options, ctx: Context) -> Plan:
    """Add a route module and register it in app/main.py."""
    name = opts.name
    return Plan(
        [
            ops.Render("route.py.j2", f"app/routes/{name}.py", name=name),
            ops.AddImport("app/main.py", "app.routes", [name]),
            ops.InsertInto("app/main.py", Module(), f"app.include_router({name}.router)"),
        ]
    )
```

```bash
joinwright run route --name invoices --dry-run
```

- **Edits by syntax, not regex.** Add imports, insert code and append to lists in Python and
  TypeScript, or set keys in TOML, JSON and YAML.
- **Preview first.** `--dry-run` shows the full diff and writes nothing.
- **Safe to re-run.** Running a generator again doesn't duplicate code.
- **Protects hand edits.** A manifest records what was generated, so joinwright stops before
  overwriting generated code you've changed.

## Get started

joinwright is in early development and needs Python 3.13 or later. To try the current version,
install it from GitHub, with TypeScript and YAML support included:

```bash
uv tool install "joinwright[typescript,yaml] @ git+https://github.com/joinwright/joinwright"
```

- [Showcase](https://github.com/joinwright/joinwright/blob/main/docs/showcase.md): everything that works today, with real output
- [Writing a generator](https://github.com/joinwright/joinwright/blob/main/docs/authoring.md): the guide
- [FastAPI example](https://github.com/joinwright/joinwright/tree/main/examples/joinwright-fastapi): a generator packaged as a plugin
- [Roadmap](https://github.com/joinwright/joinwright/blob/main/docs/roadmap.md): ideas for what comes next

Found a bug or have an idea? [Open an issue](https://github.com/joinwright/joinwright/issues).
