# Import Loco

Your friendly neighborhood localization importer! A modern Python CLI tool that fetches your localized strings
from [Loco](https://localise.biz/) and drops them right into your iOS, macOS, Qt, or Windows project. No fuss, no muss.

## What's in the Box?

- **Multi-Platform Love**: iOS, macOS, Qt, and Windows are all invited to the party
- **All the Formats**: `.strings`, `.stringsdict`, `.ts`, and `.resx` — we speak your language(s)
- **Validation Superpowers**: Catches typos, wrong punctuation, and those sneaky straight apostrophes before they reach production
- **YAML Config**: Because life's too short for INI files
- **Secure by Default**: API keys stay safe in env vars or separate files

## Quick Start

### 1. Install

#### With mise

```bash
mise install pipx@latest
pipx install pipx:infomaniak/importloco
```

### 2. Configure

Create `.import_loco.yml` in your project root:

```yaml
platform: ios
localizable_path: /path/to/your/Resources
languages: [ en, fr, de, es, it ]
```

### 3. Set Your API Key

Pick your favorite method:

```bash
# Environment variable (great for CI/CD)
export LOCO_API_KEY="your-api-key"

# Or a dedicated file (nice for local dev)
echo "your-api-key" > .import_loco_api
```

### 4. Import!

```bash
import_loco                         # Import everything
import_loco -r strings              # Just .strings files
import_loco -r strings stringsdict  # .strings and .stringsdict files
import_loco --check                 # Validate only (no import)
import_loco -v                      # Verbose mode for the curious
```

## Platform Support

| Platform | Resource Types                                               | File Format            | Path Pattern                   |
|----------|--------------------------------------------------------------|------------------------|--------------------------------|
| iOS      | `strings`, `stringsdict`, `infoplist`, `main_target_strings` | .strings, .stringsdict | `en.lproj/Localizable.strings` |
| macOS    | `strings`, `stringsdict`                                     | .strings, .stringsdict | `en.lproj/Localizable.strings` |
| Qt       | `ts`                                                         | .ts (XML)              | `client_fr.ts`                 |
| Windows  | `resx`                                                       | .resx                  | `Resources.en.resx`            |

### Qt normalization

Loco's Qt exporter emits Apple/printf-style placeholders and SwiftUI Markdown, which Qt doesn't understand at
runtime, and names each `<context>` after the string's group. When importing `.ts` files, `import_loco`
rewrites the text of every `<source>`, `<translation>`, and `<numerusform>` in place:

| From (Loco)                    | To (Qt)                            |
|--------------------------------|------------------------------------|
| `%@`, `%lld`, `%d`, …          | `%1`, `%2`, … (numbered in order)  |
| positional `%1$s`, `%2$@`      | `%1`, `%2` (index preserved)       |
| integer specifier in a plural  | `%n` (Qt's count token)            |
| `**bold**`                     | `<b>bold</b>`                      |

It also **empties every `<context>` name**: the export is id-based and looked up at runtime with
`qtTrId`/`qsTrId`, which only query the empty context, so a named context would make those ids unreachable.

It also **sets the missing `language` attribute** of the `<TS>` root to its `sourcelanguage`: Loco omits it
for the source locale only, and without it `lrelease` keeps a single plural form, so a plural message always
shows its singular text.

Numbering restarts per element, so a message's source and every translation stay consistent. `<extracomment>`
context notes are left untouched (Qt's `lrelease` strips them from the compiled `.qm`).

## Configuration example

```yaml
platform: ios

localizable_path: /path/to/Resources
main_target_localizable_path: /path/to/MainTarget  # For InfoPlist.strings

languages: [ en, fr, de, es, it ] # Optional, defaults to de, en, es, fr, it
filters: [ common ]  # Optional for additional Loco tag filters
include_filters: [ linux ]  # Optional: only import the assets carrying every listed tag
```

### All Configuration Options

| Option                         | Required | Description                                               |
|--------------------------------|----------|-----------------------------------------------------------|
| `platform`                     | Yes      | `ios`, `macos`, `qt`, or `windows`                        |
| `localizable_path`             | Yes      | Path to your localization files                           |
| `main_target_localizable_path` | No       | iOS only: path for InfoPlist.strings                      |
| `languages`                    | No       | List of language codes (defaults to `de, en, es, fr, it`) |
| `filters`                      | No       | Additional Loco tag filters to include                    |
| `include_filters`              | No       | Only import the assets carrying every listed Loco tag     |

## Validation

Run `--check` to check your translations without importing:

```bash
import_loco --check
```

The validator catches common localization issues:

- **Global rules**: Straight apostrophes (`'` → `'`), wrong ellipsis (`...` → `…`), trailing spaces
- **English**: No space before `:`, `?`, `!`
- **French**: Space before `:`, `?`, `!` and proper email formatting
- **German**: Currency symbols, specific terminology
- **Italian/Spanish**: Terminology consistency, punctuation rules

Validation errors show the language, string ID, and exactly what's wrong — so you can fix them before your users notice.

## Development

```bash
# Install dev dependencies
pdm install

# Run tests
pdm run pytest

# Lint
pdm run ruff check
```

### Requirements

- Python 3.9+
- requests == 2.28.2
- pyyaml >= 6.0.3

## Troubleshooting

**"Configuration file not found"**
→ Create `.import_loco.yml` in your project root

**"API key missing"**
→ Set `LOCO_API_KEY` env var or create `.import_loco_api` file

**"Unsupported platform"**
→ Use `ios`, `macos`, `qt`, or `windows`

**"Resource type not supported"**
→ Check the platform table above for valid resource types

## Credits

Crafted with care by the iOS team at [Infomaniak](https://www.infomaniak.com/) in Geneva, Switzerland.

Inspired by [Ink](https://github.com/Infomaniak/ink_utils).

Licensed under Apache 2.0.

---

Fin ! The End! Fine! Fin! Ende!
