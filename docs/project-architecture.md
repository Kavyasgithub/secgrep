# secgrep — Project Architecture Document

*Version 1.0 — December 2026*

---

## 1. Technology Decisions

### 1.1 CLI Framework → **Commander.js**

| Framework | Pros | Cons | Verdict |
|-----------|------|------|---------|
| Commander.js | Zero deps, 150M+ weekly downloads, simple API, chainable options, auto-help | No built-in plugin system | **Winner** |
| yargs | Middleware, `.check()` validation, shell completion | 3 dependencies, heavier API surface | Overkill |
| oclif | Formal plugin system, scaffolding, used by Heroku/Salesforce CLI | Heavy, over-engineered for our scope | Too much |
| Clipanion | Type-safe, powers Yarn | Small community, sparse docs | Too niche |

**Reasoning**: secgrep is a single-command tool with options, not a multi-command platform. Commander's zero-dep simplicity matches our "lightweight" brand. We build our own plugin system for scanner extensibility — oclif's plugin model is too opinionated.

### 1.2 JavaScript AST Parsing → **@babel/parser**

| Parser | Speed | Features | Verdict |
|--------|-------|----------|---------|
| Acorn | Fast, small | ESTree only, no JSX/TS without plugins | Limited |
| @babel/parser | ~3.5× slower than native | JSX, TS, Flow, decorators, all proposals | **Winner** |
| tree-sitter | Incremental, multi-language | CST not ESTree, native bindings complexity | For Python |
| SWC | Fastest (Rust) | Native bindings, install complexity | Overkill |

**Reasoning**: vibe coders use JSX, TypeScript, and modern syntax. @babel/parser handles all of these out of the box with zero configuration. The speed difference is negligible for our use case (scanning, not bundling). We parse files once, not repeatedly.

### 1.3 Python AST Parsing → **tree-sitter + tree-sitter-python**

We need to parse Python from a Node.js process. Options:

1. **tree-sitter + tree-sitter-python** (npm packages): Native parser, fast, produces a concrete syntax tree we can query. Avoids shelling out to Python (which may not be installed).
2. **Shell out to `python3 -c "import ast; ..."`**: Requires Python installed. Adds latency per file. Fragile.

**Decision**: tree-sitter-python. It's the same parser used by VS Code, GitHub, and Neovim. We use the `tree-sitter` npm package (Node N-API bindings) with the `tree-sitter-python` grammar. This means secgrep works even if the user doesn't have Python installed — important since some JS-only vibe coders scan Python files they inherited.

**Fallback**: If tree-sitter native bindings fail to install (rare edge cases), fall back to regex-only scanning for Python files and warn the user.

### 1.4 Terminal Output → **chalk** (colors) + **ora** (spinners) + **readline** (chat)

| Concern | Choice | Reasoning |
|---------|--------|-----------|
| Colors | chalk | Rich API (chaining, composability), widely known, only 6ms load penalty |
| Spinners | ora | De facto standard, tiny, works with chalk |
| Interactive chat | Node `readline` | Built-in, no deps, sufficient for a prompt-and-respond loop |
| Box drawing | `boxen` | For the security score card |

**Why not Ink?** Ink is React-for-terminals — powerful for full TUI apps, but overkill for our use case. Our interactive chat is a simple prompt loop, not a live-updating dashboard. readline keeps the dependency tree small and the binary lightweight.

**Why not picocolors?** Picocolors is smaller and faster, but chalk's chainable API (`chalk.bold.red(...)`) produces more readable code. The 6ms load time difference is irrelevant when our scanner takes seconds.

### 1.5 File Discovery → **fast-glob** + **.gitignore** via `ignore` package

| Library | Speed | .gitignore | Verdict |
|---------|-------|------------|---------|
| fast-glob | 1878 ops/s (benchmark) | No native support | **Winner** (with `ignore`) |
| tinyglobby | 2357 ops/s | Unclear support | Too new, unclear .gitignore |
| globby | Wraps fast-glob | Built-in but slow (8s penalty) | Too slow |

**Approach**: Use `fast-glob` for file enumeration with our own ignore list (`node_modules`, `.git`, `__pycache__`, `venv`, `dist`, `build`). Parse `.gitignore` using the `ignore` npm package and filter results. This is faster than globby's built-in gitignore support.

### 1.6 AI Client Architecture

