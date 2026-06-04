# Customer Success AI Acceleration Playbook

A practical reference of AI-powered workflows across the full post-sale lifecycle, from onboarding through health scoring, expansion, business reviews, and renewal management. Every metric ties to revenue. Built to retain and grow revenue, while increasing productivity. 

## What This Is

An interactive table mapping 10 customer success workflows to specific AI solutions, tool stacks, and success metrics. Each workflow is categorized by post-sale stage (Onboarding, Health & Retention, Expansion, Business Reviews, Renewal & Advocacy) and can be filtered in the live page.

## Live Site

👉 [View the live playbook](https://ai-acceleration-customersuccess.netlify.app/)

## Workflows Covered

- **Onboarding** - Adaptive onboarding plan generation, stall detection with automated unblock recommendations
- **Health & Retention** - Predictive health scoring using usage trajectory (not snapshots), support ticket pattern analysis feeding into account health
- **Expansion** - Usage-based expansion signal detection with talk tracks, product-usage-to-business-value translation for executive conversations
- **Business Reviews** - Automated QBR brief generation, post-QBR action plan creation with task tracking and closed-loop follow-up
- **Renewal & Advocacy** - 180-day renewal risk radar with save plans, advocacy pipeline builder matching happy customers to the right ask

## Tool Stack Architecture

Each workflow uses a consistent four-layer stack:

| Layer | Role | Examples |
|-------|------|----------|
| **Brain** | AI reasoning | Claude API |
| **Interface** | Where output lands | Slack, Notion, Google Slides, CRM |
| **Connector** | Automation glue | Zapier |
| **Data** | Input source | Product analytics, Zendesk, NPS, billing data |
