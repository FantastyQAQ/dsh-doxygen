## v1.0.4 — DSH 0.4 适配

- `engines.dsh` 使用 `>=0.2.0-rc.1`（沿用 1.0.2 的宿主范围），覆盖 DSH 0.4.0-rc.2。
- `engines.node` 对齐宿主 `^24.22.3 || >=26.13.1`；增加可选 peer `@deepseek-ai/dsh`。
- `dsh` 清单补 `manifestVersion: 1`、`kind: "plugin"`、`capabilities: ["fs:read", "subprocess"]`、`labels: []`。
- `index.js`：`ctx.get('logger')` 改为内建 `ctx.logger`；直接返回 `ctx.skills.register()` 的 disposer；`apply` 开头检查 `ctx.fiber?.signal?.aborted`。
- `scripts/lib/env.mjs`：探测增加 tree-sitter API 冒烟校验；单候选超时 3s、总预算 8s；自检提示给出探测到的解释器命令。
- 修正 `references/examples.md` 参数注释格式；`SKILL.md` 安装命令补 `--profile`、修正临时文件路径、注明 IDE 自动探测仅 Windows。
- locale 标题改为 `Doxygen comment` / `Doxygen 注释`；icon 改为 36×36 无背景 tile。
- README 补充 DSH/Node 兼容范围与 IDE 探测平台说明。

### 安装

```bash
dsh plugin --profile <name> add github:FantastyQAQ/dsh-doxygen
```

或从 npm 安装：

```bash
dsh plugin --profile <name> add dsh-doxygen
```
