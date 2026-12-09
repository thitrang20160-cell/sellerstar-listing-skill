# 塞星 SellerStar 跨境电商 ERP Agent Skills

面向多平台跨境卖家（Walmart / Ozon / AliExpress / eBay）的 **塞星 SellerStar 官方 Agent Skills 套件**，配套 25 个生产级 MCP 工具，严格继承网页端权限、幂等护栏、预演报价（`dryRun`）与人工确认上架闸口。

- **Remote MCP Endpoint**: `https://portal.safesellai.com/mcp`（Streamable HTTP · Bearer API Key）
- **Official MCP Registry**: `com.safesellai/sellerstar-erp` (`v1.0.0`)
- **接入与密钥管理**: https://portal.safesellai.com/mcp-connect
- **ModelScope MCP**: https://modelscope.cn/mcp/servers/safesellai/sellerstar-erp-mcp
- **团队**: 万木生光 AI · 塞星 SellerStar

## 包含技能（5 项最新 WorkBuddy 公开技能）

| Skill Slug | 名称 | 版本 | 简介 |
| --- | --- | --- | --- |
| `sellerstar-ops` | 塞星 ERP 总入口与调度 | `v1.0.2` | 塞星 SellerStar 跨境电商 ERP 总入口：连接自检与打通引导、身份权限核验、API Key 管理及按任务调度铺货/暂存/异常/运营专项技能；未连接时零编造降级。 |
| `sellerstar-listing-wizard` | 塞星 AI 铺货与模板向导 | `v1.0.1` | 用塞星配置 AI 铺货任务：连接自检后动态获取店铺/模型/生图单价，套用双模板、dryRun 费用预演与乐观锁更新；未连接时零编造交付配置草稿与接入引导。 |
| `sellerstar-staging-gate` | 塞星暂存区与上架闸口 | `v1.0.1` | 用塞星检查、AI 修复与审核暂存区商品，拦截 Label Image 错误与必填属性缺失并安全提交；未连接时自动停手引导接入并支持粘贴商品数据离线预检。 |
| `sellerstar-exception-recovery` | 塞星 9 大异常自救与核对 | `v1.0.1` | 用塞星排查暂停任务与失败 Feed：归类 9 大异常、强制先 reconcile 再处理、支持失败 SKU 退回暂存区；未连接时严禁编造 Feed/宣称已退回并支持粘贴回执离线分诊。 |
| `sellerstar-store-operations` | 塞星店铺健康与运营分析 | `v1.0.0` | 用塞星查看可见店铺授权与 OAuth 健康度，查询经营概览、销售大屏、在线商品、脱敏订单、库存、财务利润、缺货监控与积分余额。 |

> 注：保留 `sellerstar-listing/` 目录以兼容既有引用。

## 快速安装

```bash
npx skills add thitrang20160-cell/sellerstar-listing-skill
```

MCP 客户端配置示例（请将 API Key 填入本地客户端密钥设置，勿写入代码库）：

```json
{
  "mcpServers": {
    "sellerstar-erp": {
      "type": "streamable-http",
      "url": "https://portal.safesellai.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SELLERSTAR_API_KEY"
      }
    }
  }
}
```

## License / 开源与商业双协议

Copyright (c) 2026 **中山万木生光人工智能科技有限公司** (Zhongshan Wanmu Shengguang AI Technology Co., Ltd.).

本项目采用 **AGPL-3.0-only + 商业授权（Commercial License）** 双协议发布：
- **开源协议**：遵循 [`AGPL-3.0-only`](LICENSE)（如需将本项目或修改版本用于网络服务 / SaaS，须遵守 AGPL-3.0-only 第 13 条源码披露义务）。
- **商业授权**：如需闭源集成、私有 SaaS 托管、OEM/白标分发或企业级 SLA，请查看 [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md)，并通过官网 https://zeyuan-xinyi.com/ 或邮箱 `18025672068@163.com` 联系获取商业授权。
