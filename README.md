# 跨平台插件仓库

本仓库用于开发同时兼容以下四个平台的插件：

- ChatGPT
- DeepSeek
- Claude
- WorkBuddy

## 目录结构

```text
plugins/
├── chatgpt/
├── deepseek/
├── claude/
└── workbuddy/
```

每个插件都应使用相同的插件名称，在四个平台目录中分别提供对应实现：

```text
chatgpt/<plugin-name>/
deepseek/<plugin-name>/
claude/<plugin-name>/
workbuddy/<plugin-name>/
```

## 兼容性约定

- 四个平台实现保持一致的核心能力和行为语义。
- 平台相关配置、清单和适配代码放在对应平台目录中。
- 插件名称、版本和文档应保持同步。
- 新增或修改插件时，需要验证四个平台的实现均可用。
