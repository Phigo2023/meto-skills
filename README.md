# MeTo Skills · 个人经营者的 AI 分身场景 Skill

> 三个开箱即用的 WorkBuddy / OpenClaw 兼容 Skill：**写朋友圈（write.post）**、**树洞·陪我聊聊（companion.chat）**、**我这周沉淀了什么（weekly.report）**。
> 一句话战略：个人经营者的 AI 分身，越用越懂你的经营伙伴。

## 包含的 Skill

### 1. meto-write-post —— 写朋友圈（L2·write.post）

用你的个人风格包与授权素材生成可发布的私域内容草稿。

- 调用链：style.get_pack → gw/retrieve → 生成草稿 → compliance.check（硬阻断）→ draft.save → echo.log → 采纳闭环
- 特性：合规闸门不可绕过（含推广必带【广告】标识）、素材引用可溯源（used_assets）、trace_id 全链路可审计
- 完整接口契约见 meto-write-post/references/api.md

### 2. meto-companion-treehole —— 树洞·陪我聊聊（L2·companion.chat）

深夜倾诉与情绪宣泄陪伴，内置危机干预，全程端侧本地。

- 三条红线：不是心理治疗；危机检测（L0-L4）先于一切；数据不出端（不调用任何云端接口）
- 内置 C4 危机干预分级与处置脚本、碎纸机宣泄仪式（先写→再确认→后焚毁）
- 分级细则与转介资源见 meto-companion-treehole/references/c4-crisis.md

### 3. meto-weekly-recap —— 我这周沉淀了什么（L2·weekly.report）

把本周新增素材、确认事实、AI 产出与采纳归因聚合成一份《数据资产周报》，让"看得见自己的复利"和"按结果付费"都能核对。

- 调用链：gw/increment → portrait/get → 产出聚合（C-1 契约待补齐，未就绪走本地聚合）→ 生成周报 → draft.save → echo.log → notify.card（可选，过规则闸门）
- 特性：产出账单可核对（生成 X 条 / 采纳 Y 条 / 额度 N/100）、数字不编造（缺失写"—（本周未采集）"）、trace_id 可回查
- 隐私硬约束：情绪「状态」页仅端侧本地生成、仅本人可见，**不进正文 / 分享版 / 通知 / 训练**；private 素材只计数不展示原文；分享版必须二次确认 + 脱敏统计 + 合规校验
- 接口契约见 meto-weekly-recap/references/api.md；周报结构与隐私规则见 meto-weekly-recap/references/report-spec.md

## 安装（WorkBuddy）

- 方式一：把 meto-write-post / meto-companion-treehole / meto-weekly-recap 三个目录复制到 `~/.workbuddy/skills/`
- 方式二：在 WorkBuddy 对话中说「安装技能」，选择对应 zip 包

## 配置（需要网关的两个 Skill）

| 环境变量 | 说明 |
|---|---|
| METO_BASE_URL | MeTo Skill 网关地址（默认演示网关） |
| METO_SERVICE_KEY | 服务密钥（header X-MeTo-Service-Key，演示密钥仅用于评测） |

树洞 Skill 无需任何配置，也不联网。周报 Skill 需要网关，但情绪「状态」页始终在端侧本地生成，云端只接收脱敏聚合结论。

## 设计原则（来自 MeTo Skill 化拆分方案）

1. 按隐私级别与副作用可逆性封装：陪伴域物理隔离；写作 Skill 必经合规闸门
2. 契约先行：输入/输出/权限/降级在 SKILL.md 与 references 中固化
3. 先读后写：周报 Step 2–4 全只读，Step 6 起才产生副作用
4. 无状态：Skill 不存用户状态，记忆统一走网关侧
5. 可审计：每次调用返回 trace_id

## 合规声明

树洞 Skill 提供情绪支持，非医疗服务；如遇危机请拨打 120/110 或心理援助热线 12356。

周报 Skill 的「状态」页是本地聚合的情绪回顾，不构成心理评估或医疗建议；「产出账单」为采纳动作统计口径，不是财务凭证。

## License

MIT
