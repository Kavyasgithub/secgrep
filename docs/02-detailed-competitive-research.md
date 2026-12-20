# secgrep — Detailed Competitive Research

## Executive Summary

The code security scanning market has three tiers: enterprise SAST platforms (SonarQube, Checkmarx, Fortify), developer-focused scanners (Semgrep, Snyk, Bandit), and the emerging "vibe-coding security" niche (VibeEval, CheckYourVibe, Sentrint). None serve the beginner developer with a zero-config, offline, AI-enhanced CLI tool that teaches while it scans. This is the gap secgrep fills.

---

## 1. Competitor Deep Dive

### 1.1 Semgrep

| Attribute | Details |
|-----------|---------|
| **Type** | Open-source SAST engine + commercial platform |
| **Founded** | 2020 (r2c, now Semgrep Inc.) |
| **HQ** | San Francisco, USA |
| **Languages** | 30+ |
| **Install** | `pip install semgrep` or `brew install semgrep` |
| **Free Tier** | OSS engine unlimited; Cloud free for up to 10 repos |
| **Paid** | ~$20–35/contributor/month (Teams); Enterprise custom |
| **Key Feature** | Pattern-based rules in YAML, cross-file analysis (Pro) |

**Strengths:**
- Largest open-source rule registry (3000+ community rules)
- Write custom rules in minutes (YAML + code patterns)
- Fast — scans most repos in seconds
- Language-agnostic rule format
- Supply chain analysis (SCA) and secrets scanning in paid tier

