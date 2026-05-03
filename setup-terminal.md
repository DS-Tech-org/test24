# 终端环境配置指南

使用 Claude Code 管理 personal-brain 的快速入门步骤。

## 启动步骤

1. 关闭 Claude 客户端 App（可选，不影响操作）
2. 按 `Cmd+空格` → 输入 `terminal` → 回车，打开终端
3. 进入 personal-brain 目录：
   ```bash
   cd ~/personal-brain
   ```
4. 确认文件存在：
   ```bash
   ls
   ```
5. 启动 Claude Code：
   ```bash
   claude
   ```
6. 在 Claude Code 中输入你的指令，按回车执行

## 目录结构建议

```
~/personal-brain/
├── notes/        # 笔记
├── projects/     # 项目
└── CLAUDE.md     # Claude Code 项目配置
```

## CLAUDE.md 示例

在 `~/personal-brain/` 下创建 `CLAUDE.md` 文件，让 Claude Code 了解你的使用偏好：

```markdown
# Personal Brain

这是我的个人知识库。

## 使用说明
- 笔记存放在 notes/ 目录
- 项目存放在 projects/ 目录
```
