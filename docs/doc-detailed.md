# secgrep — Detailed Product Specification

*Version 1.0 | December 2026*

---

## Table of Contents

1. [CLI Interface Design](#1-cli-interface-design)
2. [Scanner Specifications](#2-scanner-specifications)
3. [Framework Detection & Rules](#3-framework-detection--rules)
4. [Security Score Algorithm](#4-security-score-algorithm)
5. [Terminal Report Design](#5-terminal-report-design)
6. [Interactive AI Chat](#6-interactive-ai-chat)
7. [Learn Mode](#7-learn-mode)
8. [User Stories](#8-user-stories)
9. [Error Handling & Edge Cases](#9-error-handling--edge-cases)
10. [Accessibility & Internationalization](#10-accessibility--internationalization)

---

## 1. CLI Interface Design

### Installation

```bash
# Global install
npm install -g secgrep

# One-time run (no install)
npx secgrep

# Verify installation
secgrep --version
```

### Commands & Usage

```
secgrep [path] [options]

Arguments:
  path                        Directory to scan (default: current directory ".")

Scan Options:
  -s, --severity <level>      Minimum severity: low | medium | high | critical (default: low)
  --scanners <list>           Comma-separated scanner names to run (default: all)
  --ignore <patterns>         Additional glob patterns to ignore (comma-separated)
  --framework <name>          Force framework: nextjs | express | django | fastapi | flask
  --no-fix                    Hide fix suggestions
  --baseline <file>           Path to baseline file — only report new findings

Output Options:
  -o, --output <format>       Output format: terminal | json | html | sarif (default: terminal)
  --output-file <path>        Write report to file instead of stdout
  --no-color                  Disable colored output
  --quiet                     Only show summary (no individual findings)
  --verbose                   Show all details including low-confidence findings

AI Options:
  --chat                      Enter interactive AI chat after scan
  --chat <number>             Chat about a specific finding by number
  --ai                        Enable local AI triage (auto-detects Ollama)
  --ai-model <model>          Local model to use (default: foundation-sec-8b)
  --deep                      Enable cloud AI analysis (requires API key)
  --learn                     Show educational content for each finding

Configuration:
  --init                      Create .secgrep.yml config file
  --api-key <key>             Set API key for cloud AI features
  --setup-ai                  Interactive setup for AI features

Watch Mode:
  -w, --watch                 Re-scan on file changes
  --watch-interval <ms>       Debounce interval in ms (default: 1000)

Utility:
  -v, --version               Show version number
  -h, --help                  Show help
  --score-only                Only print the security score (useful for CI)
  --list-scanners             List all available scanners
  --explain <cwe>             Explain a CWE in plain English
```

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | No findings at or above the specified severity |
| 1 | Findings found at or above the specified severity |
| 2 | Scanner error (invalid path, permission denied, etc.) |
| 3 | Configuration error (invalid options, bad config file) |

### Configuration File (.secgrep.yml)

```yaml
# .secgrep.yml — project-level configuration

# Minimum severity to report
severity: medium

# Scanners to skip
skip-scanners:
  - dependency-check

# Additional ignore patterns (glob)
ignore:
  - "tests/**"
  - "scripts/**"
  - "*.test.js"
  - "*.spec.py"

# Known issues to suppress (by finding hash)
suppress:
  - finding: "a1b2c3d4"
    reason: "False positive — input is validated upstream"
    expires: "2027-06-01"

# Framework override
framework: nextjs

# AI configuration
ai:
  enabled: true
  model: foundation-sec-8b
  cloud: false
```

---

## 2. Scanner Specifications

### 2.1 Secrets Scanner

**ID**: `secrets`  
**Severity**: CRITICAL  
**Description**: Detects hardcoded secrets, API keys, passwords, and tokens in source code.

**Detection Patterns:**

| Pattern | Regex/Logic | Languages | Example Match |
|---------|-------------|-----------|---------------|
| AWS Access Key | `AKIA[0-9A-Z]{16}` | All | `const key = "AKIAIOSFODNN7EXAMPLE"` |
| AWS Secret Key | Assignment to var matching `aws.*secret` with 40-char base64 value | All | `AWS_SECRET = "wJalrXUtnFEMI/K7MDENG..."` |
| Generic API Key | Var named `api[_-]?key` assigned a string ≥ 20 chars | All | `const apiKey = "sk-proj-abc123..."` |
| Stripe Key | `sk_(live|test)_[a-zA-Z0-9]{24,}` | All | `STRIPE_KEY = "sk_live_abc123..."` |
| GitHub Token | `gh[ps]_[A-Za-z0-9_]{36,}` | All | `token = "ghp_xxxxxxxxxxxx..."` |
| Private Key | `-----BEGIN (RSA|DSA|EC|OPENSSH) PRIVATE KEY-----` | All | PEM private key in source |
| Hardcoded Password | Var named `password\|passwd\|pwd` assigned a string literal | All | `const password = "admin123"` |
| JWT Secret | Var named `jwt.*secret\|secret.*key` assigned a string literal | All | `JWT_SECRET = "mysupersecret"` |
| Database URL | `(postgres\|mysql\|mongodb)://[^/\s]+:[^/\s]+@` | All | `DB_URL = "postgres://user:pass@host/db"` |
| .env fallback | `process.env.X \|\| "hardcoded"` or `os.environ.get("X", "hardcoded")` | JS/Py | `const key = process.env.KEY \|\| "default-key"` |

**False Positive Reduction:**
- Skip files matching `*.test.*`, `*.spec.*`, `*.example.*`, `*.sample.*`
- Skip values that are clearly placeholders: `"xxx"`, `"TODO"`, `"CHANGE_ME"`, `"your-key-here"`, `"placeholder"`
- Skip values shorter than 8 characters
- Skip comments that contain example/documentation patterns
- Entropy check: skip low-entropy strings that match key patterns but aren't real keys

---

### 2.2 SQL Injection Scanner

**ID**: `sql-injection`  
**Severity**: CRITICAL  
**Description**: Detects SQL queries built with string concatenation or interpolation using untrusted input.

**Detection Patterns:**

| Pattern | Languages | Example Match |
|---------|-----------|---------------|
| Template literal in query call | JS | `` db.query(`SELECT * FROM users WHERE id = ${id}`) `` |
| String concatenation in query call | JS | `db.query("SELECT * FROM users WHERE id = " + id)` |
| f-string in execute call | Python | `cursor.execute(f"SELECT * FROM users WHERE id = {id}")` |
| .format() in execute call | Python | `cursor.execute("SELECT ... WHERE id = {}".format(id))` |
| % formatting in execute call | Python | `cursor.execute("SELECT ... WHERE id = %s" % id)` |
| Raw SQL in Django | Python | `Model.objects.raw("SELECT ... " + user_input)` |
| Raw SQL in SQLAlchemy | Python | `db.engine.execute(text(f"SELECT ... {param}"))` |
| Sequelize raw query | JS | `sequelize.query("SELECT ... " + req.params.id)` |
| Knex raw | JS | `knex.raw("SELECT ... " + variable)` |

**False Positive Reduction:**
- If the interpolated variable is a constant (defined in the same scope as a literal), skip it
- If the query uses parameterized syntax (`$1`, `?`, `%s` with tuple), skip it
- Check if the variable comes from a whitelist/enum rather than user input

---

### 2.3 XSS Scanner

**ID**: `xss`  
**Severity**: HIGH  
**Description**: Detects patterns that render unsanitized user input as HTML.

**Detection Patterns:**

| Pattern | Languages | Example Match |
|---------|-----------|---------------|
| innerHTML assignment | JS | `element.innerHTML = userInput` |
| outerHTML assignment | JS | `element.outerHTML = data` |
| document.write() | JS | `document.write(variable)` |
| dangerouslySetInnerHTML | JS (React) | `<div dangerouslySetInnerHTML={{__html: data}} />` |
| v-html directive | JS (Vue) | `<div v-html="userContent"></div>` |
| [innerHTML] binding | JS (Angular) | `<div [innerHTML]="content"></div>` |
| Markup() without escape | Python (Flask) | `Markup(user_input)` |
| \|safe filter | Python (Jinja2) | `{{ user_input\|safe }}` |
| mark_safe() | Python (Django) | `mark_safe(user_data)` |
| format_html without escaping | Python (Django) | Using user input in format_html without conditional_escape |

---

### 2.4 Command Injection Scanner

**ID**: `command-injection`  
**Severity**: CRITICAL  
**Description**: Detects execution of shell commands or code with untrusted input.

**Detection Patterns:**

| Pattern | Languages | Example Match |
|---------|-----------|---------------|
| child_process.exec() with variable | JS | `exec("ls " + userInput)` |
| child_process.execSync() with variable | JS | `execSync(\`rm ${file}\`)` |
| eval() with variable | JS/Py | `eval(userInput)` |
| Function() constructor | JS | `new Function(userCode)()` |
| setTimeout/setInterval with string | JS | `setTimeout("doSomething(" + x + ")")` |
| os.system() | Python | `os.system("ping " + host)` |
| subprocess with shell=True | Python | `subprocess.run(cmd, shell=True)` |
| exec() with variable | Python | `exec(user_code)` |
| os.popen() | Python | `os.popen("cat " + filename)` |

---

### 2.5 Path Traversal Scanner

**ID**: `path-traversal`  
**Severity**: HIGH  
**Description**: Detects file system operations using unsanitized user input that could allow directory traversal.

**Detection Patterns:**

| Pattern | Languages | Example Match |
|---------|-----------|---------------|
| fs.readFile with req param | JS | `fs.readFile(req.params.file)` |
| fs.readFileSync with req param | JS | `fs.readFileSync("uploads/" + req.query.name)` |
| path.join with user input, no validation | JS | `path.join(__dirname, req.params.path)` |
| res.sendFile with user input | JS | `res.sendFile(req.query.doc)` |
| express.static with user input | JS | `express.static(userDir)` |
| open() with user-controlled path | Python | `open(request.args['file'])` |
| send_file() with user input | Python (Flask) | `send_file(request.form['path'])` |
| Path() with user input, no resolve check | Python | `Path(user_input).read_text()` |

**Detection Logic:**
- Track variables that originate from `req.params`, `req.query`, `req.body` (JS) or `request.args`, `request.form`, `request.json` (Python)
- Flag when these variables are used in file system operations without `path.resolve()` + prefix check or `os.path.abspath()` + prefix check

---

### 2.6 Insecure Configuration Scanner

**ID**: `insecure-config`  
**Severity**: MEDIUM to HIGH  
**Description**: Detects insecure application and framework configurations.

**Detection Patterns:**

| Pattern | Severity | Languages | Example Match |
|---------|----------|-----------|---------------|
| CORS origin wildcard | HIGH | JS | `cors({origin: '*'})` |
| CORS origin true (reflect) | HIGH | JS | `cors({origin: true})` |
| Debug mode enabled | MEDIUM | Python | `DEBUG = True` |
| All hosts allowed | HIGH | Python | `ALLOWED_HOSTS = ['*']` |
| CSRF disabled | HIGH | Python/JS | `CSRF_COOKIE_SECURE = False`, `csrf: false` |
| Cookie without secure flag | MEDIUM | JS | `cookie: {secure: false}` |
| Cookie without httpOnly | MEDIUM | JS | `cookie: {httpOnly: false}` |
| Session without secure cookie | MEDIUM | JS | `session({cookie: {secure: false}})` |
| Helmet disabled/missing | MEDIUM | JS (Express) | No `app.use(helmet())` in Express app |
| Rate limiting missing | LOW | JS (Express) | No rate-limit middleware in Express app |
| HTTPS not enforced | MEDIUM | JS/Py | HTTP URLs in production config |
| Verbose error messages | MEDIUM | JS/Py | `app.use((err, req, res) => res.json({error: err.stack}))` |
| SECRET_KEY too short | HIGH | Python | `SECRET_KEY = "short"` (< 32 chars) |

---

### 2.7 Weak Cryptography Scanner

**ID**: `weak-crypto`  
**Severity**: MEDIUM to HIGH  
**Description**: Detects use of weak or inappropriate cryptographic functions.

**Detection Patterns:**

| Pattern | Severity | Languages | Example Match |
|---------|----------|-----------|---------------|
| MD5 for passwords | HIGH | JS/Py | `crypto.createHash('md5').update(password)` |
| SHA1 for passwords | HIGH | JS/Py | `hashlib.sha1(password.encode())` |
| SHA256 for passwords (without salt/iterations) | MEDIUM | JS/Py | `hashlib.sha256(password)` — should use bcrypt/argon2 |
| Math.random() for security | HIGH | JS | `const token = Math.random().toString(36)` |
| random.random() for security | HIGH | Python | `token = str(random.random())` |
| Hardcoded IV | HIGH | JS/Py | `iv = Buffer.from("1234567890123456")` |
| Weak key length | MEDIUM | JS/Py | `crypto.generateKeyPairSync('rsa', {modulusLength: 1024})` |
| DES/3DES usage | HIGH | JS/Py | `crypto.createCipheriv('des', ...)` |
| ECB mode | HIGH | JS/Py | `AES.new(key, AES.MODE_ECB)` |

---

### 2.8 Authentication Issues Scanner

**ID**: `auth-issues`  
**Severity**: HIGH to CRITICAL  
**Description**: Detects missing or broken authentication and authorization patterns.

**Detection Patterns:**

| Pattern | Severity | Languages | Example Match |
|---------|----------|-----------|---------------|
| JWT decode without verify | CRITICAL | JS | `jwt.decode(token)` instead of `jwt.verify(token, secret)` |
| JWT with no expiration | HIGH | JS/Py | `jwt.sign(payload, secret)` — no `expiresIn` |
| JWT algorithm none | CRITICAL | JS | `jwt.verify(token, secret, {algorithms: ['none']})` |
| Password stored in plain text | CRITICAL | JS/Py | `user.password = req.body.password` (no hashing) |
| Comparison with == not timing-safe | MEDIUM | JS | `if (token == expectedToken)` |
| Express route without auth middleware | HIGH | JS | Sensitive routes (admin, user, account) without auth middleware in chain |
| Django view without login_required | HIGH | Python | Sensitive view functions without `@login_required` |
| FastAPI endpoint without Depends | HIGH | Python | Sensitive endpoints without `Depends(get_current_user)` |
| Session fixation | HIGH | JS | No session regeneration after login |
| No password strength validation | MEDIUM | JS/Py | User registration without password length/complexity check |

---

### 2.9 Dependency Check Scanner

**ID**: `dependency-check`  
**Severity**: Varies (LOW to CRITICAL)  
**Description**: Checks package manifests for known vulnerable or severely outdated dependencies.

**Implementation:**
- Parse `package.json` (JS) and `requirements.txt` / `Pipfile` / `pyproject.toml` (Python)
- Compare against a bundled database of known vulnerable package versions
- Database updated with each secgrep release
- Flag packages more than 2 major versions behind current

**Bundled Vulnerability Database:**
- Top 500 most-used npm packages + known CVEs
- Top 300 most-used PyPI packages + known CVEs
- Updated monthly with secgrep releases
- Format: JSON file mapping package@version-range → CVE + severity + description

---

## 3. Framework Detection & Rules

### Detection Logic

```
1. Check for package.json → JS project
   a. dependencies includes "next" → Next.js
   b. dependencies includes "express" → Express
   c. dependencies includes "fastify" → Fastify
   d. dependencies includes "koa" → Koa
   e. Fallback → Generic JS

2. Check for requirements.txt / Pipfile / pyproject.toml → Python project
   a. Contains "django" → Django
   b. Contains "flask" → Flask
   c. Contains "fastapi" → FastAPI
   d. Fallback → Generic Python

3. Both exist → scan both, apply framework rules per language
```

### Framework-Specific Rules

#### Next.js
- API routes (`app/api/` or `pages/api/`) without auth checks
- Server Actions without input validation
- `NEXT_PUBLIC_` env vars containing secrets
- Missing `headers()` security headers in `next.config.js`
- Client components importing server-only modules
- Exposed source maps in production config

#### Express
- Missing `helmet()` middleware
- Missing rate limiting middleware
- CORS misconfiguration
- No CSRF protection middleware
- Session configuration without secure cookies
- Error handler exposing stack traces
- Routes defined before auth middleware

#### Django
- `DEBUG = True` in settings
- `ALLOWED_HOSTS = ['*']`
- `SECRET_KEY` hardcoded in settings.py (not from env)
- Missing CSRF middleware
- `SECURE_SSL_REDIRECT = False`
- `SESSION_COOKIE_SECURE = False`
- Raw SQL in views without parameterization
- `@csrf_exempt` on sensitive views

#### FastAPI
- Endpoints without `Depends()` for auth
- Missing CORS middleware or `allow_origins=["*"]`
- Pydantic models without field validation
- Direct database queries without ORM
- No rate limiting
- Exposed docs in production (`/docs`, `/redoc`)

#### Flask
- `app.run(debug=True)` in production
- `SECRET_KEY` hardcoded
- Missing CSRF protection (no Flask-WTF)
- `@app.route` without method restriction
- `send_file()` with user input
- Missing `flask-talisman` for security headers

---

## 4. Security Score Algorithm

### Score Calculation

The Security Score is a number from 0 to 100 representing the overall security posture of the scanned codebase.

**Formula:**

```
Base Score = 100

For each finding:
  Deduction = severity_weight × category_weight × context_multiplier

  severity_weight:
    CRITICAL = 15
    HIGH     = 8
    MEDIUM   = 3
    LOW      = 1

  category_weight (some categories matter more):
    secrets          = 1.5  (leaked secrets = immediate compromise)
    sql-injection    = 1.3
    command-injection = 1.3
    auth-issues      = 1.2
    xss              = 1.0
    path-traversal   = 1.0
    weak-crypto      = 0.8
    insecure-config  = 0.7
    dependency-check = 0.6

  context_multiplier:
    Finding in route handler / API endpoint = 1.2
    Finding in utility / helper function   = 1.0
    Finding in test file                   = 0.3
    Finding in example / docs              = 0.1

Final Score = max(0, Base Score - sum(all deductions))
```

### Score Ranges

| Score | Rating | Color | Message |
|-------|--------|-------|---------|
| 90-100 | SOLID | 🟢 Green | "Your code looks great! Just a few minor things to review." |
| 70-89 | DECENT | 🟡 Yellow | "Not bad, but there are some real issues to fix." |
| 40-69 | RISKY | 🟠 Orange | "Your app has significant security gaps. Fix the critical issues ASAP." |
| 0-39 | DANGEROUS | 🔴 Red | "Your app is actively dangerous. Stop and fix these before deploying." |

### Category Breakdown

Each of the 9 scanner categories gets its own sub-score (0-10):

```
Category sub-score = 10 - (category_deductions, capped at 10)
```

This gives users a quick view of where they're weakest.

### Score Display

```
┌──────────────────────────────────────────┐
│  🔍 secgrep Security Score            │
│                                          │
│        34 / 100  🔴 DANGEROUS            │
│                                          │
│  Secrets       ██░░░░░░░░  2/10          │
│  SQL Injection ████░░░░░░  5/10          │
│  XSS           ███████░░░  7/10          │
│  Cmd Injection ██████████ 10/10          │
│  Path Traversal████████░░  8/10          │
│  Config        ██████░░░░  7/10          │
│  Crypto        █████░░░░░  6/10          │
│  Auth          █░░░░░░░░░  1/10          │
│  Dependencies  ███░░░░░░░  3/10          │
│                                          │
│  Fix the 🔴 items first — they're        │
│  actively dangerous.                     │
└──────────────────────────────────────────┘
```

---

## 5. Terminal Report Design

### Full Report Layout

```
  ╔══════════════════════════════════════════════════════╗
  ║  🔍 secgrep v1.0.0                               ║
  ╚══════════════════════════════════════════════════════╝

  Scanning: ./my-saas-app
  Framework detected: Next.js (App Router) + Python (FastAPI backend)
  Files scanned: 84 (52 JavaScript/TypeScript, 32 Python)
  Time: 2.3s

  ┌──────────────────────────────────────────────────────┐
  │  Security Score: 34/100  🔴 DANGEROUS                │
  │                                                      │
  │  🔴 CRITICAL  3 findings                             │
  │  🟠 HIGH      7 findings                             │
  │  🟡 MEDIUM    4 findings                             │
  │  🔵 LOW       2 findings                             │
  └──────────────────────────────────────────────────────┘

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  #1  🔴 CRITICAL — Hardcoded Stripe Secret Key
  ╭─ src/config.js:14
  │  const STRIPE_KEY = "sk_live_51ABC..."
  │
  │  Why: Anyone who sees your code gets full access to your
  │  Stripe account — they can issue refunds, see customer
  │  payment data, and transfer money.
  │
  │  Fix: Move this to an environment variable:
  │  ╭────────────────────────────────────────────────
  │  │  const STRIPE_KEY = process.env.STRIPE_SECRET_KEY
  │  ╰────────────────────────────────────────────────
  ╰─

  #2  🔴 CRITICAL — SQL Injection
  ╭─ backend/routes/users.py:28
  │  cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")
  │
  │  Why: An attacker can type special characters into your
  │  form/URL and run any SQL command — read your entire
  │  database, delete tables, or log in as admin.
  │
  │  Fix: Use parameterized queries:
  │  ╭────────────────────────────────────────────────
  │  │  cursor.execute(
  │  │      "SELECT * FROM users WHERE id = %s",
  │  │      (user_id,)
  │  │  )
  │  ╰────────────────────────────────────────────────
  ╰─

  #3  🔴 CRITICAL — JWT Decoded Without Verification
  ╭─ src/middleware/auth.js:12
  │  const user = jwt.decode(token)
  │
  │  Why: jwt.decode() does NOT verify the signature. Anyone
  │  can craft a fake token with any user ID and your app
  │  will trust it. They can log in as any user, including admin.
  │
  │  Fix: Use jwt.verify() with your secret:
  │  ╭────────────────────────────────────────────────
  │  │  const user = jwt.verify(token, process.env.JWT_SECRET)
  │  ╰────────────────────────────────────────────────
  ╰─

  ... (more findings) ...

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Summary: 16 issues found
  🔴 3 critical  🟠 7 high  🟡 4 medium  🔵 2 low

  Score: 34/100 🔴 DANGEROUS
  Fix the 🔴 CRITICAL issues first — they're actively dangerous.

  💬 Want to chat about a finding? Run: secgrep --chat <number>
  📚 Want to learn more? Run: secgrep --learn
```

### Quiet Mode (--quiet)

```
  🔍 secgrep v1.0.0 — ./my-saas-app
  Score: 34/100 🔴 DANGEROUS
  🔴 3 critical  🟠 7 high  🟡 4 medium  🔵 2 low
```

### Score-Only Mode (--score-only)

```
34
```

(Just the number — for CI/CD scripts)

---

## 6. Interactive AI Chat

### Overview

The killer feature. After scanning, users can have a natural-language conversation with AI about any specific finding. The AI understands their code context and can explain, demonstrate, and fix vulnerabilities.

### Entry Points

```bash
# Chat about a specific finding after scan
secgrep --chat 1

# Chat mode after scan (pick a finding interactively)
secgrep --chat

# Scan and immediately enter chat
secgrep --chat
```

### Chat Interface Design

```
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  💬 secgrep AI — Finding #1: SQL Injection
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  File: backend/routes/users.py:28
  Code: cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")

  You can ask me anything about this vulnerability.
  Type 'fix' for the fix, 'next' for next finding, 'quit' to exit.

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  you → how can someone actually hack this?

  🤖 → Here's exactly how an attacker would exploit this:

     Your URL looks like: /api/users/123
     The attacker changes it to: /api/users/1 OR 1=1--

     Your code builds this SQL:
       SELECT * FROM users WHERE id = 1 OR 1=1--

     That "OR 1=1" makes the WHERE clause always true,
     so it returns EVERY user in your database.

     Worse, they could do:
       /api/users/1; DROP TABLE users--

     Which would DELETE your entire users table.

  you → but this endpoint requires login, is it still bad?

  🤖 → Yes, still critical. Here's why:

     1. Any logged-in user can access OTHER users' data.
        A regular user could see admin accounts, passwords,
        emails — everything in the users table.

     2. A logged-in user could modify or delete data.
        Just because they're authenticated doesn't mean
        they should have full database access.

     3. If even one account is compromised (leaked password,
        session hijack), the attacker gets full DB access.

     Authentication ≠ Authorization. Login checks WHO you
     are. This bug lets any "who" do ANYTHING.

  you → fix it

  🤖 → Here's your code rewritten with parameterized queries:

     ╭─ backend/routes/users.py:28
     │  # Before (vulnerable):
     │  cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")
     │
     │  # After (safe):
     │  cursor.execute(
     │      "SELECT * FROM users WHERE id = %s",
     │      (user_id,)
     │  )
     ╰─

     The %s placeholder tells the database to treat user_id
     as DATA, never as SQL code. Even if someone types
     "1 OR 1=1", it looks for a user literally named that.

     Want me to apply this fix to your file? (y/n)

  you → y

  ✅ Fix applied to backend/routes/users.py:28

  you → next

  💬 Moving to Finding #2: Hardcoded API Key...
```

### AI Context Window

For each finding, the AI receives:
1. The finding metadata (type, severity, file, line)
2. The vulnerable code (10 lines before and after)
3. The file's imports (to understand framework context)
4. Framework detection result
5. Previous messages in this chat session

**Privacy**: Only the relevant code snippet is sent, not the full file or project.

### Quick Commands in Chat

| Command | Action |
|---------|--------|
| `fix` | Show the fix for current finding |
| `apply` | Apply the fix to the file |
| `explain` | Detailed explanation of the vulnerability type |
| `exploit` | Show how an attacker would exploit this |
| `next` | Move to next finding |
| `prev` | Move to previous finding |
| `list` | Show all findings |
| `#3` | Jump to finding #3 |
| `quit` / `q` | Exit chat |

### AI Provider Hierarchy

1. **Local (Ollama)** — auto-detected, free, private. Best for quick Q&A.
2. **Cloud (Claude API)** — opt-in, $0.01-0.05 per conversation. Best for complex analysis.
3. **No AI available** — show pre-written explanations and fixes (bundled knowledge base).

---

## 7. Learn Mode

### Overview

When run with `--learn`, each finding includes an educational section that teaches the user about the vulnerability class — not just this instance, but the general concept so they stop making the mistake.

### Learn Mode Content Structure

Each vulnerability type has a learn module:

```
  #2  🔴 CRITICAL — SQL Injection
  ╭─ backend/routes/users.py:28
  │  cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")
  │
  │  Why: An attacker can inject SQL commands through your
  │  form inputs and control your database.
  │
  │  Fix: Use parameterized queries (see below).
  ╰─

  📚 LEARN: SQL Injection

  ┌─ What is it? ──────────────────────────────────────
  │
  │  SQL Injection happens when user input becomes part
  │  of a database query. The database can't tell the
  │  difference between your code and the attacker's input.
  │
  │  Think of it like a mad-libs game:
  │    "Get me the user named ___"
  │  You expect: "Alice"
  │  Attacker types: "Alice OR delete everything"
  │
  └────────────────────────────────────────────────────

  ┌─ Try it yourself ──────────────────────────────────
  │
  │  1. Open your app's login page
  │  2. In the username field, type:  ' OR '1'='1
  │  3. Put anything in the password field
  │  4. If you get logged in, your app is vulnerable
  │
  └────────────────────────────────────────────────────

  ┌─ The rule to remember ─────────────────────────────
  │
  │  NEVER build SQL queries with string concatenation
  │  or template literals. ALWAYS use parameterized
  │  queries — the ? or $1 or %s syntax.
  │
  │  ❌  f"SELECT * FROM users WHERE id = {user_id}"
  │  ✅  "SELECT * FROM users WHERE id = %s", (user_id,)
  │
  └────────────────────────────────────────────────────

  ┌─ Why does this happen with AI code? ───────────────
  │
  │  AI assistants often generate the vulnerable version
  │  because string interpolation is more common in their
  │  training data. The safe version requires knowing
  │  about SQL injection — something the AI doesn't
  │  prioritize when you say "make it work."
  │
  └────────────────────────────────────────────────────
```

### Learn Modules (bundled with secgrep)

| Module | Covers | Difficulty |
|--------|--------|------------|
| SQL Injection 101 | What it is, how to exploit, parameterized queries | Beginner |
| XSS 101 | Stored vs reflected, DOM manipulation, sanitization | Beginner |
| Secrets Management | Env vars, .env files, secret managers, rotation | Beginner |
| Auth & Sessions | JWT, sessions, bcrypt, timing attacks | Intermediate |
| CORS & CSRF | What they protect, common misconfigurations | Intermediate |
| Crypto Basics | Hashing vs encryption, bcrypt, secure random | Intermediate |
| Path Traversal | Directory traversal, path validation, chroot | Beginner |
| Dependency Security | Supply chain attacks, lockfiles, auditing | Beginner |
| Command Injection | Shell escaping, execFile vs exec, subprocess | Intermediate |

---

## 8. User Stories

### MVP User Stories

| ID | As a... | I want to... | So that... |
|----|---------|-------------|------------|
| US-01 | Vibe coder | Run one command to scan my project | I know if my code has security issues |
| US-02 | Vibe coder | See findings in plain English | I understand what's wrong without Googling jargon |
| US-03 | Vibe coder | Get a security score | I know how bad (or good) things are at a glance |
| US-04 | Vibe coder | See copy-paste fixes | I can fix issues without figuring out the solution myself |
| US-05 | Vibe coder | Scan without internet | My code stays private on my machine |
| US-06 | Vibe coder | Not install anything permanently | I can use npx for a quick scan without commitment |
| US-07 | Junior dev | See which issues to fix first | I prioritize critical issues over minor ones |
| US-08 | Indie hacker | Get JSON output | I can integrate the scan into my CI pipeline |
| US-09 | Vibe coder | Have the tool detect my framework | I get relevant, specific advice for Next.js/Express/Django/FastAPI |
| US-10 | Vibe coder | Ignore false positives | I don't waste time on non-issues |

### AI Feature User Stories

| ID | As a... | I want to... | So that... |
|----|---------|-------------|------------|
| US-11 | Vibe coder | Chat with AI about a finding | I understand what the vulnerability means for MY code |
| US-12 | Vibe coder | Ask "how would someone hack this?" | I see the real-world impact, not abstract risk |
| US-13 | Vibe coder | Say "fix it for me" | The AI rewrites my code with the fix applied |
| US-14 | Vibe coder | Have the AI auto-apply fixes | I don't have to copy-paste — it just fixes the file |
| US-15 | Beginner | Use --learn to study security | I build security intuition over time |
| US-16 | Vibe coder | Use AI without an API key | Local AI (Ollama) works for free |
| US-17 | Privacy-focused dev | Know exactly what code is sent to AI | I control what leaves my machine |

---

## 9. Error Handling & Edge Cases

### File System Edge Cases

| Scenario | Behavior |
|----------|----------|
| Empty directory | "No source files found. Is this a JavaScript or Python project?" |
| No package.json or requirements.txt | Scan anyway, use generic rules (no framework-specific) |
| Binary files | Skip silently |
| Symlinks | Follow symlinks, detect cycles, skip on cycle |
| Very large files (> 1MB) | Scan but warn: "Large file — scan may be slower" |
| Permission denied | Skip file, warn in report: "Could not read: file.js (permission denied)" |
| Minified files | Detect (single very long line), skip with note |
| node_modules accidentally committed | Detect, warn, skip |
| > 10,000 files | Warn about scan time, suggest using --ignore |
| Non-UTF-8 encoding | Skip with note, don't crash |

### AI Edge Cases

| Scenario | Behavior |
|----------|----------|
| Ollama not running | Fall back to pre-written explanations, suggest `--setup-ai` |
| Ollama running but no model | Suggest: "Run `ollama pull foundation-sec-8b` to enable AI" |
| API key invalid | "Your API key doesn't work. Check ~/.secgrep/config" |
| API rate limited | "AI is rate-limited. Showing pre-written explanation instead." |
| AI returns nonsense | Validate response format, fall back to pre-written content |
| Network error during cloud AI | "Cloud AI unavailable. Using local analysis." |
| AI model takes too long | 30-second timeout, fall back to pre-written content |

### Scan Result Edge Cases

| Scenario | Behavior |
|----------|----------|
| Zero findings | "🎉 No security issues found! Score: 100/100. Nice work." |
| > 100 findings | Group by category, show top 10, offer full report with --verbose |
| All findings are LOW | "Your code looks mostly good. These are minor suggestions." |
| Mixed JS and Python project | Scan both, report both, single combined score |
| Test files with intentional vulnerabilities | Detect test files, reduce severity, note in report |

---

## 10. Accessibility & Internationalization

### Accessibility

- **No-color mode**: `--no-color` strips all ANSI codes for screen readers and piping
- **Severity without color**: Each severity uses text labels (CRITICAL, HIGH, MEDIUM, LOW) in addition to color
- **Structured output**: JSON output is fully accessible to screen readers via `--output json`
- **Clear hierarchy**: Findings use numbered lists, consistent formatting
- **Keyboard-only chat**: AI chat works fully with keyboard, no mouse required
- **Exit codes**: Meaningful exit codes for scripting (0 = clean, 1 = findings, 2 = error)

### Internationalization (Future)

- V1.0: English only
- Architecture supports future i18n:
  - All user-facing strings in a locale file
  - Finding descriptions, explanations, and fix messages are templates
  - Learn mode content in separate locale-specific files
- Priority languages for future: Spanish, Portuguese, Hindi, Japanese, Chinese
- Community-contributed translations via JSON locale files

---

*This specification is the source of truth for what secgrep does. Update it before changing behavior.*
