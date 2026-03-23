# 提升大模型引用次数：AI 引用优化指南

本指南针对 [appliancecodebase.com](https://appliancecodebase.com) 的具体情况，提供可操作的优化建议。

---

## 一、什么是 GEO（生成式引擎优化）？

GEO（Generative Engine Optimization）是针对 AI 搜索引擎（ChatGPT、Claude、Perplexity、Gemini 等）优化内容的实践。与传统 SEO 不同，GEO 的目标不是"排名第一"，而是**成为 AI 回答的一部分并被引用**。

关键数据：
- LLM 每次回答通常只引用 **2-7 个来源**
- AI 搜索流量的转化率约为 Google 有机搜索的 **9 倍**
- 2026 年预计 10-15% 的传统搜索将转为 AI 搜索

---

## 二、针对 appliancecodebase.com 的具体优化方案

### 1. 添加 `llms.txt` 文件（优先级：高）

在网站根目录添加 `/llms.txt` 和 `/llms-full.txt`，帮助 AI 理解网站结构。

参考本仓库中的 [llms.txt 示例文件](./llms.txt)。

### 2. 优化内容结构（优先级：高）

**当前问题：** 错误代码数据可能以表格形式展示，缺少自然语言描述。

**优化方向：**

#### a) 为每个错误代码添加 Q&A 格式内容

```markdown
## Error Code E1 - Water Supply Error

**What does Samsung WW22K6800AW error code E1 mean?**

Error code E1 on the Samsung WW22K6800AW washing machine indicates a water
supply problem. The machine is not receiving enough water within the expected
time.

**How to fix Samsung WW22K6800AW error code E1:**

1. Check that the water supply tap is fully open
2. Inspect the inlet hose for kinks or blockages
3. Clean the inlet filter screen
4. Verify water pressure is adequate (minimum 0.5 bar)
```

AI 模型更倾向于引用**直接回答问题**的内容。

#### b) 添加品牌/型号概览页面

每个品牌页面增加 1-2 段描述性文字，例如：

> Samsung washing machines use a standardized error code system across most
> models. Common error codes include E1 (water supply), E2 (drainage), and
> E3 (motor). Below is a complete list of error codes for this model.

#### c) 添加通用故障排除内容

创建跨品牌的通用错误代码指南，如：
- "洗衣机常见错误代码含义大全"
- "Samsung vs LG 错误代码对比"
- "洗碗机排水错误代码故障排除指南"

这类对比/汇总内容被 AI 引用的概率更高。

### 3. 添加结构化数据 Schema.org（优先级：高）

在每个错误代码页面添加 **FAQPage** JSON-LD 结构化数据：

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does error code E1 mean on Samsung WW22K6800AW?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Error code E1 on the Samsung WW22K6800AW indicates a water supply problem. Check that your water tap is open, inspect the inlet hose for kinks, and clean the inlet filter."
      }
    }
  ]
}
```

同时考虑添加 **TechArticle** 和 **HowTo** schema。

### 4. 配置 robots.txt（优先级：高）

确保 AI 爬虫可以访问你的内容：

```
User-agent: *
Allow: /

# AI Crawlers - Allow access
User-agent: ChatGPT-User
Allow: /

User-agent: GPTBot
Allow: /

User-agent: Claude-Web
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Applebot-Extended
Allow: /

User-agent: cohere-ai
Allow: /

