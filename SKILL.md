---
name: ed-shopify-api-rules
description: "Shopify API development rules and pitfall prevention. Use when working with Shopify GraphQL Admin API, REST Admin API, Shopify CLI tokens, product creation/publishing via API, theme push/deployment via API, OAuth token exchange, or any Shopify API integration. Trigger when the user mentions Shopify API, GraphQL Admin, productSet mutation, publishablePublish, Shopify CLI token, creating products programmatically, publishing to sales channels, market pricing, price lists, theme asset API, pushing themes via API, OAuth authorization, access token, or any programmatic Shopify store interaction. Also trigger for Chinese requests like Shopify接口, 创建产品, 发布产品, GraphQL查询, 修改价格, 多国价格, 推送主题, 部署主题, 获取token. This covers ALL programmatic Shopify interactions including theme deployment via Asset API."
---

# Shopify API Rules

Hard-won lessons from Shopify API integration work. Follow these rules to avoid common pitfalls that waste hours of debugging.

## General API Best Practices

These apply to any API, but are especially important with Shopify:

- **API call fails? Check token scope/permissions first**, not field names or payload. Most "invalid field" errors are actually permission issues.
- **Introspect before coding**: query the real schema (`__type`, GraphiQL) instead of trusting docs or blog posts. Shopify's docs can lag behind the actual API.
- **Test one, then batch**: verify a single API call succeeds end-to-end before running loops. One successful `productSet` call before importing 500 products.
- **Check for duplicates**: query by handle/title/unique key before creating resources to avoid duplicates.
- Always confirm the exact **ID type** an API expects (e.g. Channel ID vs Publication ID are different things in Shopify).

## Shopify-Specific Rules

### Authentication (2026+)

- **Custom Apps in Admin are deprecated** (Jan 2026). Admin 后台 Settings → Apps → Development 页面已无法创建新 Custom App，只能管理已有的 Legacy Custom Apps。
- **新流程完整步骤（已验证 2026-03）**：
  1. `npm init @shopify/app@latest` — 创建 App 项目（交互式，用户终端执行）
  2. 编辑 `shopify.app.toml` 中的 `[access_scopes]` 配置所需权限
  3. `npm run shopify app deploy` — 部署到 Dev Dashboard（用户终端，选 Yes 确认）
  4. 在 Shopify Admin 手动安装 App（Settings → Apps → 找到 App → Install）
  5. **通过 OAuth 授权码流程获取 access token**（见下方详细步骤）
- **`shopify app token` 命令在当前 CLI 版本不可用**，不要尝试。
- **`shopify app dev` 需要 cloudflared 权限**，可能报 EACCES 错误。且 `npm run shopify app dev --store xxx` 的 `--store` 参数不会传递，需用 `npm run dev -- --store xxx`（注意双 `--`）。
- `shopify app deploy` ≠ 安装 App。Deploy 只推送配置，App 必须手动安装后 token 才有实际权限。
- Shopify CLI 交互式命令（`app deploy`、`app dev`）**不要在 agent 里跑**，交给用户在终端手动执行。

### OAuth 授权码流程（获取 Admin API Token）

这是 2026+ 新 App 获取 token 的**唯一可靠方式**（已验证）：

```
1. 从 shopify.app.toml 获取 client_id
2. 从 Dev Dashboard (dev.shopify.com) → App Settings → Client credentials 获取 client_secret
3. 让用户在浏览器打开授权 URL（⚠️ redirect_uri 必须 URL 编码）：
   https://{shop}.myshopify.com/admin/oauth/authorize?client_id={client_id}&scope={scopes}&redirect_uri={url_encoded_redirect_uri}

   示例（redirect_uri = https://example.com/api/auth）：
   https://xxx.myshopify.com/admin/oauth/authorize?client_id=abc123&scope=read_themes,write_themes&redirect_uri=https%3A%2F%2Fexample.com%2Fapi%2Fauth

   redirect_uri 必须与 TOML 中 [auth] redirect_urls 完全一致（一个字符都不能差）
4. 用户授权后跳转到 redirect_uri?code=XXX（页面 404 没关系，复制地址栏 code 值）
5. 用 code 换 token：
   curl -X POST "https://{shop}.myshopify.com/admin/oauth/access_token" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "client_id={id}&client_secret={secret}&code={code}"
6. 返回 JSON 包含 access_token 和实际授予的 scope
```

