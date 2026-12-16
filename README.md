# 简明

给本地模型使用的 DeepSeek Harness preset，ID 为 `jianming`。在 DSH `0.2.3-alpha.4` 和 `0.3.0-rc.2` 上验证。

在本目录运行以下命令，然后重新加载 Web profile，在新会话里选择「简明」和本地模型。

```sh
dsh plugin --profile web add "link:$PWD"
```

简明用简短提示覆盖 DSH 的默认系统提示，并省略可选的运行时上下文。它沿用有度的工具清单，限制自动载入的工作区规则和技能描述长度。Profile 级插件仍可为简明提供工具。