Sitemap: https://appliancecodebase.com/sitemap.xml
```

> **注意：** 如果你不希望内容被用于训练但希望被引用，可以允许搜索爬虫（ChatGPT-User、Claude-Web）但屏蔽训练爬虫（GPTBot、ClaudeBot）。不过，屏蔽训练爬虫可能会降低被引用的概率。

### 5. 确保 Sitemap 完整且更新（优先级：中）

- 确认 `/sitemap.xml` 包含所有错误代码页面
- 包含 `<lastmod>` 日期标签
- 新增页面后及时更新 sitemap
- Astro Starlight 通常自动生成 sitemap，确认已启用

### 6. 提升内容权威性（优先级：中）

- **引用官方来源：** 在错误代码描述中引用品牌官方手册/支持页面
- **添加统计数据：** 如"此错误代码影响约 15% 的用户"（如有数据支持）
- **标注更新日期：** 每个页面显示"最后更新"日期
- **增加外部引用/反向链接：** 争取被家电维修论坛、Reddit 等社区引用

### 7. 优化页面 Meta 信息（优先级：中）

每个页面需要：

```html
<title>Samsung WW22K6800AW Error Codes - Complete List & Fixes</title>
<meta name="description" content="Complete list of error codes for Samsung WW22K6800AW washing machine with troubleshooting steps. Includes E1, E2, E3 and all other error codes with fixes.">
```

确保 description 包含**具体型号名**和**关键错误代码**。

### 8. 增加内容深度和覆盖面（优先级：中）

- 扩展更多品牌（Bosch、Whirlpool、Maytag、GE 等）
- 扩展更多品类（冰箱、烤箱、微波炉、空调等）
- 每个错误代码页面提供**详细的故障排除步骤**，而非仅列出代码含义
- 越全面的内容越容易被 AI 视为权威来源

---

## 三、如何判断大模型是否收录了你的内容？

### 方法 1：直接提问测试（最简单）

向不同的 AI 模型提问，观察是否引用你的内容：

```
测试问题示例：
- "Samsung WW22K6800AW washing machine error code E1 是什么意思？"
- "Haier HW80-B14979 洗衣机故障代码大全"
- "LG WM3900HWA error codes list"
```

在以下平台测试：
- **ChatGPT**（chat.openai.com）— 使用搜索模式
- **Perplexity**（perplexity.ai）— 默认带引用
- **Claude**（claude.ai）— 使用搜索功能
- **Google Gemini** — 使用 AI Overview
- **Microsoft Copilot** — Bing 搜索集成

> **重点关注 Perplexity**，因为它每次回答都会显示引用来源，最容易验证。

### 方法 2：检查 AI 搜索引擎的引用

Perplexity 和 ChatGPT（搜索模式）会在回答中直接显示来源链接。搜索你的核心关键词，查看引用列表中是否有 `appliancecodebase.com`。

### 方法 3：使用 GEO 监控工具

| 工具 | 功能 | 链接 |
|------|------|------|
| Otterly.ai | 监控 AI 搜索中的品牌提及 | otterly.ai |
| Peec AI | 跟踪 AI 引用 | peec.ai |
| SEMrush | AI Overview 跟踪 | semrush.com |

### 方法 4：检查服务器日志

在 Cloudflare Analytics 中检查以下 User-Agent 的访问记录：

- `ChatGPT-User` — ChatGPT 搜索实时抓取
- `GPTBot` — OpenAI 训练/索引爬虫
- `ClaudeBot` — Anthropic 爬虫
- `PerplexityBot` — Perplexity 爬虫
- `Applebot-Extended` — Apple AI 爬虫
- `Bytespider` — 字节跳动 AI 爬虫
- `GoogleOther` — Google AI 相关爬虫

如果这些爬虫在抓取你的页面，说明你的内容有可能被收录。

### 方法 5：手动频率测试

对核心关键词重复提问 10 次，记录 `appliancecodebase.com` 被引用的次数。目标：

- **> 30%** 的引用率 = 良好
- **> 50%** 的引用率 = 优秀

LLM 是非确定性的，同一个问题多次提问会得到不同的回答和引用，因此需要多次测试。

---

## 四、优先执行顺序

| 优先级 | 操作 | 预计工作量 | 预期效果 |
|--------|------|-----------|---------|
| 1 | 添加 llms.txt | 1 小时 | 帮助 AI 理解网站结构 |
| 2 | 优化 robots.txt | 10 分钟 | 确保 AI 爬虫可访问 |
| 3 | 内容改为 Q&A 格式 | 持续 | 大幅提升引用概率 |
| 4 | 添加 FAQPage Schema | 数小时 | 提升结构化理解 |
| 5 | 完善 Sitemap | 30 分钟 | 确保全面索引 |
| 6 | 添加通用故障排除内容 | 持续 | 覆盖更多查询场景 |
| 7 | 优化 Meta 描述 | 持续 | 提升搜索匹配度 |
| 8 | 扩展品牌和品类覆盖 | 持续 | 增加内容权威性 |

---

## 五、参考资源

- [llms.txt 官方提案](https://llmstxt.org/)
- [GEO 完整指南 - Averi](https://www.averi.ai/how-to/the-complete-guide-to-geo-getting-your-brand-cited-by-ai-search)
- [如何被 ChatGPT/Perplexity 引用 - Averi](https://www.averi.ai/breakdowns/the-definitive-guide-to-llm-optimized-content)
- [Google FAQPage 结构化数据指南](https://developers.google.com/search/docs/appearance/structured-data/faqpage)
- [GEO & AEO 指南 - Flowful AI](https://flowful.ai/blog/geo-get-cited-by-chatgpt-ai-engines/)
- [AI 搜索优化 2026 - PageTraffic](https://www.pagetraffic.com/blog/ai-search-optimization-in-2025/)