**Ollama Detection**:
```
GET http://localhost:11434/ → "Ollama is running" (liveness)
GET http://localhost:11434/api/tags → model list (capability check)
```
Use `fetch()` with a 2-second `AbortSignal.timeout`. Connection refusal = not running.

**Claude API**: Use `@anthropic-ai/sdk` npm package. Haiku for triage/explanations, Sonnet for fix generation.

**Chat Loop**: Node `readline` interface with a custom prompt. Each message sends the finding context + conversation history to the AI endpoint (local or cloud).

### 1.7 Testing → **Vitest**

| Framework | Speed | ESM | Watch | Verdict |
|-----------|-------|-----|-------|---------|
| Vitest | Fastest | Native | Built-in | **Winner** |
| Jest | Slower | Needs config | Plugin | Legacy |

**Test fixtures**: A `test/fixtures/vulnerable/` directory containing intentionally vulnerable JS and Python files, one per scanner category. Each fixture has comments marking expected findings by line number.

### 1.8 Distribution

| Method | Pros | Cons | Decision |
|--------|------|------|----------|
| `npm install -g secgrep` | Standard, works everywhere | Requires npm | **Primary** |
| `npx secgrep` | Zero-install, try-before-buy | Slower first run | **Secondary** |
| Standalone binary (pkg) | No Node needed | Large binary, native deps | **Future** |

---

## 2. Complete Directory Structure

