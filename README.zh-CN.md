# .NET 架构规范技能

[English](README.md) | [中文](README.zh-CN.md)

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/TheodoreCheung/dotnet-architecture-skills)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange)](https://claude.ai/code)
[![Codex](https://img.shields.io/badge/OpenAI%20Codex-compatible-10A37F)](https://developers.openai.com/codex)
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/TheodoreCheung/dotnet-architecture-skills/blob/main/LICENSE)

一套面向 [Claude Code](https://claude.ai/code) 和 [OpenAI Codex](https://developers.openai.com/codex) 的技能插件，强制执行**微软官方 .NET NuGet 分包分离模式**——自动将基础类库拆分为 `Abstractions` 抽象契约包与实现包。

## 项目背景

在 .NET 生态中，微软官方以成对的方式发布 NuGet 包：

- `Microsoft.Extensions.Logging.Abstractions` + `Microsoft.Extensions.Logging`
- `Microsoft.Extensions.Configuration.Abstractions` + `Microsoft.Extensions.Configuration`
- `Microsoft.AspNetCore.Http.Abstractions` + `Microsoft.AspNetCore.Http`

这种模式在包级别强制执行**依赖倒置原则（DIP）**——上层调用方仅依赖抽象契约，不直接依赖具体实现。但实际开发中，团队往往将接口和实现混在同一个项目中，导致紧耦合和循环依赖。

本技能将这一模式固化为 AI 编码助手的自动规范，在创建或修改 .NET 基础类库时自动应用。

**解决痛点：**
- 不污染全局 `CLAUDE.md`，按需启用技能
- 自动区分项目类型：基础类库启用规范，API/Web/Host 层自动忽略
- 强制依赖倒置、分层解耦、杜绝循环引用
- 对标微软原生包设计风格，企业级架构标准

## 内置技能

| 技能名称 | 功能 |
|---------|------|
| `microsoft-abstractions` | 强制执行 `{公司前缀}.{模块名}.Abstractions` + `{公司前缀}.{模块名}` 拆分。定义各层应包含的内容（接口、抽象类、枚举、DTO 基类 → Abstractions / 实现、DI 注册、第三方适配器 → 实现包）。自动排除 API、Web、Host、Application 层。 |

## 安装

### Claude Code

在 Claude Code 终端中添加市场：

```bash
/plugin marketplace add TheodoreCheung/dotnet-architecture-skills
```

或本地添加：

```bash
/plugin marketplace add ./path/to/dotnet-architecture-skills
```

然后安装插件：

```bash
/plugin install dotnet-architecture-skills
```

### Codex

添加市场：

```bash
codex plugin marketplace add TheodoreCheung/dotnet-architecture-skills
```

然后安装插件：

```bash
codex plugin install dotnet-architecture-skills
```

## 项目结构

```
dotnet-architecture-skills/
├── .claude-plugin/
│   ├── marketplace.json        # Claude Code 市场清单
│   └── plugin.json             # Claude Code 插件清单
├── .codex-plugin/
│   └── plugin.json             # Codex 插件清单
├── skills/
│   └── microsoft-abstractions/
│       └── SKILL.md            # 技能定义（双平台共享）
├── README.md                   # 英文文档
└── README.zh-CN.md             # 中文文档
```

Claude Code 和 Codex 共享同一套 `skills/` 目录——`SKILL.md` 格式在两个平台间通用。

## 工作流程

当你创建或修改 .NET 基础类库时，技能按四阶段执行：

1. **诊断** — 检查 `.csproj` 是否包含 Web/API/Host 框架引用，判断项目是否在适用范围内
2. **建议** — 若适用，提议拆分为 `{Company}.{Module}.Abstractions` 和 `{Company}.{Module}` 两个项目
3. **执行** — 创建两个项目，按规则分配代码（接口/抽象类/枚举/DTO 归入 Abstractions；实现/DI/适配器归入实现包）
4. **验证** — 对照禁止清单逐项检查 Abstractions 包（DB/Redis/MQ/文件/网络IO、第三方SDK、服务注册）

## Abstractions 包内容约束

**准予存放：**
- 公共接口、抽象基类
- 枚举、常量、基础实体、DTO 基类
- 自定义特性
- 无业务逻辑的静态扩展方法

**严禁存放：**
- 具体业务执行逻辑
- 数据库、Redis、MQ、文件、网络 IO 操作
- 第三方 SDK 依赖、服务注册、配置读取
- 可实例化的带执行能力工具类

## 微软参考

- [Microsoft.Extensions.Logging.Abstractions](https://www.nuget.org/packages/Microsoft.Extensions.Logging.Abstractions)
- [Microsoft.Extensions.Configuration.Abstractions](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Abstractions)
- [Microsoft.AspNetCore.Http.Abstractions](https://www.nuget.org/packages/Microsoft.AspNetCore.Http.Abstractions)

## License

[MIT](https://github.com/TheodoreCheung/dotnet-architecture-skills/blob/main/LICENSE)
