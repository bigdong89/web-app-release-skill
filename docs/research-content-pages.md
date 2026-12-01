# 调研报告：优秀产品的 Landing Page / Footer / 联盟推广页面写法

调研日期：2026-12-01 · 调研方式：4 个并行研究 agent，直接抓取真实站点 + 权威二手来源
用途：为 web-app-release-skill v1.4（内容页审查域）提供依据 · 关联文档：[docs/research.md](research.md)

---

## 0. 一页结论（TL;DR）

| 主题 | 核心发现 | 可审查性 |
|---|---|---|
| Landing page 结构 | 「Hero → logo 墙 → 产品演示/功能块 → 用例 → 量化证明 → 中部 CTA → 尾部 CTA」是主流骨架；定价/FAQ 独立成页 | 骨架可判定；文案质量靠 judgment |
| Hero 文案 | 结果导向 : 能力导向 ≈ 6:4；副标题承担具体性；主 CTA 动词开头、免费档点明（"Start for free"） | 可判定（presence + clarity） |
| CTA 纪律 | 一个主动作在页内重复 4–5 次（导航/hero/中部/尾部），绝不出现两个竞争主动词 | 可判定 |
| 社会证明 | logo 墙（hero 下缘）→ 量化指标 → 带姓名头衔的证言 → ROI 研究（Forrester）→ 评测站徽章 | presence 可判定；质量靠 judgment |
| Footer 分类 | 4–6 个命名栏目 + 底部法务行；Vercel 的「Legal & Trust」独立栏目是新范式 | 可判定（taxonomy） |
| 法务页面最小集 | Privacy · Terms · DPA(+subprocessors) · Cookie 政策+偏好入口 · AUP · Security/信任页 · 版权行含法人实体名 | 可判定（presence） |
| Status 页 | 事实上的 SaaS 必备；footer 一级链接 + 独立品牌域名（githubstatus.com 等） | 可判定（link presence） |
| 联盟页骨架 | 佣金承诺进 hero → 3 步 how-it-works → 佣金+cookie 窗口 → 分层 → 仪表盘证明 → FAQ → 报名 CTA → 条款链接 | presence 可判定；诚实度靠 judgment |
| 联盟合规 | FTC（US，2023 修订）、UCPD（EU）、ePrivacy（归因 cookie 需事先同意）；厂商对联盟方的未披露承担连带责任 | 部分可判定（条款链接/披露声明 presence） |
| 发布前内容页 | must：landing/pricing/about/contact/privacy/terms/404/cookie；信任杀手：占位文本、模板残留、staging 痕迹、死链、无联系方式 | 绝大多数可机械判定 |

---

## 1. Landing page：优秀产品怎么写

### 1.1 页面骨架（实测 14 站）

主流顺序：**Hero → logo/社会证明条 → 产品演示或功能块（与迷你 demo 交替）→ 用例/客户故事 → 量化证明 → 中部 CTA → 尾部 CTA → footer**。定价与 FAQ 几乎都独立成页，不放首页。

实测序列举例：
- **Stripe**：hero（"Financial infrastructure to grow your revenue"）→ 交互式产品 demo → 指标条（135+ 币种、2025 年处理 $1.9T、99.999% uptime）→ 企业版折叠区 → 4 条带头像证言 → 开发者区 → 年度公开信。首页无定价无 FAQ。
- **Linear**：hero → 动画 issue demo → logo 区 → 三大定位支柱 → 功能块 → **changelog**（少见）→ 证言 → 规模指标（"50,000+ product teams"）→ 尾部 CTA。
- **Slack**：hero → logo 条 → 用例滚动条 → AI 展示 → 四支柱功能 → 客户故事视频 → **中部 CTA**（"Get Started / Find Your Plan"）→ ROI 数据 → 尾部 CTA。
- **Shopify**：轮换 headline（"Be the next ___"）→ 12 个品牌 logo → AI 区 → 核心功能 → 多端销售 → 按规模用例 → 开发者区 → 结账统计 → 编号 3 步起步（"01 Add your first product"）→ 尾部 CTA。
- **反例/偏离**：Figma 首页无定价无 FAQ 无独立尾部 CTA，全部经由导航；Loom 是唯一在首页放安全区的；Raycast 以下载 CTA 收尾；Vercel 面向 AI agent 提供 llms.txt 风格页面。