```
secgrep/
├── bin/
│   └── secgrep.js                    # CLI entry point (shebang + commander setup)
│
├── src/
│   ├── cli.js                           # Commander program definition, option parsing
│   ├── scanner.js                       # Core engine: loads scanners, runs them, collects findings
│   ├── score.js                         # Security score calculator (0-100 with category breakdowns)
│   ├── framework-detector.js            # Auto-detect Next.js/Express/Django/Flask/FastAPI
│   │
│   ├── scanners/                        # One file per vulnerability category
│   │   ├── index.js                     # Scanner registry: loads built-in + plugin scanners
│   │   ├── base-scanner.js              # Base class with shared matching utilities
│   │   ├── secrets.js                   # Hardcoded API keys, passwords, tokens, .env in code
│   │   ├── sql-injection.js             # Raw SQL with string interpolation/concatenation
│   │   ├── xss.js                       # innerHTML, dangerouslySetInnerHTML, v-html, |safe
│   │   ├── command-injection.js         # exec(), eval(), os.system(), subprocess shell=True
│   │   ├── path-traversal.js            # Unsanitized file paths from user input
│   │   ├── insecure-config.js           # DEBUG=True, CORS *, disabled CSRF, no helmet
│   │   ├── weak-crypto.js              # MD5/SHA1 for passwords, Math.random for tokens
│   │   ├── auth-issues.js              # Missing auth middleware, JWT decode vs verify
│   │   └── dependency-check.js          # Known vulnerable packages in manifests
│   │
│   ├── parsers/                         # Language-specific AST parsing
│   │   ├── index.js                     # Parser factory: picks parser by file extension
│   │   ├── javascript.js               # @babel/parser wrapper for .js/.jsx/.ts/.tsx
│   │   └── python.js                    # tree-sitter-python wrapper for .py
│   │
│   ├── ai/                             # AI integration layer
│   │   ├── index.js                     # AI client factory: picks offline/local/cloud
│   │   ├── detector.js                  # Detects Ollama running, available models, API keys
│   │   ├── ollama-client.js             # Local Ollama API client
│   │   ├── claude-client.js             # Claude API client (Haiku + Sonnet)
│   │   ├── openai-client.js             # OpenAI API client (optional alternative)
│   │   ├── triage.js                    # False positive filtering via AI confidence scoring
│   │   ├── explainer.js                 # Plain-English explanation generator
│   │   ├── fixer.js                     # Code fix generator (rewrites user's code)
│   │   ├── chat.js                      # Interactive chat loop (readline-based)
│   │   └── prompts/                     # System prompts for each AI task
│   │       ├── triage.txt               # "You are a security expert reviewing a finding..."
│   │       ├── explain.txt              # "Explain this vulnerability to a beginner..."
│   │       ├── fix.txt                  # "Rewrite this code to fix the vulnerability..."
│   │       └── chat.txt                 # "You are a security mentor helping a developer..."
│   │
│   ├── reporters/                       # Output formatters
│   │   ├── index.js                     # Reporter factory: picks by --output flag
│   │   ├── terminal.js                  # Colored terminal report with score card
│   │   ├── json.js                      # Machine-readable JSON output
│   │   └── html.js                      # Standalone HTML report (shareable)
│   │
│   ├── knowledge/                       # Bundled security knowledge base
│   │   ├── cwe-database.json            # ~200 CWE entries with beginner explanations
│   │   ├── fix-examples.json            # Concrete fix patterns per vulnerability type per framework
│   │   └── learn-content.json           # Educational content for --learn mode
│   │
│   └── utils/
│       ├── file-discovery.js            # Walk directories, respect .gitignore, filter by extension
│       ├── patterns.js                  # Shared regex patterns and matching utilities
│       ├── config.js                    # Load .secgreprc / secgrep.config.js
│       ├── logger.js                    # Structured logging (verbose mode)
│       └── constants.js                 # Severity levels, exit codes, default ignores
│
├── plugins/                             # Example community plugin
│   └── example-plugin/
│       ├── package.json
│       └── index.js                     # Exports a scanner that follows the plugin interface
│
├── test/
│   ├── fixtures/
│   │   ├── vulnerable-js/               # Intentionally vulnerable JavaScript files
│   │   │   ├── hardcoded-secrets.js
│   │   │   ├── sql-injection.js
│   │   │   ├── xss-react.jsx
│   │   │   ├── command-injection.js
│   │   │   ├── path-traversal.js
│   │   │   ├── insecure-express.js
│   │   │   ├── weak-crypto.js
│   │   │   ├── no-auth-routes.js
│   │   │   └── package.json             # With known vulnerable deps
│   │   ├── vulnerable-py/               # Intentionally vulnerable Python files
│   │   │   ├── hardcoded_secrets.py
│   │   │   ├── sql_injection.py
│   │   │   ├── xss_django.py
│   │   │   ├── command_injection.py
│   │   │   ├── path_traversal.py
│   │   │   ├── insecure_django.py
│   │   │   ├── weak_crypto.py
│   │   │   ├── no_auth_views.py
│   │   │   └── requirements.txt         # With known vulnerable deps
│   │   └── clean/                       # Clean project (should report 0 findings)
│   │       ├── safe-app.js
│   │       └── safe_app.py
│   ├── scanners/                        # Unit tests for each scanner
│   │   ├── secrets.test.js
│   │   ├── sql-injection.test.js
│   │   ├── xss.test.js
│   │   ├── command-injection.test.js
│   │   ├── path-traversal.test.js
│   │   ├── insecure-config.test.js
│   │   ├── weak-crypto.test.js
│   │   ├── auth-issues.test.js
│   │   └── dependency-check.test.js
│   ├── ai/                              # AI integration tests (mocked)
│   │   ├── triage.test.js
│   │   ├── explainer.test.js
│   │   └── chat.test.js
│   ├── reporters/                       # Reporter tests
│   │   ├── terminal.test.js
│   │   └── json.test.js
│   ├── integration/                     # End-to-end tests
│   │   ├── full-scan.test.js
│   │   └── cli-options.test.js
│   └── score.test.js                    # Score calculation tests
│
├── .secgreprc.example                 # Example config file
├── package.json
├── vitest.config.js
├── .eslintrc.json
├── .gitignore
├── LICENSE                              # MIT
└── README.md
```

---

## 3. Module Dependency Graph

```
                            ┌──────────────┐
                            │ bin/         │
                            │ secgrep.js│
                            └──────┬───────┘
                                   │
                            ┌──────▼───────┐
                            │  src/cli.js  │
                            └──────┬───────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
       ┌──────▼───────┐   ┌──────▼───────┐   ┌───────▼────────┐
       │  scanner.js   │   │ reporters/   │   │  ai/chat.js    │
       │  (core engine)│   │ index.js     │   │  (interactive) │
       └──────┬───────┘   └──────┬───────┘   └───────┬────────┘
              │                    │                    │
    ┌─────────┼─────────┐         │           ┌───────┼────────┐
    │         │         │         │           │       │        │
┌───▼──┐ ┌───▼───┐ ┌───▼────┐  ┌─▼──────┐  ┌▼─────┐▼──────┐ ▼────────┐
│scan- │ │frame- │ │parsers/│  │terminal│  │ollama│claude│ │triage  │
│ners/ │ │work-  │ │index   │  │json    │  │client│client│ │explain │
│index │ │detect │ │        │  │html    │  │      │      │ │fixer   │
└──┬───┘ └───────┘ └───┬────┘  └────────┘  └──────┘──────┘ └────────┘
   │                   │
   │              ┌────┼────┐
┌──▼──────────┐ ┌─▼──┐ ┌───▼────┐
│ 9 scanner   │ │ JS │ │ Python │
│ modules     │ │bbl │ │ tree-  │
│ (secrets,   │ │prs │ │ sitter │
│  sqli, ...) │ └────┘ └────────┘
└─────┬───────┘
      │
┌─────▼──────┐    ┌────────────┐
│ utils/     │    │ knowledge/ │
│ patterns   │◄───│ cwe-db     │
│ file-disc  │    │ fix-ex     │
│ config     │    │ learn      │
│ logger     │    └────────────┘
│ constants  │
└────────────┘
```

