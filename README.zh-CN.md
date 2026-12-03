![Industry OS 封面，带索引标记的研究报告和证据图](assets/cover.svg)

# Industry OS Skills

给 Codex 一个行业问题或一组资料，生成 **Markdown 和 PDF 两种格式的中文研究报告**。这项技能要求把有出处的事实、按口径计算的估算、分析者的判断分开写。遇到数字冲突，先解释差异，再给出结论。

[![English](assets/language-en.svg)](README.md) · **简体中文**

## 看一份实际样例

[原始资料与提示词](examples/returnable-crates/source.md) → [Markdown 报告](examples/returnable-crates/report.md) · [PDF 版](examples/returnable-crates/report.pdf)

台账里 15 家运营方的箱租收入是 **1,200 万元**。报告估算虚构城市的全市收入为 **1,400 万至 1,600 万元**，并列出另外 5 家未报数运营方的箱次和单价假设，读者可以对照原始资料复算。

<a href="examples/returnable-crates/report.pdf"><img src="assets/report-preview.png" width="380" alt="中文样例报告的实际首页，包含合成资料的统计结果和全市市场估算区间"></a>

## 在 Codex 中试用

1. 下载或克隆本仓库，在 Codex 中打开仓库目录。
2. 发送下面的提示词。技能和两份合成记录都在仓库内。
3. 打开 `reports/` 下新生成的 Markdown 和 PDF。上面的样例可供对照，每次生成的措辞可能不同。

```text
请使用 skills/industry-os-analysis/SKILL.md 分析 examples/returnable-crates/source.md。
只使用所给的虚构资料，用中文写报告。
把 Markdown 和同名 PDF 保存到 reports/。
```

研究真实行业时，把资料包换成想分析的行业、地区和时间范围。分析当前市场需要访问有日期的来源。导出 PDF 需要可用的渲染工具和中文字体；若 PDF 无法导出，技能会交付 Markdown 并说明原因。

如需在多个项目使用，可将整个 `skills/industry-os-analysis/` 文件夹复制到个人 Codex 技能目录，默认为 `~/.codex/skills/`，Windows 上为 `%USERPROFILE%\.codex\skills\`。

[阅读技能和证据要求](skills/industry-os-analysis/SKILL.md)
