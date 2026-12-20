# secgrep — Product Plan

*Version 1.0 | December 2026*

---

## 1. Vision & Mission

**Vision**: A world where every developer ships secure code, regardless of their security expertise.

**Mission**: Make security scanning as easy as running `npx secgrep` — zero config, plain English, offline-first, and smart enough to teach you while it protects you.

**Tagline**: *"Security for developers who'd rather be building."*

---

## 2. Target Audience

### Primary Persona: The Vibe Coder

**Name**: Alex, 24  
**Role**: Self-taught developer, building a SaaS side project  
**Stack**: Next.js + Supabase, or Python + FastAPI  
**Security knowledge**: Near zero. Knows passwords should be hashed "somehow"  
**Behavior**: Uses Cursor/Copilot to generate 80% of code. Ships fast. Accepts AI output without reviewing it. Has hardcoded API keys in at least one repo.  
**Pain**: Knows security matters but doesn't know where to start. Existing tools are overwhelming.  
**Quote**: *"I know my code probably has security issues, but I don't even know what to Google."*

### Secondary Persona: The Junior Developer

**Name**: Priya, 22  
**Role**: First job at a startup, 6 months in  
**Stack**: Express.js + PostgreSQL, or Django  
**Security knowledge**: Heard of SQL injection in a CS class, never seen it in real code  
**Behavior**: Writes code that works, ships PRs that pass CI. No security review process exists at her company.  
**Pain**: Wants to learn security but training materials are dry and theoretical.  
**Quote**: *"My lead said 'make sure it's secure' but didn't say how."*

### Tertiary Persona: The Indie Hacker

**Name**: Marcus, 32  
**Role**: Solo founder, shipping fast to validate an idea  
**Stack**: Full-stack JS or Python, deploys to Vercel/Railway  
**Security knowledge**: Moderate. Knows the concepts but doesn't have time to audit.  
**Behavior**: Prioritizes speed over everything. Will use a tool only if it takes < 30 seconds to set up.  
**Pain**: Can't afford Snyk. Doesn't have time to configure Semgrep.  
**Quote**: *"I'll deal with security after I get users. ...Right?"*

---

## 3. Problem Statement

### The Security Crisis in AI-Generated Code

The rise of vibe coding — building software primarily through AI code generation with minimal manual review — has created a security crisis:

| Statistic | Source |
|-----------|--------|
| **45%** of AI code generation tasks introduce a known security flaw | Veracode, 2026 |
| **76%** of vibe-coded web apps contain critical/high vulnerabilities | arXiv study, 200 apps, June 2026 |
| **19.7%** of AI-generated code references hallucinated package names | Slopsquatting research |
| CVEs tied to AI tools jumped from **6 → 35** in 3 months | Georgia Tech Vibe Security Radar |

### Why Existing Tools Don't Solve This

1. **Enterprise tools** (Semgrep, Snyk, SonarQube): Require config, accounts, cloud access. Output is jargon-heavy. Built for security teams, not developers.
2. **Open-source CLI tools** (Bandit, Gitleaks): Narrow scope (Python-only, secrets-only). No explanations, no fixes.
3. **Vibe-coding scanners** (VibeEval, CheckYourVibe): URL-based only — can't scan source code. Need a deployed app.
4. **All of them**: 68-78% false positive rates (NIST). No teaching. No conversation. Find bugs and abandon you.

**Nobody is building a beginner-friendly, offline, zero-config CLI source code scanner for JS+Python vibe coders that explains findings in plain English and lets you have a conversation about them.**

---

## 4. Product Positioning

### Category
Developer security tool — CLI-first, AI-augmented source code scanner.

### Positioning Statement
For vibe coders and junior developers who build with JavaScript and Python, **secgrep** is a CLI security scanner that finds vulnerabilities in your code and explains them in plain English, with AI-powered conversations about each finding. Unlike Semgrep, Snyk, or Bandit, secgrep requires zero configuration, works fully offline, and teaches you security while it scans.

### Key Differentiators