---

## 4. Data Flow Diagram

```
User runs: npx secgrep ./my-project --learn

  ┌─────────────────────────────────────────────────────────────────┐
  │                        CLI LAYER                                │
  │  Parse args → Resolve path → Load config → Detect framework    │
  └─────────────────────────────┬───────────────────────────────────┘
                                │
  ┌─────────────────────────────▼───────────────────────────────────┐
  │                     FILE DISCOVERY                              │
  │  fast-glob walk → Apply .gitignore → Filter by extension       │
  │  → Group by language (JS/TS/JSX/TSX vs PY)                     │
  │  Output: FileInfo[] = [{path, lang, content, lines}]           │
  └─────────────────────────────┬───────────────────────────────────┘
                                │
  ┌─────────────────────────────▼───────────────────────────────────┐
  │                      PARSE LAYER                                │
  │  JS files → @babel/parser → Babel AST                          │
  │  PY files → tree-sitter-python → CST                           │
  │  Both → ParsedFile = {path, lang, ast, content, lines}         │
  └─────────────────────────────┬───────────────────────────────────┘
                                │
  ┌─────────────────────────────▼───────────────────────────────────┐
  │                    SCANNER ENGINE                               │
  │  For each ParsedFile:                                           │
  │    For each Scanner (9 built-in + plugins):                     │
  │      scanner.scan(parsedFile, frameworkContext) → Finding[]     │
  │                                                                 │
  │  Output: RawFinding[] (may contain false positives)            │
  └─────────────────────────────┬───────────────────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │  AI TIER DECISION     │
                    │                       │
            ┌───────┴──┐    ┌──────┐   ┌───┴────┐
            │ Tier 1   │    │Tier 2│   │ Tier 3 │
            │ Offline  │    │Local │   │ Cloud  │
            │ (always) │    │Ollama│   │ --deep │
            └───┬──────┘    └──┬───┘   └───┬────┘
                │              │           │
                │         ┌────▼────┐  ┌───▼─────┐
                │         │ Triage  │  │ Triage  │
                │         │ Filter  │  │ + Fix   │
                │         │ Explain │  │ + Cross │
                │         └────┬────┘  │  file   │
                │              │       └───┬─────┘
                └──────┬───────┘           │
                       └─────────┬─────────┘
                                 │
  ┌──────────────────────────────▼──────────────────────────────────┐
  │                    SCORE CALCULATOR                             │
  │  Findings → Category weights → Deductions → Score 0-100        │
  │  Output: ScoreCard = {total, categories: {name, score, max}[]} │
  └──────────────────────────────┬──────────────────────────────────┘
                                 │
  ┌──────────────────────────────▼──────────────────────────────────┐
  │                      REPORTER                                   │
  │  terminal: Colored output + score card + fix suggestions        │
  │  json: Machine-readable JSON                                    │
  │  html: Standalone HTML report                                   │
  └──────────────────────────────┬──────────────────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  INTERACTIVE CHAT       │
                    │  "Type a finding # to   │
                    │   chat about it"        │
                    │                         │
                    │  readline loop:         │
                    │  user msg → AI context  │
                    │  → AI response → print  │
                    │  → loop until 'q'       │
                    └─────────────────────────┘
```

---

## 5. Interface Definitions

