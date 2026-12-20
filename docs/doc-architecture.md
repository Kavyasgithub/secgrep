# secgrep — Architecture Document

*Version 1.0 | December 2026*

---

## 1. System Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        secgrep CLI                       │
│                                                             │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │   CLI    │───▶│   Scanner    │───▶│    Reporter      │   │
│  │  Parser  │    │   Engine     │    │    Engine         │   │
│  └──────────┘    └──────┬───────┘    └────────┬─────────┘   │
│                         │                     │             │
│         ┌───────────────┼─────────────┐       │             │
│         ▼               ▼             ▼       │             │
│  ┌────────────┐  ┌────────────┐ ┌──────────┐  │             │
│  │   File     │  │  Scanner   │ │  AI      │  │             │
│  │  Discovery │  │  Modules   │ │  Layer   │──┘             │
│  └────────────┘  │  (9 types) │ └────┬─────┘               │
│                  └────────────┘      │                      │
│                                 ┌────┼─────────┐            │
│                                 ▼    ▼         ▼            │
│                           ┌───────┐┌──────┐┌────────┐       │
│                           │Ollama ││Claude││Bundled │       │
│                           │(local)││(cloud)││KB     │       │
│                           └───────┘└──────┘└────────┘       │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Component Breakdown

### 2.1 CLI Parser (`src/cli.js`)

**Responsibility**: Parse command-line arguments, validate inputs, orchestrate the scan pipeline.

**Behavior:**
1. Parse `process.argv` using argument parser
2. Load `.secgrep.yml` if present, merge with CLI flags (CLI wins)
3. Validate: path exists, severity is valid, output format is valid
4. Construct a `ScanConfig` object
5. Call `Scanner.scan(config)` → get `ScanResult`
6. Pass `ScanResult` to appropriate reporter
7. If `--chat` flag, enter interactive chat mode
8. Set exit code based on findings

**Input**: `process.argv`  
**Output**: Exit code (0, 1, 2, or 3)

### 2.2 File Discovery (`src/utils/file-discovery.js`)

**Responsibility**: Walk the project directory and return a list of scannable files.

**Behavior:**
1. Use `fast-glob` to walk the directory tree
2. Apply built-in ignore patterns:
   ```
   node_modules/**, .git/**, __pycache__/**, venv/**,
   .venv/**, env/**, dist/**, build/**, .next/**,
   coverage/**, *.min.js, *.min.css, *.map,
   *.png, *.jpg, *.gif, *.ico, *.woff, *.ttf,
   package-lock.json, yarn.lock, pnpm-lock.yaml,
   poetry.lock, Pipfile.lock
   ```
3. Apply `.gitignore` patterns (parse and respect)
4. Apply user `--ignore` patterns
5. Filter by extension:
   - JS: `.js`, `.jsx`, `.ts`, `.tsx`, `.mjs`, `.cjs`
   - Python: `.py`
   - Config: `.json`, `.yml`, `.yaml`, `.toml`, `.env`, `.cfg`, `.ini`
6. Return `FileInfo[]`: path, language, size, relative path