| # | Differentiator | Why It Matters |
|---|---------------|----------------|
| 1 | **Interactive AI Chat Per Finding** | No other tool lets you have a conversation about a vulnerability — ask "how would someone exploit this?", "is this really bad?", "fix it for me" |
| 2 | **Plain-English Reports** | No CVE codes, no CWE numbers. Explanations a 15-year-old could understand. |
| 3 | **Security Score (0-100)** | One number that tells you if your app is "fine" or "on fire." Track improvement over time. |
| 4 | **Zero-Config, Offline-First** | `npx secgrep` — no signup, no API key, no internet. Your code never leaves your machine. |
| 5 | **Learn Mode** | Each finding becomes a mini security lesson. Build intuition over time. |
| 6 | **Framework-Aware** | Understands Next.js vs Express vs Django vs FastAPI patterns, not just raw language. |
| 7 | **Three-Tier AI** | Works without AI → better with local AI (Ollama) → best with cloud AI (opt-in). |

---

## 5. Feature List by Priority

### MVP (v1.0) — "It Works"

| Feature | Description |
|---------|-------------|
| Core scanning engine | Regex + AST pattern matching for JS and Python |
| 9 scanner modules | Secrets, SQL injection, XSS, command injection, path traversal, insecure config, weak crypto, auth issues, dependency check |
| Framework detection | Auto-detect Next.js, Express, Django, FastAPI, Flask |
| Framework-specific rules | Different rules per framework |
| Security Score | 0-100 score with category breakdown |
| Terminal report | Colored output with severity indicators and plain-English explanations |
| Fix suggestions | Copy-paste-ready code fixes for each finding |
| JSON output | `--json` flag for CI/CD integration |
| Severity filtering | `--severity high` to show only high+ findings |
| Ignore patterns | `--ignore` for custom exclusions |
| .gitignore respect | Auto-skip node_modules, venv, .git, etc. |
| npx support | `npx secgrep` works out of the box |

### V1.5 — "It's Smart"

| Feature | Description |
|---------|-------------|
| Interactive AI chat | Conversation mode per finding — ask questions, get contextual answers |
| Local AI integration | Auto-detect Ollama, use local models for triage and explanation |
| False positive reduction | AI confidence scoring to filter noise |
| Learn mode | `--learn` flag for educational explanations with "try it yourself" exercises |
| Watch mode | `--watch` to scan on file changes |
| HTML report | `--report html` for shareable reports |
| Config file | `.secgrep.yml` for project-specific settings |
| Baseline support | Track known issues and only report new ones |

### V2.0 — "It's Deep"

| Feature | Description |
|---------|-------------|
| Cloud AI (opt-in) | `--deep` flag for cross-file data flow analysis via Claude API |
| AI fix generation | Contextual code rewrites, not generic suggestions |
| Auto-fix mode | `--fix` to automatically apply safe fixes |
| SARIF output | Standard format for GitHub Code Scanning integration |
| Pre-commit hook | `secgrep hook install` |
| VS Code extension | Inline findings in the editor |
| CI/CD templates | GitHub Actions, GitLab CI, Bitbucket Pipelines |
| Score tracking | Historical score tracking across scans |

### Future (V3+)

| Feature | Description |
|---------|-------------|
| More languages | TypeScript (deep), Go, Ruby, PHP |
| Plugin system | Community-contributed scanners |
| Team dashboard | Shared dashboard for teams |
| AI learning from feedback | Adjust severity based on what users fix vs dismiss |
| Hallucinated dependency check | Detect slopsquatting risks in package.json/requirements.txt |
| Supply chain analysis | Deep dependency tree vulnerability analysis |

---

## 6. Go-to-Market Strategy

### Phase 1: Developer Community (Months 1-3)

**Channels:**
- **npm publish** — `npm install -g secgrep` and `npx secgrep`
- **GitHub** — Open-source the core scanner (MIT license). AI features as premium.
- **Dev.to / Hashnode** — "I scanned 100 vibe-coded projects. Here's what I found." (content marketing)
- **Twitter/X** — Share scan results of popular open-source projects (with permission)
- **Reddit** — r/webdev, r/node, r/Python, r/learnprogramming
- **YouTube** — "Your AI-generated code has these 5 security holes" (3-min demo videos)

**Key message**: "Run one command. See if your code is hackable."

### Phase 2: Education & Trust (Months 3-6)