```typescript
// ─── Core Types ───────────────────────────────────────────

type Severity = 'critical' | 'high' | 'medium' | 'low';
type Language = 'javascript' | 'typescript' | 'python';
type Framework = 'nextjs' | 'express' | 'react' | 'django' | 'flask' | 'fastapi' | 'unknown';
type AITier = 'offline' | 'local' | 'cloud';

// ─── File Discovery ───────────────────────────────────────

interface FileInfo {
  path: string;           // Absolute path
  relativePath: string;   // Relative to scan root
  language: Language;
  content: string;
  lines: string[];
  size: number;           // Bytes
}

// ─── Parsed File ──────────────────────────────────────────

interface ParsedFile extends FileInfo {
  ast: BabelAST | TreeSitterTree | null;  // null if parsing failed
  parseError?: string;
}

// ─── Scanner Interface ────────────────────────────────────

interface Scanner {
  id: string;                    // e.g. 'secrets', 'sql-injection'
  name: string;                  // e.g. 'Hardcoded Secrets'
  category: string;              // e.g. 'secrets', 'injection', 'auth', 'config', 'crypto', 'dependencies'
  languages: Language[];         // Which languages this scanner handles
  frameworks?: Framework[];      // Framework-specific rules (optional)

  scan(file: ParsedFile, context: ScanContext): Finding[];
}

interface ScanContext {
  framework: Framework;
  projectRoot: string;
  config: VibeAuditConfig;
  allFiles: FileInfo[];          // For cross-reference (e.g., checking if .env is gitignored)
}

// ─── Finding ──────────────────────────────────────────────

interface Finding {
  id: string;                    // Unique ID: `${scannerId}-${hash}`
  scanner: string;               // Scanner ID that produced this
  severity: Severity;
  title: string;                 // Short: "Hardcoded API Key"
  description: string;           // Plain English: "Anyone who sees your code..."
  file: string;                  // Relative path
  line: number;                  // 1-indexed
  column?: number;
  codeSnippet: string;           // The offending line(s)
  codeContext: string;           // Surrounding 5 lines for AI context

  // Fix information
  fix?: {
    description: string;         // "Move this to an environment variable"
    code?: string;               // The fixed code snippet
    autoFixable: boolean;        // Can we apply this automatically?
  };

  // Learn mode content
  learn?: {
    whatItIs: string;            // "SQL Injection is when..."
    tryItYourself?: string;      // "In your login form, type..."
    ruleToRemember: string;      // "Never put user input directly in..."
  };

  // AI-generated fields (populated by Tier 2/3)
  ai?: {
    confidence: number;          // 0-100: how likely this is a real issue
    explanation?: string;        // AI-generated beginner explanation
    generatedFix?: string;       // AI-generated code fix
    severityReason?: string;     // Why AI assigned this severity
  };

  // Metadata
  cweId?: string;                // CWE-89, CWE-79, etc. (hidden by default, shown with --verbose)
  owasp?: string;                // OWASP Top 10 category
  framework?: Framework;         // If this is a framework-specific finding
}

// ─── Score ────────────────────────────────────────────────

interface ScoreCard {
  total: number;                 // 0-100
  rating: 'dangerous' | 'weak' | 'fair' | 'good' | 'strong';
  categories: CategoryScore[];
  trend?: 'improving' | 'declining' | 'stable';  // If previous scan exists
}

interface CategoryScore {
  name: string;                  // 'Secrets', 'Injection', 'Auth', etc.
  score: number;                 // 0-10
  maxScore: number;              // Always 10
  findingCount: number;
  criticalCount: number;
}

// ─── Report ───────────────────────────────────────────────

interface Report {
  scanDate: string;              // ISO 8601
  scanDuration: number;          // Milliseconds
  projectPath: string;
  framework: Framework;
  filesScanned: number;
  filesByLanguage: Record<Language, number>;
  score: ScoreCard;
  findings: Finding[];
  aiTier: AITier;
  version: string;               // secgrep version
}

interface Reporter {
  name: string;
  render(report: Report, options: ReporterOptions): string | void;
}

interface ReporterOptions {
  minSeverity: Severity;
  showFixes: boolean;
  showLearn: boolean;
  verbose: boolean;
  colorize: boolean;
}

// ─── AI Client ────────────────────────────────────────────

interface AIClient {
  tier: AITier;
  name: string;                  // 'ollama', 'claude', 'openai', 'offline'

  isAvailable(): Promise<boolean>;

  triage(finding: Finding): Promise<{
    confidence: number;          // 0-100
    reasoning: string;
    adjustedSeverity?: Severity;
  }>;

  explain(finding: Finding): Promise<string>;

  generateFix(finding: Finding): Promise<{
    fixedCode: string;
    explanation: string;
    validated: boolean;          // Was the fix re-scanned?
  }>;

  chat(finding: Finding, history: ChatMessage[]): Promise<string>;
}

interface ChatMessage {
  role: 'user' | 'assistant';
  content: string;
}

// ─── Plugin Interface ─────────────────────────────────────

interface VibeAuditPlugin {
  name: string;
  version: string;
  scanners?: Scanner[];          // Additional scanners to register
  reporters?: Reporter[];        // Additional output formats
  hooks?: {
    beforeScan?(context: ScanContext): void;
    afterScan?(report: Report): Report;
  };
}

// ─── Configuration ────────────────────────────────────────

interface VibeAuditConfig {
  // Scanning
  ignore: string[];              // Additional glob patterns to ignore
  scanners: {
    enabled: string[];           // Scanner IDs to enable (default: all)
    disabled: string[];          // Scanner IDs to disable
  };
  severity: Severity;            // Minimum severity to report (default: 'low')

  // AI
  ai: {
    tier: 'auto' | 'offline' | 'local' | 'cloud';  // Default: 'auto'
    ollamaUrl: string;           // Default: 'http://localhost:11434'
    ollamaModel: string;         // Default: 'llama3.1:8b' (or foundation-sec if available)
    claudeApiKey?: string;       // From env ANTHROPIC_API_KEY or config
    claudeModel: string;         // Default: 'claude-haiku-5-5' for triage, 'claude-sonnet-5-5' for fixes
    openaiApiKey?: string;       // Alternative: from env OPENAI_API_KEY or config
  };

  // Output
  output: 'terminal' | 'json' | 'html';
  showFixes: boolean;            // Default: true
  showLearn: boolean;            // Default: false (enabled by --learn)
  verbose: boolean;              // Default: false (show CWE codes, timing, etc.)
  color: boolean;                // Default: auto-detect TTY

  // Plugins
  plugins: string[];             // npm package names or local paths
}
```