**关键注意事项**：
- **redirect_uri 必须 URL 编码**（已验证 2026-03）：不编码会报 `redirect_uri is missing`。`https://example.com/api/auth` → `https%3A%2F%2Fexample.com%2Fapi%2Fauth`。这是最常见的 OAuth 失败原因。
- **redirect_uri 必须与 TOML 配置完全匹配**：不匹配报 `redirect_uri is not whitelisted`。先确认 TOML 中 `[auth] redirect_urls` 的值，再构造 URL。
- shop 域名用 Shopify 内部域名（如 `f63c1c.myshopify.com`），不是自定义域名
- **scope 变更后必须重新走完整 OAuth 流程**：修改 TOML scopes → deploy → 重新打开授权 URL → 换新 code → 换新 token。仅 deploy 不会自动更新已有 token 的权限。
- 拿到 token 后**立即测试实际 scope**（如 `products(first:1)` 或 `themes.json`），不要只测 `shop { name }` 就认为权限 OK——`shop` 查询不需要任何 scope。
- 新流程 token 格式为 `shpca_xxx`（不同于旧 Custom App 的 `shpat_xxx`）
- 请求头使用 `X-Shopify-Access-Token: shpca_xxx`
- **不要尝试旧版 Custom App 方式**（去后台找 `shpat_` token）——2026+ 已废弃，后台无法创建新 Custom App

### TOML Scopes 建议

根据使用场景选择 scopes：

```toml
[access_scopes]
# 基础产品操作
scopes = "read_products,write_products"

# + 库存管理
# 加 read_locations（productSet 的 inventoryQuantities 需要 Location ID）

# + 多国市场定价
# 加 read_markets,write_markets（查询 markets、操作 price lists）

# + 发布到店面
# 加 read_publications,write_publications
```

**宁多勿少**：scope 不够需要重新 deploy + 重新 OAuth，很麻烦。建议一次性配齐。

### GraphQL API

- GraphQL API has **breaking changes between versions**. `ProductInput` fields differ significantly across API versions (e.g., 2024-01 vs 2024-10 vs 2026-04). Always introspect the target version before writing mutations.
- `productSet` mutation: uses `descriptionHtml` (not `bodyHtml`), requires `optionValues` on every variant (even single-variant products).
- API 端点格式：`https://{shop}.myshopify.com/admin/api/{version}/graphql.json`

### productSet 2026-04 Breaking Changes（已验证）

以下变更会导致从旧版 API 迁移时静默失败或报错：

1. **`media` 参数重命名为 `files`**
   - 旧：`productSet(input: {...}, media: [{ mediaContentType: IMAGE, originalSource: "..." }])`
   - 新：`productSet(input: { ..., files: [{ contentType: IMAGE, originalSource: "..." }] })`
   - `files` 移到了 `input` 内部，且 `mediaContentType` → `contentType`
   - 类型从 `CreateMediaInput` → `FileSetInput`

2. **`productOptions` 变为必填**
   - 只要传了 `variants`，就**必须**同时传 `productOptions`
   - 即使是单变体产品也不能省略：
   ```graphql
   productOptions: [{ name: "Title", position: 1, values: [{ name: "Default Title" }] }]
   variants: [{ optionValues: [{ optionName: "Title", name: "Default Title" }], price: 29.99 }]
   ```
   - 不传会报：`Product options input is required when updating variants`

3. **`CollectionRuleColumn` 枚举值变更**
   - `PRODUCT_TYPE` → `TYPE`（创建智能集合时 `ruleSet.rules[].column` 使用）
   - 用 `__type(name: "CollectionRuleColumn") { enumValues { name } }` 确认可用值

4. **`productsCount` 返回类型变更**
   - 不再是标量，变成 `Count` 对象类型
   - 需要子选择：`productsCount { count }` 而非 `productsCount`

**核心原则**：每次换 API 版本，先用 `__type` 内省目标 mutation/input 的 schema，不要假设字段名和类型没变。

### Shell 脚本 + GraphQL 的坑（已验证）

