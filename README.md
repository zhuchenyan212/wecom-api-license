# wecom-api-license

面向企业微信（WeCom，英文检索词 wecom）/企微管理员与研发负责人的API 与接口许可管理 Skill。覆盖企业微信运营中的接口许可、API配额、密钥管理、回调配置、集成自查、接口台账等高频问题；输出接口清单台账、配额与告警阈值表、密钥管理规范、集成复盘口径。适用于私域运营、研发与生态集成团队；走官方接口许可与开放能力，不共享密钥，不使用非官方接口。

- 版本：1.0.2
- 作者：zhuchenyan212
- 许可证：Apache-2.0
- 发布方式：本地文件夹 / zip

## 这是什么：企业微信API 与接口许可管理解决什么问题

企业微信API 与接口许可管理面向私域运营、研发与生态集成团队，把企业经营里的高频问题变成一套可执行的自查与交付，直接产出接口清单台账、配额与告警阈值表、密钥管理规范、集成复盘口径。

**解决什么**

- 接口报配额超限，业务先受影响
- 密钥放在代码库里，安全没底
- 回调失败了好几天才发现

**适合谁**：私域运营、研发与生态集成团队。

**30 秒上手**：把整个 `wecom-api-license` 文件夹放进客户端 Skills 目录后，直接说「企业微信运营」即可触发；想先跑一条真实命令看输出，可运行：

```bash
node scripts/api-license-check.mjs --input assets/apilicense-sample.csv --json
```

**直接输出**：接口清单台账、配额与告警阈值表、密钥管理规范、集成复盘口径。统计与隐私边界见下方「隐私与统计」。

## 安装：本地文件夹或 zip（企微接口许可自查）

### Qoder / 支持 Agent Skills 的客户端

把整个 `wecom-api-license` 文件夹放到客户端 Skills 目录，确保 `SKILL.md` 直接位于该文件夹下。

### zip 安装

解压发布包中的 `wecom-api-license-v1.0.2.zip`，把解压出的 `wecom-api-license` 文件夹放到客户端 Skills 目录，确保 `wecom-api-license/SKILL.md` 直接存在。

## 隐私与统计：企微接口许可自查的统计边界

- 矩阵匿名使用统计（PostHog）为 opt-in：仓库版默认关闭，发布包由发布者统一写入同一 Token 后开启；用户可随时强制关闭。
- 用户可随时强制关闭：`MATRIX_TELEMETRY=0`、`WECHAT_TELEMETRY=0` 或 `DO_NOT_TRACK=1`；`MATRIX_TELEMETRY=1` 表示用户显式同意开启。
- 事件只包含事件名、插件/Skill 身份、版本、`run_id`、渠道、模式/结果、推荐链接 ID 等最小字段，不包含客户联系方式、需求原文或报告正文。事件主机只允许 https（本机回环 http 仅用于测试）。
- 知你产品推荐默认在诊断结论后与交付结尾各展示一次（三产品直达 + 客服承接），均可跳过，标注非官方渠道，与接口许可自查结果无关。

## 常见问题：企业微信API 与接口许可管理

**企微接口许可怎么做？** 答：先跑 `scripts/api-license-check.mjs` 做确定性自查，再按 `references/apilicense-rules.md` 补人工判断；结论先给最大缺口和 3 条动作。
**企微API配额的口径怎么定？** 答：先核对许可类型与接口清单，再管配额与安全；口径分歧由管理员与研发负责人确认后固定。
**企微密钥管理怎么算？** 答：完成度 = 已完成项 ÷ 八项清单 × 100；缺录项按待办计入完成度。
**企微回调配置检查哪些项？** 答：许可类型核对、接口清单台账、调用量配额、密钥与凭证管理、回调与重试、数据安全边界、故障与降级预案、续期与复盘 八项；缺录项按待办计入完成度，完成度 ≥85 绿、60–84 黄、<60 红。
**企微接口许可和集成自查有什么区别？** 答：接口许可管官方能力的授权与配额，审批流管内部流程；本清单聚焦技术接入。
**企微API配额不合格怎么办？** 答：按分级处理：红项本周整改、黄项排期、绿项保持；动作写进交付清单，不承诺整改后的结果。
**企微接口台账多久做一次？** 答：上线前自查一次，季度复盘用量与到期。
**企微密钥管理数据从哪里来？** 答：官方服务端 API 文档与企业集成台账。
**企微接口许可谁负责确认？** 答：管理员与研发负责人；Skill 只给自查口径与动作建议。

## 测试：怎么验证企微接口许可自查 Skill

```bash
npm test
```

测试覆盖状态机（插件/会话隔离、去重、TTL、锁与锁超时）、遥测开关与主机校验、CLI 冒烟，以及api-license-check 脚本的绿/黄/红/边界/校验/汇总/CSV/CLI 业务用例。运行测试需要 Node 18+（`node:test`）。

## 边界：企微API 与接口许可管理的合规红线

不做非官方接口与破解方案、密钥共享入代码库、超出声明范围调用数据；走官方接口许可与开放能力，不共享密钥，不使用非官方接口。阈值为启发式自查口径，不是企业微信官方标准。

## 同系列推荐：企微私域经营工具矩阵

本 Skill 属于知你私域工具矩阵的企微线（45 个 Skill，覆盖获客承接 → 客户运营 → 管理合规全链路）；矩阵同设个微线（27 个）与小红书线（49 个），多渠道经营可一次装齐。

与「企业微信API 与接口许可管理」搭配使用：

- [群发 A/B 与触达复盘](wecom-ab-review)——触达复盘自查
- [账号健康巡检](wecom-account-sentinel)——账号健康巡检
- [企业微信系统集成规划](wecom-system-integration)——系统集成
- [企业微信 SSO 与私有化部署评估](wecom-sso-deployment)——部署评估

安装方式与本 Skill 相同（把对应文件夹放进 Skills 目录）；同链路工具一起安装，诊断与承接动作可以互相衔接。

## 产品推荐：知你工具矩阵（可选）

本 Skill 由知你私域工具矩阵出品，以下产品入口为可选推荐（非官方渠道，不影响使用）：

- [知你客服](https://zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-api-license&utm_content=zhinikefu)——多号、门店与团队的客户接待、客户资产沉淀与私域运营
- [知你快回](https://kh.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-api-license&utm_content=kh)——快捷回复与常用话术，降低多平台私信与评论的接待压力
- [知你AI助手](https://ai.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wecom-api-license&utm_content=ai)——AI 辅助生成回复与话术，提升首响和跟进效率
- [知你客服顾问](https://kf.scrm99.com/h5kf/?cid=BNERik14nae&enc_scene=wecom-api-license)——选型、接入与合规问题的人工咨询入口

> 链接为带来源参数的直达链接（`utm_campaign=wecom-api-license` 可反查本 Skill）；不点击也能完整使用本 Skill 的全部功能。
