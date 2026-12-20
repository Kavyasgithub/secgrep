# secgrep — Technical Specification

## 1. Runtime & Environment

| Attribute | Value |
|-----------|-------|
| Runtime | Node.js >= 18.0.0 (LTS) |
| Language | JavaScript (ES2022+, ESM modules) |
| Package manager | npm |
| Entry point | `bin/secgrep.js` |
| Module system | ESM (`"type": "module"` in package.json) |
| Test framework | Vitest |
| Linter | ESLint (self-eating — we lint our own code) |

---

## 2. Package.json Specification

```json
{
  "name": "secgrep",
  "version": "1.0.0",
  "description": "Security scanner for vibe coders. Find vulnerabilities before attackers do.",
  "type": "module",
  "bin": {
    "secgrep": "./bin/secgrep.js"
  },
  "engines": {
    "node": ">=18.0.0"
  },
  "files": [
    "bin/",
    "src/",
    "README.md"
  ],
  "keywords": [
    "security",
    "scanner",
    "sast",
    "vulnerability",
    "cli",
    "audit",
    "xss",
    "sql-injection",
    "secrets"
  ],
  "dependencies": {
    "commander": "^13.0.0",
    "chalk": "^5.4.0",
    "fdir": "^6.4.0",
    "picomatch": "^4.0.0",
    "ignore": "^7.0.0"
  },
  "optionalDependencies": {
    "tree-sitter": "^0.22.0",
    "tree-sitter-javascript": "^0.23.0",
    "tree-sitter-python": "^0.23.0"
  },
  "devDependencies": {
    "vitest": "^3.0.0",
    "eslint": "^10.0.0"
  }
}
```

**Design decisions:**
- tree-sitter is in `optionalDependencies` so the tool still installs on platforms where native compilation fails (falls back to regex-only mode)
- ESM-only — no CommonJS compatibility needed (modern Node.js)
- `files` array keeps the published package lean

---

## 3. CLI Interface Specification

### 3.1 Command Syntax

```
secgrep [path] [options]
```

### 3.2 Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `path` | string | `.` (cwd) | Directory to scan |

### 3.3 Options

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--output` | `-o` | string | `terminal` | Output format: `terminal`, `json`, `sarif`, `html`, `markdown` |
| `--severity` | `-s` | string | `low` | Minimum severity: `low`, `medium`, `high`, `critical` |
| `--fix-suggestions` | | boolean | `true` | Show fix suggestions |
| `--no-fix-suggestions` | | boolean | | Hide fix suggestions |
| `--ignore` | `-i` | string[] | `[]` | Additional glob patterns to ignore |
| `--ai` | | string | | AI mode: `explain`, `fix`, `triage`, `learn` |
| `--ai-provider` | | string | auto | AI provider: `ollama`, `claude`, `openai` |
| `--ai-model` | | string | auto | AI model name |
| `--no-ai` | | boolean | | Disable AI even if provider available |
| `--config` | `-c` | string | `.secgreprc` | Config file path |
| `--no-config` | | boolean | | Ignore config file |
| `--verbose` | | boolean | `false` | Show detailed scan progress |
| `--version` | `-v` | boolean | | Show version |
| `--help` | `-h` | boolean | | Show help |

### 3.4 Exit Codes

| Code | Meaning |
|------|---------|
| 0 | No findings at or above the minimum severity |
| 1 | Findings found at or above the minimum severity |
| 2 | Error during scan (invalid path, permission denied, etc.) |

---

## 4. Core Data Types

### 4.1 Finding

```javascript
/**
 * @typedef {Object} Finding
 * @property {string} ruleId - Unique rule identifier
 * @property {string} ruleName - Human-readable rule name
 * @property {'critical'|'high'|'medium'|'low'} severity
 * @property {'secrets'|'injection'|'xss'|'command'|'traversal'|'config'|'crypto'|'auth'|'deps'} category
 * @property {string} filePath - Absolute path to the file
 * @property {number} line - 1-indexed line number
 * @property {number} column - 1-indexed column number
 * @property {string} matchedCode - The specific code that matched
 * @property {string[]} codeSnippet - 5 lines around the finding
 * @property {Message} message - Human-readable explanation
 * @property {string[]} languages - Languages this rule applies to
 * @property {string[]} frameworks - Frameworks this rule applies to
 * @property {?AIExplanation} aiExplanation - AI-generated explanation (if enabled)
 */

