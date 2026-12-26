# StingyMouse Platform Overview

**StingyMouse** ([stingymouse.com](https://stingymouse.com)) helps smart shoppers evaluate whether a deal is genuinely worth buying by combining community-curated deals, automated price tracking with screenshot verification, historical pricing trends, savings programs, and customizable price-drop alerts.

## Key Features

- **Deal & Automated Price Tracking** — Community-posted deals alongside scheduled price snapshots that include price, shipping, incentives, condition (`New`, `Refurbished`, `Reconditioned`, `Used`), verified screenshots, and expiration voting.
- **Historical Price & Valuation Charts** — Interactive ECharts visualizations comparing current deals against historical lows, logarithmic price regression trends, and macro CPI context.
- **Watchlists & Price Alerts** — Follow items, deals, brands, and stores, and configure exact, dollar-drop, or percentage-drop notifications.
- **Savings Programs** — Track store and brand membership/savings programs and benefits alongside deals.
- **Community Discussions & Ratings** — Threaded comments, multi-emoji reactions, star ratings, and experience tags across deals, items, brands, stores, and events.
- **Bilingual Support** — Full English (`en`) and Traditional Chinese (`zh-Hant`) localization.

## Public Frontend Stack (`stingy-mouse-nextjs`)

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router, Turbopack), React 19, TypeScript 5 |
| UI & Styling | Ant Design 6, Tailwind CSS 4, Font Awesome |
| Charts | Apache ECharts 6 |
| Auth | Firebase Authentication |
| Deployment | Cloudflare Workers via OpenNext & GitHub Actions |
| Testing | Vitest 4 + Testing Library |

## Related Links

- [Organization Profile](https://github.com/stingymouse)
- [Frontend Repository](https://github.com/stingymouse/stingy-mouse-nextjs)
- [Deployments Log](Deployments)
- [Cloudflare Deployments Guide](Cloudflare-Deployments)
