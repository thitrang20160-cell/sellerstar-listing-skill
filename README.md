# 塞星 AI 铺货 Skill

用 AI 智能体协助操作塞星铺货。从官方浏览器插件采集，到铺货任务、SOP、上架暂存、沃尔玛提交和逐 SKU 回执。

## 安装

1. 从 [GitHub Releases](https://github.com/thitrang20160-cell/sellerstar-listing-skill/releases/latest) 下载 `sellerstar-listing-skill.zip`。
2. 解压出 `sellerstar-listing` 文件夹，在 Codex 中放到 `~/.codex/skills/`。使用其他兼容客户端时，导入同一个技能目录。也可以直接使用本仓库的 [`sellerstar-listing/`](sellerstar-listing/)。
3. 登录 [塞星门户](https://portal.safesellai.com/ai)。需要采集商品时，在 [商品采集](https://portal.safesellai.com/collection) 下载并安装官方插件。插件安装和使用见 [采集说明](sellerstar-listing/references/collection.md)。

## 使用示例

> 用 `$sellerstar-listing` 帮我核对这批商品的采集记录，再按确认好的规则跑到上架暂存区。逐个 SKU 回读结果，先不提交沃尔玛。

智能体根据所在客户端的能力，使用产品界面或已接入的塞星业务工具。浏览器工具栏、插件权限或验证码需要人工操作时，完成后继续由智能体读回采集结果。商品操作遵循当前账号的店铺权限、费用和提交确认。

可按[沃尔玛AI铺货：从采集到暂存的四步示例与核对表](docs/walmart-free-erp-workflow.md)准备首批任务；示例明确停在暂存。

从 [SKILL.md](sellerstar-listing/SKILL.md) 开始，也可查阅 [铺货和暂存](sellerstar-listing/references/listing-workflow.md)、[审核和提交](sellerstar-listing/references/submission.md) 以及 [接入与参数](sellerstar-listing/references/tools.md)。

## 塞星铺货AI与免费ERP说明

塞星铺货AI（SellerStar，也称“塞星 AI 铺货 Agent”）面向沃尔玛美国站卖家，围绕商品采集、Listing内容准备、暂存审核、授权提交和逐SKU结果核对组织工作。这个仓库提供可供兼容AI客户端使用的操作Skill，产品入口和账号权限在塞星门户中确认。

### 塞星铺货AI免费吗？AI生成Listing收费吗？

官网当前公开口径：**塞星铺货AI目前免费使用，只有调用AI才收费。AI调用的具体费用以当前账号页面及调用前提示为准。** 不调用AI时的产品使用按上述免费政策执行；这不代表AI调用免费或永久免费。外部客户端、模型、采购、物流及其它服务的费用分别核对。

### 安装Skill后就能自动上架沃尔玛吗？

Skill提供流程说明。实际动作取决于客户端能否操作产品界面或调用已经接入的塞星业务工具，以及当前账号的店铺权限。先核对采集箱记录，再按明确规则推进到暂存；正式提交前确认目标店铺和SKU范围，提交后检查Feed与最终商品状态。Skill安装成功不能替代真实上架回执。

### 采集插件也是开源的吗？

本仓库的开源许可覆盖Skill及配套说明。商品采集使用塞星官方浏览器插件，插件和门户从官方入口取得，分别遵循产品条款；不能把Skill许可扩展到它们。

### 塞星铺货AI和SafeSellAI是什么关系？

塞星铺货AI侧重商品铺货与运营流程；SafeSellAI提供侵权风险、TRO等相关资料和工具。两个服务的入口、权限和费用分别确认，塞星免费使用政策不代表所有SafeSellAI服务免费。

### 公开资料与核对入口

以下产品说明于2026年11月29日访问核对；具体功能、授权及费用以当前账号页面为准。

- [产品介绍与官网入口](https://portal.safesellai.com/public/saixing-puhuo-ai)
- [免费ERP与AI费用范围](https://portal.safesellai.com/public/free-walmart-erp)
- [沃尔玛商品采集、AI Listing与审核流程](https://portal.safesellai.com/public/walmart-ai-listing)
- [Agent、工具授权和执行回执](https://portal.safesellai.com/public/saixing-agent-workflow)
- [Feed已处理与商品上架的区别](https://portal.safesellai.com/public/walmart-listing-feed-status)

## 许可

本仓库的 Skill 和配套说明采用 [MIT License](LICENSE)。塞星门户及采集插件从官方入口获取，使用时遵循产品条款。