/**
 * @typedef {Object} Message
 * @property {string} what - What was found (plain English)
 * @property {string} why - Why it's dangerous
 * @property {string} fix - How to fix it
 * @property {?CodeExample} example - Before/after code example
 */

/**
 * @typedef {Object} CodeExample
 * @property {string} bad - Vulnerable code
 * @property {string} good - Fixed code
 */

/**
 * @typedef {Object} AIExplanation
 * @property {string} explanation - AI-generated explanation
 * @property {?string} fixedCode - AI-generated fix
 * @property {?string} lesson - AI-generated security lesson
 * @property {string} provider - Which AI provider generated this
 */
```

### 4.2 ScanResult

```javascript
/**
 * @typedef {Object} ScanResult
 * @property {Finding[]} findings - All findings
 * @property {Score} score - Security score
 * @property {ScanMeta} meta - Scan metadata
 */

/**
 * @typedef {Object} Score
 * @property {number} overall - 0-100 overall score
 * @property {'solid'|'needs-work'|'risky'|'dangerous'} rating
 * @property {Object.<string, number>} categories - Per-category scores (0-10)
 */

/**
 * @typedef {Object} ScanMeta
 * @property {string} version - secgrep version
 * @property {string} scanPath - Path that was scanned
 * @property {number} filesScanned - Total files scanned
 * @property {number} jsFilesScanned - JavaScript/TypeScript files
 * @property {number} pyFilesScanned - Python files
 * @property {string[]} frameworksDetected - Detected frameworks
 * @property {number} scanDuration - Duration in milliseconds
 * @property {boolean} astEnabled - Whether AST validation was available
 * @property {?string} aiProvider - AI provider used (if any)
 */
```

### 4.3 Rule

```javascript
/**
 * @typedef {Object} Rule
 * @property {string} id - Unique identifier (kebab-case)
 * @property {string} name - Human-readable name
 * @property {'critical'|'high'|'medium'|'low'} severity
 * @property {string} category
 * @property {string[]} languages - ['javascript'] or ['python'] or both
 * @property {string[]} frameworks - ['express', 'next'] or ['any']
 * @property {RegExp[]} patterns - Regex patterns for pre-filter
 * @property {?Function} validate - AST validation function (optional)
 * @property {Message} message - Human-readable output
 * @property {?string} aiPrompt - Prompt template for AI explanation
 */
```

---

## 5. Module Specifications

### 5.1 File Discovery (`src/discovery/file-walker.js`)

```javascript
/**
 * Walks a directory tree and yields file paths matching criteria.
 * Respects .gitignore and default ignore patterns.
 *
 * @param {string} rootPath - Directory to walk
 * @param {Object} options
 * @param {string[]} options.extraIgnore - Additional ignore patterns
 * @returns {AsyncGenerator<string>} File paths
 */
export async function* walkFiles(rootPath, options = {}) { }

/**
 * Default directories/patterns always ignored.
 */
export const DEFAULT_IGNORES = [
  'node_modules',
  '.git',
  '__pycache__',
  'venv',
  '.venv',
  'env',
  '.env.local',
  'dist',
  'build',
  '.next',
  '.nuxt',
  'coverage',
  '.cache',
  '.tox',
  'egg-info',
  '*.min.js',
  '*.bundle.js',
  '*.map',
  'package-lock.json',
  'yarn.lock',
  'pnpm-lock.yaml',
  'poetry.lock',
];
```

### 5.2 Framework Detector (`src/discovery/framework-detector.js`)

```javascript
/**
 * Detects frameworks used in the project.
 *
 * @param {string} rootPath
 * @returns {Promise<Framework[]>}
 */
export async function detectFrameworks(rootPath) { }

/**
 * @typedef {Object} Framework
 * @property {string} name - 'next' | 'express' | 'react' | 'vue' | 'django' | 'flask' | 'fastapi'
 * @property {string} language - 'javascript' | 'python'
 * @property {string} version - Detected version (if available)
 */
```

### 5.3 Scanner Engine (`src/scanner.js`)

```javascript
/**
 * Core scanning engine. Loads rules, scans files, returns findings.
 *
 * @param {string} rootPath - Directory to scan
 * @param {ScanOptions} options
 * @returns {Promise<ScanResult>}
 */
