# `@pulsbase/sdk` — Official TypeScript & JavaScript SDK

[![npm version](https://img.shields.io/npm/v/@pulsbase/sdk.svg)](https://www.npmjs.com/package/@pulsbase/sdk)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-blue.svg)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Latency: Target 4ms p50](https://img.shields.io/badge/Latency-Target%204ms%20p50-00C853.svg)](https://pulsbase.com/docs)

The official TypeScript & JavaScript SDK for **Pulsbase**, the autonomous edge database where your data thinks.

Built for zero-config deployment across **Node.js, Next.js 14+, Cloudflare Workers, Deno, and Bun**. Connect directly over low-latency HTTP without connection pooling bottlenecks, heavy TCP drivers, or mandatory region lock-in.

---

## ⚡ Quick Start

### 1. Installation

```bash
npm install @pulsbase/sdk
# or
yarn add @pulsbase/sdk
# or
pnpm add @pulsbase/sdk
```

### 2. Initialize Client

```typescript
import { Pulsbase } from '@pulsbase/sdk';

const db = new Pulsbase({
  apiKey: process.env.PULSBASE_API_KEY!,
  workspaceId: 'ws_01hz_production',
  // Optional: Pin primary write disk to specific Regional Data Residency border
  // Options: 'global' (default), 'eu', 'us-east', 'us-west', 'apac'
  jurisdiction: 'global',
});
```

### 3. Insert & Automatic Semantic Derivation

When you insert text or structured JSON, Pulsbase automatically evaluates AI virtual columns and derives vector embeddings in background edge workers—without slowing down your primary HTTP transaction:

```typescript
// Insert product row with automatic vector indexing
await db.execute(
  'INSERT INTO products (id, name, description, price) VALUES (?, ?, ?, ?)',
  ['prod_101', 'Pro Studio Headset', 'Acoustic noise-canceling headphones for creative engineers.', 249.99]
);
```

### 4. Hybrid Semantic & Vector Search in Standard SQL

Perform vector similarity matching (`vector_query`) alongside traditional SQL filtering cleanly in one round-trip:

```typescript
// Search by natural language meaning + price boundary
const results = await db.query<{ id: string; name: string; score: number }>(`
  SELECT id, name, vector_score(embedding, vector_query('creative sound gear under $300')) as score
  FROM products
  WHERE price <= 300
  ORDER BY score DESC
  LIMIT 5
`);

console.log(results.rows);
```

### 5. Ask Your Data in Plain English (AI Co-Pilot)

Let Pulsbase's native SQL derivation engine translate conversational questions into parameterized, type-safe SQL queries instantly:

```typescript
const answer = await db.ask('How many products do we currently have priced under $100?');
console.log(answer.sql);    // "SELECT COUNT(*) as count FROM products WHERE price < 100"
console.log(answer.result); // { count: 14 }
```

---

## 🌳 Copy-on-Write Cluster Branching (CI/CD & Testing)

Never risk polluting your live primary database during pull requests or e2e test runs. Pulsbase enables instant **Copy-on-Write Cluster Branching** (`pb_...`) directly from the SDK:

```typescript
// Clone your entire production database replica (up to 100GB) in <200ms
const stagingBranch = await db.branch({
  name: `pr_branch_${process.env.GITHUB_SHA || 'test'}`,
  sourceClusterId: 'pb_production_main',
});

console.log(`Cloned cluster ID: ${stagingBranch.clusterId}`);
// $0.00 storage duplication tax for idle branches until data diverges!

// Run safe migrations and e2e integration tests against stagingBranch...
await stagingBranch.execute('UPDATE products SET price = price * 0.9');

// Tear down instantly when finished
await stagingBranch.destroy();
```

---

## 🤖 Model Context Protocol (`@pulsbase/mcp-server`) Integration

Equip your AI coding assistants (**Cursor, Windsurf, Claude Code**) with live edge inspection superpowers. Install the official MCP server package:

```bash
npm install -g @pulsbase/mcp-server
```

Add to your `claude_desktop_config.json` or `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "pulsbase": {
      "command": "npx",
      "args": ["-y", "@pulsbase/mcp-server"],
      "env": {
        "PULSBASE_API_KEY": "sk_live_your_token"
      }
    }
  }
}
```
Once attached, your AI assistant can run `list_clusters`, execute schema checks, and verify query timing safely directly from your IDE!

---

## 🩺 Autonomous Edge Query Self-Healing

If an application query encounters a syntax error or missing column during execution, Pulsbase can automatically diagnose and heal the SQL syntax in real time before returning to the client:

```typescript
const response = await db.execute({
  sql: 'SELCT name, price FROM productz WHERE price < 50', // Typo in SELECT and table name
  autoHeal: true, // Enables Autonomous Edge Query Self-Healing (`healed_by_ai: true`)
});

if (response.meta.healedByAi) {
  console.warn(`Original SQL healed by edge AI: ${response.meta.healedSql}`);
}
```

---

## 💎 Transparent Developer Pricing

We believe in honest, predictable developer pricing with zero surprises:

- **Hobby Plan ($0 / forever)**: 5 databases, 500MB storage, full semantic vector search, target 4ms p50 global read replicas, and 10 natural-language queries/day.
- **Pro Plan ($9 / month)**: 25 databases, 10GB storage, dedicated anycast routing, and high-concurrency background AI columns.
- **Business Plan ($29 / month)**: 200 databases, 100GB cluster storage, unlimited copy-on-write branching, 30-day point-in-time time travel, and full query self-healing.

👉 [Compare all tiers & start free at pulsbase.com/pricing](https://pulsbase.com/pricing)

---

## 🤝 Contributing & Community

We actively welcome developer contributions, feedback, and discussion!

- 📖 **Documentation**: [pulsbase.com/docs](https://pulsbase.com/docs)
- 💬 **Discussions**: [Join the Pulsbase GitHub Community](https://github.com/orgs/pulsbase/discussions)
- 🔒 **Security Policy**: See our [`SECURITY.md`](https://github.com/pulsbase/.github/blob/main/SECURITY.md)

---

## 📜 License

Licensed under the **MIT License**. See [`LICENSE`](./LICENSE) for full details.
