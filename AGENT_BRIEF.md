# Build brief — Unified Merchant Command Center

You are building the Unified Merchant Command Center for Shopify, an AI orchestrator for a merchant's store. Work in the Google Cloud project we use for this, on the Shopify development store, in Python on Google's Agent Development Kit. Keep every secret (Shopify admin token, API keys) in GCP Secret Manager, never in code.

The merchant runs about 17 Shopify apps, updates prices and product data by hand across Amazon, Walmart, eBay, the website and social channels, and checks marketplace orders manually. The orchestrator sits above all of that: given a job, it picks the right agent to run it.

Build in this order.

1. **Orchestrator core.** One entry point that takes a task ("update this product on the website", "propose prices for these SKUs", "draft and schedule a post") and routes it to a specialist agent. Log every decision, tool call and result to BigQuery.

2. **Website product update.** Given a product change, publish the update to the Shopify storefront and report what changed. This is the first milestone we have to prove end to end.

3. **Pricing, with a human in the loop.** Store the merchant's pricing rules per marketplace in a reference database, because each channel has its own threshold based on competitors there. The pricing agent reads those rules, proposes a price per marketplace, and writes the proposal for review. It must never publish a price on its own: it waits for the merchant's approval, then executes, then logs what was approved.

4. **Social posting.** Given a product or a trend, research keywords and competitors, draft the post in the brand voice, generate the image or video asset, and schedule it. LinkedIn, X, YouTube and Instagram. Meta ads are out of scope for this merchant.

5. **Marketplace order consolidation.** Pull Amazon, Walmart and eBay orders into one view with channel-specific pricing.

## Rules

- Any conflict between two sources (stock, refund, price) stops the agent and asks the merchant, never silently picks one.
- Every action that touches the storefront, prices or money needs approval first.
- Write tests for the routing and the approval gate.
- Report back what is working, what is blocked, and what you need.