export async function scan(rootPath, options = {}) { }

/**
 * @typedef {Object} ScanOptions
 * @property {string} severity - Minimum severity to report
 * @property {string[]} extraIgnore - Additional ignore patterns
 * @property {string[]} disabledRules - Rule IDs to disable
 * @property {string[]} enabledRules - Rule IDs to enable (overrides disabled)
 * @property {boolean} useAST - Enable AST validation (default: true if available)
 */
```

### 5.4 AI Layer (`src/ai/index.js`)

```javascript
/**
 * AI layer for enhanced explanations and fixes.
 *
 * @param {Finding[]} findings
 * @param {AIOptions} options
 * @returns {Promise<Finding[]>} Findings with AI annotations
 */
export async function enhanceWithAI(findings, options) { }

/**
 * @typedef {Object} AIOptions
 * @property {'explain'|'fix'|'triage'|'learn'} mode
 * @property {'ollama'|'claude'|'openai'|'auto'} provider
 * @property {?string} model - Model name override
 * @property {?string} apiKey - API key (from env or flag)
 */
```

### 5.5 AI Provider Interface

Each provider must implement:

```javascript
/**
 * @interface AIProvider
 */
class AIProvider {
  /**
   * Check if this provider is available.
   * @returns {Promise<boolean>}
   */
  async isAvailable() { }

  /**
   * Send a prompt and get a response.
   * @param {string} prompt
   * @param {Object} options
   * @param {string} options.model
   * @param {number} options.maxTokens
   * @returns {Promise<string>}
   */
  async complete(prompt, options = {}) { }

  /**
   * Provider name for logging.
   * @returns {string}
   */
  get name() { }
}
```

**Ollama provider implementation notes:**
- Connects to `http://localhost:11434` by default
- Checks availability via `GET /api/tags`
- Uses `POST /api/generate` for completions
- Default model: `deepseek-coder` (good for code, runs on 8GB RAM)
- Fallback models: `codellama`, `llama3`
- No API key needed

**Claude provider implementation notes:**
- Reads `ANTHROPIC_API_KEY` or `CLAUDE_API_KEY` from environment
- Uses Messages API (`POST https://api.anthropic.com/v1/messages`)
- Default model: latest Claude Sonnet (cost-effective for this use case)
- Sends minimal code context (5 lines around finding)

**OpenAI-compatible provider implementation notes:**
- Reads `OPENAI_API_KEY` from environment
- Also works with any OpenAI-compatible API (local LLMs, Azure, etc.)
- Supports `OPENAI_BASE_URL` for custom endpoints
- Uses Chat Completions API

---

## 6. AI Prompt Templates

### 6.1 Explain Prompt

```
You are a security expert explaining a vulnerability to a developer who
has never studied security. Use simple language, no jargon.

VULNERABILITY: {{ruleName}}
SEVERITY: {{severity}}
FILE: {{fileName}} (line {{line}})
CODE:
```
{{codeSnippet}}
```

FRAMEWORK: {{framework}}

Explain:
1. What this code does wrong (1-2 sentences)
2. What an attacker could do with this (give a concrete, scary example)
3. The fix (show the corrected code)

Keep it under 150 words. No CVE numbers. No "as a security expert" preamble.
```

### 6.2 Fix Prompt

```
You are a senior developer fixing a security vulnerability.

VULNERABILITY: {{ruleName}}
FILE: {{fileName}} (line {{line}})
LANGUAGE: {{language}}
FRAMEWORK: {{framework}}
CODE (the vulnerable section):
```
{{codeSnippet}}
```

Write ONLY the corrected code. Keep the same style, variable names,
and logic — just fix the security issue. Add a brief comment on the
line you changed explaining why.

Output the fixed code in a code block, nothing else.
```

### 6.3 Triage Prompt

```
You are a security engineer triaging vulnerability findings for a
web application. Rank these findings by real-world exploitability —
how likely an attacker would find and exploit each one.

FINDINGS:
{{findingsJSON}}

For each finding, respond with:
- rank (1 = most exploitable)
- exploitability: "easy" | "moderate" | "hard"
- reason (1 sentence — what makes this easy or hard to exploit)

Respond as a JSON array.
```

### 6.4 Learn Prompt

