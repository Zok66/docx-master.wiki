# docx-master Wiki

> **直接操作 OOXML 的 Word 文档工具箱** —— 生成 / 读取 / 编辑 / 校验，主链路零依赖。
> 仓库：[`Zok66/docx-master`](https://github.com/Zok66/docx-master) · MIT · 作者 [佐罗斯 (Zok66)](https://github.com/Zok66)

打开 `.docx` 这个 zip、直接改里面的 XML、原样封回去 —— 不需要 Microsoft Word，不需要 LibreOffice，不需要 npm 上的 `docx` 包。

---

## 页面导航

| 页面 | 内容 |
|---|---|
| [快速开始](02-快速开始) | 5 分钟跑通第一条命令：安装 → 探测环境 → 侦察 → 写入 → 交付门 |
| [安装与版本](03-安装与版本) | 标准版 / pro 版怎么选、装法、切换分支、依赖清单 |
| [能力一览](04-能力一览) | 生成 / 规范化 / 编辑 / 扩展 / 书签 / 批量 / 编排 / 读取 / 校验 / 交付门 |
| [工具全表](05-工具全表) | 全部 CLI 工具的调用方式与何时用（侦察 18 项 + 写入 3 项 + 校验 4 项） |
| [工作流与设计原则](06-工作流与设计原则) | 标准四步流程、8 条设计原则、apply 管线顺序 |
| [FAQ](07-FAQ) | 12 个常见问题：域要 F9 更新、原文件不动、书签悬空、版本选择…… |
| [开发与贡献](08-开发与贡献) | 目录结构、回归测试、硬约束、提交规范 |

---

## 三句话读懂它

1. **原文件永不被修改** —— 所有写命令产出新副本，写盘前自动双校验（Node schema + XSD/OPC）。
2. **零依赖不是口号** —— 主链路只用 Node 标准库 + Python `lxml`，可以在 CI / 沙箱 / 服务器上跑。
3. **格式合规 ≠ 可以交付** —— `verify` 的声明式断言负责机械那一半，变更清单负责剩下那一半。

---

## 30 秒预览

```bash
git clone https://github.com/Zok66/docx-master.git ~/.workbuddy/skills/docx-master
cd ~/.workbuddy/skills/docx-master

node scripts/doctor.js                      # 探测本机实际可用能力
node scripts/overview.js 我的文档.docx        # 先侦察：结构 / 样式 / 编号 / 骨架
node scripts/apply.js --dry-run my.json      # 干跑：不落盘
node scripts/apply.js my.json                # 落盘：产出新 docx
```

---

## 相关链接

- 📦 仓库首页 · https://github.com/Zok66/docx-master
- 🚀 在线预览 demo · https://zok66.github.io/docx-master/preview/
- 📄 仓库 README · https://github.com/Zok66/docx-master/blob/main/README.md
- 🎯 技能主入口 SKILL.md · https://github.com/Zok66/docx-master/blob/main/SKILL.md
- 📋 更新日志 CHANGELOG · https://github.com/Zok66/docx-master/blob/main/CHANGELOG.md
- 🔒 安全策略 · https://github.com/Zok66/docx-master/blob/main/SECURITY.md
- 📬 贡献指南 · https://github.com/Zok66/docx-master/blob/main/CONTRIBUTING.md
