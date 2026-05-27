<p align="center">
  <img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Express.js-4.x-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Tests-100%2B-22c55e?style=for-the-badge" />
</p>

<h1 align="center">🛡️ SSRF Shield</h1>

<p align="center">
  <strong>A full-stack SSRF defense simulation platform with a 13-layer security pipeline,<br/>AI-powered analysis, ML threat classification, and real-time attack visualization.</strong>
</p>

<p align="center">
  <a href="https://ssrf-defense-platform.onrender.com/" target="_blank">🌐 Live Demo</a> •
  <a href="#-features">Features</a> •
  <a href="#%EF%B8%8F-architecture">Architecture</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-npm-package">NPM Package</a> •
  <a href="#-the-13-layer-defense-pipeline">Defense Pipeline</a> •
  <a href="#-tech-stack">Tech Stack</a>
</p>

---

## 🌐 Live Demo

The platform is fully deployed and available to test online:
👉 **[SSRF Defense & Simulation Platform (Live on Render)](https://ssrf-defense-platform.onrender.com/)**

---

## 🧠 What Is This?

**SSRF (Server-Side Request Forgery)** is an OWASP Top 10 vulnerability where attackers trick a server into making requests to internal resources — stealing cloud credentials, scanning private networks, or accessing metadata endpoints like AWS `169.254.169.254`.

**SSRF Shield** is a comprehensive platform that:

1. **Defends** — A publishable npm package (`@shashwath_45/ssrf-shield`) implementing a 13-layer validation pipeline that catches SSRF attacks including DNS rebinding, IPv6 tunneling bypasses, and cloud metadata access
2. **Simulates** — A full-stack web application that lets you run real attack scenarios (vulnerable vs. protected) against fake internal services, complete with DNS rebinding simulation
3. **Analyzes** — AI-powered multi-agent risk analysis (via Groq LLM) and a from-scratch ML classifier (logistic regression with gradient descent) for URL threat scoring
4. **Monitors** — SOC-style live dashboard with real-time event telemetry, webhook alerting, and scan history analytics

> **Built for security engineers, CTF players, and anyone who wants to deeply understand how SSRF attacks work — and how to stop them.**

---

## 🎯 Features

### 🏗️ 13-Layer Defense Pipeline
Every URL passes through 13 sequential defense layers — from URL normalization to response credential scanning. If any layer detects a threat, the request is immediately blocked.

### 🧬 DNS Rebinding Simulation
Full DNS management console with TTL-based IP rotation. Create rebinding records that rotate between public and private IPs, trigger instant DNS changes mid-scan, and watch the defense pipeline catch it in real time.

### ⚔️ Attack Playground
Side-by-side comparison of **Vulnerable** (zero defenses) vs. **Protected** (full pipeline) modes. Watch an SSRF exploit succeed and leak fake AWS credentials, then see the same attack get blocked at the IP Validator layer.

### 🤖 AI-Powered Analysis
- **Multi-Agent Risk Analyzer** — 5 specialized AI agents (Input, Network, Security, Attack Simulator, Strategist) analyze URLs and produce a composite risk score with AI reasoning via Groq LLM
- **Per-Step AI Explanations** — Click any pipeline step to get a contextual, URL-specific explanation of what happened and why

### 📊 ML Threat Classifier
Pure JavaScript logistic regression model trained from scratch with batch gradient descent. Extracts 5 features from URLs (IP usage, internal targeting, suspicious parameters, special characters, length) and outputs a probability score with anomaly detection.

### 📡 Real-Time Monitoring
SOC-style live dashboard polling every 2 seconds. Tracks total requests, blocked attacks, exploit attempts, severity distribution, top threat IPs, and system-wide event telemetry.

### 🔔 Webhook Alerting
Configurable webhook system that dispatches structured alerts on security events. Includes a built-in test receiver for development.

### 💾 Scan History & Analytics
Persistent scan history stored in SQLite (via sql.js WASM — zero native dependencies). Aggregated stats: block rate, scans per day, most-triggered defense layers.

---

## 🏛️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT  (React + Vite)                  │
│                                                             │
│  Landing ─→ Dashboard ─→ DNS Resolver ─→ Attack Demo       │
│          ─→ Risk Analyzer ─→ ML Analyzer ─→ Live Monitor   │
│          ─→ Webhook Settings                                │
│                                                             │
│  • Real-time SSE pipeline streaming                         │
│  • Animated SVG defense pipeline visualization              │
│  • Framer Motion page transitions                           │
│  • Cybersecurity-themed dark UI                             │
└──────────────────────┬──────────────────────────────────────┘
                       │  HTTP / SSE (Vite proxy :5173 → :4000)
┌──────────────────────▼──────────────────────────────────────┐
│                     SERVER  (Express.js)                     │
│                                                             │
│  10 API Route Modules:                                      │
│  ├── /api/scan           SSE pipeline streaming             │
│  ├── /api/attack-demo    Vulnerable vs Protected sim        │
│  ├── /api/analyze-risk   5-agent AI risk analysis           │
│  ├── /api/ml-analyze     ML threat classification           │
│  ├── /api/explain-step   Per-step AI explanation (Groq)     │
│  ├── /api/dns-*          DNS record CRUD + resolution       │
│  ├── /api/webhook-*      Alert configuration + dispatch     │
│  ├── /api/events         Centralized event telemetry        │
│  ├── /api/scans/*        History + analytics (SQLite)       │
│  └── /latest/meta-data/  Fake AWS metadata endpoint         │
│                                                             │
│  Engines:                                                   │
│  ├── dnsStore     DNS simulation (static/rebinding/redirect)│
│  ├── eventStore   Centralized event bus (12 event types)    │
│  └── pipeline     SSRFShield integration + custom DNS       │
└──────────────────────┬──────────────────────────────────────┘
                        │  require('@shashwath_45/ssrf-shield')
┌──────────────────────▼──────────────────────────────────────┐
│        @shashwath_45/ssrf-shield  (npm package)             │
│                                                             │
│  13-Layer Async Defense Pipeline                            │
│  ├── Audit & Alert          (observe + log)                 │
│  ├── URL Normalizer         (canonicalize)                  │
│  ├── Protocol + Port        (block file://, port 6379)      │
│  ├── DNS Resolver           (real dns.promises)             │
│  ├── IP Validator v4+v6     (9 IPv6 bypass types!)          │
│  ├── Allowlist Checker      (domain whitelist)              │
│  ├── IP Locking             (pin resolved IP)              │
│  ├── Redirect Revalidation  (re-check after 302)           │
│  ├── Metadata Limiter       (strip dangerous headers)      │
│  ├── Egress Firewall        (final IP check)               │
│  ├── Secure Fetch Engine    (execute request)              │
│  ├── Timeout & Size         (DoS protection)               │
│  └── Response Inspector     (credential leak detection)    │
│                                                             │
│  Zero runtime dependencies • 100+ test cases               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites
- **Node.js ≥ 18**
- **npm** (comes with Node.js)
- **Groq API Key** *(optional — for AI explanations)*

### 1. Clone the Repository

```bash
git clone https://github.com/Shashwath800/ssrf.git
cd ssrf
```

### 2. Start the Server

```bash
cd server
npm install
```

Create a `.env` file (optional, for AI features):
```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.1-8b-instant
```

```bash
node index.js
# 🛡️ SSRF Simulation Server running on http://localhost:4000
```

### 3. Start the Client

```bash
cd client
npm install
npm run dev
# → http://localhost:5173
```

### 4. Train the ML Model (Optional)

```bash
cd server
node train.js
# → Saves trained weights to data/ml_weights.json
```

---

## 📦 NPM Package

The core defense engine is published as a standalone npm package with **zero runtime dependencies**.

```bash
npm install @shashwath_45/ssrf-shield
```

```javascript
const SSRFShield = require('@shashwath_45/ssrf-shield');

const shield = new SSRFShield();

// Scan a URL through all 13 defense layers
const result = await shield.scan('http://169.254.169.254/latest/meta-data/');

console.log(result.status);  // "BLOCKED"
console.log(result.steps);   // Array of 13 step results
console.log(result.logs);    // Timestamped audit trail
```

### Constructor Options

```javascript
const shield = new SSRFShield({
  dnsMode: 'SAFE',              // 'SAFE' or 'ATTACK' (simulate DNS rebinding)
  allowlist: ['api.example.com'], // Domain whitelist (null = permissive)
  inspectResponses: true,        // Scan responses for leaked credentials
  timeoutMs: 5000,               // Request timeout
  maxBodyBytes: 1048576,         // Max response size (1MB)
  customDnsResolver: null,       // Inject your own DNS resolver
});
```

> **[Full API documentation →](./ssrf-shield/README.md)**

---

## 🔬 The 13-Layer Defense Pipeline

| # | Layer | What It Does | What It Catches |
|:-:|-------|-------------|-----------------|
| 1 | **Audit & Alert** | Logs all requests, detects burst patterns | Repeated probing, reconnaissance |
| 2 | **URL Normalizer** | Canonicalizes URL, decodes encoding tricks | Malformed URLs, encoding bypasses |
| 3 | **Protocol + Port** | Allows only HTTP/HTTPS on 80/443 | `file://`, `gopher://`, Redis (6379), SSH (22) |
| 4 | **DNS Resolver** | Resolves hostname via `dns.promises` | Non-existent domains, DNS failures |
| 5 | **IP Validator** | Blocks private/reserved IPs (v4 + v6) | `127.0.0.1`, `::1`, 6to4, NAT64, `169.254.x.x` |
| 6 | **Allowlist Checker** | Verifies domain is approved | Unauthorized external domains |
| 7 | **IP Locking** | Pins resolved IP for request lifetime | TOCTOU races, DNS rebinding |
| 8 | **Redirect Revalidation** | Re-validates after HTTP 302 redirects | Redirect-based SSRF (`302 → internal`) |
| 9 | **Metadata Limiter** | Strips sensitive outbound headers | `X-Forwarded-For`, `Referer` leaking |
| 10 | **Egress Firewall** | Final network-level IP check | Last-resort catch for rebound IPs |
| 11 | **Fetch Engine** | Executes the HTTP request | — |
| 12 | **Timeout & Size** | Hard limits on time and body size | Slow-loris, memory exhaustion |
| 13 | **Response Inspector** | Scans response for leaked secrets | AWS keys (`AKIA...`), bearer tokens, private IPs |

---

## 🌐 IPv6 Bypass Coverage

Most SSRF libraries only check IPv4. `ssrf-shield` catches **9 different IPv6 bypass techniques**:

| Technique | Example | Detected? |
|-----------|---------|:---------:|
| Compressed loopback | `::1` | ✅ |
| Full-form loopback | `0:0:0:0:0:0:0:1` | ✅ |
| IPv4-mapped | `::ffff:127.0.0.1` | ✅ |
| Link-local | `fe80::1` | ✅ |
| Unique local | `fc00::1`, `fd00::1` | ✅ |
| 6to4 wrapping 127.x | `2002:7f00::1` | ✅ |
| 6to4 wrapping 169.254.x | `2002:a9fe::1` | ✅ |
| 6to4 wrapping 10.x | `2002:0a00::1` | ✅ |
| NAT64 | `64:ff9b::127.0.0.1` | ✅ |

---

## 🧬 DNS Rebinding Defense

DNS rebinding exploits the time gap between DNS resolution and HTTP request execution:

```
1. Attacker controls evil.com
2. First DNS lookup:   evil.com → 93.184.216.34  (public — passes validation ✅)
3. Attacker changes DNS: evil.com → 169.254.169.254
4. HTTP client re-resolves: evil.com → 169.254.169.254  (AWS metadata! 💀)
```

### How SSRF Shield prevents it:

1. **IP Locking (Layer 7)** — Pins the IP from the first resolution. The HTTP client is forced to connect to this IP.
2. **Late DNS Re-resolution** — Just before the egress firewall, the pipeline re-resolves the domain to simulate the attacker's window.
3. **Egress Firewall (Layer 10)** — Catches the rebound private IP even if the locking layer was bypassed.

### Interactive simulation:
The DNS Resolver page lets you create rebinding records with configurable TTLs and watch the defense pipeline catch the attack in real-time.

---

## 🤖 AI & ML Systems

### Multi-Agent Risk Analyzer

Five specialized agents analyze URLs in sequence:

| Agent | Role |
|-------|------|
| **InputAnalyzer** | Scans URL parameters for SSRF-prone names (`url`, `redirect`, `target`, etc.) |
| **NetworkAgent** | Makes a safe GET request, analyzes response headers (CORS, CSP, redirects) |
| **SecurityAgent** | Cross-references findings, detects dangerous combinations |
| **AttackSimulator** | Generates theoretical payloads (never sent) to estimate exploitability |
| **Strategist** | Aggregates all agent scores, calls Groq LLM for contextual reasoning |

### ML Classifier (From Scratch)

Built without any ML libraries — pure JavaScript implementation of:

- **Feature Extraction** — 5 features: `isIP`, `isInternal`, `suspiciousParams`, `specialChars`, `lengthNorm`
- **Logistic Regression** — Sigmoid activation with trained weights
- **Batch Gradient Descent** — 5000 epochs, learning rate 0.1
- **Anomaly Detection** — Out-of-distribution trait scoring
- **Model Persistence** — Trained weights saved to JSON, loaded at runtime

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 19, React Router v7, Vite, Tailwind CSS, Framer Motion |
| **Backend** | Node.js 18+, Express.js, sql.js (WASM SQLite) |
| **AI/LLM** | Groq Cloud API (Llama 3.1 8B Instant) |
| **ML** | Pure JS logistic regression (no external libraries) |
| **Defense Engine** | `@shashwath_45/ssrf-shield` — zero-dependency npm package |
| **Testing** | Jest (100+ test cases) |
| **Fonts** | Orbitron, JetBrains Mono, Rajdhani (Google Fonts) |

---

## 🧪 Testing

```bash
cd ssrf-shield
npm install
npm test
```

The test suite covers **100+ cases** including:

- ✅ IPv4 private range detection (127.x, 10.x, 172.16-31.x, 192.168.x, 169.254.x)
- ✅ IPv6 bypass techniques (mapped, 6to4, NAT64, link-local, unique local)
- ✅ Protocol blocking (file, gopher, dict, ftp)
- ✅ Port scanning prevention (Redis 6379, MySQL 3306, SSH 22)
- ✅ Unicode/homoglyph bypass attempts
- ✅ Octal, hex, and decimal IP notation
- ✅ URL-encoded dot bypass (`%2e%2e`)
- ✅ Redirect chain overflow
- ✅ Response credential detection (AWS keys, bearer tokens, private keys)
- ✅ DNS rebinding simulation (ATTACK mode)
- ✅ Full pipeline integration tests (PASS and BLOCK flows)

---

## 📁 Project Structure

```
ssrf-shield/
├── client/                          # React frontend (Vite)
│   └── src/
│       ├── pages/
│       │   ├── Dashboard.jsx        # Main scan interface + pipeline viz
│       │   ├── Landing.jsx          # Marketing landing page
│       │   ├── DnsResolver.jsx      # DNS management + rebinding sim
│       │   ├── AttackDemo.jsx       # Vulnerable vs Protected demo
│       │   ├── RiskAnalyzer.jsx     # Multi-agent AI analysis
│       │   ├── MlAnalyzer.jsx       # ML threat classification
│       │   ├── LiveMonitor.jsx      # SOC-style real-time dashboard
│       │   └── WebhookSettings.jsx  # Webhook configuration
│       ├── components/
│       │   ├── PipelineSVG.jsx      # Animated 13-node SVG pipeline
│       │   ├── AttackInput.jsx      # URL input with presets
│       │   ├── LogsPanel.jsx        # Step-by-step log viewer
│       │   └── TogglePanel.jsx      # Settings toggle
│       └── ScanContext.jsx          # Global state (SSE + scan data)
│
├── server/                          # Express.js backend
│   ├── index.js                     # Entry point (10 route modules)
│   ├── db.js                        # SQLite via sql.js (WASM)
│   ├── train.js                     # ML model training script
│   ├── routes/
│   │   ├── scan.js                  # SSE pipeline streaming
│   │   ├── attackDemo.js            # Attack simulation engine
│   │   ├── riskAnalyzer.js          # 5-agent AI system
│   │   ├── mlAnalyzer.js            # ML threat scorer
│   │   ├── groq.js                  # LLM integration (Groq)
│   │   ├── dns.js                   # DNS record management
│   │   ├── fakeAwsMetadata.js       # Simulated cloud metadata
│   │   ├── webhook.js               # Alert dispatch system
│   │   ├── events.js                # Event telemetry API
│   │   └── history.js               # Scan history + stats
│   ├── engine/
│   │   ├── dnsStore.js              # DNS simulation engine
│   │   ├── eventStore.js            # Centralized event bus
│   │   └── pipeline.js              # SSRFShield integration
│   └── controllers/
│       └── scanController.js        # Core scan orchestrator
│
└── ssrf-shield/                     # Standalone npm package
    ├── index.js                     # SSRFShield class (13-layer pipeline)
    ├── package.json                 # Zero runtime dependencies
    ├── lib/
    │   ├── auditLayer.js            # Layer 1: Request logging
    │   ├── urlNormalizer.js          # Layer 2: URL canonicalization
    │   ├── protocolValidator.js      # Layer 3: Protocol + port checking
    │   ├── dnsResolver.js           # Layer 4: Async DNS resolution
    │   ├── ipValidator.js           # Layer 5: IPv4 + IPv6 validation
    │   ├── allowlistChecker.js      # Layer 6: Domain allowlist
    │   ├── ipLocking.js             # Layer 7: TOCTOU prevention
    │   ├── redirectRevalidation.js  # Layer 8: Redirect safety
    │   ├── requestMetadataLimiter.js# Layer 9: Header sanitization
    │   ├── egressFirewall.js        # Layer 10: Network-level firewall
    │   ├── fetchEngine.js           # Layer 11: HTTP execution
    │   ├── timeoutSizeEnforcer.js   # Layer 12: DoS protection
    │   └── responseInspector.js     # Layer 13: Credential leak scan
    └── tests/
        └── ssrf-shield.test.js      # 100+ Jest test cases
```

---

## 🔑 Key API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/scan?url=` | Stream 13-layer pipeline scan via SSE |
| `POST` | `/api/attack-demo` | Run vulnerable/protected attack simulation |
| `POST` | `/api/analyze-risk` | Multi-agent AI risk analysis |
| `POST` | `/api/ml-analyze` | ML threat classification |
| `POST` | `/api/explain-step` | AI explanation for a pipeline step |
| `GET/POST/DELETE` | `/api/dns-record` | DNS record CRUD |
| `POST` | `/api/update-dns-instant` | Instant DNS change (attack sim) |
| `GET/POST` | `/api/webhook-config` | Webhook settings |
| `GET` | `/api/events` | Security event telemetry |
| `GET` | `/api/scans/history` | Paginated scan history |
| `GET` | `/api/scans/stats` | Aggregated analytics |
| `GET` | `/latest/meta-data/` | Fake AWS EC2 metadata |

---

## 🎓 What I Learned Building This

- **Deep understanding of SSRF attack vectors** — from basic private IP targeting to advanced techniques like DNS rebinding, IPv6 tunneling (6to4, NAT64), and redirect chain attacks
- **Building production-grade defense systems** — modular pipeline architecture with pluggable layers, async execution, and configurable hooks
- **IPv6 security** — most SSRF defenses only check IPv4; I implemented full IPv6 normalization and bypass detection covering 9 different tunneling techniques
- **From-scratch ML** — implemented logistic regression with gradient descent in pure JavaScript, including feature engineering, training loop, model persistence, and inference
- **Multi-agent AI architectures** — designed a 5-agent system where each agent specializes in a different analysis domain, with a strategist agent aggregating findings
- **Real-time streaming** — SSE (Server-Sent Events) for step-by-step pipeline visualization without WebSocket complexity
- **DNS internals** — built a complete DNS simulation engine with TTL-based IP rotation, query logging, and instant DNS change capabilities

---

## 📄 License

MIT © SSRF Shield Contributors

---

<p align="center">
  <strong>Built with security in mind. Tested with 100+ edge cases. Zero dependencies in the core engine.</strong>
</p>

<p align="center">
  ⭐ Star this repo if you found it useful!
</p>
