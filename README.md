# xinyi-skills

可复用的公开 AI Skills 集合。

## Skills

### analyze-decisions

在不确定性、风险、可逆性和价值冲突下辅助个人决策。它区分事实、估计、用户假设、偏好与未知，不为既定结论编造概率或包装中立背书。

适用于职业、关系、购买、项目、医疗、法律和财务等决策。高风险场景仅支持信息整理、问题准备与安全流程，不替代合格专业人士。

## 安装

### Codex 和兼容 Agent Skills 的工具

将整个 `analyze-decisions/` 目录复制到工具的 Skills 目录，保持 `SKILL.md`、`references/` 和 `evals/` 的相对位置不变。

Codex 个人安装目录示例：

```text
C:\Users\<you>\.agents\skills\analyze-decisions
```

显式调用示例：

```text
$analyze-decisions 帮我分析是否应该换工作
```

不同 AI 工具的 Skill 发现路径和调用语法可能不同。如果工具不支持 Agent Skills，可把 `SKILL.md` 及其引用文件作为系统或开发者工作流导入。

## 目录内容

- `SKILL.md`：运行入口与工作流。
- `references/`：决策模型、偏好、证据、安全和决策洗白检测协议。
- `evals/`：对抗评测和触发评测用例。

## License

本仓库目前未授予任何许可证。除非仓库所有者以后明确添加许可证，否则保留所有权利。
