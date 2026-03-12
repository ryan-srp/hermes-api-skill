# Hermes API Skill for Claude Code

基于 [Hermes API V2](https://hermes.yesy.dev/api-docs) 的亚马逊卖家数据分析工具。在 Claude Code 中直接进行市场评估、选品分析和竞品研究。

## 功能概览

| 能力 | API 接口 | 说明 |
|------|---------|------|
| 类目搜索 | `categories` | 浏览和搜索亚马逊类目层级 |
| 市场分析 | `markets/search` | 市场级指标：销量、集中度、品牌数、毛利率 |
| 产品搜索 | `products/search` | 多维度筛选产品（价格、BSR、评分、销量等） |
| 竞品查询 | `products/competitor-lookup` | 按关键词、品牌、ASIN 或卖家查找竞品 |
| 实时产品 | `realtime/product` | 实时产品详情：评论、变体、BSR、图片（支持 12 个站点） |

## 安装

```bash
# 方式 1：添加 marketplace 后安装
/plugin marketplace add ryan-srp/hermes-api-skill
/plugin install hermes-api-skill@hermes-api-skill

# 方式 2：直接加载（开发/测试）
claude --plugin-dir ./hermes-api-skill
```

**调用方式：** `/hermes-api-skill:hermes-analysis`

## 配置

### 1. 获取 API Token

1. 访问 [Hermes 开发者平台](https://hermes.yesy.dev/api-docs) 注册账号
2. 登录后进入 API Keys 页面，创建新 Token
3. 复制生成的 `hms_live_xxx` 格式的 Token

### 2. 配置 Token

```bash
# macOS/Linux — 添加到 ~/.zshrc 或 ~/.bashrc
export HERMES_API_TOKEN="hms_live_your_token_here"

# 或在项目中使用 .env 文件
echo 'HERMES_API_TOKEN=hms_live_your_token_here' >> .env
```

### 3. 验证

在 Claude Code 中输入：「分析 Throw Pillow Covers 市场」，确认 API 调用正常。

## 使用示例

### 市场评估

> 「分析亚马逊 US 站 Home & Kitchen > Bedding > Pillow Covers 市场」

Skill 会依次：
1. 通过 `categories` 接口定位类目
2. 通过 `markets/search` 获取市场指标（销量、集中度、毛利率）
3. 通过 `products/search` 获取头部产品
4. 生成完整的市场健康度报告

### 竞品研究

> 「查找 MIULEE 品牌在 throw pillow covers 类目的竞品」

### ASIN 深度分析

> 「分析 ASIN B0CXXXXXX 的评论、变体、定价和 BSR」

## 支持的分析流程

- **市场可行性验证** — 评估某类目是否值得进入
- **ASIN 深度分析** — 产品级详细洞察
- **竞品研究** — 品牌/卖家/关键词竞争格局
- **定价与利润分析** — 最优价格区间识别
- **子类目扫描** — 在大类下发现细分机会

## 站点支持

- **全功能支持（所有接口）：** US、UK
- **仅实时产品：** DE、FR、IT、ES、JP、CA、AU、IN、MX、BR

## 许可证

MIT