### 1.2 Hero 区

**标题：结果导向 vs 能力导向（原文引用）**

| 产品 | Headline | 类型 |
|---|---|---|
| Stripe | "Financial infrastructure to grow your revenue." | 结果 |
| Notion | "A shared brain for your team and agents." | 结果/隐喻 |
| Slack | "All your people and AI agents working together" | 结果 |
| Raycast | "Your shortcut to everything." | 结果 |
| Shopify | "Be the next ___"（轮换） | 愿景 |
| Linear | "The product development system for teams and agents" | 能力/品类 |
| Figma | "Build with the full-stack creative canvas" | 能力 |
| Vercel | "Develop. Preview. Ship." | 能力（动词三连） |

约 6:4 偏结果导向。**副标题承担具体性**：Stripe — "Accept payments, handle business banking, and implement custom revenue models—from your first transaction to your billionth."

**CTA 措辞**：动词开头 + 免费框架："Start for free"（Shopify）、"Get Notion free"、"Get Loom for free"、"Get started"（Linear/Figma/Slack）、"Download for Mac"（Raycast）。副 CTA 分流企业流量："Contact sales"、"Request a demo"。**同一个主 CTA 在导航/hero/中部/尾部重复出现——一个动作，多个位置**。

**Hero 媒体**：没有一家在标题旁放静态截图。范式是**产品演示紧贴 hero（下方或内部）**：Stripe 交互式支付 demo、Linear 动画工作流、Raycast 交互式命令面板。静态截图 hero 已死。

**社会证明条**：logo 条位于 hero 下缘（Slack/Shopify/Loom/Notion/Vercel）；更强的趋势是 hero 旁量化指标（Stripe "$1.9T processed in 2025"）。

### 1.3 文案原则（实测归纳）

1. **清晰 > 噱头**：Stripe 六词讲完品类+结果；炫技放在视觉，不放在文案。
2. **具体性即信任**：99.999% uptime、"95% of the Fortune 500 uses Figma (March 2025 data)"、Slack "312% ROI over three years (Forrester TEI)"——**带出处和时间限定词的精确数字是诚实信号**。
3. **动词 CTA**，自助产品必点明免费档，从不只写 "Sign up"。
4. **JTBD 框架**：Loom 卖"录视频提效"这件事，Notion 卖"给 AI 上下文"，功能其次，工作艰巨性（job）优先。
5. 2026 特征：几乎每家 hero 都提 AI agent，但都锚定在朴素结果上，不提模型名。
6. 首页的实际模式是 **promise → proof → path**（承诺→证明→路径），而非教科书式的 AIDA/PAS。

### 1.4 社会证明格式谱系

① logo 墙（普遍，hero 下方）→ ② 量化结果（"OpenEvidence cut serverless spend 90%"）→ ③ 带姓名+头衔+公司+头像的证言（Stripe 四条，附 "Read the story"）→ ④ 评测站徽章（Slack "a leader in over 290 G2 market reports"，其余多不放首页）→ ⑤ ROI 研究（点名 Forrester TEI）→ ⑥ 安全/信任信号（多数移到定价/企业页：SAML SSO、SCIM、SOC 2）。

### 1.5 定价页范式

