# AI search provider recommendation

Access date for all sources: **2026-11-27**. Reference: **CHATAGENTPLANf5c7aebd**.

**Recommend Exa Lite overall** for the assumed use case of economical, low-latency search with up to 10 results: its documented price is **$4 per 1,000 searches**, and its vendor-estimated cached-content latency is **approximately 200 ms** ([Exa pricing](https://docs.exa.ai/admin/pricing), [Exa quickstart](https://docs.exa.ai/docs/search/quickstart)). This is a price-and-published-latency recommendation, not a measured search-quality ranking. The supplied evidence does not establish comparable relevance or reliability across providers.

## Comparison

Prices are in USD. Paid request prices exclude free credits; monthly Tavily equivalents assume all prepaid credits are used. Latencies retain their original endpoint, statistic, and evidence type.

| Provider | Paid pricing normalized to $/1,000 | Free allowance | Latency and evidence type |
|---|---|---|---|
| **Tavily** | PAYG: **$8** for basic/fast/ultra-fast; **$16** for advanced. Monthly prepaid equivalents: **$5–$7.50** for one-credit searches; **$10–$15** for advanced, assuming full use ([pricing](https://docs.tavily.com/documentation/api-credits), [search modes](https://docs.tavily.com/documentation/api-reference/endpoint/search)). | **1,000 credits/month**, no card; one credit per basic/fast/ultra-fast request, two per advanced request ([credits](https://docs.tavily.com/documentation/api-credits), [search endpoint](https://docs.tavily.com/documentation/api-reference/endpoint/search)). | **1.72 s average**, independent Openbenchmarks result for Basic `POST /search`, `search_depth=basic`; mean pooled across three runs on 100 held-out coding-agent tickets, last run 2026-09-15 ([benchmark](https://openbenchmarks.com/web-search-for-coding-agents/metric/avg-search-time-search-only)). No general numeric latency is published in the supplied official search documentation ([endpoint docs](https://docs.tavily.com/documentation/api-reference/endpoint/search)). |
| **Exa** | Lite **$4**; default Auto and Fast **$7**; Deep-lite and Deep **$12**; Deep-reasoning **$15**. Standard `/search` includes up to 10 results; extras cost **$1 per 1,000 additional results**, a result-based charge rather than a request charge ([pricing](https://docs.exa.ai/admin/pricing)). | **$10 signup credits**, resetting monthly, up to **2,500 Lite searches**, no payment method required ([pricing](https://docs.exa.ai/admin/pricing)). | Vendor approximate cached-content estimates: Lite **~200 ms**, Auto **~1 s**, Deep-lite **~4 s**, Deep **4–15 s**; fresh fetching or schema synthesis may add time ([quickstart](https://docs.exa.ai/docs/search/quickstart)). Independent SandBase reports **0.48 s median** across 90 calls (30 questions × three runs), measured through its gateway on 2026-11-01; the supplied result is not a Lite-specific measurement ([SandBase](https://blog.sandbase.ai/best-web-search-api-for-ai-agents/)). |
| **Brave** | Search API **$5 per 1,000 requests** ([official plans](https://api-dashboard.search.brave.com/app/plans)). | **$5 monthly credits**, equivalent to **1,000 requests** at the posted rate; a credit allowance, not an unlimited tier ([official plans](https://api-dashboard.search.brave.com/app/plans)). | Independent AIMultiple: LLM Context endpoint, 8,192-token configuration, **0.95 s median (p50)** and **1.22 s p95**; study covered 24 configurations, six APIs, 120 English questions, measuring each API call from Ashburn, updated 2026-11-10 ([AIMultiple](https://aimultiple.com/agentic-search)). Independent Openbenchmarks: **523 ms average** for `POST /res/v1/llm/context`, three runs on a 100-ticket coding-agent benchmark ([Openbenchmarks](https://openbenchmarks.com/web-search-for-coding-agents/metric/avg-search-time-search-only)). Vendor claim: **under 500 ms at P90**, with insufficient protocol detail for a controlled comparison ([Brave API](https://brave.com/search/api/)). These context-endpoint measurements do not necessarily describe standard Search API latency. |

## Tavily normalization

Tavily PAYG is **$0.008/credit**. Monthly plans are Project **4,000 credits/$30**, Bootstrap **15,000/$100**, Startup **38,000/$220**, and Growth **100,000/$500** ([official credit pricing](https://docs.tavily.com/documentation/api-credits)). Basic, fast, and ultra-fast consume **one credit/request**; advanced consumes **two** ([official search documentation](https://docs.tavily.com/documentation/api-reference/endpoint/search)).

The normalization is `plan price ÷ included credits × 1,000 × credits per request`. At full utilization, the four plans therefore cost approximately **$7.50, $6.67, $5.79, and $5.00 per 1,000 one-credit searches**; advanced doubles those amounts to **$15.00, $13.33, $11.58, and $10.00** ([plan inputs](https://docs.tavily.com/documentation/api-credits), [request credit consumption](https://docs.tavily.com/documentation/api-reference/endpoint/search)). Unused prepaid credits raise the effective cost per completed search. These equivalents are not separate PAYG offers.

## Decision and methodology caveats

- **Overall: Exa Lite.** Its **$4/1,000** standard search rate and **~200 ms** vendor approximate cached-content estimate support the requested emphasis on price and responsiveness ([pricing](https://docs.exa.ai/admin/pricing), [latency estimates](https://docs.exa.ai/docs/search/quickstart)). This assumes Lite's capabilities and included result count fit the application. Default Auto instead costs **$7/1,000** ([pricing](https://docs.exa.ai/admin/pricing)).
- **Lowest paid unit cost: Exa Lite** among the listed search options at **$4/1,000**, compared with Brave's **$5/1,000** and Tavily's lowest fully utilized prepaid one-credit equivalent of **$5/1,000** ([Exa](https://docs.exa.ai/admin/pricing), [Brave](https://api-dashboard.search.brave.com/app/plans), [Tavily](https://docs.tavily.com/documentation/api-credits)). This compares posted unit rates before free credits; actual bills depend on usage, plan utilization, search mode, and extra results.
- **Lowest published latency number: Exa Lite**, using the vendor's **~200 ms** cached-content estimate ([quickstart](https://docs.exa.ai/docs/search/quickstart)). **There is no defensible cross-provider latency winner** in this evidence. Vendor estimates, medians, means, and tail percentiles are different measures; endpoints, content freshness, configurations, workloads, and measurement locations also differ.

The independent sources strengthen the evidence record without validating Exa Lite's estimate as a comparable measured result. SandBase's **0.48 s Exa median** includes gateway/network effects ([SandBase](https://blog.sandbase.ai/best-web-search-api-for-ai-agents/)). Openbenchmarks measures Tavily Basic and Brave LLM Context in the same coding-agent benchmark, but those endpoints have different output semantics ([Openbenchmarks](https://openbenchmarks.com/web-search-for-coding-agents/metric/avg-search-time-search-only)). AIMultiple's Brave context configuration and percentile measurements come from another protocol ([AIMultiple](https://aimultiple.com/agentic-search)). None establishes an SLA or universal response time.

This recommendation uses only the supplied verified research, with no new API tests or inferred quality claims. Before adopting a provider, test the relevant search mode on the application's own questions and required output, using the same region, concurrency, result count, freshness requirements, and timing boundaries.

## Sources

All sources accessed **2026-11-27**, as recorded in the supplied research.

1. [Tavily official API credit pricing](https://docs.tavily.com/documentation/api-credits)
2. [Tavily official search endpoint documentation](https://docs.tavily.com/documentation/api-reference/endpoint/search)
3. [Openbenchmarks: average search time, search only](https://openbenchmarks.com/web-search-for-coding-agents/metric/avg-search-time-search-only)
4. [Exa official pricing](https://docs.exa.ai/admin/pricing)
5. [Exa official search quickstart](https://docs.exa.ai/docs/search/quickstart)
6. [SandBase: web search APIs for AI agents](https://blog.sandbase.ai/best-web-search-api-for-ai-agents/)
7. [Brave official API dashboard plans](https://api-dashboard.search.brave.com/app/plans)
8. [AIMultiple: agentic search benchmark](https://aimultiple.com/agentic-search)
9. [Brave official Search API page](https://brave.com/search/api/)
