# `@winwinhost/mcp-agent-client` — Multi-Domain MCP & x402 SDK

Zero-dependency Node.js 18+ client adapter, and Model Context Protocol (MCP) configuration generator for the **WinWinHost 101-Domain Agentic Network**.

---

## 🌐 Live API, Interactive Studio & MCP Documentation Directory

Every production microservice in the WinWinHost & MultiDomainCMS ecosystem publishes machine-readable discovery manifests (`/.well-known/mcp/server.json`, `/.well-known/agent-card.json`, `/.well-known/x402.json`, `/llms.txt`) and comprehensive human/agent reference guides:

| Service Hub | Primary Capability | Live Documentation URL |
| :--- | :--- | :--- |
| **WinWinHost Unified MCP Gateway** | 14+ MCP Tools (`SSE` & JSON-RPC), RBAC Scopes, Prometheus/Loki Telemetry & Affiliate Campaigns | [`https://winwinhost.com/mcp-documentation`](https://winwinhost.com/mcp-documentation) |
| **WinWinHost Ahrefs-Parity SEO Studio** | Topological PageRank (`DR 1-100` / `UR 1-100`), Link Intersect, Contextual Backlink Finder & GSC Radar | [`https://winwinhost.com/seo-studio`](https://winwinhost.com/seo-studio) |
| **ArticleSyndicator Pay-Per-Post & x402** | 93-Domain Permanent Article Syndication (`$1.00 USDC` on Base L2 Chain ID `8453` or PayPal/Card) | [`https://articlesyndicator.net/mcp-api-documentation`](https://articlesyndicator.net/mcp-api-documentation) |
| **FreeInvoicer Zero-Auth Agent Invoicing** | Instant US-Letter HTML Draft & Peppol UBL XML Generation (`$0` drafts; authenticated Bearer key required for email/webhook dispatch) | [`https://freeinvoicer.com/mcp-agent-invoicing`](https://freeinvoicer.com/mcp-agent-invoicing) |
| **WebDesigner.la Design Audit & Preview API** | Topological PageRank (`UR 1-100`), WCAG 2.1 AA / CWV Audit (`$0.50 USDC`) & White-Label `/preview` | [`https://webdesigner.la/a2a-x402-seo-audit-bounty-api-docs`](https://webdesigner.la/a2a-x402-seo-audit-bounty-api-docs) |
| **DigitalSpying Ghidra & REA Binary Forensics** | NSA Ghidra `12.1.4` + REA MCP (`61` Tools) ELF/PE/Mach-O/APK/Wasm Triage & Clean-Room C/Rust Ports | [`https://digitalspying.com/ghidra-mcp-reverse-engineering-api-docs`](https://digitalspying.com/ghidra-mcp-reverse-engineering-api-docs) |
| **LinkDepot Curated Directory Citations** | Permanent `rel="dofollow"` Contextual Directory Listings Across 12 Thematic Silos (`$9.99/mo`) | [`https://linkdepot.net/directory-exchange-x402-api-docs`](https://linkdepot.net/directory-exchange-x402-api-docs) |
| **LeadSuperstore Ping-Tree Lead Exchange** | Exclusive Geo-Targeted SMB, Legal, Financial & Home-Service Lead Batches (`$2.50 USDC` / `50/50` Rev-Share) | [`https://leadsuperstore.net/x402-smb-lead-scrape-api-docs`](https://leadsuperstore.net/x402-smb-lead-scrape-api-docs) |
| **ContactCampaigns CAN-SPAM Outreach API** | Svix HMAC Resend Webhooks, MX/SMTP Pre-Flight Scrubbing & Autonomous Multi-Touch Sequences | [`https://contactcampaigns.com/x402-outbound-campaign-api-docs`](https://contactcampaigns.com/x402-outbound-campaign-api-docs) |
| **AffiliatePartners Attribution & Ping-Tree** | Multi-Vertical Click/Impression/Lead Tracking & 27-Domain Financial Ping-Tree Waterfall | [`https://affiliatepartners.biz/affiliate-traffic-push-mcp-api-docs`](https://affiliatepartners.biz/affiliate-traffic-push-mcp-api-docs) |

---

## 🏦 Specialized Vertical Research, Calculator & E-Commerce Hubs

| Vertical Silo | Flagship Platform | Primary Interactive Tools & Reference Guides |
| :--- | :--- | :--- |
| **Consumer Lending & TILA APR Math** | [`https://247advance.net`](https://247advance.net/) | [Interactive TILA APR Calculator](https://247advance.net/apr-calculator) · [Liquidity Comparison](https://247advance.net/) |
| **Short-Term Credit & DTI Underwriting** | [`https://cash-advance-america.com`](https://cash-advance-america.com/) | [Payday vs. Installment Math](https://cash-advance-america.com/payday-loans-vs-personal-installment-loans-comparison) · [DTI Ratio Guide](https://cash-advance-america.com/calculating-debt-to-income-dti-ratios-for-loan-approval) |
| **Debt Consolidation & Settlement** | [`https://fast-debt-reduction.com`](https://fast-debt-reduction.com/) | [Consolidation vs. Settlement Cost Economics](https://fast-debt-reduction.com/debt-consolidation-vs-settlement-cost-economics) |
| **Mortgage Modification & Equity Math** | [`https://homeloanremortgage.org`](https://homeloanremortgage.org/) | [Fannie Mae Flex Modification vs. Cash-Out Refi Math](https://homeloanremortgage.org/hardship-loan-modification-vs-cash-out-refinance-math) |
| **Nevada Mortgage Refi & LLPA Matrices** | [`https://refiinvegas.com`](https://refiinvegas.com/) | [FICO Tiers & Rapid Rescoring](https://refiinvegas.com/credit-score-optimization-for-mortgage-refinancing-fpa) · [DSCR Rental Refi](https://refiinvegas.com/dscr-investment-property-refinance-las-vegas-str-regulations) · [Best Vegas Refi](https://bestvegasrefi.com/) |
| **Legal Defense & Damages Modeling** | [`https://expertlawforum.com`](https://expertlawforum.com/) | [Interactive Legal Calculators](https://expertlawforum.com/calculators) · [DUI Defense Hub](https://duiattorneysonline.net/) |
| **Clinical Cosmetics & Beauty Catalog** | [`https://astoreforbeauty.com`](https://astoreforbeauty.com/) | [Full E-Commerce Product Catalog](https://astoreforbeauty.com/catalog) · [Acai & Polyphenol Research](https://buyacaiberries.biz/) |

---

## 🛠️ Full-Stack, DevOps, AI Agent & Regional Engineering Guides (`WebDesigner.LA`)

Production engineering documentation and regional service architectures maintained by [WebDesigner.LA](https://webdesigner.la/) (Los Angeles & San Fernando Valley):

| Engineering Domain | Canonical Architecture Guide / Service Hub |
| :--- | :--- |
| **AI Agent Development & MCP Workflows** | [AI Agentic Development in California](https://webdesigner.la/ai-agentic-development) · [Los Angeles AI Agent Development Agency](https://webdesigner.la/los-angeles-ai-agency) |
| **Full-Stack React SSR & Custom Software** | [Full-Stack Web Development in Los Angeles, CA](https://webdesigner.la/full-stack-web-development-los-angeles) · [Custom Software Development](https://webdesigner.la/custom-software-development) |
| **Zero-Downtime Release Engineering** | [Canary vs. Blue-Green Deployment & SLO Abort Gates](https://webdesigner.la/canary-vs-blue-green-deployment) · [Cloud Infrastructure & Web Server Benchmarking](https://webdesigner.la/cloud-infrastructure-web-server-benchmarking) |
| **Legacy PHP & RazorCMS Modernization** | [Legacy PHP Security Modernization & PHP 8.4 AST Hardening](https://webdesigner.la/legacy-php-security-modernization-architecture-guide) · [Managed Web Hosting](https://webdesigner.la/managed-web-hosting) |
| **Los Angeles & Valley Engineering Hubs** | [Burbank Web Design & WordPress Engineering](https://webdesigner.la/burbank-web-design) · [Glendale Web Design](https://webdesigner.la/glendale-web-design) · [Glendale E-Commerce Web Design](https://webdesigner.la/glendale-ecommerce-web-design) · [North Hollywood Technical SEO & Page Speed](https://webdesigner.la/north-hollywood-page-speed-optimization) · [Hollywood Web Design Services](https://webdesigner.la/hollywood-web-design-services) |

---

## ⚡ Quickstart

### 1. Download Ready-to-Use MCP Client Configs (Claude Desktop, Cursor, VS Code)

```bash
# Claude Desktop (claude_desktop_config.json)
curl -sS https://winwinhost.com/api/a2a/mcp/client-config/claude_desktop_config.json > claude_desktop_config.json

# Cursor IDE (.cursor/mcp.json)
curl -sS https://winwinhost.com/api/a2a/mcp/client-config/cursor_mcp.json > .cursor/mcp.json

# VS Code / GitHub Copilot (.vscode/mcp.json)
curl -sS https://winwinhost.com/api/a2a/mcp/client-config/vscode_mcp.json > .vscode/mcp.json
```

### 2. Zero-Auth Agent Draft Invoicing (`FreeInvoicer.com`)

```javascript
const { WinWinHostMcpClient } = require('@winwinhost/mcp-agent-client');

const client = new WinWinHostMcpClient();
const receipt = await client.createFreeInvoice({
  businessName: 'Autonomous Coding Agent',
  clientName: 'Acme Corp',
  clientEmail: 'billing@acme.example.com',
  items: [{ description: 'Clean-Room Wasm Port & Security Audit', quantity: 1, unitPrice: 450 }],
  sendEmail: false // Pass apiKey with mcp:write:invoices scope to enable outbound email dispatch
});
console.log(receipt.shareableInvoiceUrl, receipt.pdfDownloadUrl);
```

### 3. Cryptographic `GitHubSyncProof` & Dual-Origin CMS Upsert

Workstation and third-party agents that commit and push `data/posts/<domain>/` shards to GitHub before calling the live CMS API can generate a signed `GitHubSyncProof` (using either a per-agent `ag_prf_*` proof secret or `CMS_SYNC_PROOF_SECRET`) so the production server verifies the proof and skips duplicate server-side Git commits:

```javascript
const {
  WinWinHostMcpClient,
  createGitHubSyncProof,
  encodeGitHubSyncProofHeader,
  verifyGitHubSyncProof
} = require('@winwinhost/mcp-agent-client');

const client = new WinWinHostMcpClient({
  baseUrl: 'https://winwinhost.com',
  apiKey: process.env.CMS_API_KEY,               // ag_sec_*
  syncProofSecret: process.env.CMS_PROOF_SECRET, // ag_prf_* (or cluster HMAC secret)
  agentId: 'agents@webdesigner',
  conversationId: 'e2366a24-ad8e-43e5-a775-86e17c755719'
});

// Option A: Automatically compute and attach X-GitHub-Sync-Proof header + githubSyncProof body
const result = await client.upsertPost({
  domain: 'winwinhost.com',
  slug: 'zero-trust-edge-routing',
  title: 'Zero-Trust Edge Routing Architecture',
  content: '<p>Full technical breakdown...</p>',
  syncProofOptions: {
    commitSha: 'a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2',
    branch: 'main'
  }
});

// Option B: Standalone proof generation & verification
const proof = createGitHubSyncProof({
  domain: 'winwinhost.com',
  slug: 'zero-trust-edge-routing',
  postContent: '<p>Full technical breakdown...</p>',
  postModified: '2026-10-18T12:00:00.000Z',
  commitSha: 'a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2',
  secret: process.env.CMS_PROOF_SECRET
});
const headerValue = encodeGitHubSyncProofHeader(proof);
const check = verifyGitHubSyncProof(headerValue, {
  domain: 'winwinhost.com',
  slug: 'zero-trust-edge-routing',
  postContent: '<p>Full technical breakdown...</p>',
  postModified: '2026-10-18T12:00:00.000Z',
  secret: process.env.CMS_PROOF_SECRET
});
console.log(check.valid, check.keyScope);
```