- **多层 JSON 转义 + Bash heredoc = 静默失败**：变量展开、引号嵌套极易导致 curl 发送损坏的 JSON，而且不报错、response 为空。
- **正确做法**：
  1. **先用 `<<'EOF'`（单引号，阻止变量展开）手动测试单条 mutation**，确认成功
  2. 成功后再批量，批量时**直接内联完整 JSON 字符串**，不要用 shell 函数拼接
  3. 如果必须用变量，用 `jq` 构建 JSON 而不是字符串拼接

### 多国市场定价（Markets & Price Lists）

通过 Price Lists 为不同市场设置固定价格（已验证）：

```
1. 查询市场对应的 Price List：
   catalogs(first: 20, type: MARKET) → MarketCatalog → priceList { id currency }

2. 为变体设置固定价格：
   mutation { priceListFixedPricesAdd(
     priceListId: "gid://shopify/PriceList/xxx",
     prices: [{
       variantId: "gid://shopify/ProductVariant/xxx",
       price: { amount: "100", currencyCode: JPY }
     }]
   ) { prices { ... } userErrors { ... } } }

3. 可并行为多个市场设置价格（每个市场一个 mutation call）
```

**注意**：需要 `write_markets` scope，否则报 ACCESS_DENIED。

### File Upload (Staged Uploads)

- Shopify 没有"直传"接口，必须走三步：`stagedUploadsCreate` → 上传到 GCS → `fileCreate` 注册。
- **上传协议由返回的 `parameters` 决定，不要死记**（verified 2026-05）：参数很多（policy/signature/success_action_status）→ multipart form POST，所有参数作为 form 字段、`file` 放最后；参数只有 `content_type` + `acl` → **直接 PUT**，这两个是 HTTP **header** 不是 form 字段（发 multipart 会 403 SignatureDoesNotMatch）。
  ```python
  # FILE 的 PUT 路径（Files/SVG/PDF）
  req = urllib.request.Request(upload_url, data=body, method="PUT", headers={
      "Content-Type": params.get("content_type", "image/jpeg"),
      "Content-Length": str(len(body)),
  })
  ```
- `resource` 选择：Content > Files 用 `FILE`（不是 `IMAGE`——那是产品媒体）；视频用 `VIDEO`（TUS/PUT）。
- 视频和图片**必须分开 stage**，混在一起会导致视频 URL 无效（`fileCreate` 报 "Invalid video url"）。
- 大文件（>20MB）上传可能 HTTP 400，用 PUT + VIDEO resource 可解决。
- 上传完成后主题引用格式：图片 `shopify://shop_images/{filename}`，视频 `shopify://files/videos/{filename}`（视频须 status: READY 后引用才生效）。
- **上传前查重须精确比对 URL 文件名**——Shopify 文件搜索按连字符分词，`cert-ce.webp` 搜索会误命中其他 cert-* 文件（verified 2026-07）。

### CLI Theme Token vs OAuth App Token（能力差异）

| 能力 | CLI theme token (`atkn_2.*`) | OAuth app token (`shpca_*`) |
|------|----------------|-----------------|
| Theme push/pull | ✅ | ✅ |
| 产品 CRUD / 图片上传 | ✅ | ✅ |
| 博客 / 菜单 / 政策 / 库存 / locations | ❌ | ✅ |

CLI token 存于 `~/Library/Preferences/shopify-cli-kit-nodejs/config.json`，有效期几小时，只有 themes 相关 scope。**所有非 theme 的 Admin API 操作必须用 OAuth app token。**

### 导航菜单管理（menuUpdate）

**没有 `menuItemDelete`**——只能 `menuUpdate` 重写整个菜单的 items 列表：

```graphql
{ menus(first:10) { edges { node { id title handle items { id title url } } } } }

mutation { menuUpdate(
  id: "gid://shopify/Menu/xxx",
  title: "Footer Help",
  items: [
    { title: "Shipping", type: SHOP_POLICY, resourceId: "gid://shopify/ShopPolicy/xxx" },
    { title: "Blog", type: BLOG, resourceId: "gid://shopify/Blog/xxx" },
    { title: "Our Story", type: HTTP, url: "https://store.myshopify.com/pages/our-story" }
  ]
) { menu { id items { title } } userErrors { field message } } }
```

每项必须有 `type`（`MenuItemType` 枚举）：`HTTP`（需 url）/ `SHOP_POLICY`、`COLLECTION`、`PRODUCT`、`PAGE`、`BLOG`、`ARTICLE`（需 resourceId）/ `FRONTPAGE` / `SEARCH`。

