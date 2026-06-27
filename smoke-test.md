# Smoke Test

- 执行日期：2026-06-27
- 结论：通过
- 结果类型：修复后通过

## 1. 结构检查

| 检查项 | 结果 | 备注 |
| --- | --- | --- |
| `name` 为 lowercase-hyphen | 通过 | `platform-content-compliance-audit` |
| `description` 长度 50-150 字符 | 通过 | 145 字符 |
| 包含 `核心定位 / 触发场景 / 工作流 / 输出格式 / Gotchas` | 通过 | 五个必需章节齐全 |
| 工作流 3-8 步 | 通过 | 6 步 |
| Gotchas 至少 4 条 | 通过 | 6 条 |
| 无未填充占位符 | 通过 | 未发现 `TODO / PLACEHOLDER / 待填写` |

## 2. README 检查

| 检查项 | 结果 | 备注 |
| --- | --- | --- |
| 安装路径与仓库名一致 | 通过 | 使用 `~/.claude/skills/platform-content-compliance-audit` |
| 文件树与实际文件一致 | 通过 | `SKILL.md / README.md / smoke-test.md` |
| 示例触发词与 skill 名称一致 | 通过 | 中英文触发词都指向发布前合规预检 |
| 未误把本地中文目录名写成安装目录 | 通过 | README 仅把中文目录名作为作者本地归档说明 |

## 3. 触发干运行

### 中文触发词

```text
帮我做一遍小红书发布前合规预检，这条内容是 AI 起草的，标题里有“7天逆转拖延症”，正文里还有“我亲测所有人都适用”。
```

**预期落点**

- 先锁定平台、AI 参与方式和内容类型
- 把标题和正文拆成可审查对象
- 给出红黄绿分层
- 产出可直接替换的标题与正文句子

**实际干运行结果**

- 能自然进入“标题风险 + 绝对化承诺 + 伪普适”这一路径
- 会输出风险表、改写建议和待确认项
- 不会停在“建议你注意平台规则”这种抽象层

### English trigger

```text
Audit this AI-assisted WeChat draft before publish. Flag risky claims, missing disclosure, and rewrite the unsafe lines.
```

**预期落点**

- 进入平台内容预检而不是泛泛写作建议
- 输出 disclosure reminder、risk table、rewrite actions

**实际干运行结果**

- 能稳定收敛到 pre-publish audit
- 输出形式与 README 里的 English trigger 对齐
- 可直接用于后续人工复核和改稿

## 4. 修复记录

- 初版 `description` 超过 150 字符，已缩短到 145 字符
- 初版标题行与部分小节换行异常，已重写为稳定结构

## 5. 发布前结论

- 当前可发布
- 下一步：检查 GitHub 仓库是否可安全新建并执行推送