- **四档是标准**：Free / 入门 / 中档 / Enterprise 定制（Notion: $0/$10/$20/custom；Linear: $0/$10/$16/custom）；中档挂徽章（"Recommended"/"Best value"）。
- 协作工具按席位；基础设施按用量（Stripe "3.4% + HK$2.35 per successful domestic card charge"）；混合模式用 metered credits 表达。
- **对比表用具体限制不用模糊勾选**："Up to 5 MB vs Up to 5 GB"、"7/30/90 days history"；Linear 的表约 60 行。
- Enterprise 列集中安全功能（SAML/SCIM/audit log），CTA "Contact sales"。
- **FAQ 放在定价页**：AI 数据用途、超额计费、退款政策；Linear 是唯一没有 FAQ 的。
- 月/年切换必须写明折扣（"Save up to 20% with yearly"）。
- 币种/本地化：默认 USD；Slack 有 "Change Region" 弹窗；Notion 有 "Price in USD" 选择器 + ~20 个 UI 语言；Stripe 按国家本地化定价页并附免责声明。

### 1.6 首屏与移动端

- NN/g 眼动：~57% 的注视时间在首屏，74% 在前两屏；"只有首屏足够有吸引力，用户才会滚动"；警惕"假地板"（false floors）。
- 实测纪律：**首屏必须回答是什么/给谁/下一步做什么**（标题+副标题+主 CTA），logo 条正好压在首屏边缘以"赚"滚动。
- 移动端：标题 6–10 词防止折行失控；Stripe 预载移动端专用 hero 图。
- 导航范式：Product · Solutions · Enterprise · Resources · Pricing + Sign in + 一个强调色 CTA 按钮；**导航 CTA 文案 = hero 主 CTA 文案**。

### 1.7 权威清单与分歧

- **YC**（Design Review）：三要素公式——**大白话说清产品的一句话标题 + 产品图 + 单一显著 CTA**；"如果标题让一个聪明的 12 岁孩子看不懂，就改"。
- **CXL**：收益型标题与广告承诺一致（message match）、首屏讲清 offer、产品图、1–3 字段表单、隐私链接、按钮=最重要动作；5–7 年级阅读水平的页面转化 11.1% vs 大学水平 5.3%。
- **分歧点（重要）**：CXL 的"去导航、单 CTA、付费流量不进首页"是**广告落地页**规则，与头部 SaaS 首页（全导航、双 CTA、多出口）直接冲突——两套规则适用于两种页面，审查时应区分 homepage 与 campaign landing page。"主 CTA 必须在首屏"与"用户会滚动"的调和版：**主 CTA 在首屏，页面负责赚得滚动**。

**来源**：stripe.com、linear.app、notion.com、slack.com、figma.com、shopify.com、raycast.com、loom.com、vercel.com 实测；NN/g Scrolling and Attention / The Fold Manifesto；CXL High-Converting Landing Page；YC Design Review；Marketing Examples / Demand Curve（Ahrefs teardown）。

---

## 2. Footer 与其链接的页面体系（实测 11 站）

### 2.1 链接分类学

**公共核心集（8+/11 站都有）**：Privacy Policy · Terms of Service · cookie 控制 · Status · Pricing · Careers · Blog/Newsroom · Customer stories · Help/Support · Developers/Docs · Contact。

栏目范式：**4–6 个命名栏目**（Product / Resources / Company / Developers）+ 底部法务行。**Vercel 的 "Legal & Trust" 独立栏目**（Privacy Policy、Terms、Cookie Policy、DPA、AUP、Trust Center、Status、Cookie Preferences）是新最佳实践；Linear 底部法务行 Privacy · Terms · Other Policies · DPA · AUP 同构。

站点特有项：Licenses + restricted businesses（Stripe，资金业务牌照）、Impressum（Figma、Atlassian，德国市场）、Notice at Collection（Atlassian，CCPA）、"Do not share my personal information"（GitHub，CPRA）、Trust Center 放 footer（Atlassian、Vercel）、Brand Center / Media Kit（Slack）、Affiliates 入口（Shopify 放 Ecosystem 栏）。

### 2.2 法务/合规页面最小集（全球 SaaS）

**Privacy · Terms · DPA(+subprocessors) · Cookie 政策 + 偏好设置入口 · AUP · Security/信任页 · 版权行含法人实体**——其余按司法辖区/业务模型增补：

