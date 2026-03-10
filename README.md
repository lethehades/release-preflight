# Release Preflight

[中文说明](#中文说明)

Release Preflight is a pre-release safety and scope checker for skills, repos, and export bundles.

It helps catch the most common mistakes before something becomes public:
- private artifacts included by accident
- overscoped publish surfaces
- obvious local identity leakage
- missing release basics

## What it checks
- private/local-only directories such as `memory/`, `logs/audit/`, local temp folders, and virtual environments
- whether a target is larger than its likely minimal public surface
- obvious local path leakage in text files
- basic readiness for `skill`, `repo`, and `bundle` targets

## Current scope
This first version focuses on:
- CLI usage
- P0 checks
- text reports
- minimal publish-surface guidance

It does **not** aim to be a full secret scanner, dependency auditor, or automated publisher.

## Usage
```bash
scripts/release_preflight.py <target-path> [--type skill|repo|bundle|auto] [--publish-target generic|github|clawhub|manual-export] [--output report.txt]
```

Example:
```bash
scripts/release_preflight.py ./my-skill --type skill --publish-target clawhub
```

## Output
The report includes:
- decision (`ready`, `ready_after_fixes`, `not_ready`)
- blocking issues
- warnings
- suggested exclusions
- minimal publish surface
- identity leakage review
- action hints

## Included files in this release
- `SKILL.md`
- `references/`
- `scripts/`

---

## 中文说明

Release Preflight 是一个面向 **skill、仓库和导出目录** 的发布前体检工具。

它主要用于在内容公开之前，提前发现最常见的问题：
- 私有内容被误带进发布包
- 发布面过大，超出最小公开范围
- 文本里泄露了本机路径或本地环境痕迹
- 缺少最基础的公开结构或说明

## 它会检查什么
- `memory/`、`logs/audit/`、本地临时目录、虚拟环境等私有或本地目录
- 一个目标是否明显大于它应有的最小公开面
- 文本文件里是否存在明显的本地路径泄露
- `skill`、`repo`、`bundle` 三类目标的基础就绪情况

## 当前范围
这一版主要聚焦：
- CLI 使用方式
- P0 级别检查
- 文本报告输出
- 最小发布面建议

它**不是**完整的 secret 扫描器、依赖漏洞审计器，也不是自动发布系统。

## 用法
```bash
scripts/release_preflight.py <target-path> [--type skill|repo|bundle|auto] [--publish-target generic|github|clawhub|manual-export] [--output report.txt]
```

示例：
```bash
scripts/release_preflight.py ./my-skill --type skill --publish-target clawhub
```

## 输出内容
报告会包含：
- 决策结果（`ready`、`ready_after_fixes`、`not_ready`）
- 阻断问题
- 警告项
- 建议排除项
- 最小发布面建议
- 本地身份/路径泄露检查
- 后续动作提示

## 当前发布包包含
- `SKILL.md`
- `references/`
- `scripts/`
