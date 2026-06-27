# 平台内容合规预检 | Platform Content Compliance Audit

面向小红书、微信公众号、视频号等平台的发布前预检 skill。它专门处理 AI 辅助创作内容里的合规缺口：风险表述、绝对化承诺、伪亲历案例、AI 标识提醒、平台差异化改写。

## 适用场景

- 发图文、脚本、直播预热文案前，想先扫一遍风险。
- 已经有标题、正文、封面字、标签，希望拿到可直接替换的安全版本。
- 需要把同一份内容拆成“小红书版 / 公众号版 / 视频号版”。

## 触发词

- `帮我做一遍小红书发布前合规预检`
- `这条公众号文案能不能发，顺手改安全一点`
- `audit this AI-assisted post before publish`
- `check platform risk for this creator copy`

## 工作流

1. 锁定平台、账号定位、商业目的、AI 参与方式和高风险领域。
2. 把标题、封面、正文、标签、评论区引导拆成可判断的陈述单元。
3. 对照平台规则、监管文件和近期来源做红黄绿分层。
4. 输出两类改写建议：保守可发版、保留风格版。
5. 收口成一份发布前报告，包含待确认项和最终动作清单。

## 输出内容

- 风险总览表
- 可直接替换文案
- AI 标识与平台提醒
- 待确认项
- 最终发布建议

## 示例

### 中文触发

```text
帮我检查这条小红书图文。主题是“用 AI 写周报”，我想保留犀利语气，但别碰到夸大和导流红线。
```

### English trigger

```text
Audit this Xiaohongshu draft before publish. Flag risky claims, missing AI disclosure, and rewrite the unsafe parts.
```

## 安装

发布后的推荐安装路径是：

```bash
git clone https://github.com/ReiSei0824/platform-content-compliance-audit.git ~/.claude/skills/platform-content-compliance-audit
```

如果你在本地做中文归档，也可以把作者目录命名为 `平台内容合规预检（platform-content-compliance-audit）`；但对外发布、README 示例和仓库名统一使用 `platform-content-compliance-audit`。

## 文件树

```text
platform-content-compliance-audit/
├── SKILL.md
├── README.md
└── smoke-test.md
```

## 发布说明

- 推荐仓库名：`platform-content-compliance-audit`
- 推荐可见性：`public`
- GitHub README 与 clone 路径都使用英文 slug，不使用本地中文目录名
- 发布前先运行 `smoke-test.md` 中的结构检查和触发干运行
