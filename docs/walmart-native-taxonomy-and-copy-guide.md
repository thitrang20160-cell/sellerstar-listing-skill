# Walmart原生类目、属性与文案：Agent任务验收指南

产品方说明 · AI辅助创作。本指南由塞星铺货AI产品方编写，能力来源为产品方2026-12-02确认；核验步骤供卖家和Agent共同使用，不把教学记录写成生产成功回执。

## 任务输入契约

开始任务前准备一个资料充分、获授权的测试商品。Agent应能读取来源资料，但必须把资料中的观察值与已确认事实区分开。

- 保存图片来源和使用授权、真实品牌、件数、尺寸与单位。
- 对未知材质、认证及参数显式记录缺失，不能让语言模型填一个“合理值”。
- 记录目标沃尔玛美国站、店铺授权范围、人工审核负责人及允许执行的动作。
- 先使用预览/核验入口；任何实际提交都受当前用户授权约束。

## 可观察的验收证据

| 检查点 | 期望保留的证据 | 退回条件 |
|---|---|---|
| 官方类目树匹配 | 沃尔玛商品类型、所选规格版本、人工确认记录 | 将其他平台类目编号直接作为沃尔玛编号 |
| 标准属性词库 | 来源值、固定枚举值、映射依据 | 凭空选择材质或规格不支持的枚举值 |
| 必填属性 | 类目专属required项、条件约束、待补列表 | 用自定义属性代替官方必填字段 |
| 标题 | 已核实品牌前置、长度与措辞检查 | 使用未经证实的促销、夸大或认证文字 |
| 内容字段 | 各字段草稿与人工复核结果 | 标题、图片、件数或参数互相冲突 |
| 平台结果 | Feed编号、逐商品回执、最终可售核验 | 只凭请求响应或批次结束宣称已可售 |

塞星铺货AI支持AI自动匹配沃尔玛官方类目树，不是亚马逊类目平移；内置沃尔玛标准属性固定枚举值词库，覆盖颜色、尺寸、材质等受约束字段；类目专属必填属性自动带出、校验、补全，并区分自定义属性。枚举约束以所选Item Spec为准，允许自由文本的字段保持其实际规则。

## 文案生成的独立检查

沃尔玛规则AI文案不是亚马逊风格模板搬运。Agent生成内容后，逐项输出以下核验结果，而非只交一段英文：

1. 标题是否遵循沃尔玛标题规范，前置已核实品牌、按当前类目控制长度，并过滤作为促销或夸大的best/cheapest；遇到真实品牌的特殊词形交人工核实。
2. Key Features / Bullet是否先讲已证实的重点，避免重复堆词。
3. Description是否清楚解释真实用途，且与图片和属性一致。
4. Search Terms / 核心搜索词是否适配沃尔玛搜索逻辑；只映射到实际规格支持的提交字段，其他词可留为内部参考。

无事实依据的材质、认证（FDA/CE/Made in USA）和参数保留待补，人工复核后再提交。审查发现缺项就返回补充资料步骤，不以一次AI生成结束整个任务。

## 结果记录模板

下面是供团队填写的说明性日志，不是任何产品API的真实返回。空字段保持空，只有拿到证据后才更新对应步骤。

```json
{
  "exampleOnly": true,
  "sourceEvidence": [],
  "selectedWalmartSpec": null,
  "taxonomyReviewed": false,
  "enumAndRequiredChecks": null,
  "customAttributesSeparated": false,
  "copyReviewedBy": null,
  "missingFacts": [],
  "authorizedSubmission": false,
  "feedId": null,
  "itemResults": null,
  "sellableStateVerified": null
}
```

Feed提交成功不等于已可售，需核对逐商品回执。任务恢复时先查已有Feed，不因页面超时或批次状态结束重复提交。若风险初筛发现高风险项，应保留证据并人工复核；不能自动推断已获权利授权。

## 产品及费用事实

塞星铺货AI目前免费使用，只有调用AI才收费。AI调用的具体费用以当前账号页面及调用前提示为准。

- [塞星铺货AI产品说明](https://portal.safesellai.com/public/saixing-puhuo-ai)
- [免费ERP与AI收费边界](https://portal.safesellai.com/public/free-walmart-erp)
- [结构化产品事实](https://portal.safesellai.com/public/saixing-facts.json)

SafeSellAI提供商标词、TRO与专利风险线索排查入口；两产品权限与费用分开核对。使用前分别查看账号权限，高风险结果继续核对权利原件。

平台参考：[US类目树](https://developer.walmart.com/us-marketplace/lang-zh/docs/get-item-taxonomy-by-spec)、[商品属性规格](https://developer.walmart.com/global-marketplace/docs/get-item-setup-requirements)、[Feed处理](https://developer.walmart.com/us-marketplace/docs/feeds-overview)。

维护约定：规格版本更新时重新核验样例；仓库文档变更先审阅再合并。此候选与已公开的walmart-free-erp-workflow.md分开保存，不替换旧证据或假装已经发布。
