# Sorftime 海外社媒（Reddit·Quora） 卖家助手 · 快速上手

> 本包是总技能 **sorftime-seller-agent** 的 海外社媒（Reddit·Quora） 专版——数据与总技能同源、同步迭代，只接 海外社媒（Reddit·Quora） 端点。同一把 Account-SK 全平台通用、配额共享。

## 三步开始

**第 1 步 · 放进你 AI 助手的技能目录**——把整个 `sorftime-social` 文件夹（不要拆散）复制到对应目录，然后重启 / 新开会话：

| 你在用 | 放到这里 |
|---|---|
| Claude Code | `~/.claude/skills/`（Windows：`C:\Users\你的用户名\.claude\skills\`） |
| ZCode | `~/.zcode/skills/` |
| OpenClaw | active workspace 的 skills 目录 |
| 其他支持 Agent Skills 的工具 | 该工具的技能目录（其文档会写） |

**第 2 步 · 拿到你的 Key（Account-SK）**——注册入口两站任选：大陆 https://open.sorftime.com/home?tag=NTIw （手机号/微信，人民币）或国际 https://open-intl.sorftime.com （邮箱/Google，PayPal/Stripe），新账号免费体验包 200 积分 / 7 天（优惠码 500 积分 / 7 天）→ 进入「MCP 服务」页 → 购买开通 → 复制 **Account-SK**。一次开通全平台可用，用量按积分计费、各通道通用。

**第 3 步 · 让 AI 配好**——直接对你的 AI 说：

> 帮我配置 Sorftime，我的 Key 是 <粘贴 Account-SK>

AI 会自动完成安装、验证并跑通第一条数据。喜欢手动：`python scripts/install.py --key <你的Key>`（**Windows 命令行用 `python`，不是 `python3`**）。

## 也可以走官网一键配置

官网「MCP 服务」页可按平台勾选（支持多选）生成配置指令。若你的 AI 已按官网指令配置了原生 MCP 服务（服务名与本包同名：`sorftime-social`），本技能自动作为知识层（平台工具文档 / 参数坑 / 选品方法论）配合使用，数据查询走原生 MCP 工具，**无需再配 Key**；要用批量脚本（选品引擎/监控）时再跑一次 `install.py` 配本地 Key 即可。

## 常用

- 环境体检：`python scripts/healthcheck.py`（连接 / 端点 / 配额一次看清）
- 查剩余配额：直接问 AI「还剩多少配额」
- **想加做别的平台**：再放一个对应平台包（同一把 Key 直接用），或换总技能 `sorftime-seller-agent`（全平台合一，官网下载地址 oss.sorftime.com/download/skill/sorftime-mcp.zip）
- 出问题：`references/onboarding.md` 排障表；`references/platforms/social.md` 本平台全部工具与参数坑

## 当前端点

`https://mcp.sorftime.com/social` · 7 工具（以 `scripts/probe_endpoints.py` 实测为准，服务端持续上新）
