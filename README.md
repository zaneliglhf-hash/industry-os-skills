![Industry OS — research papers with an indexed evidence chart](assets/cover.svg)

# Industry OS Skills

Turn an industry question or a set of source documents into a **Chinese research report in Markdown and PDF**. This Codex skill asks the analyst to distinguish sourced facts, calculated estimates and judgments, and to explain conflicting figures before drawing conclusions.

**English** · [![简体中文](assets/language-zh.svg)](README.zh-CN.md)

## Read a worked example

[Source packet and prompt](examples/returnable-crates/source.md) → [Markdown report](examples/returnable-crates/report.md) · [PDF edition](examples/returnable-crates/report.pdf)

The 15 reporting operators earned **¥12 million** in crate rental. The report estimates **¥14–16 million** for the whole fictional city and shows the assumptions for the five operators missing from the ledger. Both records and the report are in Chinese.

<a href="examples/returnable-crates/report.pdf"><img src="assets/report-preview.png" width="380" alt="First page of the worked Chinese report with its synthetic records and estimated market range"></a>

## Try it in Codex

1. Download or clone this repository and open its folder in Codex.
2. Send the prompt below. The skill and both source records are inside this checkout.
3. Open the new Markdown and PDF files in `reports/`. The checked-in report above is the reference example. Wording can vary between runs.

```text
Apply skills/industry-os-analysis/SKILL.md to examples/returnable-crates/source.md.
Use only the supplied fictional records. Write the report in Chinese.
Save the Markdown and matching PDF in reports/.
```

For a live industry study, replace the source packet with a topic, geography and period. Current market claims require access to dated sources. PDF export needs a renderer and a font that supports Chinese. If PDF export is unavailable, the skill delivers the Markdown and identifies the unfinished step.

To reuse the skill across projects, copy the entire `skills/industry-os-analysis/` folder into your Codex skills directory (by default `~/.codex/skills/` or `%USERPROFILE%\.codex\skills\` on Windows).

[Read the skill and its evidence standards](skills/industry-os-analysis/SKILL.md)
