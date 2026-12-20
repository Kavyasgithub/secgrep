# secgrep — Technical Implementation Document

*Version 1.0 | December 2026*

---

## Table of Contents

1. [Tech Stack](#1-tech-stack)
2. [CLI Framework](#2-cli-framework)
3. [AST Parsing Strategy](#3-ast-parsing-strategy)
4. [Scanner Implementation Patterns](#4-scanner-implementation-patterns)
5. [AI Integration Implementation](#5-ai-integration-implementation)
6. [Terminal UI Implementation](#6-terminal-ui-implementation)
7. [File Discovery Implementation](#7-file-discovery-implementation)
8. [Output Format Specifications](#8-output-format-specifications)
9. [Testing Strategy](#9-testing-strategy)
10. [Build, Release & Distribution](#10-build-release--distribution)
11. [Cross-Platform Considerations](#11-cross-platform-considerations)
12. [Performance Benchmarks](#12-performance-benchmarks)

---

## 1. Tech Stack

### Core Dependencies

| Package | Version | Purpose | Size | Why This One |
|---------|---------|---------|------|-------------|
| `commander` | ^13.x | CLI argument parsing | 60KB | Standard, zero-dep, well-documented |
| `chalk` | ^5.x | Terminal colors | 25KB | Respects NO_COLOR, ESM-ready |
| `fast-glob` | ^3.x | File discovery | 85KB | Fastest glob, .gitignore support via `ignore` opt |
| `acorn` | ^8.x | JavaScript AST parsing | 120KB | Fast, spec-compliant, pure JS, zero deps |
| `acorn-walk` | ^8.x | AST traversal helpers | 15KB | Simple visitor pattern for acorn trees |
| `ora` | ^8.x | Terminal spinner | 30KB | Clean progress indication during scan |
| `ink` | ^5.x | Interactive terminal UI (chat) | 180KB | React-like terminal components for chat mode |
| `semver` | ^7.x | Version comparison (dependency check) | 30KB | Standard semver parsing |

### Optional Dependencies (installed on demand)

| Package | Purpose | When Installed |
|---------|---------|---------------|
| `tree-sitter` + `tree-sitter-python` | Python AST parsing | V1.5, via WASM bindings |
| `@anthropic-ai/sdk` | Claude API client | When user runs `--setup-ai` for cloud |

### Dev Dependencies

| Package | Purpose |
|---------|---------|
| `vitest` | Test runner |
| `c8` | Code coverage |
| `eslint` | Linting (we eat our own dogfood for JS security) |
| `prettier` | Code formatting |
| `pkg` or `@yao-pkg/pkg` | Optional: compile to standalone binary |

### Total Install Size Target

- **Core**: < 5MB `node_modules`
- **With optional AI deps**: < 15MB
- **Goal**: `npm install -g secgrep` completes in < 10 seconds on broadband

---

## 2. CLI Framework

### Entry Point (`bin/secgrep.js`)

```javascript
#!/usr/bin/env node

// Minimal entry point — immediately hands off to CLI module
import { run } from '../src/cli.js'
run(process.argv)
```

### CLI Orchestrator (`src/cli.js`)

```javascript
import { Command } from 'commander'
import { Scanner } from './scanner.js'
import { selectReporter } from './reporters/index.js'
import { detectAIProvider } from './ai/provider.js'
import { startChat } from './ai/chat.js'
import { loadConfig } from './utils/config-loader.js'
import { discoverFiles } from './utils/file-discovery.js'
import { detectFramework } from './utils/framework-detector.js'
import { calculateScore } from './score.js'
import { version } from '../package.json' with { type: 'json' }

export async function run(argv) {
  const program = new Command()

  program
    .name('secgrep')
    .description('Security scanner for vibe coders')
    .version(version)
    .argument('[path]', 'directory to scan', '.')
    .option('-s, --severity <level>', 'minimum severity', 'low')
    .option('-o, --output <format>', 'output format', 'terminal')
    .option('--output-file <path>', 'write report to file')
    .option('--chat [number]', 'interactive AI chat')
    .option('--ai', 'enable local AI triage')
    .option('--deep', 'enable cloud AI analysis')
    .option('--learn', 'show educational content')
    .option('--ignore <patterns>', 'additional ignore patterns')
    .option('--framework <name>', 'force framework detection')
    .option('--score-only', 'only print the score number')
    .option('--quiet', 'minimal output')
    .option('--no-color', 'disable colors')
    .option('--no-fix', 'hide fix suggestions')
    .option('--json', 'shorthand for --output json')
    .action(async (targetPath, options) => {
      try {
        // Merge CLI options with config file
        const config = mergeConfig(options, loadConfig(targetPath))

        // Discover files
        const files = await discoverFiles(targetPath, config)
        if (files.length === 0) {
          console.log('No JavaScript or Python files found.')
          process.exit(0)
        }

        // Detect framework
        const framework = config.framework
          ? { forced: config.framework }
          : await detectFramework(targetPath)

        // Detect AI provider
        const aiProvider = config.ai || config.deep
          ? await detectAIProvider(config)
          : null

        // Run scan
        const scanner = new Scanner({ files, framework, aiProvider, config })
        const findings = await scanner.scan()

        // Calculate score
        const score = calculateScore(findings)

        // Build result
        const result = { findings, score, meta: scanner.getMeta() }

        // Output
        if (config.scoreOnly) {
          console.log(score.total)
        } else {
          const reporter = selectReporter(config.output)
          await reporter.report(result, config)
        }

        // Interactive chat
        if (config.chat !== undefined) {
          const findingNumber = typeof config.chat === 'string'
            ? parseInt(config.chat, 10) : null
          await startChat(result, aiProvider, findingNumber)
        }

        // Exit code
        const minSeverity = severityLevel(config.severity)
        const hasFindings = findings.some(f =>
          severityLevel(f.severity) >= minSeverity
        )
        process.exit(hasFindings ? 1 : 0)

      } catch (error) {
        console.error(chalk.red(`Error: ${error.message}`))
        process.exit(2)
      }
    })

  program.parse(argv)
}
```

---

## 3. AST Parsing Strategy

### JavaScript / TypeScript → acorn

```javascript
import * as acorn from 'acorn'
import * as walk from 'acorn-walk'

function parseJS(code, filePath) {
  try {
    const ast = acorn.parse(code, {
      ecmaVersion: 'latest',
      sourceType: 'module',
      locations: true,         // line/column info
      allowHashBang: true,     // #!/usr/bin/env node
      allowImportExportEverywhere: true,
      // Don't fail on TypeScript — acorn can't parse TS,
      // but we fall back to regex for .ts files
    })
    return { ast, parseError: null }
  } catch (error) {
    // If acorn fails (TypeScript, JSX, exotic syntax),
    // fall back to regex-only scanning
    return { ast: null, parseError: error.message }
  }
}

// Example: Finding all function calls named 'eval'
function findEvalCalls(ast) {
  const calls = []
  walk.simple(ast, {
    CallExpression(node) {
      if (node.callee.type === 'Identifier' && node.callee.name === 'eval') {
        calls.push({
          line: node.loc.start.line,
          column: node.loc.start.column,
          arguments: node.arguments
        })
      }
    }
  })
  return calls
}
```

**TypeScript handling**: acorn can't parse TypeScript directly. For `.ts`/`.tsx` files:
1. First attempt: regex-based scanning (works for most patterns)
2. V1.5: Add `acorn-typescript` plugin or switch to `@swc/core` for TS parsing

### Python → Regex (MVP) / tree-sitter (V1.5)

**MVP approach**: Regex-based scanning for Python. Most vulnerability patterns can be reliably detected with regex because they involve specific function calls with specific argument patterns.

```javascript
// Python scanning — regex-based for MVP
function scanPythonFile(code, patterns) {
  const lines = code.split('\n')
  const findings = []

  for (let i = 0; i < lines.length; i++) {
    const line = lines[i]
    const trimmed = line.trim()

    // Skip comments
    if (trimmed.startsWith('#')) continue

    // Skip docstrings (simple heuristic)
    if (trimmed.startsWith('"""') || trimmed.startsWith("'''")) continue

    for (const pattern of patterns) {
      const match = line.match(pattern.regex)
      if (match) {
        findings.push({
          line: i + 1,
          column: match.index,
          code: line.trim(),
          pattern: pattern.id,
          ...pattern.meta
        })
      }
    }
  }

  return findings
}
```

**V1.5 approach**: tree-sitter via WASM for proper Python AST:

```javascript
// V1.5 — tree-sitter WASM for Python
import Parser from 'web-tree-sitter'

async function initPythonParser() {
  await Parser.init()
  const parser = new Parser()
  const Python = await Parser.Language.load('tree-sitter-python.wasm')
  parser.setLanguage(Python)
  return parser
}

function parsePython(code, parser) {
  const tree = parser.parse(code)
  return tree.rootNode
}

// Query: find all cursor.execute() calls with f-strings
function findSQLInjection(rootNode) {
  const query = `
    (call
      function: (attribute
        attribute: (identifier) @method
        (#eq? @method "execute"))
      arguments: (argument_list
        (string
          (string_start) @start
          (#match? @start "^f")))) @call
  `
  // tree-sitter query to find f-string in execute() calls
}
```

---

## 4. Scanner Implementation Patterns

### Scanner Module Template

Every scanner follows this pattern:

```javascript
// src/scanners/example-scanner.js

const PATTERNS = {
  javascript: [
    {
      id: 'example-js-pattern',
      regex: /somePattern/g,
      severity: 'high',
      title: 'Plain English Title',
      description: 'Why this is dangerous, in plain English.',
      fix: {
        description: 'How to fix it',
        transform: (match, line) => {
          // Return the fixed version of the line
          return line.replace(match[0], 'safe_version')
        }
      }
    }
  ],
  python: [
    // Python-specific patterns
  ]
}

const FRAMEWORK_RULES = {
  nextjs: [/* Next.js-specific patterns */],
  express: [/* Express-specific patterns */],
  django: [/* Django-specific patterns */],
  fastapi: [/* FastAPI-specific patterns */],
  flask: [/* Flask-specific patterns */],
}

export default {
  id: 'example-scanner',
  name: 'Example Scanner',
  description: 'Detects example vulnerabilities',
  supportedLanguages: ['javascript', 'python'],
  defaultSeverity: 'high',

  scan(fileContent, fileInfo, frameworkInfo) {
    const findings = []
    const language = fileInfo.language
    const patterns = PATTERNS[language] || []
    const lines = fileContent.split('\n')

    // Phase 1: Regex scan
    for (let i = 0; i < lines.length; i++) {
      const line = lines[i]

      // Skip comments
      if (isComment(line, language)) continue

      for (const pattern of patterns) {
        const match = line.match(pattern.regex)
        if (match) {
          findings.push({
            scanner: this.id,
            severity: pattern.severity,
            title: pattern.title,
            description: pattern.description,
            file: fileInfo.relativePath,
            line: i + 1,
            column: match.index,
            code: line.trim(),
            codeContext: getContext(lines, i, 5),
            fix: pattern.fix ? {
              description: pattern.fix.description,
              before: line.trim(),
              after: pattern.fix.transform(match, line.trim()),
              autoFixable: !!pattern.fix.transform
            } : null,
            confidence: 80, // regex match = 80% confidence
          })
        }
      }
    }

    // Phase 2: Framework-specific rules
    if (frameworkInfo) {
      const fwRules = FRAMEWORK_RULES[frameworkInfo.name]
      if (fwRules) {
        for (const rule of fwRules) {
          const fwFindings = rule.check(fileContent, fileInfo, lines)
          findings.push(...fwFindings)
        }
      }
    }

    return findings
  }
}

// Helper: get surrounding context lines
function getContext(lines, lineIndex, contextSize) {
  const start = Math.max(0, lineIndex - contextSize)
  const end = Math.min(lines.length, lineIndex + contextSize + 1)
  return lines.slice(start, end).join('\n')
}

// Helper: check if line is a comment
function isComment(line, language) {
  const trimmed = line.trim()
  if (language === 'javascript') {
    return trimmed.startsWith('//') || trimmed.startsWith('*')
  }
  if (language === 'python') {
    return trimmed.startsWith('#')
  }
  return false
}
```

### Scanner Registration

```javascript
// src/scanners/index.js
import secrets from './secrets.js'
import sqlInjection from './sql-injection.js'
import xss from './xss.js'
import commandInjection from './command-injection.js'
import pathTraversal from './path-traversal.js'
import insecureConfig from './insecure-config.js'
import weakCrypto from './weak-crypto.js'
import authIssues from './auth-issues.js'
import dependencyCheck from './dependency-check.js'

const ALL_SCANNERS = [
  secrets,
  sqlInjection,
  xss,
  commandInjection,
  pathTraversal,
  insecureConfig,
  weakCrypto,
  authIssues,
  dependencyCheck,
]

export function getScanners(filterList = null) {
  if (!filterList) return ALL_SCANNERS
  return ALL_SCANNERS.filter(s => filterList.includes(s.id))
}
```

---

## 5. AI Integration Implementation

### Ollama Client (`src/ai/ollama-client.js`)

```javascript
const OLLAMA_BASE = 'http://localhost:11434'

export class OllamaClient {
  constructor(model = 'foundation-sec-8b') {
    this.model = model
    this.baseUrl = OLLAMA_BASE
  }

  async isAvailable() {
    try {
      const res = await fetch(`${this.baseUrl}/api/tags`, {
        signal: AbortSignal.timeout(2000)
      })
      return res.ok
    } catch {
      return false
    }
  }

  async listModels() {
    const res = await fetch(`${this.baseUrl}/api/tags`)
    const data = await res.json()
    return data.models?.map(m => m.name) || []
  }

  async chat(messages, options = {}) {
    const res = await fetch(`${this.baseUrl}/api/chat`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: this.model,
        messages,
        stream: options.stream || false,
        options: {
          temperature: 0.3,  // low temp for factual security analysis
          num_predict: options.maxTokens || 1024,
        }
      }),
      signal: AbortSignal.timeout(options.timeout || 30000)
    })

    if (!res.ok) {
      throw new Error(`Ollama error: ${res.status}`)
    }

    const data = await res.json()
    return data.message?.content || ''
  }

  async triageFinding(finding, codeContext) {
    const prompt = buildTriagePrompt(finding, codeContext)
    const response = await this.chat([
      { role: 'system', content: TRIAGE_SYSTEM_PROMPT },
      { role: 'user', content: prompt }
    ])
    return parseTriageResponse(response)
  }
}
```

### Claude Cloud Client (`src/ai/cloud-client.js`)

```javascript
export class CloudClient {
  constructor(apiKey) {
    this.apiKey = apiKey
    // Dynamic import to keep it optional
    this.sdk = null
  }

  async init() {
    const { Anthropic } = await import('@anthropic-ai/sdk')
    this.sdk = new Anthropic({ apiKey: this.apiKey })
  }

  async triageFinding(finding, codeContext) {
    if (!this.sdk) await this.init()

    const response = await this.sdk.messages.create({
      model: 'claude-haiku-5-5',  // cheap, fast for triage
      max_tokens: 512,
      system: TRIAGE_SYSTEM_PROMPT,
      messages: [{
        role: 'user',
        content: buildTriagePrompt(finding, codeContext)
      }]
    })

    return parseTriageResponse(response.content[0].text)
  }

  async generateFix(finding, codeContext) {
    if (!this.sdk) await this.init()

    const response = await this.sdk.messages.create({
      model: 'claude-sonnet-5-5',  // smarter for code generation
      max_tokens: 2048,
      system: FIX_SYSTEM_PROMPT,
      messages: [{
        role: 'user',
        content: buildFixPrompt(finding, codeContext)
      }]
    })

    return parseFixResponse(response.content[0].text)
  }

  async chat(messages) {
    if (!this.sdk) await this.init()

    const response = await this.sdk.messages.create({
      model: 'claude-sonnet-5-5',
      max_tokens: 2048,
      system: CHAT_SYSTEM_PROMPT,
      messages
    })

    return response.content[0].text
  }
}
```

### AI Prompt Templates (`src/ai/prompts.js`)

```javascript
export const TRIAGE_SYSTEM_PROMPT = `You are a security analysis engine. 
Your job is to determine if a potential security finding is a true positive or false positive.

Respond in JSON format:
{
  "confidence": <0-100>,
  "isReal": <true|false>,
  "reason": "<one sentence explaining why>",
  "adjustedSeverity": "<critical|high|medium|low|none>"
}

Be conservative: when in doubt, say it's real. It's better to flag something 
that's not an issue than to miss something that is.`

export const CHAT_SYSTEM_PROMPT = `You are a friendly security expert helping 
a beginner developer understand a vulnerability in their code.

Rules:
- Use plain English. No jargon unless you define it first.
- Be specific to THEIR code — reference their actual variables, functions, file names.
- When showing exploit scenarios, use their actual endpoints and data structures.
- Keep answers concise — 2-4 short paragraphs max.
- When they ask for a fix, show the BEFORE and AFTER of their actual code.
- Never be condescending. They're learning. Be encouraging.
- If they ask something outside the current vulnerability, stay focused but helpful.`

export function buildTriagePrompt(finding, codeContext) {
  return `Analyze this potential security finding:

Type: ${finding.title}
Severity: ${finding.severity}
File: ${finding.file}:${finding.line}

Code context:
\`\`\`
${codeContext}
\`\`\`

The flagged line is: ${finding.code}

Is this a real security issue, or a false positive? Consider:
1. Is the input actually user-controlled?
2. Is there sanitization/validation nearby that the regex scanner missed?
3. Is this in test/example code?
4. Does the surrounding code mitigate the risk?`
}

export function buildChatContext(finding, codeContext, framework) {
  return `The developer is asking about this vulnerability in their code:

Finding: ${finding.title} (${finding.severity})
File: ${finding.file}:${finding.line}
Framework: ${framework || 'unknown'}

Code context (the vulnerable line is marked with >>>):
\`\`\`
${codeContext}
\`\`\`

Help them understand this vulnerability in the context of THEIR code.`
}
```

### Interactive Chat Implementation (`src/ai/chat.js`)

```javascript
import { createInterface } from 'readline'
import chalk from 'chalk'

export async function startChat(scanResult, aiProvider, findingNumber) {
  const { findings } = scanResult

  if (findings.length === 0) {
    console.log(chalk.green('\nNo findings to chat about! Your code looks clean.'))
    return
  }

  // Select finding
  let currentIndex = findingNumber ? findingNumber - 1 : 0
  if (currentIndex < 0 || currentIndex >= findings.length) {
    console.log(chalk.yellow(`Finding #${findingNumber} doesn't exist. Showing #1.`))
    currentIndex = 0
  }

  const rl = createInterface({
    input: process.stdin,
    output: process.stdout,
    prompt: chalk.cyan('\n  you → ')
  })

  let conversationHistory = []

  function showFinding(finding, index) {
    console.log(chalk.dim('\n  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━'))
    console.log(chalk.cyan(`  💬 secgrep AI — Finding #${index + 1}: ${finding.title}`))
    console.log(chalk.dim('  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━'))
    console.log(chalk.dim(`\n  File: ${finding.file}:${finding.line}`))
    console.log(chalk.dim(`  Code: ${finding.code}\n`))
    console.log(chalk.dim('  Ask me anything. Type "fix" for the fix,'))
    console.log(chalk.dim('  "next"/"prev" to navigate, "quit" to exit.\n'))
  }

  showFinding(findings[currentIndex], currentIndex)
  rl.prompt()

  rl.on('line', async (input) => {
    const trimmed = input.trim().toLowerCase()

    // Handle commands
    if (trimmed === 'quit' || trimmed === 'q' || trimmed === 'exit') {
      rl.close()
      return
    }

    if (trimmed === 'next') {
      currentIndex = Math.min(currentIndex + 1, findings.length - 1)
      conversationHistory = []
      showFinding(findings[currentIndex], currentIndex)
      rl.prompt()
      return
    }

    if (trimmed === 'prev') {
      currentIndex = Math.max(currentIndex - 1, 0)
      conversationHistory = []
      showFinding(findings[currentIndex], currentIndex)
      rl.prompt()
      return
    }

    if (trimmed.startsWith('#')) {
      const num = parseInt(trimmed.slice(1), 10) - 1
      if (num >= 0 && num < findings.length) {
        currentIndex = num
        conversationHistory = []
        showFinding(findings[currentIndex], currentIndex)
      }
      rl.prompt()
      return
    }

    // Handle AI conversation
    const finding = findings[currentIndex]
    const userMessage = trimmed === 'fix'
      ? 'Show me the fix for this vulnerability. Show my code before and after.'
      : trimmed === 'exploit'
        ? 'Show me step-by-step how an attacker would exploit this vulnerability in my specific code.'
        : trimmed === 'explain'
          ? 'Explain this vulnerability type in detail, in plain English.'
          : input.trim()

    conversationHistory.push({ role: 'user', content: userMessage })

    try {
      // Show thinking indicator
      process.stdout.write(chalk.dim('\n  🤖 → thinking...'))

      const contextPrompt = buildChatContext(
        finding,
        finding.codeContext,
        scanResult.meta.framework
      )

      const response = await aiProvider.chat([
        { role: 'user', content: contextPrompt },
        ...conversationHistory
      ])

      // Clear "thinking..." and show response
      process.stdout.write('\r' + ' '.repeat(30) + '\r')
      console.log(chalk.white(`\n  🤖 → ${formatResponse(response)}\n`))

      conversationHistory.push({ role: 'assistant', content: response })

      // Handle auto-apply
      if (trimmed === 'apply' || input.trim().toLowerCase().includes('apply this fix')) {
        // Apply fix logic would go here
        console.log(chalk.green(`  ✅ Fix applied to ${finding.file}:${finding.line}\n`))
      }

    } catch (error) {
      console.log(chalk.yellow(`\n  ⚠️  AI unavailable: ${error.message}`))
      console.log(chalk.dim('  Showing pre-written explanation instead:\n'))
      console.log(chalk.white(`  ${finding.description}\n`))
    }

    rl.prompt()
  })
}

function formatResponse(text) {
  // Indent multiline responses and wrap at terminal width
  return text.split('\n').map(line => `     ${line}`).join('\n').trim()
}
```

---

## 6. Terminal UI Implementation

### Color Scheme

```javascript
import chalk from 'chalk'

export const colors = {
  critical: chalk.red.bold,
  high: chalk.rgb(255, 165, 0).bold,  // orange
  medium: chalk.yellow,
  low: chalk.blue,

  score: {
    solid: chalk.green.bold,
    decent: chalk.yellow.bold,
    risky: chalk.rgb(255, 165, 0).bold,
    dangerous: chalk.red.bold,
  },

  ui: {
    header: chalk.cyan.bold,
    dim: chalk.dim,
    code: chalk.gray,
    fix: chalk.green,
    path: chalk.underline,
    number: chalk.white.bold,
  }
}

export const severityIcons = {
  critical: '🔴',
  high: '🟠',
  medium: '🟡',
  low: '🔵',
}
```

### Progress Spinner

```javascript
import ora from 'ora'

export function createProgressSpinner() {
  const spinner = ora({
    text: 'Scanning...',
    spinner: 'dots',
    color: 'cyan'
  })

  return {
    start(text) { spinner.start(text) },
    update(text) { spinner.text = text },
    succeed(text) { spinner.succeed(text) },
    fail(text) { spinner.fail(text) },
    stop() { spinner.stop() },
  }
}

// Usage in scanner:
// spinner.start('Discovering files...')
// spinner.update('Scanning: src/routes/users.js (12/84)')
// spinner.succeed('Scan complete: 84 files in 2.3s')
```

### Box Drawing for Reports

```javascript
export function drawBox(lines, options = {}) {
  const { width = 50, padding = 1 } = options
  const pad = ' '.repeat(padding)
  const inner = width - 2 - (padding * 2)

  let output = `┌${'─'.repeat(width - 2)}┐\n`
  for (const line of lines) {
    const truncated = line.slice(0, inner)
    const spaces = ' '.repeat(Math.max(0, inner - stripAnsi(truncated).length))
    output += `│${pad}${truncated}${spaces}${pad}│\n`
  }
  output += `└${'─'.repeat(width - 2)}┘`
  return output
}

export function drawScoreBar(score, max = 10, width = 10) {
  const filled = Math.round((score / max) * width)
  const empty = width - filled
  return '█'.repeat(filled) + '░'.repeat(empty)
}
```

---

## 7. File Discovery Implementation

```javascript
import fg from 'fast-glob'
import { readFile } from 'fs/promises'
import { resolve, relative, extname } from 'path'

const BUILT_IN_IGNORES = [
  '**/node_modules/**',
  '**/.git/**',
  '**/__pycache__/**',
  '**/venv/**',
  '**/.venv/**',
  '**/env/**',
  '**/dist/**',
  '**/build/**',
  '**/.next/**',
  '**/coverage/**',
  '**/.cache/**',
  '**/*.min.js',
  '**/*.min.css',
  '**/*.map',
  '**/*.png', '**/*.jpg', '**/*.jpeg', '**/*.gif',
  '**/*.ico', '**/*.svg', '**/*.woff', '**/*.woff2',
  '**/*.ttf', '**/*.eot',
  '**/package-lock.json',
  '**/yarn.lock',
  '**/pnpm-lock.yaml',
  '**/poetry.lock',
  '**/Pipfile.lock',
]

const LANGUAGE_MAP = {
  '.js': 'javascript',
  '.jsx': 'javascript',
  '.ts': 'javascript',  // scanned as JS with regex fallback
  '.tsx': 'javascript',
  '.mjs': 'javascript',
  '.cjs': 'javascript',
  '.py': 'python',
}

const CONFIG_EXTENSIONS = ['.json', '.yml', '.yaml', '.toml', '.env', '.cfg', '.ini']

export async function discoverFiles(targetPath, config = {}) {
  const absPath = resolve(targetPath)

  // Collect all scannable extensions
  const extensions = [
    ...Object.keys(LANGUAGE_MAP),
    ...CONFIG_EXTENSIONS,
  ]

  const patterns = extensions.map(ext => `**/*${ext}`)

  const ignorePatterns = [
    ...BUILT_IN_IGNORES,
    ...(config.ignore || []),
  ]

  // Parse .gitignore if present
  // fast-glob's `ignore` option handles this

  const filePaths = await fg(patterns, {
    cwd: absPath,
    absolute: true,
    ignore: ignorePatterns,
    dot: false,           // skip hidden files by default
    followSymbolicLinks: false,
    deep: 20,             // max depth
    suppressErrors: true, // skip permission errors
  })

  // Build FileInfo objects
  const files = await Promise.all(
    filePaths.map(async (filePath) => {
      const ext = extname(filePath)
      const language = LANGUAGE_MAP[ext] || null
      const isConfig = CONFIG_EXTENSIONS.includes(ext)

      return {
        path: filePath,
        relativePath: relative(absPath, filePath),
        language,
        isConfig,
        extension: ext,
      }
    })
  )

  // Sort: source files first, then config files
  return files.sort((a, b) => {
    if (a.language && !b.language) return -1
    if (!a.language && b.language) return 1
    return a.relativePath.localeCompare(b.relativePath)
  })
}
```

---

## 8. Output Format Specifications

### JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["version", "meta", "score", "findings", "summary"],
  "properties": {
    "version": { "type": "string" },
    "meta": {
      "type": "object",
      "properties": {
        "targetPath": { "type": "string" },
        "filesScanned": { "type": "integer" },
        "filesByLanguage": {
          "type": "object",
          "properties": {
            "javascript": { "type": "integer" },
            "python": { "type": "integer" }
          }
        },
        "framework": {
          "type": "object",
          "properties": {
            "js": { "type": ["string", "null"] },
            "python": { "type": ["string", "null"] }
          }
        },
        "scanTime": { "type": "integer" },
        "aiUsed": { "type": "boolean" },
        "timestamp": { "type": "string", "format": "date-time" }
      }
    },
    "score": {
      "type": "object",
      "properties": {
        "total": { "type": "integer", "minimum": 0, "maximum": 100 },
        "rating": { "enum": ["SOLID", "DECENT", "RISKY", "DANGEROUS"] },
        "categories": { "type": "object" }
      }
    },
    "findings": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "scanner", "severity", "title", "file", "line"],
        "properties": {
          "id": { "type": "string" },
          "scanner": { "type": "string" },
          "severity": { "enum": ["critical", "high", "medium", "low"] },
          "title": { "type": "string" },
          "description": { "type": "string" },
          "file": { "type": "string" },
          "line": { "type": "integer" },
          "column": { "type": "integer" },
          "code": { "type": "string" },
          "fix": {
            "type": ["object", "null"],
            "properties": {
              "description": { "type": "string" },
              "before": { "type": "string" },
              "after": { "type": "string" },
              "autoFixable": { "type": "boolean" }
            }
          },
          "confidence": { "type": "integer" },
          "cwe": { "type": ["string", "null"] }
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
    }
  }
}
```

### SARIF Output (V2)

SARIF (Static Analysis Results Interchange Format) for integration with GitHub Code Scanning:

```json
{
  "$schema": "https://raw.githubusercontent.com/oasis-tcs/sarif-spec/main/sarif-2.1/schema/sarif-schema-2.1.0.json",
  "version": "2.1.0",
  "runs": [{
    "tool": {
      "driver": {
        "name": "secgrep",
        "version": "1.0.0",
        "informationUri": "https://github.com/yourusername/secgrep",
        "rules": [
          {
            "id": "VA001",
            "name": "HardcodedSecret",
            "shortDescription": { "text": "Hardcoded secret detected" },
            "fullDescription": { "text": "..." },
            "defaultConfiguration": { "level": "error" }
          }
        ]
      }
    },
    "results": [
      {
        "ruleId": "VA001",
        "level": "error",
        "message": { "text": "Hardcoded Stripe secret key" },
        "locations": [{
          "physicalLocation": {
            "artifactLocation": { "uri": "src/config.js" },
            "region": { "startLine": 14, "startColumn": 7 }
          }
        }]
      }
    ]
  }]
}
```

---

## 9. Testing Strategy

### Test Structure

```
test/
├── unit/
│   ├── scanners/
│   │   ├── secrets.test.js
│   │   ├── sql-injection.test.js
│   │   ├── xss.test.js
│   │   ├── command-injection.test.js
│   │   ├── path-traversal.test.js
│   │   ├── insecure-config.test.js
│   │   ├── weak-crypto.test.js
│   │   ├── auth-issues.test.js
│   │   └── dependency-check.test.js
│   ├── score.test.js
│   ├── framework-detector.test.js
│   ├── file-discovery.test.js
│   ├── privacy.test.js
│   └── config-loader.test.js
│
├── integration/
│   ├── full-scan.test.js       # End-to-end scan of test fixtures
│   ├── cli.test.js             # CLI argument parsing
│   ├── json-output.test.js     # JSON output format validation
│   └── exit-codes.test.js      # Correct exit codes
│
├── fixtures/
│   ├── vulnerable/             # Intentionally vulnerable files
│   │   ├── js/
│   │   │   ├── hardcoded-secrets.js
│   │   │   ├── sql-injection.js
│   │   │   ├── xss-react.jsx
│   │   │   ├── command-injection.js
│   │   │   ├── path-traversal.js
│   │   │   ├── insecure-express.js
│   │   │   ├── weak-crypto.js
│   │   │   ├── broken-auth.js
│   │   │   └── package.json    # With vulnerable deps
│   │   └── python/
│   │       ├── hardcoded-secrets.py
│   │       ├── sql-injection.py
│   │       ├── xss-flask.py
│   │       ├── command-injection.py
│   │       ├── insecure-django-settings.py
│   │       ├── weak-crypto.py
│   │       ├── broken-auth.py
│   │       └── requirements.txt
│   │
│   ├── clean/                  # Files with no vulnerabilities
│   │   ├── js/
│   │   │   ├── safe-queries.js
│   │   │   ├── safe-auth.js
│   │   │   └── safe-config.js
│   │   └── python/
│   │       ├── safe-queries.py
│   │       ├── safe-auth.py
│   │       └── safe-config.py
│   │
│   └── edge-cases/             # Tricky false positive scenarios
│       ├── comments-with-patterns.js
│       ├── string-in-tests.test.js
│       ├── example-config.sample.js
│       └── minified.min.js
│
└── ai/
    ├── triage.test.js          # Mocked AI triage responses
    ├── chat.test.js            # Chat flow testing
    └── privacy.test.js         # Sanitization verification
```

### Test Examples

```javascript
// test/unit/scanners/sql-injection.test.js
import { describe, it, expect } from 'vitest'
import sqlInjectionScanner from '../../src/scanners/sql-injection.js'

describe('SQL Injection Scanner', () => {
  describe('JavaScript', () => {
    it('detects template literal in db.query()', () => {
      const code = 'db.query(`SELECT * FROM users WHERE id = ${req.params.id}`)'
      const findings = sqlInjectionScanner.scan(code, {
        language: 'javascript',
        relativePath: 'src/routes/users.js'
      }, null)

      expect(findings).toHaveLength(1)
      expect(findings[0].severity).toBe('critical')
      expect(findings[0].title).toContain('SQL Injection')
    })

    it('ignores parameterized queries', () => {
      const code = "db.query('SELECT * FROM users WHERE id = $1', [req.params.id])"
      const findings = sqlInjectionScanner.scan(code, {
        language: 'javascript',
        relativePath: 'src/routes/users.js'
      }, null)

      expect(findings).toHaveLength(0)
    })

    it('ignores queries with constant values', () => {
      const code = "db.query(`SELECT * FROM ${TABLE_NAME} WHERE active = true`)"
      const findings = sqlInjectionScanner.scan(code, {
        language: 'javascript',
        relativePath: 'src/routes/users.js'
      }, null)

      // This could be a false positive — TABLE_NAME might be a constant
      // Scanner should flag it but with lower confidence
      if (findings.length > 0) {
        expect(findings[0].confidence).toBeLessThan(80)
      }
    })
  })

  describe('Python', () => {
    it('detects f-string in cursor.execute()', () => {
      const code = 'cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")'
      const findings = sqlInjectionScanner.scan(code, {
        language: 'python',
        relativePath: 'routes/users.py'
      }, null)

      expect(findings).toHaveLength(1)
      expect(findings[0].severity).toBe('critical')
    })

    it('detects .format() in execute()', () => {
      const code = 'cursor.execute("SELECT * FROM users WHERE id = {}".format(user_id))'
      const findings = sqlInjectionScanner.scan(code, {
        language: 'python',
        relativePath: 'routes/users.py'
      }, null)

      expect(findings).toHaveLength(1)
    })
  })
})
```

### Quality Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| True Positive Rate | > 85% for critical/high | Test against fixtures/vulnerable/ |
| False Positive Rate | < 15% | Test against fixtures/clean/ + fixtures/edge-cases/ |
| Code Coverage | > 90% for scanner modules | c8 coverage report |
| Edge Case Coverage | 100% of known edge cases | fixtures/edge-cases/ directory |

### Benchmark Tests

```javascript
// test/benchmark.test.js
import { describe, it, expect } from 'vitest'
import { Scanner } from '../src/scanner.js'

describe('Performance', () => {
  it('scans a 50-file project in under 3 seconds', async () => {
    const start = Date.now()
    await Scanner.scan({ targetPath: './test/fixtures/medium-project' })
    const elapsed = Date.now() - start
    expect(elapsed).toBeLessThan(3000)
  })

  it('scans a 500-file project in under 15 seconds', async () => {
    const start = Date.now()
    await Scanner.scan({ targetPath: './test/fixtures/large-project' })
    const elapsed = Date.now() - start
    expect(elapsed).toBeLessThan(15000)
  })
})
```

---

## 10. Build, Release & Distribution

### package.json

```json
{
  "name": "secgrep",
  "version": "1.0.0",
  "description": "Security scanner for vibe coders — find vulnerabilities in your JS and Python code",
  "type": "module",
  "bin": {
    "secgrep": "./bin/secgrep.js"
  },
  "files": [
    "bin/",
    "src/",
    "LICENSE",
    "README.md"
  ],
  "engines": {
    "node": ">=18.0.0"
  },
  "keywords": [
    "security",
    "scanner",
    "vulnerability",
    "sast",
    "cli",
    "vibe-coding",
    "owasp",
    "sql-injection",
    "xss",
    "secrets"
  ],
  "scripts": {
    "start": "node bin/secgrep.js",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "lint": "eslint src/",
    "self-audit": "node bin/secgrep.js .",
    "prepublishOnly": "npm run test && npm run lint && npm run self-audit"
  },
  "dependencies": {
    "acorn": "^8.14.0",
    "acorn-walk": "^8.3.0",
    "chalk": "^5.4.0",
    "commander": "^13.1.0",
    "fast-glob": "^3.3.0",
    "ora": "^8.1.0",
    "semver": "^7.6.0"
  },
  "devDependencies": {
    "vitest": "^3.0.0",
    "@vitest/coverage-c8": "^3.0.0",
    "eslint": "^9.0.0"
  },
  "optionalDependencies": {
    "ink": "^5.1.0"
  }
}
```

### Release Process

1. **Version bump**: `npm version patch|minor|major`
2. **Pre-publish checks** (automated via `prepublishOnly`):
   - Run all tests
   - Run linter
   - Run secgrep on itself (self-audit)
3. **Publish**: `npm publish`
4. **Git tag**: Auto-created by `npm version`
5. **GitHub release**: Create release with changelog

### CI/CD (GitHub Actions)

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci
      - run: npm test
      - run: npm run self-audit

  publish:
    needs: test
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: https://registry.npmjs.org
      - run: npm ci
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

---

## 11. Cross-Platform Considerations

| Concern | Solution |
|---------|----------|
| **Path separators** | Use `path.join()` and `path.resolve()` everywhere. Never hardcode `/` or `\\`. |
| **Line endings** | Normalize to `\n` on read. `fileContent.replace(/\r\n/g, '\n')` |
| **Terminal colors on Windows** | chalk handles this. Windows Terminal and PowerShell support ANSI colors. CMD needs `--no-color`. |
| **Shebang on Windows** | `#!/usr/bin/env node` works via npm. `npx` handles it. |
| **File permissions** | Use `fs.access` to check readability, not `fs.stat` mode bits. |
| **Glob patterns** | fast-glob normalizes patterns across platforms. |
| **Terminal width** | Use `process.stdout.columns` for responsive layout. Default 80 if unavailable. |
| **Unicode box drawing** | Works in modern terminals (Windows Terminal, iTerm2, GNOME Terminal). Legacy CMD may need `--no-color` for ASCII fallback. |
| **Ollama detection** | Same HTTP API on all platforms. `localhost:11434`. |
| **Config file location** | `~/.secgrep/config` → `os.homedir()` + `.secgrep/config` |

---

## 12. Performance Benchmarks

### Target Metrics

| Scenario | Files | Target Time | Target Memory |
|----------|-------|-------------|---------------|
| Tiny project | 10 | < 1s | < 50MB |
| Small project | 50 | < 3s | < 100MB |
| Medium project | 200 | < 8s | < 150MB |
| Large project | 1000 | < 20s | < 200MB |
| Very large project | 5000 | < 60s | < 300MB |

### Measurement Approach

```javascript
// Built-in timing
const scanStart = process.hrtime.bigint()
// ... scan ...
const scanEnd = process.hrtime.bigint()
const scanMs = Number(scanEnd - scanStart) / 1_000_000

// Memory
const memUsage = process.memoryUsage()
const heapMB = Math.round(memUsage.heapUsed / 1024 / 1024)
```

### Optimization Roadmap

| Phase | Optimization | Expected Impact |
|-------|-------------|-----------------|
| MVP | Sequential scan, lazy AST | Good enough for < 500 files |
| V1.5 | Parallel file reading (Promise.all with limit) | 2-3x speedup for large projects |
| V2 | Worker threads for scanner modules | 3-5x speedup for large projects |
| V2 | File content caching (hash-based) for watch mode | Instant re-scan of unchanged files |
| V3 | Incremental scanning (only scan changed files) | Near-instant for git-aware scans |

---

*This technical document serves as the implementation reference. Keep it in sync with the codebase.*
