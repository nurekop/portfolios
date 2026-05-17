# Projects

## Internal Project: Hadona Dashboard - Google Ads Account Rental System
This internal project is a full-stack operational dashboard designed to manage Google Ads account rental workflows end-to-end. It centralizes account management, payment/top-up processing, approval flow, and reporting for internal teams.

**Tech Stack:**
- Next.js (App Router) and React for the web application architecture.
- TypeScript for type-safe frontend and backend logic.
- Tailwind CSS and HeroUI for the user interface.
- API Routes (Next.js) for backend endpoints and business logic.
- Supabase/PostgreSQL for data storage and operational data handling.
- Vitest and ESLint for testing and code quality.

**Key Features Included:**
- Role-based dashboards for admin, agent, and client users.
- Account and client management modules.
- Top-up request workflow with transfer-proof image upload.
- Payment validation and approval/rejection flow.
- Status tracking across stages (need approval, suspended, done, etc.).
- Reporting pages for operational monitoring.
- Automation support for selected operational flows (including scheduled/background handling where needed).
- Status: Done.

## Internal Project: Trading AI - Real-Time Market Insights with AI Analysis
Trading AI is a real-time market dashboard built to track crypto and stock price action, then generate AI-powered market insights.

**Tech Stack:**
- Next.js 16 with App Router for full-stack web development
- TypeScript 5 (strict mode) for safer, maintainable code
- Tailwind CSS 4 for fast, consistent UI styling
- lightweight-charts 5 for responsive financial chart rendering
- TradingView WebSocket data via @mathieuc/tradingview for live and historical OHLCV market data
- AI integrations with OpenAI, Anthropic, and Ollama for flexible analysis providers
- pnpm for fast and reliable package management

**Key Features Included:**
- Real-time trading charts for Bitcoin and stock symbols
- Multiple timeframe support for short-term and long-term market views
- Server API route that fetches and normalizes TradingView chart data
- AI market analysis endpoint that supports multiple providers
- Provider switching through request headers or query params
- Structured analysis cards that present trend direction, key levels, and context in a readable format
- Clean, modular architecture with shared types and separated UI/API responsibilities