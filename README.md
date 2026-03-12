# Ignore Manager

统一管理 `.claudeignore` 和 `.cursorignore` 文件的忽略规则，让两个 AI 编辑器的忽略配置始终保持同步。

## 为什么需要它

作为产品经理，你的项目里可能有：
- 废弃的需求文档（不想删除，但不希望 AI 每次都读取）
- 历史版本的 PRD（需要保留归档，但不参与当前讨论）
- 大量的原型图和设计稿（占用 token，拖慢响应速度）
- 敏感的商业数据和用户调研报告

这些文件你想保留在项目里，但又不想让 AI 助手读到。如果你同时用 Claude Code 和 Cursor，就得分别维护 `.claudeignore` 和 `.cursorignore` 两个文件。手动同步它们既繁琐又容易遗漏，Ignore Manager 就是为了解决这个问题——一条命令搞定添加、删除、查看和同步。


## 功能

- **查看规则** — 展示两个文件的忽略规则
- **添加规则** — 同时向两个文件添加忽略条目，支持拖拽路径和 glob 模式
- **删除规则** — 同时从两个文件移除指定条目
- **双向同步** — 将两个文件的规则合并去重，保持一致
- **变更日志** — 每次操作自动在文件头部记录带时间戳的变更历史

## 项目结构

```
ignore-manager/
└── ignore-manager.md    # Skill 主文件
```

## 使用示例

所有命令支持中英文，直接在 AI 对话中输入即可。

### 场景 1：废弃需求不想删除，但不让 AI 读取

你的项目里有个 `archived/` 目录，存放了已废弃的需求文档和旧版 PRD。这些文档需要保留作为历史记录，但每次和 AI 讨论新需求时，它总是读取这些过时内容，给出错误的建议。

```
/ignore-manager add archived/
/ignore-manager 添加 old_requirements/
```

一条命令，`.claudeignore` 和 `.cursorignore` 同时生效，AI 不会再读取这些历史文档，但文件依然保留在项目里。

### 场景 2：原型图太多，拖慢 AI 响应

你的 `designs/` 目录有几百张原型图和设计稿，每次对话 AI 都要扫描这些文件，浪费 token 还拖慢速度。

```
/ignore-manager add designs/*.png
/ignore-manager add *.fig
```

### 场景 3：换了 AI 工具，忽略规则对不上

你之前只用 Cursor 写文档，`.cursorignore` 配了一堆规则。现在开始用 Claude Code，发现它完全不知道该忽略什么，又把废弃需求读了一遍。

```
/ignore-manager sync
```

一键同步，两个文件的规则自动合并，不用手动复制粘贴。

### 场景 4：临时放开某个目录让 AI 分析

之前忽略了 `user_research/` 目录，现在需要 AI 帮你分析用户调研数据。

```
/ignore-manager remove user_research/
```

分析完再加回来：

```
/ignore-manager add user_research/
```

### 命令速查

| 命令 | 说明 |
|------|------|
| `/ignore-manager view` 或 `查看` | 查看当前规则及差异 |
| `/ignore-manager add <path>` 或 `添加` | 添加忽略规则 |
| `/ignore-manager remove <path>` 或 `删除` | 删除忽略规则 |
| `/ignore-manager sync` 或 `同步` | 双向同步两个文件 |

路径支持相对路径（`logs/`）、glob 模式（`**/*.log`）、直接拖拽文件进对话框（绝对路径自动转换）。

## 自动变更日志

每次操作都会在忽略文件头部自动追加一条带时间戳的记录，方便回溯"谁在什么时候改了什么"：

```
# ===============================
# Change Log
# ===============================
# 2026-03-12 10:18 - Added: logs/
# 2026-03-12 10:20 - Removed: drafts/
# 2026-03-12 10:25 - Synced
#
```

这样当多人协作或者你过段时间回来看，不用 `git blame`，直接打开文件就知道忽略规则的演变过程。

## 贡献

欢迎提交 Issue 和 Pull Request！

## License

MIT
