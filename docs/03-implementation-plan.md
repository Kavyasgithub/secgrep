# secgrep — Implementation Plan

## Overview

This document breaks down the build into phases with clear milestones. Each phase produces a working increment — the tool is usable after Phase 1 and gets progressively more powerful.

---

## Phase 1: Core Scanner (MVP)
**Goal:** `npx secgrep` works, finds real issues, outputs a readable terminal report.
**Timeline estimate:** Core foundation

### Step 1.1 — Project Bootstrap
- [ ] Initialize npm project with `package.json`
- [ ] Configure `bin` field for CLI entry point
- [ ] Install core dependencies: `commander`, `chalk`, `fdir`, `picomatch`, `ignore`
- [ ] Set up project structure (see Architecture Document §3)
- [ ] Create `bin/secgrep.js` with shebang and bootstrap

### Step 1.2 — File Discovery Engine
- [ ] Implement directory walker using `fdir`
- [ ] Implement `.gitignore` parser using `ignore` package
- [ ] Add default ignore patterns: `node_modules`, `.git`, `__pycache__`, `venv`, `dist`, `build`, `.next`, `coverage`
- [ ] Add file extension filtering (`.js`, `.jsx`, `.ts`, `.tsx`, `.mjs`, `.cjs`, `.py`)
- [ ] Implement framework detection:
  - Detect `package.json` → Node.js project
  - Detect `next.config.*` → Next.js
  - Detect `express` in dependencies → Express
  - Detect `requirements.txt` or `Pipfile` → Python
  - Detect `manage.py` → Django
  - Detect `app.py` + `flask` import → Flask
  - Detect `main.py` + `fastapi` import → FastAPI

### Step 1.3 — Rule Engine (Regex Phase Only)
- [ ] Design rule schema (see Architecture Document §2.4)
- [ ] Implement rule loader that discovers rules from `src/rules/` directories
- [ ] Implement regex matching engine with line/column tracking
- [ ] Build the core scan loop: discover files → load rules → match → collect findings

### Step 1.4 — Build Initial Rules (Regex-Based)

