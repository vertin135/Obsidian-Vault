# Obsidian Vault

个人 Obsidian 知识库，收录学习笔记、课程资料与电子书，使用 Git 同步到 GitHub 私有仓库。

## 内容

| 文件 | 简介 |
| --- | --- |
| [LaTeX.md](LaTeX.md) | LaTeX 数学公式入门：行内/块级公式、上下标与堆叠、分式与根式、大型运算符等 |
| [Markdown.md](Markdown.md) | Markdown 入门教程：标题、段落与换行、文本强调等基础语法 |
| [SCUT考研指南.md](SCUT考研指南.md) | 华南理工大学 2026 年硕士研究生入学考试指南：初试概况、812 电路原理大纲、复试流程 |
| [反常积分.md](反常积分.md) | 反常积分敛散性笔记：两类反常积分、标尺积分、判别法、例题与常见误区 |
| [激荡三十年.epub](<激荡三十年_中国企业1978—2008 - 吴晓波.epub>) | 吴晓波《激荡三十年：中国企业1978—2008》电子书 |

## 目录结构

```text
Obsidian Vault/
├── .obsidian/      # Obsidian 配置、主题与插件
├── .gitignore
├── README.md
├── *.md            # 学习笔记
└── *.epub          # 电子书
```

## 同步

本目录本身就是一个 Git 工作区，`main` 分支跟踪 `origin/main`。修改笔记后，在 Vault 目录执行：

```powershell
git add -A
git commit -m "update notes"
git push
```

`.obsidian/workspace.json`（本机工作区布局）和 `.trash/` 由 `.gitignore` 排除；`.obsidian` 下的其余配置、主题与插件随仓库同步。

远程仓库：[vertin135/Obsidian-Vault](https://github.com/vertin135/Obsidian-Vault)

![[Sonetto.png]]