---

## 6. Plugin Architecture

### Discovery
Plugins are npm packages that export a `VibeAuditPlugin` object as their default export.

```javascript
// In a plugin: secgrep-plugin-nosql/index.js
export default {
  name: 'nosql-injection',
  version: '1.0.0',
  scanners: [{
    id: 'nosql-injection',
    name: 'NoSQL Injection',
    category: 'injection',
    languages: ['javascript'],
    scan(file, context) {
      // ... return findings
    }
  }]
};
```

### Loading
1. Read `plugins` array from config (`.secgreprc` or `secgrep.config.js`)
2. Resolve each entry:
   - If starts with `.` → `require(path.resolve(entry))`
   - Otherwise → `require(entry)` (npm package)
3. Validate the exported object matches `VibeAuditPlugin` interface
4. Register scanners and reporters with the engine

### Hook System
- `beforeScan`: Modify context before scanning (e.g., add custom ignore patterns)
- `afterScan`: Post-process the report (e.g., add custom severity adjustments)

---

## 7. Configuration File Format

Supported file names (checked in order):
1. `.secgreprc` (JSON)
2. `.secgreprc.json`
3. `.secgreprc.yml`
4. `secgrep.config.js` (CommonJS export)
5. `secgrep.config.mjs` (ESM export)
6. `"secgrep"` key in `package.json`

Example `.secgreprc`:
```json
{
  "ignore": ["**/generated/**", "**/migrations/**"],
  "severity": "medium",
  "scanners": {
    "disabled": ["dependency-check"]
  },
  "ai": {
    "tier": "auto",
    "ollamaModel": "foundation-sec:8b"
  },
  "output": "terminal",
  "plugins": ["secgrep-plugin-nosql"]
}
```

Global config at `~/.secgrep/config.json` stores:
- API keys (Claude, OpenAI)
- Default preferences
- Scan history (for trend tracking)

---

## 8. Error Handling Strategy

| Layer | Error Type | Handling |
|-------|-----------|----------|
| File discovery | Permission denied | Log warning, skip file, continue scan |
| File reading | Encoding error | Try UTF-8, fall back to latin-1, skip on binary |
| AST parsing | Syntax error | Fall back to regex-only scanning for that file, log warning |
| Scanner | Unexpected error | Catch per-scanner, log error, continue with other scanners |
| AI (Ollama) | Connection refused | Silently fall back to offline tier |
| AI (Ollama) | Timeout | Fall back to offline for that finding, warn once |
| AI (Cloud) | Auth error | Report "Invalid API key", continue in offline mode |
| AI (Cloud) | Rate limit | Queue remaining findings, retry with backoff |
| AI (Cloud) | Network error | Fall back to offline mode, warn once |
| Config | Invalid config | Log error, use defaults, warn user |
| Plugin | Load error | Log error, skip plugin, continue without it |

