# 免责声明、非商业许可与合规要求

最后更新：2026-08-10

> [!CAUTION]
> 本文件用于明确项目的授权和风险边界，不能也不试图排除适用法律规定不得排除的责任。免责声明不能把违法的数据处理、招聘决定或平台操作变成合法行为，也不能替代针对实际业务的律师审查。

## 1. 源码可见，仅限非商业用途

本项目不是 OSI 定义下的开源软件，而是采用 [PolyForm Noncommercial License 1.0.0](LICENSE) 的源码可见软件。仅 `LICENSE` 明确定义的非商业目的获得许可。

未经著作权人事先另行书面授权，不得将本项目的全部或部分代码、修改版或衍生作品用于任何直接或间接商业目的。通常不获本许可证授权的商业使用包括但不限于：

- 企业、个体工商户或其他经营主体用于内部生产招聘或日常经营；
- 向客户提供招聘、人才筛选、面试、测评、咨询、外包或代运营服务；
- 以 SaaS、托管服务、API、私有化部署、付费安装或技术支持等方式提供；
- 销售、转售、出租、收费培训、产品集成、引流获客、广告或数据变现；
- 为商业产品、商业研究、经营提效或降低经营成本而使用。

是否直接收费不是判断商业目的的唯一标准。拟进行商业使用者必须另行取得著作权人的书面商业许可；普通 Issue、Discussion、口头回复或未签署的沟通不构成商业授权。

若本说明与 `LICENSE` 冲突，以 `LICENSE` 为准。第三方依赖、模型、API、素材、商标、平台内容和数据仍受各自权利人的许可和条款约束，本项目无权为其授权。

## 2. 非官方、非关联与商标声明

本项目由独立开发者发布，不是 BOSS直聘或任何招聘平台、AI 服务商、云服务商的官方产品，也未获得其开发、授权、认证、合作、赞助或背书。

“BOSS直聘”及其他第三方名称仅用于说明可能的业务场景或数据来源。相关名称、商标、界面、内容和其他权利归各自权利人所有。本项目不授予任何第三方商标、账号、接口、平台内容或平台数据的使用权，也不保证与任何第三方服务持续兼容。

## 3. 招聘平台、账号与数据访问

代码能够执行某项操作，不代表该操作获得了平台、候选人或其他权利人的许可。账号持有人授权、已登录或页面可见，也不当然意味着有权通过第三方工具复制、转存、分析、自动处理或再利用平台内容。