| 页面 | 观察结果 |
|---|---|
| Cookie 偏好入口 | 六站有；措辞漂移："Manage cookies"/"Cookie Preferences"/"Cookie settings"/"Your Privacy Choices" |
| DPA | Vercel/Linear/Netlify/Stripe/Cloudflare；**bare PDF 是反模式**（Vercel/Linear 用 HTML 承载 DPA） |
| Subprocessor 清单 | 通常在 DPA 内，无一家作为独立 footer 链接 |
| EULA | 11 站无一有——SaaS 用 Service Terms 替代 |
| 退款政策 | 无一 SaaS footer 有——电商专属 |
| Accessibility statement | Slack（Product 栏）等 |

### 2.3 信任页/信任中心

范式：**公开的营销安全页（不设门）+ 受控信任门户（SafeBase/Vanta 式，审计报告按需下载）**。
- Stripe（docs.stripe.com/security）：PCI DSS L1、SOC 1/2 Type II、公开 SOC 3 PDF、EU-US DPF、渗透测试+红队、HackerOne 赏金；`/.well-known/security.txt` 指向 HackerOne。
- Atlassian /trust：四支柱（Security/Compliance/Privacy/Responsible AI）+ customertrust.atlassian.com 信任门户。
- Datadog：SafeBase 门户（SOC 2、ISO 27001/17/18、HIPAA、FedRAMP）。
- **security.txt（RFC 9116）在这一梯队是标准实践**（现有 skill 已查 DIS-009）。
- **合规徽章放在信任页，不放 footer**（footer 徽章几乎绝迹）。

### 2.4 Status 页

- **事实上的 SaaS 必备**：非法定，但对有 API/SLA 的产品是 enterprise 合同的引用物；11 站全部从 footer 链接。
- 新浪潮用**独立品牌域名**：slack-status.com、githubstatus.com、vercel-status.com、linearstatus.com；Vercel 甚至在 footer 放实时状态点。

### 2.5 Footer 微内容

- **版权行范式 `© YYYY 法人实体`**："© 2026 Stripe, LLC"、"© 2026 Notion Labs, Inc."、"©2026 Slack Technologies, LLC, a Salesforce company"。这是 GDPR 数据控制者的公示位；**legal 页实体名必须与 footer 完全一致**（Atlassian 只写 "Atlassian" 被视为弱化）。
- 语言/地区选择器（Notion 20+、Shopify 60+）；newsletter（GitHub/Stripe，附营销同意声明）；社交图标 4–7 个；careers 人人都有；changelog/roadmap 7 站有；**App store badge 已从营销站 footer 退场**。

### 2.6 反模式

① footer 膨胀（Figma ~90 链接 vs Linear/Vercel 的克制——新产品趋势是少而精）；② 法人实体命名不一致；③ cookie 控件措辞漂移；④ 孤儿法务页/404 的旧 legal hub（Netlify）、bare-PDF DPA；⑤ 无联系方式（Linear 曾多年没有，Baymard：20% 电商缺退货/配送直达链接）。

### 2.7 UX 研究背书

- NN/g：用户**直接去 footer 找联系方式和支持入口**；footer 是导航失败后的"第二次机会"；Contact 链接应同时出现在主导航+工具栏+footer。
- Baymard：footer 链接应按**语义分栏且带清晰标题**（13% 站点不达标）；政策/退货直达链接是信任关键。
- footer 位于注意力谷地（~74% 注视在前两屏）——所以放那里的必须是"用户主动来找"的链接（法务/联系/招聘/状态），而非营销内容。

**来源**：stripe.com、notion.com、vercel.com/home、slack.com、figma.com、github.com、shopify.com、linear.app、netlify.com、cloudflare.com/trust-hub、atlassian.com/trust、trust.datadoghq.com 实测；NN/g Web Page Footers 101 / Contact Us Page Guidelines；Baymard footer 三篇；RFC 9116。

---

## 3. 联盟推广（Affiliate）页面怎么写

### 3.1 页面骨架（Notion、beehiiv、Webflow、Elementor、Shopify 实测归纳）

