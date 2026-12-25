# 简明

给本地模型使用的 DeepSeek Harness preset，ID 为 `jianming`。从 1.0.1 起，简明移除了 DSH `0.4.0-alpha.1` 已停用的 workflow 插件，仍可使用 `subagent` 和 `subagent_fork` 分派任务。

在本目录运行以下命令，然后重新加载 Web profile，在新会话里选择「简明」和本地模型。

```sh
dsh plugin --profile web add "link:$PWD"
```

简明用简短提示覆盖 DSH 的默认系统提示，并省略可选的运行时上下文。它沿用有度的工具清单，限制自动载入的工作区规则和技能描述长度。Profile 级插件仍可为简明提供工具。
