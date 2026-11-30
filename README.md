# Codex BugHunter

一个面向 Codex Desktop 的本地安全审查插件。把一份 diff、一个模块或一组扫描告警交给 `bug-hunt`，它会追踪安全控制实际生效的位置、核对误报，并为确认的漏洞写出维护者可以直接处理的报告。漏洞分析、证据复核与报告撰写共用一个 skill。[设计参考 Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

## 安装到 Codex Desktop

在本项目根目录（含 `.agents` 和 `plugins` 的目录）打开终端，注册本地插件源。

```sh
codex plugin marketplace add .
```

在 Desktop 的插件目录中选择 **BugHunter Local → Codex BugHunter → 安装**。如果目录已经打开且看不到新来源，重启 Desktop 后再打开。也可以在终端完成同一步安装。

```sh
codex plugin add codex-bughunter@bughunter-local
```

已从这个本地源安装 0.1.0 的用户可以再次运行上面的 `codex plugin add` 命令，以加载 0.2.0。安装或更新后，打开**要审查的代码项目**并新建对话。插件使用 Codex 已有的工作区读取和本地测试能力。[本地插件安装文档](https://developers.openai.com/plugins/build/plugins)

## 使用同一个 skill 分析漏洞和复核告警

审查一份改动时，可以明确指定想保护的资源。

> 用 `$codex-bughunter:bug-hunt` 审查这次工单导出的改动。谁可以看到私密备注？沿调用方核对权限和字段筛选，为确认的漏洞写报告。

已有扫描结果时，可以直接贴出告警编号、位置和原始判断。

> 用 `$codex-bughunter:bug-hunt` 复核下面三条告警。给出每条告警的结论与依据，合并根因相同的问题，指出还缺哪些配置才能定论。

### 如何读报告

假设扫描器在三处工单导出逻辑里都标记了私密备注。三条告警可能有不同的处理结果。

| 告警 | 分诊结果 | 报告中的依据 |
| --- | --- | --- |
| A · 摘要导出 | 已确认 | 摘要面向普通支持人员，写入前重新加入了仅承办人可见的备注。修复应复用允许字段列表，回归断言应同时验证备注被省略、摘要仍可读。 |
| B · 列表导出 | 已排除 | 当前调用在写入前只投影编号和状态，传入对象上的备注没有进入输出。 |
| C · 归档导出 | 待核实 | 最终字段取决于部署侧序列化器，还需要对应版本的字段映射才能判断。 |

每个已确认的根因都有独立报告，包含严重度与理由、适用前提、源码证据、已核对的防护、修复位置和验收断言。结尾列出本次覆盖范围和实际运行的检查。报告默认出现在对话里，也可以指定保存为项目内的 Markdown 文件。

核心工作流可在 [SKILL.md](plugins/codex-bughunter/skills/bug-hunt/SKILL.md) 中调整。
