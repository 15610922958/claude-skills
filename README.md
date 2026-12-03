# Claude Code 个人 Skills

自己用的 Claude Code skill 合集，每台电脑克隆后复制到 skills 目录即可使用。

## 安装

Windows（PowerShell）：

```powershell
git clone https://github.com/15610922958/claude-skills.git
Copy-Item claude-skills\body-composition-report -Destination $env:USERPROFILE\.claude\skills\ -Recurse -Force
```

macOS / Linux：

```bash
git clone https://github.com/15610922958/claude-skills.git
cp -r claude-skills/body-composition-report ~/.claude/skills/
```

复制后重启 Claude Code，输入 `/` 即可看到。

## 包含的 skill

| 名称 | 作用 |
| --- | --- |
| body-composition-report | 读取体测图片或数据，生成 200-280 字、无表格的体测分析报告 |