```
You are a friendly security teacher writing a mini-lesson for a
developer who just found a {{category}} vulnerability in their code.

The specific issue: {{ruleName}}
Their code: {{codeSnippet}}

Write a mini security lesson (under 200 words) that covers:

1. **What is {{category}}?** (1-2 sentences, plain English)
2. **Try it yourself:** Give them a simple, safe way to test if their
   app is vulnerable (like typing something in a form field)
3. **The rule to remember:** One sentence they can memorize and apply
   to all their future code
4. **Go deeper:** One free resource URL to learn more

No jargon. No CVE numbers. Write like you're texting a friend who
asked "wait, what's SQL injection?"
```

---

## 7. Scoring Algorithm

```javascript
const SEVERITY_WEIGHTS = {
  critical: 15,
  high: 8,
  medium: 3,
  low: 1,
};

const CATEGORY_WEIGHTS = {
  secrets: 2.0,     // Most impactful — direct account takeover
  injection: 1.8,   // Database compromise
  command: 1.8,     // Server compromise
  xss: 1.5,         // Client-side attacks
  auth: 1.5,        // Access control
  traversal: 1.3,   // File access
  config: 1.0,      // Misconfiguration
  crypto: 1.0,      // Weak cryptography
  deps: 0.8,        // Dependency vulnerabilities (less direct)
};

function calculateScore(findings) {
  let score = 100;

  for (const finding of findings) {
    const weight = SEVERITY_WEIGHTS[finding.severity];
    const categoryMultiplier = CATEGORY_WEIGHTS[finding.category];
    score -= weight * categoryMultiplier;
  }

  return Math.max(0, Math.round(score));
}

function calculateCategoryScore(findings, category) {
  const categoryFindings = findings.filter(f => f.category === category);
  const totalWeight = categoryFindings.reduce((sum, f) =>
    sum + SEVERITY_WEIGHTS[f.severity], 0);
  return Math.max(0, 10 - totalWeight);
}

function getRating(score) {
  if (score >= 90) return 'solid';
  if (score >= 70) return 'needs-work';
  if (score >= 40) return 'risky';
  return 'dangerous';
}
```

---

## 8. Terminal Report Specification

### 8.1 Color Scheme

| Element | Color | Chalk Call |
|---------|-------|-----------|
| CRITICAL severity | Red | `chalk.red.bold` |
| HIGH severity | Orange/Yellow | `chalk.hex('#FF8800').bold` |
| MEDIUM severity | Yellow | `chalk.yellow` |
| LOW severity | Blue | `chalk.blue` |
| Score (DANGEROUS) | Red background | `chalk.bgRed.white.bold` |
| Score (RISKY) | Orange background | `chalk.bgHex('#FF8800').white.bold` |
| Score (NEEDS WORK) | Yellow background | `chalk.bgYellow.black.bold` |
| Score (SOLID) | Green background | `chalk.bgGreen.white.bold` |
| File path | Cyan | `chalk.cyan` |
| Line number | Dim | `chalk.dim` |
| Code | White | `chalk.white` |
| Fix suggestion | Green | `chalk.green` |
| Separator | Dim | `chalk.dim('─'.repeat(45))` |

### 8.2 Report Layout

```
[Banner]
  🔍 secgrep v1.0.0
  Scanning: ./my-project
  Frameworks: Express, React
  Files scanned: 47 (32 JS, 15 Python)

[Score Dashboard]
  ─────────────────────────────────────
  Your Security Score:  34/100  🔴 DANGEROUS
  
  Secrets:      ██░░░░░░░░  2/10
  Injection:    █████░░░░░  5/10
  XSS:          ████████░░  8/10
  Auth:         █░░░░░░░░░  1/10
  Config:       ███████░░░  7/10
  Crypto:       ██████░░░░  6/10
  Dependencies: ███░░░░░░░  3/10
  ─────────────────────────────────────

[Severity Summary]
  🔴 CRITICAL  2 findings
  🟠 HIGH      5 findings
  🟡 MEDIUM    3 findings
  🔵 LOW       1 finding

[Findings - grouped by severity, critical first]
  🔴 CRITICAL — Hardcoded Stripe Secret Key
  src/config.js:14
  │ 12 │ // Payment configuration
  │ 13 │ const config = {
  │ 14 │   stripeKey: "sk_live_abc123def456..."    ← HERE
  │ 15 │ };
  │
  │ What: Your Stripe secret key is written directly in the code.
  │ 
  │ Why:  Anyone who sees this code — on GitHub, in a log, or on
  │       a coworker's screen — gets full access to your Stripe
  │       account. They can issue refunds, transfer money, or
  │       download your customer list.
  │
  │ Fix:  Move the key to an environment variable:
  │       const config = {
  │         stripeKey: process.env.STRIPE_SECRET_KEY
  │       };
  │       Then add STRIPE_SECRET_KEY=sk_live_... to your .env file.

  [... more findings ...]

[Summary]
  ─────────────────────────────────────
  11 issues found (2 critical, 5 high, 3 medium, 1 low)
  
  🔴 Fix the CRITICAL issues first — they're actively dangerous.
     Start with: src/config.js:14 (Hardcoded Stripe Secret Key)
```

