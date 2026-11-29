---
paths:
  - "**/*.py"
  - "**/pyproject.toml"
  - "**/requirements*.txt"
---

# Python Style

Conventions preferred in this codebase beyond standard PEP 8.

## Format with Ruff

After writing or editing Python files, run `ruff format <files>` (or `uvx ruff format <files>` if ruff isn't installed). Don't hand-format line wrapping, trailing commas, or quote style; let ruff decide.

## Dataclasses Over Bare Dicts and Tuples

When a dict's value type is known, or a tuple has more than one conceptual field, use a dataclass.

```python
# ❌ Bare dict value — unclear what the tuple contains
sessions: dict = field(default_factory=dict)

# ❌ Typed tuple — better, but fields are anonymous
sessions: dict[str, tuple[requests.Session, float]] = field(default_factory=dict)

# ✅ Dataclass — fields are named and self-documenting
@dataclass
class SessionEntry:
    session: requests.Session
    last_used: float

sessions: dict[str, SessionEntry] = field(default_factory=dict)
```

Keep dataclasses minimal — only include fields that serve a purpose. Remove tracking fields if they're not used after construction.

## No Frozen Dataclasses

Don't use `frozen=True` on dataclass definitions. Use plain `@dataclass`.

```python
# ❌
@dataclass(frozen=True)
class SessionEntry:
    session: requests.Session
    last_used: float

# ✅
@dataclass
class SessionEntry:
    session: requests.Session
    last_used: float
```

## Dataclass Returns Over Tuples

When a function returns multiple related values, use a dataclass instead of a tuple, even for just two fields.

```python
# ❌ Anonymous tuple return
def parse_version_header(header: str) -> tuple[str, str]:
    # ...
    return version, date

# ✅ Named dataclass return
@dataclass
class VersionHeader:
    version: str
    date: str

def parse_version_header(header: str) -> VersionHeader:
    # ...
    return VersionHeader(version, date)
```

Named returns make call sites self-documenting and prevent field order mistakes.

## Specific Type Hints

Always hint the full structure when you know it — don't use bare `dict`, `list`, or `tuple`.

```python
# ❌
sessions: dict = field(default_factory=dict)

# ✅
sessions: dict[str, SessionEntry] = field(default_factory=dict)
```

**Prefer `typing.Optional` over union syntax for optional parameters:**

```python
# ❌ Union syntax with None default
def process(name: str | None = None):
    pass

# ✅ Optional syntax
def process(name: Optional[str] = None):
    pass
```

The `Optional[T]` form makes the optional nature more explicit and is the established convention in this codebase.

## Descriptive Names in Comprehensions

Use meaningful variable names in comprehensions, not single letters.

```python
# ❌
{k: v for k, v in self.sessions.items() if now - v.last_used <= self.idle_timeout}

# ✅
{origin: entry for origin, entry in self.sessions.items() if now - entry.last_used <= self.idle_timeout}
```

Same applies to `lambda` parameters when the key is semantic:

```python
# ❌
min(self.sessions, key=lambda k: self.sessions[k].last_used)

# ✅
min(self.sessions, key=lambda origin: self.sessions[origin].last_used)
```

## No Keywords as Variable Names

Don't use Python soft keywords (`match`, `case`, `type`, `_` outside of throwaway use) as variable, parameter, or attribute names. They're legal, but read like syntax and are confusing near `match` statements and `type` aliases. Hard keywords (`class`, `for`, ...) are already a syntax error.

```python
# ❌
match = get_matching_value()
type = row["type"]

# ✅
matching_value = get_matching_value()
record_type = row["type"]
```

## Module-Level Variable Names

Module-level variables that are part of the public interface should not have a leading underscore, even if they're not intended for direct use by callers. Leading underscores at module level signal "truly private — do not import." Use a leading underscore only when the variable should never be referenced outside the module.

```python
# ❌ Misleadingly private
_pool = _SessionPool()

# ✅ Correctly public
SESSION_POOL = SessionPool()
```

## XML Generation with lxml

Prefer `lxml.builder.E` over `xml.etree.ElementTree` for XML construction. The builder pattern is more declarative and readable.

```python
# ❌ Imperative with ElementTree
from xml.etree.ElementTree import Element, SubElement

rss = Element("rss", version="2.0")
channel = SubElement(rss, "channel")
SubElement(channel, "title").text = "My Feed"
SubElement(channel, "link").text = "https://example.com"

# ✅ Declarative with lxml
from lxml.builder import E

rss = E.rss(
    E.channel(
        E.title("My Feed"),
        E.link("https://example.com")
    ),
    version="2.0"
)
```

## Inline Simple Helpers

Don't extract helper functions for one-time use. Inline simple transformations directly where they're used.

```python
# ❌ Helper for single use
def version_to_anchor(version: str) -> str:
    return f"v{version.replace('.', '-')}"

link = f"https://example.com#{version_to_anchor(entry.version)}"

# ✅ Inline the transformation
link = f"https://example.com#v{entry.version.replace('.', '-')}"
```

Extract a helper only when:
- Used in multiple places
- Logic is complex enough to benefit from a name
- You want to test it independently

## CLI Scripts Print to Stdout

Command-line scripts should prefer printing results to stdout (and diagnostics to stderr) and use shell redirection for file I/O. Use `argparse` for argument parsing.

Writing to a file is allowed when:
- The user asks for it
- A multistep workflow is being built where one command's output feeds a later command (e.g. `get_x` writes `./tmp/x`, `process_x` reads it). Suggest this approach in that case rather than silently choosing it.

```python
# ❌ Script manages file writing
def main(input_path: str, output_path: str):
    result = process(input_path)
    Path(output_path).write_text(result)

# ✅ Script prints, shell handles redirection
def main(input_path: str):
    result = process(input_path)
    print(result)

def parse_args():
    parser = argparse.ArgumentParser(description="Process data")
    parser.add_argument("input_path", help="Input file")
    return parser.parse_args()

if __name__ == "__main__":
    ARGS = parse_args()  # Uppercase for module-level constant
    sys.exit(main(ARGS.input_path))
```

Users can redirect: `./script.py input.txt > output.txt`

## Subcommands as a StrEnum

When a CLI has subcommands, define them as a `StrEnum` and use the members as the subparser names. Dispatch in `main()` with `match`, returning from each case, and end with `assert_never` so a type checker flags any unhandled command.

```python
from enum import StrEnum, auto
from typing import assert_never


class Command(StrEnum):
    GET_CUSTOMER_KEYS = auto()  # "get_customer_keys"
    CORRELATE_ENVSTACKS = auto()


def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="...")
    subparsers = parser.add_subparsers(dest="command", required=True)
    subparsers.add_parser(Command.GET_CUSTOMER_KEYS, help="...")
    subparsers.add_parser(Command.CORRELATE_ENVSTACKS, help="...")
    return parser.parse_args()


def main(command: Command) -> int:
    match command:
        case Command.GET_CUSTOMER_KEYS:
            return get_customer_keys()
        case Command.CORRELATE_ENVSTACKS:
            return correlate_envstacks()
        case _:
            assert_never(command)


if __name__ == "__main__":
    ARGS = parse_args()
    sys.exit(main(Command(ARGS.command)))
```

- Command names live only in the enum; no `set_defaults` or repeated string literals.
- `Command(ARGS.command)` converts argparse's plain string back to the enum.
- Avoid a dict of callables for dispatch; `match` + `assert_never` is checked exhaustively.
- If the CLI name should differ from `auto()` (e.g. hyphens), set the value explicitly: `GET_CUSTOMER_KEYS = "get-customer-keys"`.

## Executable Standalone Scripts

When writing a standalone script with a `__main__` entrypoint, make the first line a shebang and mark the file executable with `chmod +x`. This applies only to standalone executable scripts, not to library modules that happen to have a `__main__` block.

```python
#!/usr/bin/env python

import sys
...

if __name__ == "__main__":
    sys.exit(main())
```

## Inline Comments

Avoid inline section comments that merely label code blocks. Well-named functions, clear logic flow, and good variable names make the code self-documenting.

```python
# ❌ Unnecessary section comments
def update(self, name: str, value: Optional[int] = None):
    # Validation - string parameters
    if not isinstance(name, str) or not name.strip():
        raise ValueError("name must be a non-empty string")
    
    # Validation - at least one field must be provided
    if value is None:
        raise ValueError("value must be provided")
    
    # Build SQL parameters
    sql_params = [...]

# ✅ Clean code without comments
def update(self, name: str, value: Optional[int] = None):
    if not isinstance(name, str) or not name.strip():
        raise ValueError("name must be a non-empty string")
    
    if value is None:
        raise ValueError("value must be provided")
    
    sql_params = [...]
```

## Pythonic Idioms

Use idiomatic Python constructs when they improve clarity.

**Prefer `all()` and `any()` for multiple boolean checks:**

```python
# ❌ Verbose chained conditions
if enable is None and default_value is None and force_default_value is None:
    raise ValueError("At least one field must be provided")

# ✅ Pythonic with all()
if all((enable is None, default_value is None, force_default_value is None)):
    raise ValueError("At least one field must be provided")
```

```python
# ❌ Verbose chained OR conditions
if status == "pending" or status == "processing" or status == "queued":
    continue

# ✅ Use `in` for membership
if status in ("pending", "processing", "queued"):
    continue
```

## Docstrings

Write a docstring when the purpose or behavior isn't obvious from the name alone.

**Explain *why* the thing exists** when the name is clear but the motivation is not:

```python
@dataclass
class SessionPool:
    """Maintains a pool of reusable Session objects keyed by origin (scheme+host+port).

    Reusing sessions avoids rebuilding TCP connections on repeated calls to the same host.
    Sessions are evicted when idle longer than idle_timeout seconds, or when the pool
    reaches max_size and a new origin is requested (least recently used evicted first).
    """
```

**Explain *what* the code does** when the implementation might surprise a reader — a non-obvious algorithm, a subtle invariant, or behavior that differs from what the name implies.

**Describe hidden interactions** when the name states the intent but not the side effects: which external API it calls, what files it reads or writes, what it filters out.

**Explain return values whose meaning the type hint doesn't convey**, using a `:return:` field. For example, an `int` that is a process exit code:

```python
def get_customer_keys() -> int:
    """
    Reads from insight API, writes filtered results to CUSTOMER_KEYS_PATH

    :return: Exit status code
    """
```

Don't write a docstring just to restate the name in prose.
