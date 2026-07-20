# xinyi-skills

可复用、可移植的公开 AI Skills 集合。每个 skill 使用独立的 kebab-case 目录，以 `SKILL.md` 作为运行入口，并可携带按需加载的参考资料和可移植评测。

## Skills

### analyze-decisions

在不确定性、风险、可逆性和价值冲突下辅助个人决策。它区分事实、估计、用户假设、偏好与未知，不为既定结论编造概率或包装中立背书。

适用于职业、关系、购买、项目、医疗、法律和财务等决策。高风险场景仅支持信息整理、问题准备与安全流程，不替代合格专业人士。

显式调用示例：

```text
$analyze-decisions 帮我分析是否应该换工作
```

### gpt-5p6-prompt-writer

根据用户提供的目标、上下文、约束、授权边界和输出要求，生成一段可直接复制给 GPT-5.6 使用的精简提示词。信息不足时先询问关键问题；生成后按 OpenAI 官方实践进行对抗性检查并修正失败项。

该 skill 只接受显式调用：用户必须写出 `$gpt-5p6-prompt-writer`，或明确要求使用 `gpt-5p6-prompt-writer` skill。普通的 GPT-5.6、提示词编写或提示词优化请求不会触发；仅提及或讨论该 skill 的名称也不会触发。

显式调用示例：

```text
$gpt-5p6-prompt-writer 帮我生成一段用于只读代码审查的 GPT-5.6 提示词
```

## 安装

### Codex 和兼容 Agent Skills 的工具

将所需的整个 `<skill-name>/` 目录复制到工具的 Skills 目录，保持 `SKILL.md`、`references/` 和 `evals/` 的相对位置不变。

Codex 个人安装目录示例：

```text
C:\Users\<you>\.agents\skills\<skill-name>
```

不同 AI 工具的 skill 发现路径和调用语法可能不同。如果工具不支持 Agent Skills，可以把 `SKILL.md` 及其引用文件作为系统或开发者工作流导入。

## 目录结构

- `<skill-name>/SKILL.md`：运行入口、触发规则与工作流。
- `<skill-name>/references/`：按需加载的方法、证据、安全或官方文档参考。
- `<skill-name>/evals/`：行为、对抗和触发评测用例。
- `README.md`：仓库索引与安装说明。

## 验证要求

提交前验证 JSON、相对 Markdown 链接和关键对抗场景。不要把私有用户数据、本地评测运行、源对话、凭证或机器专属路径加入仓库。

## License

本仓库目前未授予任何许可证。除非仓库所有者以后明确添加许可证，否则保留所有权利。

---

# English

`xinyi-skills` is a public collection of reusable, portable AI skills. Each skill lives in its own kebab-case directory, uses `SKILL.md` as its runtime entrypoint, and may include on-demand references and portable evaluations.

## Skills

### analyze-decisions

Helps analyze consequential personal choices under uncertainty, risk, reversibility, and competing values. It separates facts, estimates, user-supplied assumptions, preferences, and unknowns instead of inventing probabilities or disguising advocacy as neutral analysis.

It supports career, relationship, purchase, project, medical, legal, and financial decisions. In high-stakes domains, it is limited to organizing information, preparing questions, and designing safer processes; it does not replace a qualified professional.

Explicit invocation example:

```text
$analyze-decisions Help me decide whether to change jobs.
```

### gpt-5p6-prompt-writer

Generates a lean, copy-ready GPT-5.6 prompt from the user's goal, context, constraints, approval boundaries, and output requirements. It asks focused questions when material information is missing, then adversarially reviews the draft against OpenAI's GPT-5.6 prompting practices and fixes failed checks before delivery.

This skill is explicit-use only. The user must invoke `$gpt-5p6-prompt-writer` or clearly request the `gpt-5p6-prompt-writer` skill. Generic GPT-5.6, prompt-writing, or prompt-improvement requests do not trigger it. Merely mentioning or discussing the skill name does not trigger it either.

Explicit invocation example:

```text
$gpt-5p6-prompt-writer Create a GPT-5.6 prompt for a read-only code review.
```

## Installation

### Codex and compatible Agent Skills tools

Copy the complete `<skill-name>/` directory into the tool's Skills directory. Preserve the relative locations of `SKILL.md`, `references/`, and `evals/`.

Example personal Codex installation path:

```text
C:\Users\<you>\.agents\skills\<skill-name>
```

Skill discovery paths and invocation syntax vary by tool. If a tool does not support Agent Skills, load `SKILL.md` and its referenced files as a system or developer workflow.

## Repository layout

- `<skill-name>/SKILL.md`: runtime entrypoint, trigger rules, and workflow.
- `<skill-name>/references/`: method, evidence, safety, or official-documentation references loaded on demand.
- `<skill-name>/evals/`: behavior, adversarial, and trigger evaluation fixtures.
- `README.md`: repository index and installation guidance.

## Validation requirements

Before publishing, validate JSON, relative Markdown links, and critical adversarial cases. Do not commit private user data, local evaluation runs, source conversations, credentials, or machine-specific paths.

## License

No license is currently granted for this repository. All rights remain reserved unless the repository owner explicitly adds a license later.
