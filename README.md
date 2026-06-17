# Claude Code 常见排障合集（中国网络环境）

一个 [Claude Skill](https://docs.claude.com/en/docs/claude-code/skills)，帮助在**中国大陆 / 受限网络环境**下使用 Claude Code 终端 CLI 的用户，快速排查和修复登录、403、代理、授权等常见问题。

## 它能解决什么

- 终端登录失败、`403 Request not allowed`
- `OAuth error` / 授权点了没反应 / "克洛德很快就会回来"中断页
- Clash / 小云朵 / ClashX 等代理在终端不生效
- 模型不可用（如 `claude-opus-4-8[1m]` 无权访问）
- **每次退出终端又要重新登录**
- cc Switch 等第三方配置工具造成的登录被顶掉

## 核心思路

> 终端不会自动继承系统代理——浏览器能用 ≠ 终端能用。
> 所以排障永远是：**先确认终端是否真的走了代理，再谈登录。**

## 目录结构

```
claude-code-troubleshooting/
├── SKILL.md                      # 主文件：触发条件 + 排障总流程
└── references/
    ├── proxy-setup.md            # 代理配置详解（节点/端口/全局模式/永久生效）
    └── login-oauth.md            # 登录与授权详解（授权页识别/验证码/中断页）
```

## 如何使用

将 `claude-code-troubleshooting/` 目录放入你的 Claude skills 目录，之后在 Claude 里提到相关问题（如"Claude Code 登录不上 403"）时会自动触发。具体安装方式以你所用的 Claude 产品文档为准：https://docs.claude.com

## 贡献

欢迎提交 issue / PR 补充新的报错场景和解法。

## 免责声明

本仓库为社区排障经验整理，不隶属于 Anthropic 官方。涉及代理工具的使用请遵守当地法律法规。
