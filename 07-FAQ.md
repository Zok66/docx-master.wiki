# FAQ

12 个常见问题。

---

### ① 需要装 Microsoft Word 或 LibreOffice 吗？

主链路**都不需要**。哪些能力依赖什么，见 [安装与版本](03-安装与版本#依赖)；两个可选能力（`.doc` 转换、渲染成图）需要 LibreOffice。`node scripts/doctor.js` 会探测本机实际可用情况。

---

### ② 会改动我的原文件吗？

**不会。** 原文件一个字节都不动，`verify.js --diff` 也只读不写。

---

### ③ 目录生成了但打开是空的 / 页码没显示？

这是 OOXML 的固有行为，**不是缺陷**。TOC / 页码 / SEQ 都是**域（field）**，Word 打开时按缓存值显示；域代码已写入，但结果页需要 Word 计算。

处理方式：打开后 `Ctrl+A` → `F9`（或右键目录 → 更新域）刷新一次。WPS 同理。

---

### ④ 「错误！未定义书签。」是什么？

有个 REF 域或页内跳转链接指向了**不存在的书签**。这种问题 XSD 查不出来、Word 只在正文里印一行字。

先用侦察工具确认：

```bash
node scripts/inspect_bookmarks.js 我的文档.docx
```

再用 `verify` 的 `refsResolve` / `bookmarkProblems` 断言把它挡在交付前。

---

### ⑤ 标准版和 pro 版怎么选？切过去要重装吗？

不用重装 —— 同一个仓库两个分支，`git checkout pro` / `git checkout main` 即可。

日常办公、论文、实训报告用标准版就够；要水印、形状、图表再切 `pro`。完整差异见 [安装与版本](03-安装与版本#两个版本怎么选)。

---

### ⑥ 标准版里误用了 pro 才有的操作会怎样？

**明确报错，不会静默降级**。被剥离的 8 个 op 函数体仍在代码里，只是没注册进 `OPERATIONS`；调用时会 `exit` 并列出标准版可用的 16 项操作，同时提示怎么切到 pro 分支。

---

### ⑦ 中文排版（首行缩进、字体、间距）默认是什么？

正文默认两字符首行缩进（`firstLineIndent: "2char"`）、CJK 字体与字号按中文公文 / 论文习惯配置，中英文之间是否自动加空格由 `lint.panguSpacing` 控制（默认静默）。具体字段见 `references/config-schema.md` 与 `references/chinese-font-sizes.md`。

---

### ⑧ 能批量生成吗（一份模板 → N 份文档）？

能，这是 Word 邮件合并的替代品 —— 一条命令：

```bash
node scripts/batch_fill.js 合同模板.docx 客户.csv --out-dir out/ --name "{{编号}}-{{客户名称}}.docx" --validate
```

模板里放占位符，CSV / JSON 每行产出一份成品，`--validate` 逐份跑校验。

---

### ⑨ 处理涉密 / 内部文档安全吗？

全程本地：不联网、不上传云转换、不执行文档里的宏和 OLE 载荷。详见 [安装与版本](03-安装与版本#隐私与安全) 与 [SECURITY.md](https://github.com/Zok66/docx-master/blob/main/SECURITY.md)。处理来源不明的文档时，仍建议在隔离环境跑。

---

### ⑩ 支持 PDF / xlsx / Markdown 吗？

**不做**。这是 docx 专用技能：PDF、表格（xlsx）、纯文本 / Markdown 源文件都不在范围内（除非任务本身就是**输出** docx）。

---

### ⑪ 布局表格能重排结构吗？

不能直接重排表格结构（增删行 / 合并单元格的整体重排），但**单元格内的段落可以正常编辑**。这是刻意划的边界：结构重排的失败模式太多，交给人在 Word 里做更稳。

---

### ⑫ 可以商用吗？

可以。[MIT](https://github.com/Zok66/docx-master/blob/main/LICENSE) 许可，自由使用、修改、分发、商用，**保留版权与许可声明**即可。

---

## 补充：配置相关

### 为什么我的 `replace` 没生效？

多半是文档来源不明导致的 run 碎片。先跑 `merge_runs`，再对着合并后的版面写索引。

### 为什么样式绑错了？

`styles[]` 里，被源文档已有段落表达的角色**必须**用 `fromParagraph: N`；不写会被当成「新建样式」，静默覆盖模板排版。

### 为什么目录 / 图表目录是空的？

见 ③ —— 需要在 Word 里 `Ctrl+A` → `F9` 更新域。

### `pipeline` 能用在我没有子进程权限的环境吗？

能。`--emit-script` 会把链路写成 `set -e` 的 bash 脚本，`bash out.sh` 一次执行得到同样的中止语义。

---

**相关页面**：[快速开始](02-快速开始) · [安装与版本](03-安装与版本) · [能力一览](04-能力一览) · [工具全表](05-工具全表) · [工作流与设计原则](06-工作流与设计原则)