使用者必须在每次使用前核对招聘平台届时有效的用户协议、隐私政策、技术限制和许可。BOSS直聘的现行规则请以其[官方协议页面](https://about.zhipin.com/agreement?id=registerprotocol)为准。

在没有招聘平台明确许可或其规则明确允许前，不得使用本项目对该平台执行浏览器控制、自动登录、自动操作、采集或转存。严禁绕过登录、权限、验证码、风控、频率限制、反自动化措施或其他技术保护；严禁未经许可的爬取、拟人自动化、批量采集、账号共享、数据转售、公开传播或超目的使用。

如果平台规则不允许相关操作，必须停止使用对应功能，改用平台明确允许的导出、官方 API，或由候选人通过合法渠道主动提供的资料。

## 4. 个人信息与候选人数据

本项目可能处理姓名、联系方式、简历、工作和教育经历、所在地、求职意向、照片、录音、视频、作品、面试回答、转写文本、评价和录用结果等个人信息，其中部分信息可能属于敏感个人信息。

仅发布本项目源代码，通常不意味着作者参与某个使用者部署实例中的数据处理。谁在实际业务中决定个人信息处理的目的和方式，谁就应根据其真实角色承担相应责任；如果作者另行提供托管、运维、数据分析或其他会接触数据的服务，也应按实际行为承担责任，本声明不会改变该事实。

每一部署者或运营者必须自行完成并持续维护至少以下事项：

- 确定合法、正当、必要且明确的处理目的和法律依据；
- 在处理前以显著、清晰方式告知处理者身份和联系方式、信息种类、目的、方式、保存期限及权利行使渠道；
- 在依法需要同意、单独同意或书面同意时，先取得有效同意；
- 对照片、身份核验、音视频、自动化决策等高风险处理进行必要性审查和个人信息保护影响评估；
- 实行最小必要收集、权限隔离、加密、日志保护、安全审计、事件响应和最短必要保存；
- 支持查询、复制、更正、删除、撤回同意、解释和人工复议等法定权利；
- 核查模型 API、语音转写、对象存储、短信、飞书及其他供应商的数据处理条款；
- 在委托处理、向其他处理者提供、公开或跨境传输时完成适用法律要求的手续。

公开仓库、Issue、Discussion、日志、截图、测试数据和示例文件中不得提交真实候选人资料、账号凭据、Cookie、访问令牌、录音、视频、内部链接或其他秘密信息。本仓库不提供开箱即用的隐私合规保证。

## 5. AI 输出与招聘决定

简历分析、推荐等级、风险提示、问题生成、转写、评分、评估报告和通知文案可能由规则或概率型 AI 模型生成，可能存在错误、遗漏、偏见、幻觉、转写失真或结果不一致。

这些输出仅可作为辅助信息，不构成法律、人力资源、背景调查或其他专业意见，不得作为录用、淘汰、定薪或其他对候选人权益有重大影响决定的唯一依据。部署者必须进行实质性人工复核，并提供必要的解释、纠错、申诉和人工复议渠道。

部署者必须使用与岗位职责直接相关、可解释且非歧视的标准，并在上线前审查和移除与具体岗位无关的学校层次、学历、年龄、性别、民族、宗教、籍贯、地域、健康状况或其他不当偏好及其代理变量。部署者对最终招聘决定、通知内容及其后果独立承担责任。

## 6. 第三方服务

模型 API、语音转写、云存储、飞书、短信和其他第三方服务由部署者自行选择、配置、签约和付费。作者不控制也不保证第三方服务的可用性、准确性、安全性、数据位置、价格、条款或持续提供。

部署者应自行阅读并遵守各供应商的最新条款，签署必要的数据处理安排，并避免向无合法依据或未经评估的服务商发送候选人个人信息、平台数据或商业秘密。

## 7. 安全、生产使用与数据损失

本项目是按现状提供的参考实现，不保证不存在漏洞、配置错误、中断、数据泄露、数据丢失、兼容性问题或第三方依赖风险，也不保证适合生产环境。

部署者应在处理真实数据前独立完成代码审查、依赖审计、权限设计、HTTPS、密钥管理、备份恢复、删除机制、渗透测试和端到端验收。公开 token 链接应视为访问凭证，必须限制有效期和传播范围，并提供撤销能力。

## 8. 无担保与责任限制

在适用法律允许的最大范围内，本软件按“现状”和“可获得”状态提供，不作任何明示或默示保证，包括准确性、完整性、适销性、特定用途适用性、不侵权、安全性、合规性或持续可用性保证。

使用者自行判断是否下载、使用、修改或部署，并对其自身的部署、数据处理、招聘决定、平台账号、第三方服务及违法违规使用负责。在适用法律允许的最大范围内，著作权人不对因本软件的使用或性质而产生的任何损失承担责任。

本声明不排除或限制适用法律规定不得排除或限制的责任，也不免除任何主体对其自身故意、重大过失、侵权、违法或其他依法应承担行为的责任。

## 9. 权利通知与联系

版权和许可信息见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。商业授权仅以著作权人另行出具的书面文件为准。

可通过 GitHub 账号 [@ewinhao-ops](https://github.com/ewinhao-ops) 联系项目发布者。提交权利通知或安全问题时，不得在公开 Issue 中附带候选人个人信息、平台凭据或其他秘密信息。

---

## English summary

This is an independent, source-available project licensed only for the purposes permitted by the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a separate prior written license from the copyright holder.

The project is not affiliated with, authorized by, endorsed by, or sponsored by BOSS Zhipin or any referenced platform or service provider. It grants no right to access third-party accounts, content, APIs, trademarks, or data. Authorization from an account holder alone may be insufficient. Do not use browser control, automation, scraping, or data transfer against a platform unless the platform clearly permits it and all other required authorizations and lawful bases have been obtained.

AI-generated screening, scoring, transcription, reports, and messages are fallible and must not be the sole basis for a decision materially affecting a candidate. Each deployer is independently responsible for lawful recruitment, privacy notices and consent where required, data security, retention and deletion, human review, platform rules, and third-party services.

To the maximum extent permitted by law, the software is provided “as is” and “as available,” without warranties. Nothing in this notice excludes liability that cannot lawfully be excluded. If this summary conflicts with `LICENSE`, `LICENSE` controls.
