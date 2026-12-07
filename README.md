# 行业研究会议纪要 Skill

把飞书妙记、专家访谈或公司调研的转写整理成 **Word 会议纪要（DOCX）**。按讨论顺序保留数据、判断、分歧和问答；有团队模板就沿用，也可以对照转写修订已有纪要。

**Industry research meeting minutes** · Chinese transcripts and expert interviews to Word.

## 看一个整理示例

| 原始转写 | Word 纪要 |
| --- | --- |
| 收入大概一亿吧，但这个没包括海外。如果原料涨价，毛利率可能就会低一点。 | 收入约为 1 亿元，不含海外业务。若原材料价格上涨，毛利率可能下降。 |

这段话里值得留下的是估算精度、收入范围和预测条件。口语可以收短，这三项会影响读者对数据的理解。

## 安装与试用

把下面这句话发给能访问 GitHub 的 Codex：

> 请从 https://github.com/Hanx-lucas/meeting_memo 安装行业研究会议纪要技能 industry-research-meeting-memo。

也可以在项目根目录手动安装：

```bash
git clone https://github.com/Hanx-lucas/meeting_memo.git .agents/skills/industry-research-meeting-memo
```

在该项目打开新的 Codex 会话，附上材料，任选一种用法：

- **从转写出纪要**　`用 $industry-research-meeting-memo 把这份飞书妙记整理成 Word。按发言顺序保留数字、问答和不同意见，用附件里的团队模板排版。`
- **对照原文修订**　`用 $industry-research-meeting-memo 对照访谈转写校订这份 Word 纪要。检查遗漏、公司名称和数据口径，保留原版式，另存一份修订稿。`

只有转写也能开始。未提供模板时使用[内置 Word 模板](assets/会议纪要模板.docx)。只有 MP3/M4A 录音时，运行环境需具备转写或回听能力。

## 工作流程

| 环节 | 怎么处理 |
| --- | --- |
| 梳理讨论 | 依发言顺序梳理主题、事实和问答，保留案例、预测条件、不同意见及待办。 |
| 整理与核对 | 改顺断句，对照原材料核查公司名称、术语、日期、单位和核心数字。引用公开资料时先对齐期间与统计口径，重大冲突单列。 |
| 生成 Word | 沿用用户模板的标题、正文、表格和页眉页脚。修订已有 DOCX 时只改受影响的部分，另存新稿。 |
| 交付检查 | 对照转写排查遗漏，结合脚本检查数字和术语，再逐页检查成稿有无截断、缺字或多余空白页。 |

录音与转写有出入时，以能听清的原话为准。对外核查以会议当时已公开的材料为准，非公开录音和整份转写保留在获准使用的环境中。[信息核验规则](references/verification.md) · [Word 格式与语言规则](references/style-and-language.md)

## 可选的检查工具

在仓库根目录运行。内容审查需要 Python 3.10+，逐页渲染另需 LibreOffice 和 Poppler。

```bash
python -m pip install -r requirements.txt
python scripts/docx_memo_audit.py --docx FINAL.docx --source PREVIOUS.docx --transcript TRANSCRIPT.txt
python scripts/render_docx_windows.py --docx FINAL.docx --output-dir QA_DIR
```

将示例文件名换成自己的路径。没有旧稿或转写时可省略对应参数。仅使用内置模板时添加 `--default-format`，关键术语可用 `--required-term` 指定。审查脚本给出待复核的文字和格式线索，报告中的 `pass` 表示已启用的机器检查通过。

[完整技能说明](SKILL.md) · [运行与渲染手册](references/runtime-playbook.md) · [MIT 许可证](LICENSE)