1. **Headline = 金钱承诺**，数字进 hero："Recommend beehiiv. Get paid every month."（"up to 60% commission every month"）；Webflow："50% commission … for up to 12 months"。
2. **面向谁**：Notion 列资格人群（博主/教育者/newsletter 作者/AI influencer）；Webflow 显式取消机构资格并引流到 Partner Program。
3. **How it works 恒定 3 步**："01 SIGN UP → 02 SHARE EVERYWHERE → 03 EARN EVERY MONTH"。
4. **佣金细节 + 归因窗口**：cookie 窗口 Webflow 90 天 / beehiiv 60 天 / Elementor 45 天 / Shopify 30 天。
5. **工具/仪表盘证明**：beehiiv "A custom referral link tied to a real-time dashboard… No guessing, no lag." + 素材库（swipe copy/banners）。
6. **分层**：beehiiv Launch→Bronze(50%)→Silver(55%, 联合品牌页)→Gold(60%, 季度奖金)。
7. 社会证明：带收入的伙伴证言（"Real partners. Real revenue."）。
8. **FAQ 回答运营问题**：cookie 时长、分层规则、支付失败怎么办、能否投付费流量、能否自推。
9. **报名 CTA + 条款链接**：Webflow 在页尾并列 "Program Rules" + "Affiliate Program Agreement"。
10. 支付细节常躲在 FAQ/TOS 里（Elementor 只在 TOS）——**这是常见弱点**。

诚实范式：Notion 页面明示 "Program is currently not accepting new affiliates"——稀缺即高级；Notion 明说 last-click："your link must be the last touch point before the user signed up" + 合格转化定义（180 天内升级付费 Plus/Business）。

### 3.2 文案模式

- **期限精确**："50% for 12 months"（beehiiv/Kit）、"up to 12 months"（Webflow 诚实对冲）、"lifetime recurring" 罕见且是大差异化（Systeme.io 60% lifetime）。
- **归因诚实**：last-click + cookie 窗口 + 合格转化定义三者齐备；Elementor TOS：无有效 cookie 注册者永久 "Non-Affiliate"。
- **禁止行为页面声明 + TOS 执行**：自推（Notion 页面上直接写 "Self-referrals are not allowed"）、品牌词竞价、仿冒域名、cookie stuffing、黑帽 SEO、AI 换脸。
- **语气两极**：开放注册（Elementor "approval is mostly automatic"）vs 门槛制（Webflow 要求申请审核+粉丝数+**30 天内必须发一篇内容**的持续义务）。
- 市场基准（~50 个项目分析）：**30% recurring 或 $200–$1000 高额一次性**是竞争甜蜜点。

### 3.3 程序条款（TOS）关键条款（Elementor 实测最全）

支付条款（$200 起付、EOM+60、缺税单延付、12 个月未领取作废）· 佣金口径（剔除税/费/退款/优惠券；**仅首购**；反抵扣权）· 归因（last-click、45 天 cookie、365 天注册窗）· 商标（只用官方素材、禁品牌词竞价、禁混淆域名）· **FTC 条款（必须 "clearly and conspicuously disclose"，违者立即终止）**· 终止与没收（"Universal Forfeiture Rule"）· 欺诈/退款追回（可冻结 6 个月、可暂扣 180 天）· 税务（W-9/W-8BEN 先税后款）· 辖区与制裁国排除。

### 3.4 法律合规

- **US FTC**（16 CFR Part 255，2023-06 修订）：联盟链接=**重大关联（material connection）必须披露**；披露须"难以错过"且与推荐同一媒介（正文内，不是 bio 里）；"#ad"/"I get commissions…" 合格，"sp"/"collab" 不合格。**厂商对联盟方的未披露承担连带责任**——所以 Elementor/Notion 把披露义务写进合同和营销页。
- **EU UCPD**（2005/29/EC 第 7 条）：隐藏商业意图=误导性遗漏；欧委会排查发现 97% 网红发商业内容仅 ~20% 合规披露，品牌担责；拟议 Digital Fairness Act 将升级为直接适用的条例。
- **GDPR/ePrivacy**：归因 cookie **非严格必要**，须事先 opt-in 同意才能设置；服务端/第一方追踪改变机制但不改变同意要求。
- 厂商自营内容上的联盟链接：正文顶部/链接前方放 "we may earn a commission" 披露行是新兴最佳实践。

