***REMOVED*** SupaDex Public Landing & Visualizer Architecture (`/landing`)

***REMOVED******REMOVED*** 1. Executive Summary
The **SupaDex Landing Portal** is the institutional public entryway, interactive protocol visualizer, and developer documentation hub for the SupaDex AMM. It demonstrates the technical superiority over Uniswap V4 through interactive simulations of dynamic LVR capture, anti-JIT liquidity vesting, and the multi-curve engine.

---

***REMOVED******REMOVED*** 2. Directory Structure & Module Breakdown

```
landing/src/
├── assets/                  ***REMOVED*** High-definition vector graphics, technical diagrams
├── components/
│   ├── ui/                  ***REMOVED*** Shared Apple-minimalist UI Primitives (Button, Modal, Card, etc.)
│   ├── visualizers/         ***REMOVED*** Interactive Protocol Demonstrators
│   │   ├── LVRSimulator/    ***REMOVED*** Live CEX-DEX arbitrage vs. Dynamic Spread simulation
│   │   ├── MultiCurveCanvas/***REMOVED*** Interactive SVG/Canvas for CLAMM vs BinAMM vs StableSwap
│   │   ├── ComparisonTable/ ***REMOVED*** Uniswap V4 vs SupaDex architectural matrix
│   │   └── MetricsBanner/   ***REMOVED*** Real-time TVL, Volume, LVR Retained statistics
│   ├── sections/            ***REMOVED*** Page Sections
│   │   ├── Hero/            ***REMOVED*** Apple-style typography headline & interactive AMM ribbon
│   │   ├── ProblemSolution/ ***REMOVED*** In-depth flaw breakdown of legacy AMMs
│   │   ├── EngineMatrix/    ***REMOVED*** Multi-curve explanation & bin zero-slippage demo
│   │   ├── AntiMEV/         ***REMOVED*** LVR Shield & Anti-JIT fee vesting explanation
│   │   ├── Developers/      ***REMOVED*** Hybrid Plugin SDK code preview & hook architecture
│   │   └── Community/       ***REMOVED*** Ecosystem links, audit reports & documentation
│   └── layout/              ***REMOVED*** Landing Navbar, Footer, Sticky CTA
├── config/                  ***REMOVED*** App configuration, public RPCs, doc links
├── constants/               ***REMOVED*** Protocol benchmarks, comparative data sets
├── context/                 ***REMOVED*** ThemeContext, AnimationContext
├── hooks/
│   ├── useTheme.ts          ***REMOVED*** Dark / Light theme controller
│   ├── useProtocolStats.ts  ***REMOVED*** Live on-chain metrics aggregator
│   └── useScrollSpy.ts      ***REMOVED*** Active navigation section tracker
├── pages/                   ***REMOVED*** Lazy-Loaded Landing Routes
│   ├── Home/                ***REMOVED*** Main Landing Page
│   ├── Compare/             ***REMOVED*** Deep technical comparison (Uniswap V4 vs SupaDex)
│   ├── Simulator/           ***REMOVED*** Full-screen LVR & Arbitrage interactive sandbox
│   └── Docs/                ***REMOVED*** Hook developer quickstart & contract references
├── providers/               ***REMOVED*** Theme & Query Providers
├── routes/                  ***REMOVED*** Route definitions
├── types/                   ***REMOVED*** TypeScript interfaces
└── utils/                   ***REMOVED*** Math calculations, canvas physics, formatters
```
