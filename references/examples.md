# 实际使用、改稿依据与测试局限

日期：2026-12-08。下面保存实际执行结果，不是预先写好的“理想答案”。第 0 项是本仓库真实交付文档的修订；第 1–5 项是由独立测试代理执行的原创情景任务，代表真实工作类型，不冒充实际客户、真实试验或已发生的采访。

这是模型辅助的定性评审，没有盲评、对照组、人类读者效果或跨模型验证。除第 0 项使用于本仓库 README 外，其余输出仅供测试，没有发送或发布。测试者执行时来源地图尚在编写，因此当时未独立查原书；来源归属由正文阅读与章节地图另行核对，不能把使用测试当来源核验。

## 0. 实际交付任务：本仓库介绍

**请求：** 为仓库写清楚用途和来源，让首次读者能判断是否适用。原稿为本次原创初稿。

**原稿：**

> 本项目的建立旨在通过将 William Zinsser 所著 On Writing Well 中的相关写作方法进行结构化的提炼和重新组织，使其能够作为一种可供人工智能助手在未来的各类非虚构写作场景当中持续进行调用的技能，从而实现对于起草、问题诊断、文字修改以及修改原因解释等多种写作需求的支持，同时也尽可能地保留使用者原有的表达意图与个人风格。

**实际改稿（已用于 README）：**

> 把非虚构文本写清楚、改顺，同时保留事实和作者的声音。
>
> 这是基于 William Zinsser《On Writing Well》30 周年版制作的独立 Agent Skill。适用于中文和英文的起草、问题诊断、改稿与修改说明；重点是选择材料、组织文章、消除赘余和歧义，保留个人语气。中文用法、保真检查与任务流程是本项目的补充设计，均与作者观点分别标明。

**依据与核对：** 将用户所得置前，用有用的动作替代“进行”“实现”等机构腔，拆开用途与来源，保留书名、作者、用途和声音要求（第 2、3、8、10、16 章）。中文适配与补充归属来自本仓库的实际设计，是有材料支持的说明，不由原句擅自推断。此项由制作者执行并评审，不能称为独立盲测；缩短不是唯一效果证据。

## 1. 改稿：客户交期邮件

### 用户请求

请把这封给客户的交期邮件写清楚，语气坦率温和，保留原意，并说明主要修改。

### 原稿

> 关于贵司订单交付事宜，我们已经进行了积极的内部沟通。目前的初步安排是，如果贵司能够在周三中午前确认包装样稿，我们预计可以在下周五之前完成发货。这里的时间仍需要以工厂最后确认为准。另外，上次说的含运费价格只适用于上海仓收货，其他地址要重新核算。麻烦您方便的时候尽快给予确认。

### 实际输出

您好，

关于这笔订单，目前的初步安排是：如果您能在周三中午前确认包装样稿，我们预计可在下周五之前发货。具体时间仍以工厂最终确认为准。

另外，上次的含运费报价仅适用于上海仓收货。如需发往其他地址，报价需重新核算。

麻烦您尽快确认包装样稿，谢谢。

主要修改：

| 原处 | 修改 | 读者得到什么 | 依据 |
|---|---|---|---|
| “关于贵司订单交付事宜，我们已经进行了积极的内部沟通” | 直接进入订单安排 | 更快看到影响交期的条件；内部沟通不是本次客户行动所需的信息 | 作者观点：第 3 章《Clutter》；本技能补充：工作邮件按事项、影响、所需动作组织 |
| 交期、工厂确认及报价限制挤在一段 | 将交期与报价分段 | 分清两项条件，便于核对和回复 | 本技能补充：工作邮件体裁适配、读者所需信息 |
| “预计”“以工厂最后确认为准” | 保留计划性质和工厂确认限制；保留“周三中午前”“下周五之前” | 不把有条件的计划误读为保证，也不把发货误读为送达 | 本技能补充：保真检查 |
| “方便的时候尽快给予确认” | “尽快确认包装样稿” | 明确需确认的对象，避免“方便时”和“尽快”互相牵扯 | 作者观点：第 6 章《Words》；本技能补充：所需行动检查 |

### 遇到的问题与判断

- “其他地址要重新核算”的对象可能是总报价，也可能只指运费。成稿写“报价需重新核算”，没有擅自缩为只重算运费。
- “下周五之前”沿用原文，没有改成“下周五发货”或“下周五前送达”。具体日历日期未提供，不补日期。
- 删除内部沟通句会少一条过程信息，但不影响交期、价格边界和客户动作。这里将其判断为可删，属于编辑取舍，不是已经取得客户确认。

## 2. 轻改：私人回忆

### 用户请求

请轻改这段私人回忆，不要改得像鸡汤，并解释保留了什么。