**Weaknesses for vibe coders:**
- Output is technical and terse — assumes security knowledge
- Requires choosing/configuring rulesets (`--config auto` helps but isn't beginner-friendly)
- No security score or progress tracking
- No AI explanations or fix generation in OSS
- Cloud features (cross-file, secrets) are paywalled
- Free tier slashed from 50 to 10 repos in early 2026

**What their output looks like:**
```
src/routes/users.js
  severity:error rule:javascript.express.security.audit.xss.mustache.var-in-href
    5:   <a href="{{url}}">
    Detected a template variable used in an anchor tag href.
    This could be used to inject a malicious link.
```

**Gap we exploit:** Their output assumes the developer knows what XSS is. No score, no "here's what an attacker would do," no fix code.

---

### 1.2 Snyk Code

| Attribute | Details |
|-----------|---------|
| **Type** | Commercial SAST with AI fixes |
| **Founded** | 2015 |
| **HQ** | Boston, USA / London, UK |
| **Languages** | 15+ |
| **Install** | `npm install -g snyk` + account required |
| **Free Tier** | 100 code tests/month, limited features |
| **Paid** | $25/dev/month (Team, min 5 devs); Enterprise custom |
| **Key Feature** | AI-powered fix suggestions, real-time IDE integration |

**Strengths:**
- Best IDE integration (VS Code, JetBrains, etc.)
- AI-generated fix suggestions
- Covers SAST + SCA + containers + IaC in one platform
- Developer experience is their marketing pitch
- Brand recognition and trust

**Weaknesses for vibe coders:**
- **Requires account creation** — most vibe coders abandon at signup
- Free tier is too limited for regular use (100 tests/month)
- Paid tier requires minimum 5 developers — solo devs are excluded
- Code is sent to Snyk's cloud for analysis (privacy concern)
- Results still use security terminology
- No gamification or progress tracking
- No offline mode

**Gap we exploit:** Account required, cloud-only, pricing excludes solo developers. Vibe coders want `npx tool-name` and results in 10 seconds, not a signup flow.

---

### 1.3 Bandit (Python)

| Attribute | Details |
|-----------|---------|
| **Type** | Open-source Python security linter |
| **Languages** | Python only |
| **Install** | `pip install bandit` |
| **Free Tier** | Fully free (Apache 2.0) |
| **Key Feature** | Finds common Python security issues |

**Strengths:**
- Dead simple: `bandit -r ./src`
- Well-known in Python community
- Fast and lightweight
- No account, no config needed
- Good coverage of Python-specific issues (eval, pickle, subprocess, weak hashing)

**Weaknesses for vibe coders:**
- **Python only** — doesn't touch JavaScript
- Output is terse: `>> Issue: [B108:hardcoded_tmp_directory] Possible hardcoded tmp directory.`
- No explanations of *why* something is dangerous
- No fix suggestions
- No severity scoring or progress tracking
- Not actively maintained (last major update was 2024)

**Gap we exploit:** Python-only, no teaching, no fixes. We cover both JS and Python with beginner-friendly output.

---

### 1.4 SonarQube / SonarCloud

| Attribute | Details |
|-----------|---------|
| **Type** | Enterprise code quality + security platform |
| **Languages** | 30+ |
| **Install** | Server-based (Docker or cloud) |
| **Free Tier** | Community Edition (self-hosted); SonarCloud free for public repos |
| **Paid** | $150/year (Developer); $20K+ (Enterprise) |
| **Key Feature** | Comprehensive quality gates, security hotspots |

**Strengths:**
- Deepest analysis across the most languages
- Quality gates can block deployments
- Security hotspot feature highlights areas that need human review
- Rich web dashboard
- Well-established in enterprise

**Weaknesses for vibe coders:**
- **Requires running a server** — Docker setup is a dealbreaker for beginners
- Enterprise-oriented UI and terminology
- Overkill for a solo dev or small project
- Steep learning curve
- Not a CLI-first experience
- SonarCloud requires GitHub/GitLab integration

**Gap we exploit:** Too heavy, too enterprise. Vibe coders need a 10-second CLI scan, not a Docker deployment.

---

### 1.5 ESLint Security Plugins

| Attribute | Details |
|-----------|---------|
| **Type** | Plugins for the ESLint JavaScript linter |
| **Install** | `npm install eslint-plugin-security` |
| **Free** | Fully free |

**Strengths:**
- Zero extra tooling if you already use ESLint
- Inline IDE feedback
- Well-known in JS ecosystem

**Weaknesses:**
- **Very weak coverage**: benchmarks show eslint-plugin-security misses 65%+ of security vulnerabilities
- Hasn't been updated for ESLint flat config (broken on modern ESLint setups)
- No cross-file analysis
- Pattern matching only — no data flow, no taint tracking
- No Python support
- Not a substitute for real SAST

**Gap we exploit:** ESLint's security plugins give a false sense of security. We provide actual SAST-level detection.

---

### 1.6 CodeAnt AI (India)

| Attribute | Details |
|-----------|---------|
| **Type** | AI-powered code review + security platform |
| **Founded** | India-based startup |
| **Languages** | Multiple |
| **Free Tier** | Free for teams up to 10 on GitHub Marketplace |
| **Paid** | $10–40/dev/month depending on tier |
| **Key Feature** | AI code review, SAST, India-hosted option |

**Strengths:**
- India-hosted data processing (compliance with DPDP/CSCRF)
- AI-powered code review (not just scanning)
- Good free tier for small teams
- CLI for local scanning
- SOC2, HIPAA, VAPT audit reports (Premium)

**Weaknesses for vibe coders:**
- Platform-oriented (GitHub/GitLab integration, not standalone CLI)
- Primarily a code review tool, security is secondary
- Enterprise positioning doesn't speak to solo vibe coders
- Unclear which security rules are free vs paid

**Gap we exploit:** CodeAnt is a platform play. We're a single CLI command with no platform needed.

---

### 1.7 Vibe-Coding-Specific Scanners

| Tool | Type | What It Does | Limitation |
|------|------|-------------|------------|
| **VibeEval** | Live URL scanner | Scans deployed apps for exposed keys, missing RLS, open buckets | No source code analysis; requires deployed app |
| **CheckYourVibe** | Live URL scanner | Probes live apps for common vibe-coding mistakes | No source code analysis; vendor-biased comparisons |
| **Vibe App Scanner** | Live URL scanner | Checks browser bundles for exposed API keys | Narrow scope; no code-level analysis |
| **Sentrint** | AI scanner | AI-powered vulnerability scanner for AI-built apps | Cloud-based; unclear feature set |
| **VibeSecurity** | AI scanner | AI-powered vulnerability scanning platform | Early stage; unclear documentation |

**Key insight:** All vibe-coding-specific tools scan the *deployed app* (URL-based), not the *source code*. They find what's already exposed, not what's about to be exposed. secgrep works *before* deployment — it's the pre-commit/pre-deploy safety net.

---

### 1.8 Gitleaks

| Attribute | Details |
|-----------|---------|
| **Type** | Secrets detection tool |
| **Install** | Go binary or Docker |
| **Free** | Fully free (MIT) |
| **Key Feature** | Pre-commit hook to prevent hardcoded secrets |

**Strengths:**
- Best-in-class secrets detection
- Pre-commit hook integration
- Scans git history (not just current files)
- Very fast (Go binary)

**Weaknesses:**
- **Secrets only** — doesn't find SQL injection, XSS, etc.
- Not a full security scanner
- Output is technical

**Gap we exploit:** We include secrets scanning as one of nine categories, plus everything else.

---

## 2. Competitive Matrix

| Feature | secgrep | Semgrep | Snyk | Bandit | SonarQube | Gitleaks | VibeEval |
|---------|-----------|---------|------|--------|-----------|----------|----------|
| Zero config | ✅ | ⚠️ Rules needed | ❌ Account | ✅ | ❌ Server | ✅ | ✅ |
| No signup | ✅ | ✅ (OSS) | ❌ | ✅ | ❌ | ✅ | ❌ |
| Offline/private | ✅ | ✅ (OSS) | ❌ | ✅ | ✅ (self-host) | ✅ | ❌ |
| JavaScript | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ |
| Python | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Framework-aware | ✅ | ⚠️ | ⚠️ | ❌ | ⚠️ | ❌ | ❌ |
| Beginner-friendly output | ✅ | ❌ | ⚠️ | ❌ | ❌ | ❌ | ✅ |
| Security score | ✅ | ❌ | ❌ | ❌ | ⚠️ Quality gate | ❌ | ❌ |
| AI explanations | ✅ | ❌ (OSS) | ✅ | ❌ | ❌ | ❌ | ❌ |
| AI fix generation | ✅ | ❌ (OSS) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Learn mode | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Secrets scanning | ✅ | ⚠️ Paid | ✅ | ⚠️ Limited | ⚠️ Limited | ✅ | ✅ |
| Dependency check | ✅ | ⚠️ Paid | ✅ | ❌ | ⚠️ | ❌ | ❌ |
| Source code scan | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Free | ✅ | ✅ (OSS) | ⚠️ Limited | ✅ | ⚠️ | ✅ | ⚠️ |
| Install command | `npx secgrep` | `pip install semgrep` | `npm i -g snyk` + login | `pip install bandit` | Docker + config | Go binary | Web only |

## 3. Market Positioning Map

```
                    BEGINNER-FRIENDLY
                          ↑
                          │
              secgrep  │  VibeEval
              ★           │  (URL only)
                          │
    OFFLINE ──────────────┼──────────────── CLOUD
                          │
              Semgrep     │  Snyk
              Bandit      │  SonarCloud
              Gitleaks    │  CodeAnt AI
                          │
                          ↓
                    EXPERT-ORIENTED
```

## 4. What Competitors Charge (Summary)

| Tool | Solo Dev Cost | Small Team (5) Cost | What You Get |
|------|-------------|-------------------|--------------|
| **secgrep** | $0 (free forever) | $0 | Full scanner + AI via local Ollama |
| Semgrep OSS | $0 | $0 | Scanner only, no cross-file, no secrets |
| Semgrep Cloud | $0 (10 repos) | ~$100-175/mo | Cross-file, secrets, supply chain |
| Snyk | $0 (100 tests/mo) | $125/mo minimum | Full platform, AI fixes |
| Bandit | $0 | $0 | Python security linting only |
| SonarQube CE | $0 (self-host) | $0 (self-host) | Needs Docker, manual setup |
| CodeAnt AI | $0 (10 devs) | $50-200/mo | Code review + security |
| Gitleaks | $0 | $0 | Secrets only |

**Key insight:** The free tier is crowded, but no free tool combines: beginner-friendly output + both languages + AI explanations + offline + zero config. That's our lane.

## 5. Competitor Weaknesses We Exploit

| Weakness | Who Has It | How We Win |
|----------|-----------|------------|
| Requires account/signup | Snyk, SonarCloud, CodeAnt | Zero signup, `npx secgrep` |
| Sends code to cloud | Snyk, SonarCloud, VibeEval | 100% offline, code stays local |
| Jargon-heavy output | Semgrep, Bandit, SonarQube | Plain English, "talk to me like I'm 5" |
| No security score | All except SonarQube (quality gate) | 0–100 score with category breakdown |
| No learning component | All | `--learn` mode teaches security concepts |
| Single language | Bandit (Python), ESLint plugins (JS) | Both JS and Python |
| No framework awareness | Most (generic pattern matching) | Framework-specific rules for Next.js, Express, Django, FastAPI |
| No AI without payment | Semgrep, Snyk | AI via free local Ollama |
| URL-only scanning | VibeEval, CheckYourVibe | Source code scanning (pre-deployment) |
| Complex setup | SonarQube, Semgrep (rules config) | Zero config, smart defaults |

## 6. Sources

- [Is Semgrep Free? Understanding OSS vs Cloud](https://dev.to/rahulxsingh/is-semgrep-free-understanding-oss-vs-semgrep-cloud-in-2026-ge8)
- [Semgrep Pricing](https://semgrep.dev/pricing)
- [Semgrep Free Plan 2026](https://costbench.com/software/ai-code-review/semgrep/free-plan/)
- [Is Snyk Worth the Cost? 2026 Breakdown](https://dev.to/rahulxsingh/is-snyk-worth-the-cost-complete-pricing-breakdown-for-2026-39m1)
- [Snyk Pricing](https://snyk.io/plans/)
- [Snyk Free Pricing and Limits](https://www.safeguard.sh/blog/is-snyk-free-pricing-and-limits)
- [CodeAnt AI SAST India](https://www.codeant.ai/lp/sast-in)
- [CodeAnt AI Pricing](https://codeant.ai/pricing)
- [CodeAnt AI raises $2M](https://www.securityweek.com/codeant-ai-raises-2-million-for-code-quality-and-application-security-platform/amp/)
- [I Benchmarked 17 ESLint Security Plugins](https://dev.to/ofri-peretz/i-benchmarked-17-eslint-security-plugins-only-one-found-every-vulnerability-c83)
- [SonarJS Misses 65% of Security Vulnerabilities](https://dev.to/ofri-peretz/sonarjs-has-269-rules-it-still-misses-65-of-security-vulnerabilities-3jh)
- [Semgrep vs ESLint Security Comparison](https://dev.to/rahulxsingh/semgrep-vs-eslint-security-focused-sast-vs-javascript-linter-2026-hef)
- [Best Vibe Coding Security Tools 2026](https://vibe-eval.com/guides/best-vibe-coding-security-tools/)
- [I Tested Every Vibe Coding Security Scanner](https://dev.to/solobillions/i-tested-every-vibe-coding-security-scanner-2026-heres-what-actually-works-p9k)
- [Top 12 Code Vulnerability Scanners 2026](https://www.aikido.dev/blog/top-code-vulnerability-scanners)
- [38 Best SAST Tools 2026](https://appsecsanta.com/sast-tools)