**Secrets Scanner (14 rules):**
- [ ] AWS access key pattern (`AKIA[0-9A-Z]{16}`)
- [ ] AWS secret key assignment
- [ ] Generic API key in variable assignment (`apiKey`, `api_key`, `API_KEY`)
- [ ] Hardcoded password in variable assignment
- [ ] JWT token hardcoded
- [ ] Private key (RSA/EC) in source
- [ ] Stripe secret key (`sk_live_`, `sk_test_`)
- [ ] GitHub token (`ghp_`, `gho_`, `ghs_`)
- [ ] Database connection string with credentials
- [ ] `.env` file committed (check if `.env` exists and isn't in `.gitignore`)
- [ ] Google API key
- [ ] Slack webhook URL / token
- [ ] SendGrid / Mailgun API key
- [ ] Generic `secret` / `token` variable with string literal

**SQL Injection (9 rules):**
- [ ] JS: Template literal in `.query()` / `.execute()`
- [ ] JS: String concatenation in `.query()`
- [ ] JS: `${req.params}` / `${req.query}` / `${req.body}` in SQL
- [ ] JS: Sequelize `raw` query with interpolation
- [ ] Python: f-string in `cursor.execute()`
- [ ] Python: `.format()` in `cursor.execute()`
- [ ] Python: `%` formatting in `cursor.execute()`
- [ ] Python: Django `raw()` / `extra()` with interpolation
- [ ] Python: SQLAlchemy `text()` with f-string

**XSS (10 rules):**
- [ ] JS: `innerHTML` assignment
- [ ] JS: `outerHTML` assignment
- [ ] JS: `document.write()` with variable
- [ ] JS: `dangerouslySetInnerHTML` in JSX
- [ ] JS: `v-html` directive (Vue)
- [ ] JS: Response without content-type / encoding
- [ ] Python: `Markup()` with variable
- [ ] Python: `|safe` filter in Jinja2 template
- [ ] Python: `mark_safe()` in Django
- [ ] Python: Direct HTML string response without escaping

**Command Injection (7 rules):**
- [ ] JS: `child_process.exec()` with variable
- [ ] JS: `eval()` with variable input
- [ ] JS: `Function()` constructor
- [ ] Python: `os.system()` call
- [ ] Python: `subprocess` with `shell=True`
- [ ] Python: `eval()` / `exec()` with variable
- [ ] Python: `os.popen()` call

**Path Traversal (6 rules):**
- [ ] JS: `fs.readFile` / `fs.writeFile` with `req.params` / `req.query`
- [ ] JS: `path.join` with user input without sanitization
- [ ] JS: `res.sendFile` with user input
- [ ] Python: `open()` with user-controlled path
- [ ] Python: `os.path.join` with user input, no `abspath` check
- [ ] Python: `send_file()` / `send_from_directory()` with user input

**Insecure Config (15 rules):**
- [ ] JS: `cors({ origin: '*' })` or `cors()` with no origin
- [ ] JS: Missing `helmet()` middleware in Express app
- [ ] JS: `DEBUG` or `NODE_ENV` set to development in production files
- [ ] JS: Disabled CSRF protection
- [ ] JS: Cookie without `secure`, `httpOnly`, `sameSite` flags
- [ ] JS: Listening on `0.0.0.0` without restriction
- [ ] JS: No rate limiting on auth endpoints
- [ ] JS: HTTP instead of HTTPS in production URLs
- [ ] Python: Django `DEBUG = True`
- [ ] Python: Django `ALLOWED_HOSTS = ['*']`
- [ ] Python: Django `CSRF_COOKIE_SECURE = False`
- [ ] Python: Django `SESSION_COOKIE_SECURE = False`
- [ ] Python: Flask `debug=True` in `app.run()`
- [ ] Python: Flask `SECRET_KEY` set to simple string
- [ ] Python: `CORS(app)` with no origin restriction

**Weak Crypto (8 rules):**
- [ ] JS: `crypto.createHash('md5')` for passwords
- [ ] JS: `crypto.createHash('sha1')` for passwords
- [ ] JS: `Math.random()` for tokens/secrets/IDs
- [ ] JS: Hardcoded IV or key in crypto operations
- [ ] Python: `hashlib.md5()` / `hashlib.sha1()` for passwords
- [ ] Python: `random.random()` / `random.randint()` for tokens
- [ ] Python: DES / RC4 / Blowfish usage
- [ ] Python: `cryptography` with small key size (<2048 for RSA)

**Auth Issues (9 rules):**
- [ ] JS: Express route handler without auth middleware
- [ ] JS: `jwt.decode()` without `jwt.verify()`
- [ ] JS: Password stored without hashing
- [ ] JS: Comparison of password with `==` instead of timing-safe
- [ ] JS: No `expiresIn` on JWT sign
- [ ] Python: Django view missing `@login_required`
- [ ] Python: Flask route without `@login_required`
- [ ] Python: Password stored in plaintext (direct DB insert)
- [ ] Python: JWT `decode()` with `verify=False` or `options={"verify_signature": False}`

**Dependency Check (4 rules):**
- [ ] JS: Check `package.json` dependencies against bundled known-vulnerable list
- [ ] JS: Detect severely outdated packages (major version behind)
- [ ] Python: Check `requirements.txt` against bundled known-vulnerable list
- [ ] Python: Detect unpinned dependencies (`package` without `==version`)

### Step 1.5 — Scoring Engine
- [ ] Implement score calculator (see Architecture Document §2.6)
- [ ] Calculate per-category scores (0–10)
- [ ] Calculate overall score (0–100)
- [ ] Determine rating (SOLID / NEEDS WORK / RISKY / DANGEROUS)

### Step 1.6 — Terminal Reporter
- [ ] Implement banner with version and scan path
- [ ] Implement score dashboard with colored bars
- [ ] Implement finding display: file:line, code snippet, what/why/fix
- [ ] Implement severity grouping (critical first)
- [ ] Implement summary line with actionable advice
- [ ] Handle edge cases: no findings, single finding, 100+ findings (paginate)

### Step 1.7 — CLI Integration
- [ ] Wire Commander.js with all flags (see Architecture Document §2.1)
- [ ] Implement `--severity` filter
- [ ] Implement `--output json` for JSON reporter
- [ ] Implement `--ignore` for custom ignore patterns
- [ ] Implement `--version` and `--help`
- [ ] Implement config file loading (`.secgreprc`)
- [ ] Handle errors gracefully (not a git repo, empty dir, permission denied)

### Phase 1 Milestone
```bash
$ npx secgrep ./my-project
# Working scanner with 82 rules, terminal report, security score
```

---

## Phase 2: AST Validation (Accuracy Boost)
**Goal:** Eliminate false positives by validating regex matches against the AST.

### Step 2.1 — Tree-sitter Integration
- [ ] Install `tree-sitter`, `tree-sitter-javascript`, `tree-sitter-python`
- [ ] Create JS/TS parser wrapper
- [ ] Create Python parser wrapper
- [ ] Handle parse errors gracefully (tree-sitter is error-tolerant)

### Step 2.2 — AST Validation Functions
- [ ] Add `validate()` function to each rule that benefits from AST context
- [ ] Filter out matches in comments
- [ ] Filter out matches in string literals (non-code)
- [ ] Filter out matches in test files (optional — configurable)
- [ ] Validate that matched variables actually flow from user input (basic taint)

### Step 2.3 — Performance Optimization
- [ ] Implement worker thread pool for parallel file scanning
- [ ] Lazy-load tree-sitter parsers (only when AST validation is needed)
- [ ] Add caching for parsed ASTs (useful for multiple rules on same file)
- [ ] Benchmark: target <3s for 100 files, <15s for 1000 files

### Phase 2 Milestone
```bash
$ npx secgrep ./my-project
# Same output, but with 60-80% fewer false positives
```

---

## Phase 3: AI Layer
**Goal:** Optional AI-powered explanations, fixes, triage, and learning.

### Step 3.1 — Provider Abstraction
- [ ] Design provider interface: `explain()`, `suggestFix()`, `triage()`, `generateLesson()`
- [ ] Implement Ollama provider (local, default)
- [ ] Implement Claude API provider
- [ ] Implement OpenAI-compatible provider
- [ ] Implement auto-detection: check Ollama → check env keys → skip

### Step 3.2 — Prompt Engineering
- [ ] Design `explain` prompt: takes code snippet + finding → beginner explanation
- [ ] Design `fix` prompt: takes code snippet + finding → corrected code
- [ ] Design `triage` prompt: takes all findings → ranked by real-world exploitability
- [ ] Design `learn` prompt: takes finding category → mini security lesson
- [ ] Test prompts against each AI provider for quality and consistency

### Step 3.3 — CLI Integration
- [ ] Add `--ai` flag with modes: `explain`, `fix`, `triage`, `learn`
- [ ] Add `--ai-provider` flag: `ollama`, `claude`, `openai`
- [ ] Add `--ai-model` flag for model selection
- [ ] Add progress indicator for AI processing (can be slow)
- [ ] Handle provider unavailable gracefully (fall back to static output)

### Step 3.4 — Privacy Controls
- [ ] Only send the code snippet (5 lines around finding), never the full file
- [ ] Never send file paths, project names, or metadata to cloud providers
- [ ] Add `--no-ai` flag to explicitly disable AI even if provider is detected
- [ ] Log what's being sent when `--verbose` is active

### Phase 3 Milestone
```bash
$ npx secgrep ./my-project --ai explain
# Findings now have AI-generated beginner-friendly explanations

$ npx secgrep ./my-project --ai fix
# Each finding includes AI-generated corrected code

$ npx secgrep ./my-project --ai learn
# Each finding category includes a mini security lesson
```

---

## Phase 4: Advanced Reporters
**Goal:** HTML report for sharing, SARIF for CI/CD integration.

### Step 4.1 — HTML Reporter
- [ ] Design single-file HTML template (inline CSS + JS, no external deps)
- [ ] Interactive features: filter by severity, search, expand/collapse findings
- [ ] Include score dashboard with visual charts
- [ ] Make it printable (PDF via browser print)
- [ ] Add `--output html` flag and auto-open in browser option

### Step 4.2 — SARIF Reporter
- [ ] Implement SARIF v2.1.0 schema
- [ ] Include rule metadata, locations, messages
- [ ] Test with GitHub Code Scanning upload
- [ ] Test with VS Code SARIF Viewer extension
- [ ] Add `--output sarif` flag

### Step 4.3 — Markdown Reporter
- [ ] Generate markdown report for pasting into PRs/issues
- [ ] Include collapsible sections for large reports
- [ ] Add `--output markdown` flag

### Phase 4 Milestone
```bash
$ npx secgrep ./my-project --output html
# Opens beautiful interactive HTML report in browser

$ npx secgrep ./my-project --output sarif > results.sarif
# SARIF report ready for GitHub Code Scanning
```

---

## Phase 5: Framework-Aware Rules
**Goal:** Deep, framework-specific security rules.

### Step 5.1 — Next.js Rules
- [ ] Server Actions without input validation
- [ ] API routes without authentication
- [ ] Environment variables exposed to client (`NEXT_PUBLIC_` with secrets)
- [ ] Middleware bypass patterns
- [ ] Unsafe `headers()` / `cookies()` usage

### Step 5.2 — Express Rules
- [ ] Missing `helmet()` middleware
- [ ] Missing rate limiting on sensitive routes
- [ ] `express.static()` serving sensitive directories
- [ ] Session configuration issues
- [ ] Trust proxy misconfiguration

### Step 5.3 — Django Rules
- [ ] `DEBUG = True` with `ALLOWED_HOSTS = ['*']`
- [ ] Missing CSRF middleware
- [ ] `@csrf_exempt` on sensitive views
- [ ] Insecure `SESSION_ENGINE` configuration
- [ ] `FilePathField` with unrestricted paths

### Step 5.4 — FastAPI Rules
- [ ] Missing Depends() for auth on routes
- [ ] Pydantic models without validation constraints
- [ ] CORS origins set to `["*"]`
- [ ] File upload without size/type restrictions
- [ ] Missing rate limiting

### Phase 5 Milestone
```bash
$ npx secgrep ./my-nextjs-app
# Output now includes Next.js-specific findings like exposed env vars
```

---

## Phase 6: Plugin System & Community
**Goal:** Let users and the community contribute custom rules.

### Step 6.1 — Plugin Architecture
- [ ] Define plugin format (directory with `index.js` + rule files)
- [ ] Implement plugin loader (discover from `~/.secgrep/plugins/` and `.secgrep/plugins/`)
- [ ] Implement rule override/disable system
- [ ] Create `secgrep init` command to generate plugin scaffold

### Step 6.2 — Community Infrastructure
- [ ] Create rule contribution guide
- [ ] Set up rule testing framework (`secgrep test-rule`)
- [ ] Create rule quality criteria (requires test fixtures with true + false positive cases)

### Phase 6 Milestone
```bash
$ secgrep install-plugin company-security-rules
$ secgrep --plugins company-security-rules ./my-project
# Scans with custom rules in addition to built-in ones
```

---

## Phase 7: Distribution & Polish
**Goal:** Easy to install everywhere, great first-run experience.

### Step 7.1 — npm Distribution
- [ ] Publish to npm as `secgrep`
- [ ] Ensure `npx secgrep` works without global install
- [ ] Test on Windows, macOS, Linux
- [ ] Handle native dependency issues (tree-sitter) with fallback to WASM

### Step 7.2 — Alternative Distribution
- [ ] `brew install secgrep` (Homebrew formula)
- [ ] Consider single-binary via Node SEA or Bun compile
- [ ] Docker image for CI environments
- [ ] GitHub Action for automated scanning

### Step 7.3 — Documentation
- [ ] README with quick start, examples, and GIF demo
- [ ] Rule reference documentation
- [ ] Contributing guide
- [ ] Website/landing page

---

## Build Priority Summary

| Phase | What | Why First |
|-------|------|-----------|
| 1 | Core Scanner (MVP) | Usable product, proves the concept |
| 2 | AST Validation | Accuracy is trust — high false positives kill adoption |
| 3 | AI Layer | The unique differentiator |
| 4 | Advanced Reporters | Sharing and CI/CD unlock team adoption |
| 5 | Framework Rules | Depth over breadth |
| 6 | Plugin System | Community growth |
| 7 | Distribution | Reach |