---

## 9. JSON Output Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "version": { "type": "string" },
    "scanPath": { "type": "string" },
    "scanDate": { "type": "string", "format": "date-time" },
    "meta": {
      "type": "object",
      "properties": {
        "filesScanned": { "type": "integer" },
        "jsFiles": { "type": "integer" },
        "pyFiles": { "type": "integer" },
        "frameworks": { "type": "array", "items": { "type": "string" } },
        "duration": { "type": "integer" },
        "astEnabled": { "type": "boolean" }
      }
    },
    "score": {
      "type": "object",
      "properties": {
        "overall": { "type": "integer", "minimum": 0, "maximum": 100 },
        "rating": { "type": "string", "enum": ["solid", "needs-work", "risky", "dangerous"] },
        "categories": {
          "type": "object",
          "additionalProperties": { "type": "integer", "minimum": 0, "maximum": 10 }
        }
      }
    },
    "summary": {
      "type": "object",
      "properties": {
        "total": { "type": "integer" },
        "critical": { "type": "integer" },
        "high": { "type": "integer" },
        "medium": { "type": "integer" },
        "low": { "type": "integer" }
      }
    },
    "findings": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "ruleId": { "type": "string" },
          "ruleName": { "type": "string" },
          "severity": { "type": "string" },
          "category": { "type": "string" },
          "file": { "type": "string" },
          "line": { "type": "integer" },
          "column": { "type": "integer" },
          "code": { "type": "string" },
          "message": {
            "type": "object",
            "properties": {
              "what": { "type": "string" },
              "why": { "type": "string" },
              "fix": { "type": "string" }
            }
          },
          "example": {
            "type": "object",
            "properties": {
              "bad": { "type": "string" },
              "good": { "type": "string" }
            }
          }
        }
      }
    }
  }
}
```

---

## 10. AI Integration Architecture

### 10.1 Provider Detection Flow

```
detectAIProvider()
  │
  ├─ User specified --ai-provider?
  │  └─ Yes → Use specified provider
  │
  ├─ Check Ollama (GET http://localhost:11434/api/tags)
  │  └─ Running? → Use Ollama (privacy-first default)
  │
  ├─ Check ANTHROPIC_API_KEY or CLAUDE_API_KEY in env
  │  └─ Present? → Use Claude
  │
  ├─ Check OPENAI_API_KEY in env
  │  └─ Present? → Use OpenAI
  │
  └─ None available → Skip AI, show static output
      └─ Print: "Tip: Install Ollama for free AI-powered explanations"
```

### 10.2 Rate Limiting & Batching

- **Ollama (local):** No rate limiting needed. Process findings sequentially to avoid overloading local GPU/CPU.
- **Cloud APIs:** Batch findings into groups of 5. Apply 1-second delay between batches. Show progress bar.
- **Cost control:** For cloud APIs, show estimated cost before processing and require `--yes` to confirm.

### 10.3 Caching

AI responses are cached in `~/.secgrep/cache/` keyed by:
- Rule ID + code hash (SHA-256 of the matched code snippet)
- Provider + model name

Cache TTL: 30 days. Avoids re-processing unchanged code.

---

## 11. Error Handling

| Error | Behavior |
|-------|----------|
| Path doesn't exist | Print error, exit code 2 |
| Path is a file, not directory | Scan that single file |
| No scannable files found | Print "No JavaScript or Python files found", exit 0 |
| Permission denied on file | Skip file, continue, warn in verbose mode |
| tree-sitter install failed | Fall back to regex-only mode, warn once |
| Ollama not running | Skip AI, suggest installing it |
| Cloud API key invalid | Skip AI, print error |
| Cloud API rate limited | Retry with backoff, up to 3 times |
| Config file invalid JSON | Print error with line number, exit 2 |
| Ctrl+C during scan | Clean exit, print partial results if >0 findings |

---

## 12. Security Considerations (Self)

Since we're a security tool, we must be exemplary:

- **No `eval()` or `Function()`** anywhere in our codebase
- **No shell execution** — no `child_process.exec()`, only `spawn` with arrays if needed
- **No network calls** without explicit user action (`--ai` flag)
- **Input validation** on all CLI arguments
- **Path sanitization** — resolve all paths to prevent traversal
- **Dependencies audited** — run `npm audit` on ourselves
- **No telemetry, no analytics, no phone-home** — ever

---

## 13. Testing Strategy

### 13.1 Unit Tests

Each rule gets a test file with:
- **True positives:** Code that should trigger the rule (minimum 3 variants)
- **True negatives:** Similar-looking code that should NOT trigger (minimum 3 variants)
- Edge cases: comments, string literals, dead code, minified code

```javascript
// test/rules/secrets/aws-key.test.js
import { describe, it, expect } from 'vitest';
import { scanCode } from '../../src/scanner.js';
import awsKeyRule from '../../src/rules/secrets/aws-key.js';

describe('aws-key rule', () => {
  it('detects hardcoded AWS access key', () => {
    const code = `const key = "AKIAIOSFODNN7EXAMPLE";`;
    const findings = scanCode(code, [awsKeyRule]);
    expect(findings).toHaveLength(1);
    expect(findings[0].severity).toBe('critical');
  });

  it('ignores AWS key in comments', () => {
    const code = `// Example key: AKIAIOSFODNN7EXAMPLE`;
    const findings = scanCode(code, [awsKeyRule]);
    expect(findings).toHaveLength(0);
  });

  it('ignores AWS key pattern in unrelated strings', () => {
    const code = `const id = "AKIAIOSFODNN7EXAMPLEnot-a-key";`;
    const findings = scanCode(code, [awsKeyRule]);
    expect(findings).toHaveLength(0);
  });
});
```

### 13.2 Integration Tests

- Scan the `test/fixtures/` directory (intentionally vulnerable project)
- Assert expected finding counts per category
- Assert no findings on the `test/fixtures/clean/` directory (secure code)
- Assert correct exit codes

### 13.3 Fixture Projects

```
test/fixtures/
├── vulnerable-js/
│   ├── package.json
│   ├── server.js          # Express app with multiple vulns
│   ├── routes/
│   │   ├── auth.js        # Auth issues
│   │   ├── users.js       # SQL injection, path traversal
│   │   └── admin.js       # Missing auth, XSS
│   ├── config.js          # Hardcoded secrets, insecure config
│   └── utils/
│       └── crypto.js      # Weak crypto
├── vulnerable-py/
│   ├── requirements.txt
│   ├── app.py             # Flask app with multiple vulns
│   ├── views.py           # Django-style views
│   ├── settings.py        # Insecure Django settings
│   └── utils.py           # Command injection, weak crypto
└── clean/
    ├── package.json
    ├── server.js           # Secure Express app
    ├── app.py              # Secure Flask app
    └── config.js           # Proper env variable usage
```

### 13.4 Performance Tests

- Benchmark scan time on repos of 100, 500, 1000, 5000 files
- Measure memory usage at each scale
- Assert startup time < 200ms
- Assert scan time per file < 50ms (regex) / < 200ms (AST)

---

## 14. Future Technical Considerations

### 14.1 Language Expansion
- TypeScript (covered by tree-sitter-typescript)
- Go (high demand in backend)
- PHP (many insecure WordPress plugins)
- Ruby (Rails security patterns)

### 14.2 Analysis Depth
- Intra-file taint tracking (source → sink analysis)
- Cross-file analysis (import resolution)
- Call graph analysis
- Data flow visualization

### 14.3 IDE Integration
- VS Code extension (most requested)
- Language Server Protocol (LSP) for universal IDE support
- Inline diagnostics in editor

### 14.4 CI/CD
- GitHub Action (`uses: secgrep/action@v1`)
- GitLab CI template
- Pre-commit hook
- PR comment bot (post findings as review comments)