**Performance:**
- Use `fast-glob` with `ignore` option (don't walk ignored dirs at all)
- Limit directory depth to 20 levels (configurable)
- Skip files > 5MB
- Parallel file reading with configurable concurrency (default: 10)

### 2.3 Framework Detector (`src/utils/framework-detector.js`)

**Responsibility**: Detect which frameworks/libraries the project uses.

**Behavior:**
1. Check for `package.json` → parse `dependencies` + `devDependencies`
2. Check for `requirements.txt`, `Pipfile`, `pyproject.toml` → parse dependencies
3. Match against known framework packages
4. Return `FrameworkInfo`: name, version, language, detected config files

**Output**: `{ js: 'nextjs' | 'express' | ... | null, python: 'django' | 'flask' | ... | null }`

### 2.4 Scanner Engine (`src/scanner.js`)

**Responsibility**: Core orchestrator. Loads scanner modules, runs them against discovered files, collects findings.

**Behavior:**
1. Receive `ScanConfig` (files, framework, severity threshold, scanner whitelist)
2. Load scanner modules from `src/scanners/`
3. For each file:
   a. Read file content
   b. Parse into AST (if applicable)
   c. Run each scanner against the file
   d. Collect raw findings
4. Deduplicate findings (same location, same type)
5. If AI is enabled, pass findings through AI triage layer
6. Calculate Security Score
7. Sort findings by severity (CRITICAL first)
8. Return `ScanResult`

**Data structures:**

```javascript
// Input
ScanConfig {
  targetPath: string
  files: FileInfo[]
  framework: FrameworkInfo
  severity: 'low' | 'medium' | 'high' | 'critical'
  scanners: string[]          // which scanners to run
  aiEnabled: boolean
  aiProvider: 'ollama' | 'cloud' | null
  baseline: Finding[] | null  // known issues to skip
}

// Output
ScanResult {
  findings: Finding[]
  score: SecurityScore
  meta: ScanMeta
}

Finding {
  id: string                  // unique hash of location + type
  scanner: string             // scanner module name
  severity: 'critical' | 'high' | 'medium' | 'low'
  title: string               // plain English title
  description: string         // plain English explanation
  file: string                // relative file path
  line: number                // line number
  column: number              // column number
  code: string                // the vulnerable line(s)
  codeContext: string         // 5 lines before and after
  fix: FixSuggestion          // suggested fix
  framework: string | null    // which framework rule matched
  confidence: number          // 0-100 (100 = certain)
  cwe: string | null          // CWE ID (hidden from user, used internally)
  aiExplanation: string | null // AI-generated explanation (if AI enabled)
}

FixSuggestion {
  description: string         // plain English description of the fix
  before: string              // the vulnerable code
  after: string               // the fixed code
  autoFixable: boolean        // can secgrep apply this automatically?
}

SecurityScore {
  total: number               // 0-100
  rating: string              // SOLID | DECENT | RISKY | DANGEROUS
  categories: {
    [scannerName]: {
      score: number           // 0-10
      findingCount: number
    }
  }
}

ScanMeta {
  targetPath: string
  filesScanned: number
  filesByLanguage: { js: number, python: number }
  framework: FrameworkInfo
  scanTime: number            // milliseconds
  aiUsed: boolean
  version: string
}
```

### 2.5 Scanner Modules (`src/scanners/*.js`)

**Responsibility**: Each scanner module is a self-contained detector for one vulnerability class.

**Interface**: Every scanner module exports a single function:

```javascript
// Scanner module interface
module.exports = {
  id: 'scanner-name',
  name: 'Human Readable Name',
  description: 'What this scanner detects',
  supportedLanguages: ['javascript', 'python'],
  defaultSeverity: 'critical',

  scan(fileContent, fileInfo, frameworkInfo) {
    // Returns: Finding[] (without id, aiExplanation — engine adds those)
    return findings
  }
}
```

**Scanner architecture:**

```
┌─────────────────────────────────────────────────┐
│                Scanner Module                    │
│                                                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │  Language   │  │  Pattern   │  │  Framework │ │
│  │  Detector   │──▶  Matcher   │──▶  Rules     │ │
│  └────────────┘  └────────────┘  └────────────┘ │
│        │               │              │          │
│        ▼               ▼              ▼          │
│  Is this file     Match regex    Apply rules     │
│  JS or Python?    + AST patterns specific to     │
│                   against code   the framework   │
│                                                  │
│  Output: Finding[]                               │
└─────────────────────────────────────────────────┘
```

**Pattern matching strategy (hybrid regex + AST):**

1. **Fast pass (regex)**: Quick regex scan for obvious patterns. If nothing matches, skip the file for this scanner. This keeps scans fast.
2. **AST pass (when regex matches)**: Parse the relevant section into AST for precise analysis. Confirms the regex hit is real, not in a comment/string, and gathers context (variable origin, function scope, etc.).
3. **Framework pass**: If a framework is detected, apply framework-specific rules that may elevate or suppress findings.

### 2.6 AI Layer (`src/ai/`)

**Responsibility**: Optional intelligence layer that improves scan quality using AI.

**Sub-components:**

```
src/ai/
├── index.js            # AI layer orchestrator
├── provider.js         # Provider detection and selection
├── ollama-client.js    # Local Ollama API client
├── cloud-client.js     # Claude API client
├── triage.js           # False positive filtering
├── explainer.js        # Plain-English explanation generation
├── fixer.js            # Code fix generation
├── chat.js             # Interactive chat session manager
├── privacy.js          # Code sanitization before sending to AI
└── knowledge-base.js   # Bundled CWE + fix examples
```

#### AI Orchestrator (`index.js`)

```
┌─────────────────────────────────────────────────────┐
│                   AI Layer                           │
│                                                      │
│  Input: Raw findings from scanner engine             │
│                                                      │
│  ┌──────────────────────────────────────────────┐    │
│  │  1. Provider Detection                        │    │
│  │     Is Ollama running? → Use local            │    │
│  │     API key configured? → Use cloud (opt-in)  │    │
│  │     Neither? → Use bundled knowledge base     │    │
│  └──────────────────┬───────────────────────────┘    │
│                     ▼                                │
│  ┌──────────────────────────────────────────────┐    │
│  │  2. Privacy Sanitizer                         │    │
│  │     Strip secrets from code context           │    │
│  │     Mask variable values                      │    │
│  │     Keep structure, remove sensitive data     │    │
│  └──────────────────┬───────────────────────────┘    │
│                     ▼                                │
│  ┌──────────────────────────────────────────────┐    │
│  │  3. Triage (per finding)                      │    │
│  │     Send: finding + code context + framework  │    │
│  │     Receive: confidence score (0-100)         │    │
│  │     Filter: drop findings below threshold     │    │
│  └──────────────────┬───────────────────────────┘    │
│                     ▼                                │
│  ┌──────────────────────────────────────────────┐    │
│  │  4. Explain (per finding that survived triage)│    │
│  │     Generate plain-English explanation         │    │
│  │     Contextualized to their specific code     │    │
│  └──────────────────┬───────────────────────────┘    │
│                     ▼                                │
│  Output: Enhanced findings with AI explanations     │
└─────────────────────────────────────────────────────┘
```

#### Chat Session Manager (`chat.js`)

Manages the interactive conversation between the user and AI about a specific finding.

```
┌──────────────────────────────────────────────────┐
│              Chat Session                         │
│                                                   │
│  State:                                           │
│  ├── currentFinding: Finding                      │
│  ├── conversationHistory: Message[]               │
│  ├── provider: 'ollama' | 'cloud' | 'kb'         │
│  └── fileContext: string (10 lines around code)   │
│                                                   │
│  System Prompt:                                   │
│  "You are a security expert explaining a          │
│   vulnerability to a beginner developer.          │
│   Be friendly, use plain English, give            │
│   concrete examples from THEIR code.              │
│   The finding is: [finding details]               │
│   The code context is: [sanitized code]           │
│   The framework is: [framework]"                  │
│                                                   │
│  Commands:                                        │
│  ├── fix → Generate and show fix                  │
│  ├── apply → Write fix to file                    │
│  ├── exploit → Show exploitation scenario         │
│  ├── next/prev → Navigate findings                │
│  └── quit → End chat                              │
└──────────────────────────────────────────────────┘
```

#### Privacy Sanitizer (`privacy.js`)

Before any code is sent to an AI provider (even local), it's sanitized:

```
Input:  const STRIPE_KEY = "sk_live_51ABC123def456"
        const dbUrl = "postgres://admin:s3cret@db.host.com/prod"
        db.query(`SELECT * FROM users WHERE id = ${req.params.id}`)

Output: const STRIPE_KEY = "[REDACTED_API_KEY]"
        const dbUrl = "[REDACTED_DATABASE_URL]"
        db.query(`SELECT * FROM users WHERE id = ${req.params.id}`)
        // ^ The vulnerability pattern is preserved, only secrets are stripped
```

**Rules:**
1. Replace any value matched by the secrets scanner with `[REDACTED_*]`
2. Replace string literals assigned to vars named `password`, `secret`, `key`, `token` with `[REDACTED]`
3. Replace database connection strings with `[REDACTED_DATABASE_URL]`
4. Keep variable names, function names, and code structure intact
5. Keep the vulnerability pattern intact (the whole point is to analyze it)

### 2.7 Reporter Engine (`src/reporters/`)

**Responsibility**: Format scan results for output.

```
src/reporters/
├── terminal.js    # Colored terminal output (default)
├── json.js        # Structured JSON
├── html.js        # Shareable HTML report
└── sarif.js       # SARIF format for GitHub Code Scanning
```

#### Terminal Reporter

- Uses `chalk` for colors
- Box-drawing characters for structure
- Responsive to terminal width (wraps long lines)
- Respects `NO_COLOR` env var and `--no-color` flag
- Streams output (shows findings as they're found, not all at once)

#### JSON Reporter

```json
{
  "version": "1.0.0",
  "meta": {
    "targetPath": "./my-project",
    "filesScanned": 84,
    "filesByLanguage": { "javascript": 52, "python": 32 },
    "framework": { "js": "nextjs", "python": "fastapi" },
    "scanTime": 2341,
    "timestamp": "2026-12-19T10:30:00Z"
  },
  "score": {
    "total": 34,
    "rating": "DANGEROUS",
    "categories": {
      "secrets": { "score": 2, "findings": 3 },
      "sql-injection": { "score": 5, "findings": 2 }
    }
  },
  "findings": [
    {
      "id": "a1b2c3d4",
      "scanner": "secrets",
      "severity": "critical",
      "title": "Hardcoded Stripe Secret Key",
      "description": "Anyone who sees your code gets full access to your Stripe account.",
      "file": "src/config.js",
      "line": 14,
      "column": 7,
      "code": "const STRIPE_KEY = \"sk_live_51ABC...\"",
      "fix": {
        "description": "Move this to an environment variable",
        "before": "const STRIPE_KEY = \"sk_live_51ABC...\"",
        "after": "const STRIPE_KEY = process.env.STRIPE_SECRET_KEY",
        "autoFixable": true
      },
      "confidence": 98,
      "cwe": "CWE-798"
    }
  ],
  "summary": {
    "total": 16,
    "critical": 3,
    "high": 7,
    "medium": 4,
    "low": 2
  }
}
```

---

## 3. Data Flow

### Complete Scan Pipeline

```
  User runs: npx secgrep ./my-project --ai

  ┌─────────┐
  │  CLI    │  Parse args, load config
  │  Parser │  Validate inputs
  └────┬────┘
       ▼
  ┌─────────────┐
  │  File       │  Walk directory tree
  │  Discovery  │  Apply ignore patterns
  │             │  Filter by extension
  └────┬────────┘  Return FileInfo[]
       ▼
  ┌─────────────┐
  │  Framework  │  Parse package.json / requirements.txt
  │  Detector   │  Match known frameworks
  └────┬────────┘  Return FrameworkInfo
       ▼
  ┌─────────────┐
  │  Scanner    │  For each file:
  │  Engine     │    Read content
  │             │    Run each scanner module
  │             │    Collect raw findings
  │             │  Deduplicate
  └────┬────────┘  Return Finding[] (raw)
       ▼
  ┌─────────────┐
  │  AI Layer   │  (if --ai or Ollama detected)
  │  (optional) │  Sanitize code snippets
  │             │  Triage: score each finding
  │             │  Filter low-confidence findings
  │             │  Generate explanations
  └────┬────────┘  Return Finding[] (enhanced)
       ▼
  ┌─────────────┐
  │  Score      │  Calculate category scores
  │  Calculator │  Calculate total score
  │             │  Determine rating
  └────┬────────┘  Return SecurityScore
       ▼
  ┌─────────────┐
  │  Reporter   │  Format findings for output
  │             │  terminal | json | html | sarif
  └────┬────────┘  Print to stdout or file
       ▼
  ┌─────────────┐
  │  Chat       │  (if --chat)
  │  Session    │  Interactive conversation
  │             │  Per-finding Q&A with AI
  └─────────────┘
```

---

## 4. AI Integration Architecture (Three-Tier)

```
┌─────────────────────────────────────────────────────────┐
│                     AI Integration                       │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  Tier 1: FAST (always available, offline, free)    │  │
│  │                                                     │  │
│  │  • Regex + AST pattern matching                     │  │
│  │  • All 9 scanners run deterministically             │  │
│  │  • Bundled knowledge base for explanations          │  │
│  │  • Pre-written fix suggestions                      │  │
│  │  • ~2-5 seconds per scan                            │  │
│  │  • No network calls whatsoever                      │  │
│  └────────────────────────────────────────────────────┘  │
│                         │                                │
│                         ▼                                │
│  ┌────────────────────────────────────────────────────┐  │
│  │  Tier 2: SMART (auto-detected, local, free)       │  │
│  │                                                     │  │
│  │  Activated when: Ollama running on localhost:11434  │  │
│  │                                                     │  │
│  │  • False positive triage (confidence scoring)       │  │
│  │  • Contextual plain-English explanations            │  │
│  │  • Framework-aware analysis                         │  │
│  │  • Interactive chat (basic)                         │  │
│  │  • ~30-60 seconds with 8B model                     │  │
│  │  • Code never leaves localhost                      │  │
│  │                                                     │  │
│  │  Models: foundation-sec-8b (preferred),             │  │
│  │          qwen2.5-coder:7b, phi-4-mini              │  │
│  └────────────────────────────────────────────────────┘  │
│                         │                                │
│                         ▼                                │
│  ┌────────────────────────────────────────────────────┐  │
│  │  Tier 3: DEEP (opt-in, cloud, paid)               │  │
│  │                                                     │  │
│  │  Activated when: --deep flag + API key configured  │  │
│  │                                                     │  │
│  │  • Cross-file data flow analysis                    │  │
│  │  • Contextual code rewrite (fix generation)         │  │
│  │  • Multi-file vulnerability chain detection         │  │
│  │  • Advanced interactive chat                        │  │
│  │  • ~$0.01-0.05 per scan                             │  │
│  │  • Only sanitized snippets sent (not full files)    │  │
│  │                                                     │  │
│  │  Provider: Claude API                               │  │
│  │    Haiku 5.5 for triage (~$0.00005/finding)         │  │
│  │    Sonnet 5.5 for fixes (~$0.004/fix)               │  │
│  │    Sonnet 5.5 for chat conversations                │  │
│  └────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Provider Detection Flow

```javascript
async function detectProvider(config) {
  // 1. Check if user forced a specific provider
  if (config.deep && config.apiKey) return 'cloud'
  if (config.ai === false) return null

  // 2. Try Ollama (auto-detect)
  try {
    const response = await fetch('http://localhost:11434/api/tags')
    if (response.ok) {
      const models = await response.json()
      const secModel = models.find(m => m.name.includes('foundation-sec'))
      return { provider: 'ollama', model: secModel?.name || 'qwen2.5-coder:7b' }
    }
  } catch {
    // Ollama not running, continue
  }

  // 3. Check for API key in config
  const apiKey = config.apiKey || loadConfigFile()?.apiKey
  if (apiKey && config.deep) return { provider: 'cloud', apiKey }

  // 4. Fall back to bundled knowledge base
  return { provider: 'knowledge-base' }
}
```

---

## 5. Privacy Architecture

### Data Flow by Provider

```
┌──────────────────────────────────────────────────────────────┐
│  What leaves your machine?                                    │
│                                                               │
│  Tier 1 (Offline):     NOTHING                                │
│  ┌──────────────────────────────────────────────────────┐     │
│  │  scan → findings → report                            │     │
│  │  All local. Zero network calls.                      │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                               │
│  Tier 2 (Local AI):    NOTHING (Ollama = localhost)           │
│  ┌──────────────────────────────────────────────────────┐     │
│  │  scan → sanitize code → Ollama (localhost) → enhance │     │
│  │  Secrets stripped. Stays on your machine.             │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                               │
│  Tier 3 (Cloud AI):    Sanitized code snippets only          │
│  ┌──────────────────────────────────────────────────────┐     │
│  │  scan → sanitize code → strip secrets →               │     │
│  │  send 10-50 lines per finding → Claude API →          │     │
│  │  receive explanation/fix                               │     │
│  │                                                        │     │
│  │  What IS sent:                                         │     │
│  │  • Code structure around the finding (10-50 lines)     │     │
│  │  • Variable names, function names                      │     │
│  │  • Framework name                                      │     │
│  │  • Finding type and severity                           │     │
│  │                                                        │     │
│  │  What is NOT sent:                                     │     │
│  │  • Full files or project structure                     │     │
│  │  • Secrets, API keys, passwords (stripped)             │     │
│  │  • Database URLs (stripped)                            │     │
│  │  • File paths (sent as relative, project name omitted) │     │
│  │  • Any telemetry or usage data                         │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                               │
│  --dry-run: Shows exactly what would be sent before sending   │
└──────────────────────────────────────────────────────────────┘
```

### No Telemetry Policy

secgrep collects **zero telemetry** by default:
- No usage analytics
- No crash reporting
- No "phone home" on startup
- No version check pings
- No anonymous data collection

If we add opt-in telemetry in the future, it will be:
- Explicitly opt-in (not opt-out)
- Documented exactly what's collected
- A separate `--telemetry` flag to enable

---

## 6. Plugin / Extensibility Architecture

### Custom Scanner Rules (V2)

Users can write custom scanner rules in a `.secgrep/rules/` directory:

```yaml
# .secgrep/rules/no-console-log.yml
id: custom/no-console-log
name: Console.log in production
severity: low
languages: [javascript]
description: Remove console.log before deploying

patterns:
  - regex: 'console\.(log|debug|info)\('
    message: "console.log found — remove before deploying"
    fix:
      description: "Remove or replace with a proper logger"
```

### Scanner Plugin API (V3)

Third-party scanners can be published as npm packages:

```javascript
// secgrep-plugin-react-security/index.js
module.exports = {
  id: 'react-security',
  name: 'React Security Scanner',
  version: '1.0.0',
  supportedLanguages: ['javascript'],

  scan(fileContent, fileInfo, frameworkInfo) {
    const findings = []
    // Custom scanning logic
    return findings
  }
}
```

Install and use:
```bash
npm install -g secgrep-plugin-react-security
secgrep --scanners react-security,secrets,sql-injection
```

---

## 7. Complete File Structure

```
secgrep/
├── bin/
│   └── secgrep.js                 # CLI entry point (shebang)
│
├── src/
│   ├── cli.js                        # Argument parsing & orchestration
│   ├── scanner.js                    # Core scanning engine
│   ├── score.js                      # Security Score calculator
│   │
│   ├── scanners/
│   │   ├── index.js                  # Scanner module loader
│   │   ├── secrets.js                # Hardcoded secrets detection
│   │   ├── sql-injection.js          # SQL injection detection
│   │   ├── xss.js                    # Cross-site scripting detection
│   │   ├── command-injection.js      # Command/code injection detection
│   │   ├── path-traversal.js         # Path traversal detection
│   │   ├── insecure-config.js        # Insecure configuration detection
│   │   ├── weak-crypto.js            # Weak cryptography detection
│   │   ├── auth-issues.js            # Authentication issues detection
│   │   └── dependency-check.js       # Vulnerable dependency detection
│   │
│   ├── reporters/
│   │   ├── index.js                  # Reporter selection
│   │   ├── terminal.js               # Colored terminal output
│   │   ├── json.js                   # JSON output
│   │   ├── html.js                   # HTML report (V1.5)
│   │   └── sarif.js                  # SARIF output (V2)
│   │
│   ├── ai/
│   │   ├── index.js                  # AI layer orchestrator
│   │   ├── provider.js               # Provider detection & selection
│   │   ├── ollama-client.js          # Ollama API client
│   │   ├── cloud-client.js           # Claude API client
│   │   ├── triage.js                 # False positive triage
│   │   ├── explainer.js              # Explanation generation
│   │   ├── fixer.js                  # Fix code generation
│   │   ├── chat.js                   # Interactive chat manager
│   │   ├── privacy.js                # Code sanitization
│   │   └── prompts.js                # AI prompt templates
│   │
│   ├── utils/
│   │   ├── file-discovery.js         # Directory walker
│   │   ├── framework-detector.js     # Framework detection
│   │   ├── ast-parser.js             # AST parsing (acorn + tree-sitter)
│   │   ├── patterns.js               # Shared regex patterns
│   │   ├── config-loader.js          # .secgrep.yml loader
│   │   └── logger.js                 # Internal logging
│   │
│   └── data/
│       ├── knowledge-base.json       # Bundled CWE explanations + fixes
│       ├── vulnerable-packages.json  # Known vulnerable package versions
│       └── framework-rules.json      # Framework-specific rule definitions
│
├── test/
│   ├── fixtures/                     # Intentionally vulnerable test files
│   │   ├── js/                       # Vulnerable JS files
│   │   └── python/                   # Vulnerable Python files
│   ├── scanners/                     # Scanner unit tests
│   ├── integration/                  # End-to-end scan tests
│   └── ai/                           # AI layer tests (mocked)
│
├── package.json
├── README.md
├── LICENSE                           # MIT
├── .gitignore
└── .secgrep.yml                    # Example config (dogfood)
```

---

## 8. Key Design Decisions & Rationale

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| **Language** | Node.js | Python, Go, Rust | Target audience uses npm. `npx` enables zero-install usage. |
| **AST Parsing (JS)** | acorn | babel-parser, tree-sitter, swc | Lightweight, fast, no native deps. Pure JS. |
| **AST Parsing (Python)** | tree-sitter | Shelling to `python -c "import ast"` | No Python runtime dependency. Cross-platform. |
| **File walking** | fast-glob | glob, recursive-readdir, custom | Fastest, respects .gitignore, battle-tested. |
| **Terminal colors** | chalk | kleur, ansi-colors, picocolors | Most popular, good API, respects NO_COLOR. |
| **Arg parsing** | commander | yargs, oclif, meow | Simple, well-documented, no overhead. |
| **AI local** | Ollama | llama.cpp, LM Studio, vLLM | Most popular, simple API, auto-install. |
| **AI cloud** | Claude API | OpenAI, Gemini | Best code understanding, security expertise. |
| **Distribution** | npm (global + npx) | Homebrew, binary, Docker | Target audience lives in npm. Zero friction. |
| **License** | MIT | Apache 2.0, GPL | Maximum adoption, no corporate friction. |
| **Config format** | YAML | JSON, TOML | Human-readable, comments supported, familiar. |
| **No native deps** | Yes | tree-sitter-cli requires build | npm install must work without C compiler. |

**Note on tree-sitter**: The initial build will use regex for Python analysis. tree-sitter (via WASM bindings, not native) will be added in V1.5 for deeper Python AST analysis without requiring a C compiler.

---

## 9. Performance Considerations

### Targets

| Metric | Target | How |
|--------|--------|-----|
| Small project (< 50 files) | < 3 seconds | Sequential scan, no parallelism needed |
| Medium project (50-500 files) | < 10 seconds | Parallel file reading, 10 concurrent |
| Large project (500-5000 files) | < 30 seconds | Worker threads, streaming, 20 concurrent |
| npm install time | < 10 seconds | Minimal dependencies, no native builds |
| npx first run | < 15 seconds | Small package size, fast download |
| Memory usage | < 200MB | Stream large files, don't hold all in memory |

### Optimization Strategies

1. **Early termination**: If a file has no imports related to a scanner's domain, skip that scanner for the file
2. **Lazy AST parsing**: Parse AST only when regex finds a potential match
3. **File streaming**: Read large files in chunks, not all at once
4. **Parallel scanning**: Use Promise.all with concurrency limit for file processing
5. **Result caching**: Cache file hashes — skip unchanged files in watch mode
6. **Minimal deps**: Keep `node_modules` small for fast install

---

## 10. Security of the Scanner Itself

secgrep scans for security issues — it must not introduce them.

### Threat Model

| Threat | Mitigation |
|--------|------------|
| Malicious input files | Scanner treats all file content as untrusted data. No `eval()`, no dynamic imports. |
| Supply chain attack via our deps | Minimal dependencies, lockfile pinning, regular audits |
| Code execution via regex | Use safe regex patterns, test for ReDoS |
| Path traversal via scan path | Validate and resolve path before scanning |
| Secrets in our own code | No hardcoded keys, no telemetry endpoints |
| AI prompt injection | Sanitize code before sending to AI, validate AI responses |

### Security Practices

1. Run `npm audit` on every release
2. No `eval()` or `Function()` anywhere in our codebase
3. All file paths resolved with `path.resolve()` and checked against project root
4. AI prompts use structured output, not free-form parsing
5. Regular dependency updates via automated PRs
6. Dog-food: run secgrep on itself in CI

---

*This architecture document should be updated as the system evolves. Major changes warrant a new version.*
