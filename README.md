# Patent and Attribution License with Anthropic Exclusion (PALAE-1.1)

[![License PALAE-1.1](https://img.shields.io/badge/License-PALAE--1.1-red.svg)](https://github.com/fangbm/patent-no-anthropic-license/blob/v1.1.0/LICENSE)

**A source-available license based on Apache-2.0, with an explicit exclusion for Anthropic and related parties.**

Eligible recipients can use, modify, and redistribute covered material,
including commercially. PALAE-1.1 includes an express patent grant and
requires redistributors to preserve applicable notices.

[License text](LICENSE) · [Download LICENSE](https://github.com/fangbm/patent-no-anthropic-license/releases/download/v1.1.0/LICENSE) · [Release](https://github.com/fangbm/patent-no-anthropic-license/releases/tag/v1.1.0)

## Why PALAE exists

Project maintainers who want to withhold permission from Anthropic can still
give eligible recipients broad permissions and an express patent grant.
The patent and notice provisions draw on [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).
The targeted exclusion draws on [MITNC-1.0](https://github.com/the-shop/mitnc).

## What PALAE-1.1 covers

- **Permissions.** Eligible recipients can copy, modify, distribute, sell
  copies of, and sublicense the covered work. Redistributions carry the
  license, applicable notices, and the Anthropic exclusion.
- **Patents.** The grant covers licensable claims necessarily infringed by
  a licensor's contribution alone or as incorporated into the work. Filing
  a claim that the work or an incorporated contribution infringes a patent
  terminates the patent grant for that work.
- **Anthropic exclusion.** Section 5 bars sublicensing or knowingly
  providing covered material to an excluded party. It also reserves
  applicable rights against text and data mining and related uses, including
  model training and evaluation. [License, section 5](LICENSE)

### Who is excluded

| Category | Scope |
| --- | --- |
| Anthropic and successors | Anthropic, PBC, its legal successors, and successors to its AI model or services business. Assignees are covered when acting in connection with the rights or operations they took over. |
| Affiliates | Entities that control, are controlled by, or share a controller with Anthropic or a covered successor. Control means more than half of the voting power, held directly or indirectly, or authority over management or policies. |
| Representatives | Employees, contractors, agents, and others when acting on behalf of or at the direction of a covered company. This includes work done through intermediaries. |
| Automated activity | Activity for an excluded party's benefit through systems it owns, operates, or controls, or systems run for it. This includes crawling, training, distillation, evaluation, public APIs, and internal research models. |

Section 1 applies to representatives in their covered role. An independent
user's choice of a tool does not by itself make that user an excluded party.
Section 5 still governs any provision of the work to an excluded party
through that tool. [License, sections 1 and 5](LICENSE)

## Adopt PALAE-1.1

### 1. Add the license

Copy the [versioned license text](https://github.com/fangbm/patent-no-anthropic-license/blob/v1.1.0/LICENSE)
to the root of your project as `LICENSE`. Set the copyright year and holder
for your work and identify which material the license covers. Retain any
third-party licenses and notices that apply.

### 2. Set package metadata

Use `LicenseRef-Patent-No-Anthropic-1.1` in source headers and metadata that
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
license = "LicenseRef-Patent-No-Anthropic-1.1"
license-files = ["LICENSE"]
```

### 3. Add a badge (optional)

```markdown
[![License PALAE-1.1](https://img.shields.io/badge/License-PALAE--1.1-red.svg)](https://github.com/fangbm/patent-no-anthropic-license/blob/v1.1.0/LICENSE)
```

## Licensing notes

- **Source availability.** The targeted exclusion places PALAE-1.1 outside
  the Open Source Definition. [Open Source Initiative](https://opensource.org/osd)
- **Relicensing.** Apply PALAE-1.1 to material you own or have permission
  to relicense. Earlier releases remain available under their existing
  grants. In a project with multiple licensing options, recipients may
  choose any option offered as an independent grant. [PALAE-1.0 license text](https://github.com/fangbm/patent-no-anthropic-license/blob/v1.0.2/LICENSE)
- **Text and data mining.** Section 5 reserves rights where applicable law
  allows. The legal effect depends on how the rights holder communicates
  that reservation. Site operators can separately publish crawler
  preferences in their own site's `robots.txt`. [EU Directive 2019/790, article 4](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng)

## License

The [license text](LICENSE) grants permission to reuse it as a template.
The other original material in this repository is available under PALAE-1.1.