### 原稿

> 我记得那天大概是入冬以后，具体哪一周，已经说不上来了。父亲把那只缺了口的杯子往我这边推了推。我等他说话。他没说。我也没说。后来我总想，他是不是在等我先开口。但那只是我的猜想。杯子里的茶，倒是一直热着。

### 实际输出

我记得那天大概是入冬以后，具体哪一周，已经说不上来了。父亲把那只缺了口的杯子往我这边推了推。我等他说话。他没说。我也没说。后来我总想，他是不是在等我先开口。但那只是我的猜想。杯子里的茶倒是一直热着。

只删了末句“茶”后的一个逗号，让最后的观察连贯地落下。原稿已经成立，不需要为了显示改动而重写。

保留了三处：

- “大概”“已经说不上来了”和“只是我的猜想”：这些说明记忆与推测的边界，不能为了利落而删掉。依据：本技能补充，回忆录边界与保真检查。
- “我等他说话。他没说。我也没说”：重复和短句把双方的沉默留在纸上。依据：作者观点，第 3 章《Clutter》以作用判断赘余；本技能补充，声音检查。
- 缺口的杯子、推杯子的动作和热茶的结尾：不把它们解释成父亲的心意，也不补一句人生感悟。依据：本技能补充，不猜人物内心、结尾不强制升华。

### 遇到的问题与判断

- 末句原来的逗号也可以是有意停顿。删除它的收益很小，而且是节奏判断；保留原标点同样有充分理由。这一处不能被当作客观“修正”。
- Skill 足以支持“少改并停手”，但不能替作者决定哪种停顿更像本人。本次没有作者的其他作品作参照，只能依据当前片段。
- 没有把“父亲等我开口”改成事实，没有增加对白、心理、茶水为何一直热着的解释或和解情节。

## 3. English revision：面向非技术主管

### User request

Make this paragraph easier for a nontechnical manager to follow and explain key edits.

### Original

> Caching involves the utilization of a stored response for purposes of the avoidance of repeated computation. In our trial, the median response time was 180 ms rather than 300 ms, but this comparison covered only requests that could reuse the stored response. A request for changed data may still need to run the calculation again. These results do not establish that every request will be faster.

### Actual output

Caching saves a response so it can be reused without repeating a calculation. In our trial, requests that could reuse a saved response had a median response time of 180 milliseconds, compared with 300 milliseconds. The median describes the middle of the measured response times. If the data changes, a request may still need a new calculation. These results do not show that every request will be faster.

Key edits:

| Original | Revision | Benefit for the reader | Basis |
|---|---|---|---|
| “involves the utilization … for purposes of the avoidance” | “saves … so it can be reused” | Shows the action directly | Author's principle: Chapter 3, *Clutter*, and Chapter 6, *Words* |
| The request limitation appeared after the numbers | Put “requests that could reuse a saved response” before the result | Gives the scope before the reader interprets the performance figure | Skill supplement: technical explanation and fidelity check |
| “180 ms … 300 ms” and an unexplained “median” | Spelled out milliseconds and briefly explained median | Reduces the amount of technical shorthand a manager has to decode | Skill supplement: explain terms according to the audience's knowledge |
| “may” and “do not establish that every request…” | Kept the uncertainty and the limit on the conclusion | Avoids turning a selective trial result into a promise for all requests | Skill supplement: evidence boundaries and fidelity check |

### Issues and judgment

- The original does not identify what produced the 300 ms figure. I did not label it “before caching,” “without caching,” or a separate control group.
- The added sentence explains the term “median”; it does not add a new trial observation. It is a plain-language description, not a formal definition for all sample-size and calculation cases.
- I did not convert the figures into an average or claim a percentage improvement. The values, unit, trial setting, reusable-request subset, changed-data exception, and universal-claim limitation remain present.
- The revision is not dramatically shorter. Here, easier reading required one brief explanation rather than a compression target.

## 4. 只诊断，不改稿

### 用户请求

原稿如下，请找出最影响可信度与阅读的问题。只诊断，不改稿。

### 原稿

> 上个月我们开始使用新的客户跟进表。客户回复率提高了。这说明新的表格解决了我们的销售问题。下一步应该推广到所有团队。

### 实际输出

最影响可信度的是结论跨得太远，而不是句子不够简洁。

