# secgrep — Architecture Document

## 1. System Overview

secgrep is a CLI-based static application security testing (SAST) tool designed for JavaScript and Python developers who build fast and lack security expertise. It combines deterministic pattern-based scanning with optional AI-powered explanations and fix generation.

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLI Interface                             │
│  (Commander.js — arg parsing, help, version)                     │
├──────────────────────────────────────────────────────────────────┤
│                     Orchestrator Engine                           │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐  │
│  │   File       │  │   Scanner    │  │   Report               │  │
│  │   Discovery  │  │   Pipeline   │  │   Generator            │  │
│  │              │  │              │  │                        │  │
│  │  • Walk tree │  │  • Load rules│  │  • Terminal (chalk)    │  │
│  │  • .gitignore│  │  • Parse AST │  │  • JSON / SARIF        │  │
│  │  • Filter    │  │  • Match     │  │  • HTML                │  │
│  │  • Detect    │  │  • Dedupe    │  │  • Score calculator    │  │
│  │    framework │  │  • Score     │  │                        │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬───────────────┘  │
│         │                 │                    │                  │
│         ▼                 ▼                    ▼                  │
│  ┌──────────────────────────────────────────────────────────────┐│
│  │                    AI Layer (Optional)                        ││
│  │  • Local: Ollama (llama3, codellama, deepseek-coder)         ││
│  │  • Cloud: Claude API, OpenAI API (user provides key)         ││
│  │  • Functions: explain, suggest-fix, triage, learn-mode       ││
│  └──────────────────────────────────────────────────────────────┘│
├──────────────────────────────────────────────────────────────────┤
│                      Plugin System                               │
│  • Built-in rules (ship with tool)                               │
│  • Community rules (~/.secgrep/rules/)                        │
│  • Project rules (.secgrep/rules/)                            │
└──────────────────────────────────────────────────────────────────┘
```

## 2. Core Components

### 2.1 CLI Interface

**Choice: Commander.js**

| Framework    | Verdict | Reason |
|-------------|---------|--------|
| Commander.js | ✅ Selected | Zero dependencies, ~50M weekly downloads, minimal startup cost, simple API |
| yargs        | ❌ Rejected | 3 dependencies, heavier — overkill for our arg surface |
| oclif        | ❌ Rejected | 200–500ms startup overhead, designed for multi-command enterprise CLIs |
| citty        | ❌ Rejected | Smaller ecosystem, known compatibility issues flagged in 2026 |

Commander gives us a fast, well-documented entry point with no dependency overhead. Our CLI is a single command with flags, not a multi-command framework — Commander is the right fit.

### 2.2 File Discovery Engine

**Choice: fdir + custom .gitignore handling**

The file discovery engine must:
1. Walk the project directory recursively
2. Respect `.gitignore` patterns (never scan `node_modules`, `.git`, `__pycache__`, `venv`, `dist`, `build`)
3. Filter files by extension (`.js`, `.jsx`, `.ts`, `.tsx`, `.py`, `.json`, `.yaml`, `.yml`, `.env`)
4. Detect framework from markers (`package.json`, `next.config.*`, `requirements.txt`, `manage.py`, `app.py`)
5. Handle large codebases (100K+ files) without memory issues

**Performance considerations:**
- fdir claims 1M files in <1 second and supports custom glob filtering via picomatch
- For .gitignore, we use the `ignore` npm package to parse and apply patterns
- Streaming file discovery (yield files as found) prevents memory spikes on huge repos
- Worker threads are unnecessary at discovery time — the bottleneck is I/O, not CPU

```
FileDiscovery
├── walk(rootPath)          → AsyncGenerator<FilePath>
├── detectFrameworks(root)  → Framework[]
├── shouldIgnore(path)      → boolean
└── getLanguage(ext)        → 'javascript' | 'python' | null
```

### 2.3 Scanner Pipeline

The scanner pipeline is the core of the tool. It takes discovered files and runs them through a series of scanners.

**Parsing Strategy: Hybrid (Regex + AST)**

| Approach | Speed | Accuracy | Complexity |
|----------|-------|----------|------------|
| Regex only | ⚡⚡⚡ | Medium — high false positives | Low |
| AST only | ⚡ | High — fewer false positives | High (needs parser per language) |
| Hybrid | ⚡⚡ | High — best of both | Medium |

**Our approach:**
- **Phase 1 (Regex pre-filter):** Fast pattern scan to identify candidate files and lines. Skips files with no potential matches. This is the speed gate.
- **Phase 2 (AST validation):** For candidates, parse the relevant code with tree-sitter and validate the match in context. This eliminates false positives from comments, strings, and dead code.

**AST Parser: tree-sitter**

| Parser | JS/TS | Python | Speed | Node.js binding | Error tolerance |
|--------|-------|--------|-------|-----------------|-----------------|
| tree-sitter | ✅ | ✅ | ⚡⚡⚡ | Native (node-tree-sitter) | ✅ Partial parse |
| Babel | ✅ | ❌ | ⚡⚡ | Native | ❌ Fails on errors |
| Acorn | ✅ | ❌ | ⚡⚡⚡ | Native | ❌ Fails on errors |

tree-sitter wins because:
1. Single API for both JavaScript and Python
2. Error-tolerant — parses partial/broken code (vibe coders' code is often syntactically messy)
3. Fastest among full-featured parsers
4. Used by GitHub's code search, Neovim, and multiple SAST tools

```
ScannerPipeline
├── loadRules(config)        → Rule[]
├── scanFile(file, rules)    → Finding[]
├── regexPreFilter(content)  → CandidateLine[]
├── astValidate(candidate)   → Finding | null
└── deduplicateFindings()    → Finding[]
```

### 2.4 Rule System

Rules are the atomic unit of detection. Each rule is a self-contained module.

```javascript
// Rule schema
{
  id: 'sql-injection-template-literal',
  name: 'SQL Injection via Template Literal',
  severity: 'critical',          // critical | high | medium | low
  category: 'injection',         // injection | secrets | xss | auth | config | crypto | deps | traversal | command
  languages: ['javascript'],
  frameworks: ['express', 'any'],
  
  // Phase 1: fast regex pre-filter
  patterns: [
    /\.(query|execute|raw)\s*\(\s*`/,
    /\.(query|execute|raw)\s*\(\s*(['"]).*\$\{/
  ],
  
  // Phase 2: AST validation function
  validate: (astNode, context) => { /* ... */ },
  
  // Human-readable output
  message: {
    what: 'Your database query uses a template literal with user input.',
    why: 'An attacker can inject SQL commands through the input, potentially reading or deleting your entire database.',
    fix: 'Use parameterized queries instead of template literals.',
    example: {
      bad:  "db.query(`SELECT * FROM users WHERE id = ${req.params.id}`)",
      good: "db.query('SELECT * FROM users WHERE id = $1', [req.params.id])"
    }
  },
  
  // AI prompt template (used when --ai is enabled)
  aiPrompt: 'Explain this SQL injection vulnerability to a beginner developer. The code is: {{code}}. Suggest a fix specific to their framework ({{framework}}).'
}
```

**Rule categories and counts (MVP):**

| Category | JS Rules | Python Rules | Total |
|----------|----------|-------------|-------|
| Secrets | 8 | 6 | 14 |
| SQL Injection | 4 | 5 | 9 |
| XSS | 6 | 4 | 10 |
| Command Injection | 3 | 4 | 7 |
| Path Traversal | 3 | 3 | 6 |
| Insecure Config | 8 | 7 | 15 |
| Weak Crypto | 4 | 4 | 8 |
| Auth Issues | 5 | 4 | 9 |
| Dependency Check | 2 | 2 | 4 |
| **Total** | **43** | **39** | **82** |

### 2.5 AI Layer

The AI layer is optional and activated by flags. It never runs by default — the tool works fully offline without it.

**AI modes:**

| Mode | Flag | What It Does |
|------|------|-------------|
| Explain | `--ai explain` | AI rewrites each finding's explanation for the specific code context |
| Fix | `--ai fix` | AI generates a code patch for each finding |
| Triage | `--ai triage` | AI sorts findings by real-world exploitability, not just severity |
| Learn | `--ai learn` | AI generates a mini security lesson for each finding category |

**AI provider architecture:**

```
AILayer
├── providers/
│   ├── ollama.js          # Local: Ollama (default if installed)
│   ├── claude.js          # Cloud: Claude API
│   └── openai.js          # Cloud: OpenAI-compatible
├── promptTemplates/
│   ├── explain.js
│   ├── fix.js
│   ├── triage.js
│   └── learn.js
├── detectProvider()        → Provider
├── explain(finding, code)  → string
├── suggestFix(finding)     → CodePatch
└── triage(findings)        → RankedFindings
```

**Provider selection logic:**
1. If `--ai-provider` is set, use that
2. If Ollama is running locally (`http://localhost:11434`), use it (privacy first)
3. If `CLAUDE_API_KEY` or `OPENAI_API_KEY` is in env, use that
4. If none available, skip AI features with a one-line note

**Privacy guarantee:** When using Ollama, code never leaves the machine. When using cloud providers, only the specific code snippet around the finding is sent — never the full file or project.

### 2.6 Scoring Engine

The scoring engine converts raw findings into a 0–100 security score.

```
Score Calculation:
  base = 100
  
  For each finding:
    critical  → -15 points
    high      → -8 points
    medium    → -3 points
    low       → -1 point
  
  Minimum score: 0
  
  Category scores (0–10 each):
    score = 10 - (category_findings * weight)
    
  Overall rating:
    90-100: 🟢 SOLID
    70-89:  🟡 NEEDS WORK
    40-69:  🟠 RISKY
    0-39:   🔴 DANGEROUS
```

### 2.7 Report Generators

**Terminal Reporter (default):**
- Uses `chalk` for colors (256-color with fallback)
- Groups findings by severity (critical first)
- Shows security score with category breakdown
- Includes code snippet with highlighted vulnerable line
- Plain-English explanation + fix suggestion

**JSON Reporter (`--output json`):**
- Machine-readable format for CI/CD integration
- Includes all metadata (file, line, column, rule ID, severity)
- Compatible with common CI tooling

**SARIF Reporter (`--output sarif`):**
- SARIF v2.1.0 standard for GitHub Code Scanning, VS Code SARIF Viewer
- Enables GitHub to annotate PRs with findings

**HTML Reporter (`--output html`):**
- Self-contained single HTML file (no external dependencies)
- Interactive: filter by severity, search, expand/collapse
- Shareable with team members who don't use the CLI

## 3. Directory Structure

```
secgrep/
├── bin/
│   └── secgrep.js                 # CLI entry point (shebang + bootstrap)
├── src/
│   ├── cli.js                        # Argument parsing, orchestration
│   ├── scanner.js                    # Core scanning engine
│   ├── scoring.js                    # Security score calculator
│   ├── discovery/
│   │   ├── file-walker.js            # Directory traversal with fdir
│   │   ├── ignore.js                 # .gitignore + default ignore patterns
│   │   └── framework-detector.js     # Detect Next.js, Express, Django, etc.
│   ├── parsers/
│   │   ├── tree-sitter-js.js         # JS/TS AST parsing
│   │   └── tree-sitter-py.js         # Python AST parsing
│   ├── rules/
│   │   ├── index.js                  # Rule loader
│   │   ├── secrets/                  # 14 rules
│   │   ├── injection/                # 9 SQL injection rules
│   │   ├── xss/                      # 10 XSS rules
│   │   ├── command-injection/        # 7 rules
│   │   ├── path-traversal/           # 6 rules
│   │   ├── config/                   # 15 insecure config rules
│   │   ├── crypto/                   # 8 weak crypto rules
│   │   ├── auth/                     # 9 auth issue rules
│   │   └── deps/                     # 4 dependency rules
│   ├── ai/
│   │   ├── index.js                  # AI layer orchestrator
│   │   ├── providers/
│   │   │   ├── ollama.js
│   │   │   ├── claude.js
│   │   │   └── openai.js
│   │   └── prompts/
│   │       ├── explain.js
│   │       ├── fix.js
│   │       ├── triage.js
│   │       └── learn.js
│   ├── reporters/
│   │   ├── terminal.js               # Colored terminal output
│   │   ├── json.js                   # JSON output
│   │   ├── sarif.js                  # SARIF v2.1.0
│   │   └── html.js                   # Self-contained HTML report
│   └── utils/
│       ├── patterns.js               # Shared regex patterns
│       ├── severity.js               # Severity constants and helpers
│       └── config.js                 # Config file loading (.secgreprc)
├── test/
│   ├── fixtures/                     # Intentionally vulnerable test files
│   │   ├── js/                       # Vulnerable JS files per category
│   │   └── py/                       # Vulnerable Python files per category
│   ├── scanners/                     # Scanner unit tests
│   ├── reporters/                    # Reporter unit tests
│   └── integration/                  # End-to-end scan tests
├── package.json
├── README.md
└── .secgreprc.example              # Example config file
```

## 4. Data Flow

```
User runs: npx secgrep ./my-project --ai explain

1. CLI Layer
   ├── Parse args (Commander.js)
   ├── Load config (.secgreprc if exists)
   └── Initialize scanner

2. Discovery Phase
   ├── Walk ./my-project (fdir)
   ├── Apply .gitignore + default ignores
   ├── Detect frameworks (Express + Next.js found)
   └── Yield: 142 files (89 JS/TS, 53 Python)

3. Scan Phase (per file, parallelized via worker pool)
   ├── Phase 1: Regex pre-filter
   │   ├── 142 files tested → 23 candidates
   │   └── Skip 119 files (no pattern matches)
   ├── Phase 2: AST validation (tree-sitter)
   │   ├── Parse 23 candidate files
   │   ├── Validate each match in AST context
   │   └── 18 confirmed findings, 5 false positives eliminated
   └── Deduplicate overlapping findings → 16 unique findings

4. AI Phase (optional, --ai explain)
   ├── Detect Ollama running locally
   ├── For each of 16 findings:
   │   ├── Extract code context (5 lines around finding)
   │   ├── Send to Ollama with explain prompt
   │   └── Receive beginner-friendly explanation
   └── Attach AI explanations to findings

5. Scoring Phase
   ├── Calculate category scores
   ├── Calculate overall score: 41/100 (RISKY)
   └── Determine priority order

6. Report Phase
   ├── Render terminal report with chalk
   ├── Group by severity (critical first)
   ├── Show score dashboard
   ├── Show each finding with:
   │   ├── File:line reference
   │   ├── Code snippet
   │   ├── Plain English + AI explanation
   │   └── Fix suggestion with code example
   └── Summary line with actionable next step
```

## 5. Performance Targets

| Metric | Target | How |
|--------|--------|-----|
| Startup time | <200ms | Commander.js (no oclif), lazy-load parsers |
| Scan 100 files | <3 seconds | Regex pre-filter skips 80%+ of files |
| Scan 1000 files | <15 seconds | Worker thread pool for AST parsing |
| Memory usage | <200MB | Stream files, don't load all at once |
| npm install size | <30MB | Minimal dependencies, tree-sitter grammars are small |

## 6. Dependencies (MVP)

| Package | Purpose | Size |
|---------|---------|------|
| commander | CLI argument parsing | 54KB |
| chalk | Terminal colors | 44KB |
| fdir | Fast directory walking | 12KB |
| picomatch | Glob pattern matching | 24KB |
| ignore | .gitignore parsing | 18KB |
| tree-sitter | AST parsing engine | ~5MB (native) |
| tree-sitter-javascript | JS grammar | ~600KB |
| tree-sitter-python | Python grammar | ~400KB |

Total: ~6.2MB (lean for a security tool)

## 7. Configuration

Optional `.secgreprc` (JSON or YAML):

```json
{
  "ignore": ["test/**", "scripts/**"],
  "severity": "medium",
  "rules": {
    "disable": ["weak-crypto-math-random"],
    "enable": ["custom-rule-id"]
  },
  "ai": {
    "provider": "ollama",
    "model": "deepseek-coder",
    "enabled": false
  },
  "output": "terminal",
  "customRulesDir": ".secgrep/rules"
}
```
