# Write Style｜写出风格

2026-12-08 加入 **Write 系列**，调用名由 `zinsser-write` 统一为 `$write-style`。历史测试记录保留测试时的名称。

## Write 系列｜写作三件套

| 调用名 | 中文名称 | 侧重点 | 来源书 |
| --- | --- | --- | --- |
| [`$write-clear`](https://github.com/janetariachen-netizen/clear-prose-skill) | 写清楚 | 读者理解、句子与篇章结构 | The Sense of Style |
| [`$write-style`](https://github.com/janetariachen-netizen/zinsser-write-skill) | 写出风格 | 自然表达、个人声音与非虚构写作 | On Writing Well |
| [`$write-sell`](https://github.com/janetariachen-netizen/copyflow-skill) | 写出说服力 | 广告、销售文案与行动引导 | The Adweek Copywriting Handbook |

可分别调用；处理同一篇稿时，按实际问题选用，不要求三者全部运行。

把非虚构文本写清楚、改顺，同时保留事实和作者的声音。

这是基于 William Zinsser《On Writing Well》30 周年版制作的独立 Agent Skill。适用于中文和英文的起草、问题诊断、改稿与修改说明；重点是选择材料、组织文章、消除赘余和歧义，保留个人语气。中文用法、保真检查与任务流程是本项目的补充设计，均与作者观点分别标明。

## 安装

Codex 本机安装目录：`~/.codex/skills/write-style`。

若该目录尚不存在：

```bash
git clone https://github.com/janetariachen-netizen/zinsser-write-skill.git ~/.codex/skills/write-style
```

已有同名目录时先检查其来源和本地修改，不覆盖。若当前会话的技能列表未刷新，在新会话中使用 `$write-style`；也可直接让助手读取安装目录里的 `SKILL.md`。其他支持 Agent Skills 的工具可按其规则放置同一文件夹。

技能本身不依赖 Python、API key、外部服务或原书文件，没有 scripts。引用核查需自行持有原书；技能提供章号、英文标题、小节及本次抽取的辅助段落号。

## 三个调用示例

**起草**

```text
请用 $write-style 根据以下材料起草一篇 600 字以内的中文文章。先确定一个清楚的切口，语气自然克制；只用我给的事实，缺失处标明。材料：……
```

**诊断和改稿**

```text
请用 $write-style 先指出下面原稿最影响阅读的三个问题，再给一版改稿。保留我的原意、事实限定和个人语气，并解释关键修改及对应章节。原稿：……
```

**轻改并核对含义**

```text
请用 $write-style 轻改下面这封英文邮件，让动作和所需回复更清楚。不要改变日期、价格、条件、承诺强度或直接引语；最后列出你保留的限定和仍需我确认的歧义。原稿：……
```

## 结构与依据

| 文件 | 用途 |
|---|---|
| [SKILL.md](SKILL.md) | 触发、任务路由、关键判断、保真与交付 |
| [workflows.md](references/workflows.md) | 起草、诊断、改写、解释修改 |
| [principles.md](references/principles.md) | 作者方法、条件、误读与原创微例 |
| [forms.md](references/forms.md) | 按体裁适配和处理卡稿 |
| [source-map.md](references/source-map.md) | 原书信息、25 章覆盖、出处与补充方法区分 |
| [method-selection.md](references/method-selection.md) | GitHub 转换方案比较、选择理由与维护方式 |
| [examples.md](references/examples.md) | 实际执行的原稿、改稿、依据、修订与局限 |

正文全部读取后才提炼。原书、逐章原文、提取全文、图片与私人研究材料均不上传。本技能采用原创转述和原创示例，供执行写作任务使用；不替代原书阅读，也不代表作者授权或背书。

## 使用边界与验证

写作改进不能证明事实正确。没有材料时不会补造采访、场景、数字或效果；对引语、条件和证据强度优先保真。简洁不等于固定压缩比例，也不等于删掉所有长句、重复或修饰。

验证包含本仓库介绍的真实文档修订任务，以及五个独立执行的原创情景任务；详见测试记录。测试反映本次模型在这些样本中的表现，不保证任何模型与未来任务都同样有效。起草和改稿不表示已经发送、发布或获得客户批准。

原创技能内容与原创示例采用 [MIT License](LICENSE)。书籍、书名、作者名及其原有表达的权利不因本仓库许可改变。维护时保留出处与作者/补充区分；后续不同书籍分别制作独立技能。