### 博客与文章

- 创建用 REST（GraphQL articleCreate 较新，REST 更稳）：`GET /blogs.json` 查 ID → `POST /blogs/{id}/articles.json`（title/body_html/tags/published）。
- **封面图用 base64 attachment，不用 src URL**——`{"src": "https://..."}` 约 70% 被拒（"image is corrupt"）；抓字节转 base64 传 `{"attachment": "<b64>", "filename": "x.jpg"}` 可靠。
- **`publishablePublish` 不接受 Blog GID**（RESOURCE_NOT_FOUND）。REST 创建的 blog 自动前台可见，无需发布；文章继承 blog 可见性，payload 设 `"published": true` 即可。

### 店铺政策

GraphQL `shopPolicyUpdate`（REST `/policies.json` 只读）：
```graphql
{ shop { shopPolicies { id type title } } }
mutation { shopPolicyUpdate(shopPolicy: {
  type: REFUND_POLICY,    # PRIVACY_POLICY / SHIPPING_POLICY / TERMS_OF_SERVICE / SUBSCRIPTION_POLICY
  body: "<h2>Refund Policy</h2><p>...</p>"
}) { shopPolicy { id } userErrors { field message } } }
```

### ProductInput.variants 已移除（2025-01+）

`productCreate/productUpdate` 不再接受 `variants` 数组。迁移三选一：①`productSet`（原子，变体/选项内联）；②`productCreate` → `productVariantsBulkCreate` 两步；③**B2B 询盘站直接跳过变体**，SKU 存 metafield，Liquid 读 `product.metafields.<ns>.sku.value`——不结账的目录站最务实。

### Publishing

- Products created via API are **unpublished by default** — they won't render in Liquid or appear in the storefront until explicitly published to the Online Store channel.
- `publishablePublish` needs a **Publication ID** (`gid://shopify/Publication/...`), NOT a Channel ID (`gid://shopify/Channel/...`). Query `publications` first to get the correct ID.

### Shipping Zones（物流区域）

通过 `deliveryProfileUpdate` mutation 管理，不要用 REST `shipping_zones.json`（POST 返回空响应）。

```
1. 查询当前 delivery profile：
   deliveryProfiles(first: 5) → profileLocationGroups → locationGroupZones → zone { id name countries }

2. 删除旧 zone + 创建新 zone（一次 mutation）：
   mutation deliveryProfileUpdate(id: $profileId, profile: {
     zonesToDelete: ["gid://shopify/DeliveryZone/xxx"],
     locationGroupsToUpdate: [{
       id: "gid://shopify/DeliveryLocationGroup/xxx",
       zonesToCreate: [{
         name: "Continental US (Free Shipping)",
         countries: [{ code: "US", provinces: [{ code: "AL" }, { code: "CA" }, ...] }],
         methodDefinitionsToCreate: [{
           name: "Free Standard Shipping",
           active: true,
           rateDefinition: { price: { amount: 0, currencyCode: "USD" } }
         }]
       }]
     }]
   })
```

**注意**：
- `zonesToDelete` 在 `profile` 顶层，不在 `locationGroupsToUpdate` 内部
- **`methodDefinitionsToDelete`（删运费档）也在 `profile` 顶层**，不在 `zonesToUpdate` 内部（放 zone 里报 `Field is not defined on DeliveryLocationGroupZoneInput`）。想改运费=顶层 `methodDefinitionsToDelete:[旧档id]` + 在 `zonesToUpdate[].methodDefinitionsToCreate` 建新档。
- **改成"免邮"**（已验证 2026-08）：查现有 zone 默认有 `Standard $8`/`Express $15` + 一个 RateRangeCondition 的 $0 条件档 → 顶层删掉两个付费档 id，zone 里 create 一个 `{name:"Free Shipping", active:true, rateDefinition:{price:{amount:"0", currencyCode:"USD"}}}`。删父 method 会连带删它的 RateRangeCondition 子档。
- `countries.provinces` 可精确控制州/省，用于排除 AK/HI/领地等
- REST `DELETE /shipping_zones/{id}.json` 看似成功但实际不生效，用 GraphQL

### Store details（Settings › General）无 API —— 只能后台手改（已验证 2026-08）

