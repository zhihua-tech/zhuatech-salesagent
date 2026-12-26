# ZhuaTech SalesAgent

## 商机任务台账与执行历史

通过正式工作台下达、查询和反馈商机任务。进度取自真实数据；按部门隔离，提交支持回执重放与并发冲突检查。详情关联同部门同编号的核算异常。主管可暂停执行、调整数量与截止日、记录原因并恢复，历史回执保留提交时的进度。升级依次执行 Flyway 至 V4。[操作和回执说明](docs/EXECUTION.md)。

## 销售净签约与目标缺口：异常处理与独立复核

在 [专项核算工作台](docs/REVIEW-DESK.md) 查看结果，选择异常条目登记、修正和提交复核。关联新增订单及退单明细，核对净签约额。支持退回重提、逾期筛选和逐版查阅，提交人不能复核自己的记录。执行核算不写库，确认登记后保存选中记录及处置历史。升级需执行 Flyway V2。

## 本次升级：销售净签约与目标缺口

从本期签约中扣除互斥的取消/退单，结合存量已签未交和本期目标核对净达成；不把加权商机当已签收入。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

**单独执行核算**时：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 本次功能更新：销售漏斗加权汇总

根据各商机的人工维护概率计算加权金额，按阶段汇总并识别过期未结商机；按统一币种核算，不自动承诺销售结果。 登录后从「业务计算工具」进入，支持真实后端校验与结果导出。详见[接口、示例与边界说明](docs/AI_BUSINESS_UPGRADE_20261023.md)。本次不改变既有许可及联系方式。

[简体中文](README.md) | [English](README.en.md)

## 给 B2B 销售团队一位“先研究、后建议”的智能协作伙伴

知华科技 SalesAgent 社区源码版围绕账户研究、商机策略、会议准备、跟进行动和客户内容审批展开。智能体整理事实并提出下一步行动，客户经理保留客户关系、承诺和最终判断。

> 产品与定制服务：[知华科技（上海如静知华信息科技有限公司）官网](https://www.zhuatech.cn/)

![SalesAgent 销售智能体指挥中心](docs/images/salesagent-command-center.png)

### 适用场景

- 汇总客户公告、CRM 互动、会议纪要和已授权资料
- 生成账户简报、关键人地图、需求假设与会议问题
- 识别商机停滞、竞争、预算和决策链风险
- 推荐 Next Best Action，并由销售确认责任人与截止日
- 对外邮件、方案表述和商业承诺进入人工审批
- 复盘建议采纳、阶段转化、销售周期与赢单原因

![SalesAgent 客户经理 H5 工作台](docs/images/salesagent-copilot-h5.png)

Next Best Action 引擎会结合预计金额、赢率、停滞天数、决策人参与和竞争态势计算商机热度，输出行动清单及经理升级标记。它只提供可解释的销售建议，不替代客户经理作出价格、交付或合同承诺。

跟进节奏规划会结合商机阶段、停滞天数、未回复次数、干系人覆盖和下一次会议安排，生成带日期偏移、渠道与目的的多触点计划。连续三次未回复时系统会暂停自动触达，先交由客户经理复核，避免机械式营销影响客户关系。

### 工程速览

后端：Java 21 + Spring Boot + Spring Security + JWT + JPA + Flyway；包名 `cn.zhuatech.salesagent`。前端：Vue 3 + Pinia + Vue Router + Axios + Vite，支持桌面与 H5。数据库：MySQL 8，自动化测试使用 H2。`AgentRuntime` 提供可替换边界，默认仅运行本地演示流程，不接入真实 CRM、邮箱或模型服务。

```bash
cd frontend
npm install
npm run dev:demo
```

打开 `http://localhost:5173`，使用 `planner / Demo@2026` 查看销售运营端，使用 `operator / Demo@2026` 查看客户经理端。全栈部署见 [部署指南](deploy/README.md)，接口见 [API 文档](docs/api.md)。

### 非商业许可

本工程仅供个人学习、研究及非商业技术交流，**禁止商用**。企业内部使用、生产部署、项目交付、SaaS、收费服务、二次销售、品牌替换等均需获得上海如静知华信息科技有限公司书面授权；完整边界以 [LICENSE](LICENSE) 为准。

深度定制、私有化部署、商业授权与销售智能体实施，可通过[知华科技官网](https://www.zhuatech.cn/)或下方微信二维码联系。

| 商务与技术咨询 | 项目合作咨询 |
| --- | --- |
| ![知华科技微信二维码一](docs/images/zhuatech-wechat-consulting.png) | ![知华科技微信二维码二](docs/images/zhuatech-wechat-consulting-2.png) |

关键词：销售智能体源码、Sales Agent、B2B 销售助手、商机管理 AI、客户研究 Agent、Java Vue 销售系统、知华科技。

## 商机行动优先级

新增 `POST /api/salesagent/insights/opportunity-priority`，综合金额、阶段、互动、停滞、决策期、内部支持者和竞品，输出 `ACT_NOW`、`NURTURE` 或 `MONITOR`。

## 企业级销售 Agent 对外动作授权

新增 `POST /api/enterprise/salesagent/outbound-action-authorization`，覆盖客户偏好、数据、商业陈述、折扣承诺、人工批准、频率和撤回，返回 `EXECUTE / REVIEW / BLOCKED`。详见 [动作授权说明](docs/ENTERPRISE_OUTBOUND_ACTION.md)。

## 商机预测与 Commit 治理

`POST /api/enterprise/salesagent/opportunity-forecast` 使用 CRM 阶段、最近客户活动、预计成交日、决策人、预算、下一步和阶段证据计算调整后概率与加权金额，对过期 Commit、证据缺口和经理覆盖实施复核或阻断。详见[商机预测说明](docs/ENTERPRISE_OPPORTUNITY_FORECAST.md)。

## 输入对照与版本化快照

在既有「销售净签约与目标缺口」基础上，新增 `/comparison.html`：基准与候选两组数据都由当前真实算法重算，按编号展示新增、移除、逐字段变化和精确数值差，支持筛选、分页和全量导出。原核算入口可导出输入快照，对照页经后端完整校验后整体导入；失败不覆盖当前输入。

快照区分项目、字段契约及算法版本。建议较宽松不代表风险已下降，输入摘要不是签名；操作人和时间仅为响应元数据，不是持久化审计。本次未新增模型调用或业务写入，也不代表全系统生产认证。详见[输入对照操作与接口说明](docs/INPUT-COMPARISON.md)。
