# Patent and Attribution License with Anthropic Exclusion 1.0

A source-available license based on [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0),
with an exclusion for Anthropic, its affiliates and successors, and parties
acting on their behalf. Eligible recipients receive broad copyright permissions
and an express patent grant.

[Full license text](LICENSE) · [Version 1.0 release](https://github.com/fangbm/patent-no-claude-license/releases/tag/v1.0.1)

## What the terms cover

- **Copyright.** Eligible recipients may use, modify, sublicense, and distribute
  covered material, including commercially, subject to the license conditions.
- **Patents.** The grant covers certain claims that licensors can license and
  that are necessarily infringed by their contributions. The patent grant for
  the Work terminates for a recipient who files a patent claim alleging
  infringement by the Work or an incorporated contribution.
- **No Claude.** The terms withhold both grants from excluded parties, restrict
  downstream transfers to them, and reserve applicable text and data mining
  rights against them. The legal effect of a reservation depends on applicable
  law and how the rights holder communicates it. See
  [Article 4 of Directive (EU) 2019/790](https://eur-lex.europa.eu/eli/dir/2019/790/oj/eng).

## Adopt it in a project

1. Copy the [versioned license text](https://github.com/fangbm/patent-no-claude-license/blob/v1.0.1/LICENSE)
   into your project as `LICENSE` and fill in your own copyright year and name.
2. Identify the material covered by the license in your README or source
   headers. Apply it to material you own or have authority to relicense. Include
   existing third-party license and attribution notices where they apply.
3. Update your package metadata using the convention for your ecosystem.

For source headers and metadata that accept custom SPDX identifiers, use
`LicenseRef-Patent-No-Claude-1.0`. Ship the full license text with the identifier.

| Ecosystem | Package metadata |
| --- | --- |
| Rust | Use `license-file = "LICENSE"` in `Cargo.toml` in place of the package's `license` field. |
| npm | Set `"license": "SEE LICENSE IN LICENSE"` in `package.json`. |
| Python with PEP 639 | Set `license = "LicenseRef-Patent-No-Claude-1.0"` and `license-files = ["LICENSE"]` in `[project]`. |

Existing grants on earlier releases continue under the terms under which they
were made. For dual-licensed projects, recipients can use any independently
offered option on its own terms.

## Origins

The patent grant, patent-litigation termination, and attribution provisions
draw on the structure of [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
The exclusion takes inspiration from [MITNC-1.0](https://github.com/the-shop/mitnc).
Version 1.0 was first published as **Patent + No Claude License**. Both names
refer to the terms identified by `LicenseRef-Patent-No-Claude-1.0`. The
exclusion places the license outside the [Open Source Definition](https://opensource.org/osd).

The permission at the end of [LICENSE](LICENSE) allows reuse of the license
text as a template. The repository's other original content is distributed
under the Patent and Attribution License with Anthropic Exclusion 1.0.
