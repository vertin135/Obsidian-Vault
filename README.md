# Obsidian Vault

个人 Obsidian 知识库，收录学习笔记、课程资料与电子书，使用 Git 同步到 GitHub 仓库。

## 目录结构

```text
Obsidian Vault/
├── .obsidian/      # Obsidian 配置、主题与插件
├── .gitignore
├── README.md
├── *.md            # 学习笔记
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
![](assets/README/IMG-20261231214026297.png)