# 残障辅助器具借用与维护管理系统

**项目编号** `031`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 031，残障辅助器具借用与维护管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

系统面向社区康复驿站或公益服务机构，管理轮椅、拐杖、助行器、护理床等器具的台账、消毒、检测、借用申请、领用交接、延期、归还、损坏和维修。系统不作医疗诊断，只管理器具与服务流程。

#### 适用角色

- **借用人/代办人**　注册档案、提交申请、查看可用器具、延期和报修。
- **评估员**　核验需求、适配型号、借用期限和使用注意事项。
- **仓管员**　入库、交接、归还检查、消毒、盘点和备件管理。
- **机构管理员**　维护器具类型、标准、借用政策、人员权限和统计。

#### 核心功能

- **器具台账**　编号、类型、品牌、规格、载重、适用说明、来源、入库日期、仓位和状态。
- **检测消毒**　配置各类器具的安全检查项、消毒方式和周期，记录执行人和结果。
- **适配评估**　评估员选择建议型号、附件、借用时长、使用指导和是否需保证金。
- **库存预留**　审批通过后锁定一台检测合格且已消毒器具，超时未领用自动释放。
- **交接管理**　记录器具状况、配件、押金线下状态、使用指导确认和交接照片。
- **故障维修**　损坏器具生成工单，记录故障、零件、费用、完工检测和报废建议。

关联区域展示残障辅助器具与借用维护单的上下游关系。点击关联编号在新页签或抽屉打开详情。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统根据使用者需求类别、身体条件、器具规格、历史维护次数和累计借用天数生成适配提示与维护等级，工作人员必须完成适配确认后才能出借。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **借用审批台**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **维护生命周期**　单独呈现“适配度与维护周期联合提醒”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **申请**　待评估→待审批→待交接→借用中→待归还检查→已完成。
- 检测过期、未消毒或维修中器具不可预留，延期不得与后续预留冲突。
- 损坏责任和线下赔偿状态必须经管理员复核，不在系统内支付。

- **主流程**　需求申请→适配评估→审批出借→使用跟踪→归还检查→维护入库。

#### 系统设计

**技术与可用性要求**

器具图片、需求证明、交接、损坏和维修图片通过上传组件管理。前端字号、对比度和按钮尺寸支持无障碍设计，申请表单提供清晰错误提示。

#### 可演示的业务场景

**统计与验收**

统计器具类型、可用率、借用率、平均借期、逾期率、故障率、维修费用、需求缺口和满意度。验收覆盖适配评估、库存预留、交接、延期冲突、到期预警、归还损坏、消毒和维修/报废。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/031/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「购买项目 031」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
