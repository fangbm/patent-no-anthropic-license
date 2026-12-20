# Patent and Attribution License with Anthropic Exclusion (PALAE-1.0)

[![License PALAE-1.0](https://img.shields.io/badge/License-PALAE--1.0-red.svg)](https://github.com/fangbm/patent-no-anthropic-license/blob/v1.0.2/LICENSE)

**A source-available license based on Apache-2.0, with an explicit exclusion for Anthropic and related parties.**

Eligible recipients can use, modify, and redistribute covered material,
including commercially. PALAE-1.0 includes an express patent grant and
requires redistributors to preserve applicable notices.

[License text](LICENSE) · [Download LICENSE](https://github.com/fangbm/patent-no-anthropic-license/releases/download/v1.0.2/LICENSE) · [Release](https://github.com/fangbm/patent-no-anthropic-license/releases/tag/v1.0.2)

## Why PALAE-1.0 exists

Project maintainers who want to withhold permission from Anthropic can still
give eligible recipients broad permissions and an express patent grant.
The patent and notice provisions draw on [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).
The targeted exclusion draws on [MITNC-1.0](https://github.com/the-shop/mitnc).

## What PALAE-1.0 covers

- **Permissions.** Eligible recipients can copy, modify, distribute, sell
  copies of, and sublicense the covered work. Redistributions carry the
  license, applicable notices, and the Anthropic exclusion.
- **Patents.** The grant covers licensable claims necessarily infringed by
  a licensor's contribution alone or as incorporated into the work. Filing
  a claim that the work or an incorporated contribution infringes a patent
  terminates the patent grant for that work.
- **Excluded parties.** The copyright and patent grants exclude Anthropic,
  PBC, its affiliates and successors, and parties acting on their behalf.
  Section 5 bars sublicensing to them and knowingly providing covered
  material to them. It also reserves applicable rights against their text
  and data mining and related uses, including model training and
  evaluation. [License, sections 1 and 5](LICENSE)
- **Independent use.** Eligible recipients can choose their own tools for
  their own purposes, subject to the terms on providing the work to
  excluded parties. [License, section 5](LICENSE)

## Adopt PALAE-1.0

### 1. Add the license

Copy the [versioned license text](https://github.com/fangbm/patent-no-anthropic-license/blob/v1.0.2/LICENSE)
to the root of your project as `LICENSE`. Set the copyright year and holder
for your work and identify which material the license covers. Retain any
third-party licenses and notices that apply.

### 2. Set package metadata

Use `LicenseRef-Patent-No-Anthropic-1.0` in source headers and metadata that
accept custom SPDX identifiers. Include the full license text with your
distribution. [SPDX license expressions](https://spdx.github.io/spdx-spec/v3.0.1/annexes/SPDX-license-expressions/)

**npm** (`package.json`)

```json
{
  "license": "SEE LICENSE IN LICENSE"
}
```

**Rust** (`Cargo.toml`)

Replace the package's `license` field with the following field in `[package]`.
The path is relative to the manifest. [Cargo manifest reference](https://doc.rust-lang.org/cargo/reference/manifest.html#the-license-and-license-file-fields)

```toml
license-file = "LICENSE"
```

**Python** (`pyproject.toml`, with a PEP 639-compatible build backend)

Set these keys in `[project]`. [Python packaging specification](https://packaging.python.org/en/latest/specifications/license-expression/)

```toml
license = "LicenseRef-Patent-No-Anthropic-1.0"
license-files = ["LICENSE"]
```

### 3. Add a badge (optional)

```markdown
[![License PALAE-1.0](https://img.shields.io/badge/License-PALAE--1.0-red.svg)](https://github.com/fangbm/patent-no-anthropic-license/blob/v1.0.2/LICENSE)
```

## Licensing notes

- **Source availability.** The targeted exclusion places PALAE-1.0 outside
  the Open Source Definition. [Open Source Initiative](https://opensource.org/osd)
- **Relicensing.** Apply PALAE-1.0 to material you own or have permission
  to relicense. Earlier releases remain available under their existing
  grants. In a project with multiple licensing options, recipients may
  choose any option offered as an independent grant.
- **Text and data mining.** Section 5 reserves rights where applicable law
  allows. The legal effect depends on how the rights holder communicates
  that reservation. Site operators can separately publish crawler
  preferences in their own site's `robots.txt`. [EU Directive 2019/790, article 4](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng)

## License

The [license text](LICENSE) grants permission to reuse it as a template.
The other original material in this repository is available under PALAE-1.0.
