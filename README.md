# 一个月打通高中物理

这里保存《一个月打通高中物理》的讲义源稿。正文、公式和章节用 LaTeX 排版，示意图用 TikZ 绘制。

Hermes 编写和修改源稿，Codex 检查版本差异、物理内容、编译结果和配图。每次修改用 Git 记录。

## 基本命令

在本机进入项目目录。

```bash
cd ~/dongxingxi/一个月打通高中物理-Hermes-LaTeX
```

首次建库时，初始化 Git。

```bash
git init
git branch -M main
git config user.name "Dongxingxi"
git config user.email "xingxidecnu@gmail.com"
git add .
git commit -m "初始化《一个月打通高中物理》LaTeX/TikZ 项目"
```

编译讲义。

```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

## Hermes 启动后固定提示

```text
请先阅读 HERMES.md，然后查看当前项目结构。接下来只在本项目目录内工作，不要修改项目外的文件。
```