- **Hackathon sponsorships** — Free scanning for hackathon projects
- **Boot camp partnerships** — Integrate into coding bootcamp curricula
- **"Security Score" badges** — Embeddable badge for README.md ("Security Score: 87/100")
- **Blog series** — "Security for Vibe Coders" educational content
- **Conference talks** — "Why 76% of AI-Generated Apps Are Hackable"

### Phase 3: Monetization (Months 6-12)

**Free tier (forever):**
- All 9 scanners, offline mode, terminal report, security score, JSON output

**Pro tier ($9/month or $79/year):**
- Interactive AI chat per finding
- Cloud AI deep analysis
- HTML reports
- Score history tracking
- Priority support

**Team tier ($19/dev/month):**
- Everything in Pro
- Team dashboard
- CI/CD integration with gating
- Custom rules
- SSO

---

## 7. Success Metrics

### Adoption (Year 1)

| Metric | Target |
|--------|--------|
| npm weekly downloads | 10,000 by month 6, 50,000 by month 12 |
| GitHub stars | 5,000 by month 12 |
| Active monthly users | 20,000 by month 12 |
| Dev.to/blog post shares | 500+ per post |

### Engagement

| Metric | Target |
|--------|--------|
| Scan completion rate | > 95% (users who run it actually read the report) |
| AI chat engagement | > 30% of users interact with at least one finding |
| Repeat usage | > 40% of users run it on more than one project |
| Learn mode usage | > 15% of scans use --learn |

### Quality

| Metric | Target |
|--------|--------|
| False positive rate | < 20% (vs industry 68-78%) |
| True positive rate | > 80% for critical/high severity |
| Scan time (avg project) | < 5 seconds (offline), < 30 seconds (with AI) |
| npm install time | < 10 seconds |

### Revenue (Post-Monetization)

| Metric | Target |
|--------|--------|
| Free → Pro conversion | > 5% |
| Monthly recurring revenue | $10K by month 12 |
| Churn rate | < 5% monthly |

---

## 8. Timeline

### Phase 1: Foundation (Weeks 1-4)

- Week 1: Project scaffold, CLI framework, file discovery engine
- Week 2: Core scanner engine, first 4 scanners (secrets, SQL injection, XSS, command injection)
- Week 3: Remaining 5 scanners, framework detection, framework-specific rules
- Week 4: Security Score algorithm, terminal reporter, JSON output

**Deliverable**: Working CLI that scans JS+Python projects and produces a report.

### Phase 2: Polish & Launch (Weeks 5-8)

- Week 5: Testing with real-world projects, false positive tuning
- Week 6: Severity filtering, ignore patterns, .gitignore respect, edge cases
- Week 7: npm publishing, README, demo videos, landing page
- Week 8: Launch on Product Hunt, Dev.to, Reddit, Twitter

**Deliverable**: Public v1.0 on npm.

### Phase 3: AI Integration (Weeks 9-14)

- Week 9-10: Ollama integration, local AI triage and explanation
- Week 11-12: Interactive AI chat per finding (the killer feature)
- Week 13: Cloud AI opt-in (Claude API), deep analysis mode
- Week 14: Learn mode, watch mode

**Deliverable**: v1.5 with AI features.

### Phase 4: Ecosystem (Weeks 15-20)

- Week 15-16: HTML reports, pre-commit hook, baseline support
- Week 17-18: VS Code extension, CI/CD templates
- Week 19-20: Pro tier launch, payment integration, team features

**Deliverable**: v2.0 with monetization.

---

## 9. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| High false positive rate | High | High | AI triage layer, extensive testing on real projects, easy dismiss/ignore |
| Semgrep/Snyk add beginner mode | Medium | High | Move fast, build community, own the "vibe coder" niche |
| AI costs exceed revenue | Medium | Medium | Local-first architecture, cloud is opt-in, batch API for CI |
| Low adoption | Medium | High | Strong content marketing, hackathon presence, free forever tier |
| Security of the scanner itself | Low | Critical | No network calls by default, no telemetry, audit our own code |

---

## 10. Team & Resources

### MVP (1-2 people)
- Full-stack developer with Node.js CLI experience
- Security domain knowledge (OWASP Top 10, common vulnerability patterns)

### Growth (3-5 people)
- Frontend for VS Code extension and dashboard
- DevRel for community building and content
- Security researcher for rule quality and false positive tuning

---

*This document is a living plan. Update it as the product evolves and market conditions change.*