**Principle**: The scanner should **always** produce results. AI features degrade gracefully. A broken plugin should never crash the tool.

### Exit Codes
- `0`: No findings (or all below minimum severity)
- `1`: Findings found (useful for CI: `secgrep || exit 1`)
- `2`: Scanner error (some files could not be scanned)
- `3`: Invalid arguments or config

---

## 9. Performance Targets

| Metric | Target | How |
|--------|--------|-----|
| Startup time | < 500ms | Lazy-load scanners, minimal deps |
| Scan speed (Tier 1) | 100 files/sec | Parallel file reading, regex-first |
| Scan speed (Tier 2) | 10-20 findings/min | Batch local AI calls, 8B model |
| Scan speed (Tier 3) | 30-50 findings/min | Parallel API calls, Haiku for triage |
| Memory | < 256MB for 1000-file project | Stream files, don't hold all ASTs in memory |
| Install size | < 15MB (without tree-sitter) | Minimal deps, no bundled models |
| npx cold start | < 10s | Small package, few post-install scripts |

### Parallelism Strategy
- **File reading**: Use `Promise.all` with concurrency limit (10 files at a time)
- **Scanner execution**: Run all scanners per file (not all files per scanner) to minimize memory
- **AI calls**: Batch findings and send to local/cloud AI in parallel (5 concurrent requests)
- **Large projects**: If > 500 files, show a progress bar (ora spinner + count)

---

## 10. Security Score Algorithm

```
Starting score: 100

Deductions per finding:
  CRITICAL:  -15 points
  HIGH:      -8 points
  MEDIUM:    -3 points
  LOW:       -1 point

Category scores (0-10 each):
  Start at 10, deduct per finding in that category:
    CRITICAL in category: -5
    HIGH in category:     -3
    MEDIUM in category:   -1.5
    LOW in category:      -0.5
  Floor at 0.

Rating thresholds:
  90-100: STRONG  (green)
  70-89:  GOOD    (blue)
  50-69:  FAIR    (yellow)
  30-49:  WEAK    (orange)
  0-29:   DANGEROUS (red)

Categories (6):
  1. Secrets     (secrets scanner)
  2. Injection   (sql-injection, command-injection, xss)
  3. Auth        (auth-issues)
  4. Config      (insecure-config)
  5. Crypto      (weak-crypto)
  6. Dependencies (dependency-check, path-traversal)
```

If AI triage is active, findings with confidence < 30% are excluded from the score.

---

## 11. npm Package Configuration

```json
{
  "name": "secgrep",
  "version": "1.0.0",
  "description": "Security scanner for vibe coders. One command. Plain English. Zero config.",
  "bin": {
    "secgrep": "./bin/secgrep.js"
  },
  "type": "module",
  "engines": {
    "node": ">=18.0.0"
  },
  "files": [
    "bin/",
    "src/",
    "README.md",
    "LICENSE"
  ],
  "keywords": [
    "security", "scanner", "vulnerability", "sast", "cli",
    "vibe-coding", "javascript", "python", "audit"
  ],
  "dependencies": {
    "@babel/parser": "^7.x",
    "@anthropic-ai/sdk": "^1.x",
    "chalk": "^5.x",
    "commander": "^13.x",
    "fast-glob": "^3.x",
    "ignore": "^6.x",
    "ora": "^8.x",
    "boxen": "^8.x",
    "tree-sitter": "^0.22.x",
    "tree-sitter-python": "^0.25.x"
  },
  "optionalDependencies": {
    "tree-sitter": "^0.22.x",
    "tree-sitter-python": "^0.25.x"
  },
  "devDependencies": {
    "vitest": "^3.x",
    "eslint": "^9.x"
  }
}
```

Note: `tree-sitter` and `tree-sitter-python` are in both `dependencies` and `optionalDependencies`. If the native build fails (e.g., no C++ compiler), the tool degrades to regex-only Python scanning. This is handled by a try/catch in `src/parsers/python.js`.