### 3.5 Referral vs Affiliate vs Partner 的页面差异

| 类型 | 奖励 | 页面形态 |
|---|---|---|
| Referral（双向客户积分） | 产品本身（Dropbox：双方得空间） | **在应用内**，不放公开营销页；文案"give X, get X"，无佣金数学 |
| Affiliate（现金佣金） | 一对多变现 | 公开营销页：hero 佣金数、cookie 窗口、支付门槛、报名表、法律 TOS |
| Partner/Reseller（代理商） | 服务分成/认证/目录位 | "grow your practice" 价值框架；Stripe 无联盟项目，Partner Program 有门户/培训/认证层 |

平台足迹：PartnerStack 程序挂 partnerstack.com 子域或品牌 /partners 页；Rewardful 挂品牌 /affiliate 路径；FirstPromoter 挂 affiliates.brand.io 子域；beehiiv 已迁移到 Dub（链接管理平台新趋势）。

**来源**：notion.com/affiliates、beehiiv.com/partners、webflow.com/solutions/affiliates、elementor.com/terms/affiliate-program-terms-and-conditions 实测；FTC Disclosures 101 / Endorsement Guides；European Commission UCPD；GDPR.eu cookies；Awin publisher guidance；Omnisend/Salesforge 项目列表；Dropbox referral 案例（Kalzumeus）。

---

## 4. 发布前内容页清单与可信度研究

### 4.1 必备页 vs 加分页（跨清单共识）

**必备（可信清单一致同意）**：
- Landing page 上线：一句话价值主张 + 单一清晰 CTA（YC：清晰 > 炫酷）
- Pricing（或显式定价信息），费用在账单信息**之前**展示（NN/g：隐藏费用是信任头号杀手）
- About：公司故事 + 真实团队介绍（Stanford G3/G4）
- Contact：邮箱 + 电话 + 实体地址（Stanford G5；德/英法定强制）
- Privacy policy（收集数据即法定）
- Terms of service
- **自定义 404 页**（错误摧毁可信度，Stanford G10）
- Cookie/追踪披露 + （如适用）同意机制

**加分**：blog/changelog（新鲜度=活体信号；空 blog 不如没有）· docs/help center（开发者工具必备）· status page（SaaS 信任信号）· FAQ · **press/media kit（/press：logo 包、boilerplate、创始人介绍、媒体联系）** · careers · security 页。

注：What If Design 的 pre-fundraise 清单主张融资前别建 docs/blog/pricing——是面向投资人的少数派意见；面向客户发布时，其余清单一律视为必备。

### 4.2 信任/转化杀手（可机械扫描）

占位文本（lorem ipsum、TODO、TBC、"Your headline here"、"coming soon"）· 模板残留（默认主题示例文案、"Hello world!" 首帖、demo 页）· **staging 痕迹**（staging 链接、debug 横幅、dev 徽章）· 死链（内+外）· 高流量页错别字（NN/g：错误"以超乎想象的程度损害可信度"）· 图片缺失/无 alt · footer 死链 · 库照片充数（NN/g：真实过程照片 > 摆拍成品）· 联系表单未端到端测试 · 不可防御的声明（未经授权的客户 logo、不可验证的数字）。

### 4.3 页面 QA 细则

**404 页**：明说页面不存在（不要只有玩笑）· 保留主导航+搜索框 · 3–4 个高价值链接 + 显著回首页 · 品牌一致 · 禁 meta-refresh 自动跳转。
**About**：可扫读的"你是谁/谁在背后/为何在乎"· 团队姓名+照片+资历 · 实体地址（Stanford：最容易的加分项）。
**Contact**：邮箱在场；表单能通**且**直邮可见（德国法要求"快速电子联系方式"）· 真实地址。

