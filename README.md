# Reading Notes — 团队文献清单

> **标题为主键。开读前先查一下，同一篇论文只由一个人读。**

## 目的

- 团队成员把自己读过 / 在读 / 想读的论文登记在一张表里，避免重复阅读。
- 详细笔记和 PDF 都是可选的：只登记标题也算数。

## 目录结构

```
reading-notes/
├── README.md              # 规则 + 主清单
├── index-by-keyword.md    # 按关键字分组的索引
├── templates/
│   └── paper-note.md      # 可选笔记模板
├── notes/                 # 可选，有详细笔记才放
└── assets/                # 可选，有核心图才放
```

## 主清单规则

1. 按标题字母顺序 **A→Z** 排列，忽略大小写与标点。
2. 标题写论文**官方原题**，不翻译、不缩写，副标题保留。
3. 一行一篇，字段：序号、标题、一句话总结、关键字、年份、DOI/arXiv、笔记（可选）、状态（想读 / 在读 / 已读）。
4. 表格里不放图。

## 主清单

| # | Title (A–Z) | One-line Summary | Keywords | Year | DOI / arXiv | Note | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Example Paper Title: A Placeholder Subtitle | 一句话总结占位符：这篇论文研究的问题、方法和结论。 | 关键字一、关键字二 | 20XX | 10.XXXX/placeholder | [notes/20xx-example-paper-title.md](notes/20xx-example-paper-title.md) | 在读 |
| 2 | When Knowledge Is Not Free: Cost-Aware Evidence Selection in Retrieval-Augmented Generation | 提出 cost-aware RAG 设定：检索到的证据有访问成本分层，需在证据预算内选择；静态选择器不稳定，智能体式自适应选择更有前景。 | 检索增强生成、证据选择、成本感知、智能体 | 2026 | arXiv:2606.02245 |  | 在读 |

> 第一行是**占位符示例**，添加真实文献时替换或删除即可；其余行均为真实登记。

## 防重复（最重要）

1. **加之前先搜**：用仓库搜索或 `Ctrl+F` 搜标题关键词、DOI / arXiv ID，确认没人登记过再新增。
2. **同一篇以 DOI / arXiv ID 为准**：ID 相同就是同一篇，更新已有那一行，不要新加。

## 协作

- **想读先开 Issue**：标题写 `[想读] 论文标题`，附 DOI 和一句话说明，避免撞车。
- **改动走 PR**：开分支提交，至少一人 review 后合并。
- **合并后确认**：主清单和 `index-by-keyword.md` 两处都更新了。
- **提交信息前缀**：`add:` / `update:` / `fix:` / `chore:`。

## 其他

- 关键字用顿号分隔，主表 `Keywords` 列与 `index-by-keyword.md` 保持一致。
- PDF 不入库，需要时在笔记里放外部链接。
- 核心图压到 ≤100KB 放 `assets/`，用相对路径引用。
- 笔记文件名：全小写连字符，`年份-短标题.md`。