1. **“这说明新的表格……”把先后关系写成了因果。** 目前只知道使用新表与回复率提高发生在这一阶段，没有说明如何排除其他影响。读者会卡在“为什么能归因于表格”。修复方向：先交代支持归因的证据；没有足够证据时，只能保留为待验证的解释。依据：作者观点，第 2 章《Simplicity》；本技能补充，因果与证据等级检查。
2. **“解决了我们的销售问题”超出了回复率这一指标能说明的范围。** 原文没有界定“销售问题”，也没有给出成交等其他结果。“推广到所有团队”又将这个宽结论变成了行动建议，适用范围尚无依据。修复方向：界定具体问题、表格已覆盖的场景与仍未解决的部分，再判断推广范围。依据：作者观点，第 8 章《Unity》；本技能补充，不让结论超过材料。
3. **“客户回复率提高了”缺少判断分量所需的数据。** 没有前后数值、对比时段、样本规模或统计口径，读者无法判断提高多少、是否可比。修复方向：补上实际可核的数据和口径；现阶段把这些列为待核项，不凭空填数。依据：本技能补充，事实待核与缺证据诊断。

原文句子短、先交代变化再提出行动，阅读入口清楚，可以保留。优先补证据和收紧结论，逐字润色解决不了这几处跳跃。

### 遇到的问题与判断

- 没有交整段新稿或局部试改，遵守“只诊断”。
- 缺证据不等于已经证明表格无效，也不等于回复率没有提高。这里只诊断原文尚未支持的结论。
- 不知道“销售问题”的具体含义，因此没有替用户选定一个实际销售指标或自造失败原因。

## 5. 起草：120 字以内项目更新

### 用户请求

请为没有技术背景的主管起草 120 字以内的中文项目更新。不要自行添加事实。

### 给定材料（无原稿）

- 已整理客服最常见的 20 个问题。
- 做了一个内部演示。
- 尚未接入真实客服渠道。
- 没有节省工时数据。
- 下一步希望主管确认是否安排两名客服各试用半小时。

### 实际输出

已整理客服最常见的20个问题，并完成内部演示。目前尚未接入真实客服渠道，也没有节省工时的数据。请您确认是否安排两名客服各试用半小时。

### 遇到的问题与判断

- 采用“已有进展→当前边界→待决定的下一步”，无需先展示策划模板。依据：本技能补充，短文起草与工作邮件体裁适配。
- “没有节省工时的数据”保持为未知收益，没有改写成“尚未节省工时”，也没有许诺效率提升。
- 试用仍是待主管确认的安排，没有写成已批准、已排期或已开展。
- 主管与项目名称未提供；短更新可以直接使用，不补名字，也不需要先追问。
- 字数以末尾核对记录为准；按包含标点、数字每字符计数，仍应低于 120。

## 本次发现与据此修订

第 2 项实际输出删去了“茶”后的逗号，但测试者自己指出原停顿也成立，收益很小。这暴露了“收到改稿任务就要动一点”的倾向。

据此修订了入口与改写流程：原稿有效可以原样交付；标点或停顿两种写法都成立且收益不明时默认保留，替代写法只能作为选项，不能称为纠错。其余任务没有显示需要增加新规则，不为每项测试堆特殊要求。

第 5 项输出按含标点和数字的逐字符口径计 66 字，低于 120；没有把“无工时数据”写成“没有节省工时”，试用仍待主管确认。第 4 项没有附整段新稿。第 1 项保留发货而非到货、条件日期与工厂最终确认；删除内部沟通句属于有意取舍一条过程信息，不是宣称所有信息逐字保留。

## 修订后复测：同一段私人回忆

重新读取修订后的入口、改稿流程及相关体裁规则，按相同请求再次执行。**实际正文原样保留**，包括“杯子里的茶，倒是一直热着”的逗号；输出明确说明原文已经成立，没有需要硬改的地方。

实际说明保留了记忆的不确定性、三句沉默的节奏、推测与事实的区别，以及落在热茶上的结尾；没有增加父爱、和解或人生感悟。章号依据与技能补充分别标注。

这是同一测试者在知道前一轮与修订方向后的再次使用，不是盲测；前后行为变化不单独证明修订的因果效果。该样本支持的是“当前规则允许有理由地不改”，并不证明标点的唯一正确写法。本轮来源索引已存在但没有重新查原书；最终文件链接另由制作者全量检查。

## 适用限制

- 私人声音和节奏没有客观唯一答案；只有当前片段时，不能推定完整作者风格。
- 情景事实来自给定材料，没有独立查证。改稿保真检查不能替代事实核查。
- 技术稿中补充 median 的通俗说明是术语解释，不是新增试验结果；原稿没有说 300 ms 来自哪个对照条件，所以没有补“未使用缓存”等实验设定。需要精确统计定义时仍须按任务解释。
- 测试者读取了部分无关体裁参考，实际阅读成本可以通过按需加载降低；这不是每次调用的必需成本。未取得精确 token 或费用遥测，不填写估算成本。
- 窄样本表现只支持这些具体观察，不能证明“提升多少写作质量”、自动保护所有事实，或保证后续模型行为。