### 4.4 各市场监管一览（一行版）

- **德国**：§5 DDG（原 TMG，2024-05 起）要求 Impressum——法人名/地址/快速联系方式/代表人/注册法院+号/VAT ID，**每页 ≤2 次点击可达**；境外站点瞄准德国用户同样适用。
- **英国**：Companies Act 2006 要求网站公示注册名+公司号+注册地址+注册地（footer/About 均可）。
- **美国**：无联邦 imprint 法；州级有限（CCPA 系要求隐私政策 + "Do Not Sell/Share" 链接）。
- **欧盟**：E-Commerce/Consumer Rights 指令要求经营者身份识别 + 快速联系方式 + 邮箱。
- **电商退款**：EU 买家 14 天撤回权必须披露（缺失则延长至 12 个月）；Directive (EU) 2023/2673 要求结账处显著撤回按钮；EU 标价必须含 VAT（Price Indication + Omnibus，降价声明需 30 天最低价）。
- **Cookie policy vs privacy policy**：privacy=全部个人数据（收数据即必备）；cookie=仅追踪技术（可并入隐私政策但 ePrivacy 仍要求非必要 cookie 事先 opt-in；CPRA 要求 "Do Not Sell" 退出机制）。

### 4.5 Stanford 可信度十条 → 可检查项

① 事实主张给出处/链接 ② 实体地址（最强"真实组织"信号）③ 团队资历/可信关联 ④ 真人照片/介绍 ⑤ 联系便捷（电话+地址+邮箱）⑥ 专业且符合用途的设计 ⑦ 有用易用 > 炫 ⑧ 新鲜度可见 ⑨ 营销克制、广告与内容分离 ⑩ **零错误——错别字和死链的杀伤力超比例**。
NN/g 补充：前期披露（费用/政策在承诺前可见）、内容全面且最新、**与外部网络相连**（外评测比自证言更可信——敢链出去）。

### 4.6 联盟/媒体在发布清单中的位置

核心发布清单几乎不含联盟页（非上线门槛）；存在的关联项：自营内容的 FTC 披露、/press 媒体页、面向伙伴的品牌素材页。

**来源**：credibility.stanford.edu/guidelines；NN/g trustworthy-design / about-us-summaries；YC Design Review；Orbit Media / YaleSites / WooCommerce 发布清单；gesetze-im-internet.de §5 DDG；gov.uk Companies Act；europa.eu（撤回权/PID/Omnibus）；LogRocket/Telerik 404 指南；pr.co press kit。

---

## 5. 跨主题提炼（对"审查 web app"最要紧的六条模式）

1. **两层分离：presence 可机械判定，quality 需 agent 判断**——页面存在/链接通/披露在 = 脚本层；标题清不清、证明强不强、措辞诚不诚 = judgment 层。这与本 skill 的 script/judgment 双层架构完全同构。
2. **信任的最小机械信号集**：联系信息 + 法人实体 + 真人团队 + 政策直达 + 零占位零死链。缺任何一项都是可报告的 finding。
3. **一致性是信任的隐藏维度**：footer 实体名 = legal 页实体名；导航 CTA 文案 = hero CTA 文案；佣金页数字 = TOS 数字；支付方式 logo = 结账实际支持。审查应做**交叉核对**而非单点检查。
4. **市场定向决定法务增量**：GDPR triage 的 EU 信号同样驱动 Impressum（DE）、VAT 标价（EU）、撤回权（EU 电商）、CPRA 链接（CA）——一个 triage，多处复用。
5. **联盟项目 = 厂商的合规延伸责任**：披露义务、归因 cookie 同意、条款完备性都反噬厂商本体；有联盟页的站点需要专门检查面。
6. **home page 与 campaign landing page 是两种页面**，各有一套正确规则（1.7 节分歧点）——审查时必须先问流量来源与页面用途，避免用错规则产生假阳性。