**没有 `shopUpdate` mutation**：店名、法定/营业地址、电话、店铺联系邮箱（store contact email / sender email）都无法用 GraphQL 改，商家必须去 Admin › Settings › General 手动填。`shop` 只能读不能写这些。给客户配店铺时，这几项列进"你必须手动做"清单，别承诺 API 能设。（可 API 设的相邻项：产品/集合/政策 `shopPolicyUpdate`/运费 `deliveryProfileUpdate`/市场 `marketCreate`/菜单 `menuUpdate`——这些能设；Settings›General 的店铺身份信息不能。）

### Markets（市场）

```
1. 查询现有市场：
   markets(first: 10) → id, name, enabled, primary, regions → code, name

2. 创建市场：
   mutation marketCreate(input: {
     name: "United States",
     enabled: true,
     regions: [{ countryCode: US }]   ← 注意是 countryCode 不是 code
   })

3. 删除市场：
   mutation marketDelete(id: "gid://shopify/Market/xxx")
```

**Primary Market 限制（已验证 2026-03）**：
- `MarketUpdateInput` 没有 `primary` 字段，**无法通过 API 切换主市场**
- `marketRegionsCreate` 对主市场报错："Cannot add regions to the primary market"
- 主市场跟店铺注册地址绑定，只能在后台 **Settings > Store details** 改地址或 **Settings > Markets** 手动切换
- 非主市场可以正常通过 API 创建/删除/启用/禁用

### 订单数据拉取与销售分析（已验证 2026-04）

**所需 scope**：`read_orders`（含 `read_all_orders` 可查历史订单）

**GraphQL 查询模板**：
```graphql
query($query: String!, $cursor: String) {
  orders(first: 100, query: $query, after: $cursor) {
    pageInfo { hasNextPage endCursor }
    edges {
      node {
        createdAt
        totalPriceSet { shopMoney { amount } }
        lineItems(first: 50) {
          edges {
            node { sku title quantity originalTotalSet { shopMoney { amount } } }
          }
        }
      }
    }
  }
}
# 变量: {"query": "created_at:>=2025-10-01 AND created_at:<2026-04-01", "cursor": null}
```

**关键注意事项**：
- **用 `originalTotalSet` 获取行项销售额**，不是 `discountedTotalSet`（后者扣折扣后的价格）
- **过滤 $0 订单**：`totalPriceSet.shopMoney.amount == 0` 的订单通常是网红单/客服单/换货单，不应计入销量
- **分页**：大店 6 个月可能有 4000+ 单，每页 100 单，需 40+ 页。用 `pageInfo.endCursor` 翻页
- **速率限制**：每页请求间隔 0.3s，可用点数 < 500 时 sleep 2s。被 throttle 后加重试 + 指数退避
- **SSL 错误**：连续快速请求可能触发 `SSL: WRONG_VERSION_NUMBER`，加 retry + sleep 即可解决
- **用 Python 而非 Shell**：订单数据处理涉及大量聚合逻辑，shell + jq 拼接容易出错，优先用 Python（`urllib.request` 即可，无需第三方库）

**数据处理流程**：
```
拉取订单 → 过滤$0订单 → 提取lineItems(sku/qty/revenue) → SKU归并 → 按月聚合 → 排序输出
```

### 完整工作流（2026+ 已验证）

```
Phase 1: 创建 & 部署 App
  1. npm init @shopify/app@latest（用户终端）
  2. 编辑 shopify.app.toml — 配齐所有需要的 scopes
  3. npm run shopify app deploy（用户终端，确认 release）
  4. 在 Shopify Admin 安装 App

Phase 2: 获取 Token
  5. 拿到 client_id（TOML）+ client_secret（Dev Dashboard）
  6. 浏览器打开 OAuth 授权 URL → 复制 code
  7. curl 换 token → 验证实际 scope

Phase 3: API 操作
  8. 查询产品：productByHandle / products(first:N)
  9. 修改产品：productSet / productUpdate
  10. 多国定价：catalogs query → priceListFixedPricesAdd
  11. 上传文件：stagedUploadsCreate → upload → fileCreate
  12. 发布产品：publishablePublish
  13. 订单分析：orders(query: "created_at:>=..") 分页拉取 → 过滤$0 → SKU归并 → 聚合
```
