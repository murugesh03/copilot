# 🤖 GitHub Copilot Commands — Beginner to Super Advanced

> A comprehensive reference guide covering GitHub Copilot usage across VS Code, CLI, Chat, and advanced workflows.

---

## Table of Contents

1. [What is GitHub Copilot?](#what-is-github-copilot)
2. [Setup & Installation](#setup--installation)
3. [Beginner — Core Completions](#beginner--core-completions)
4. [Intermediate — Copilot Chat Commands](#intermediate--copilot-chat-commands)
5. [Advanced — Slash Commands & Agents](#advanced--slash-commands--agents)
6. [Super Advanced — Copilot CLI & API](#super-advanced--copilot-cli--api)
7. [Custom Instructions & Prompt Engineering](#custom-instructions--prompt-engineering)
8. [Keyboard Shortcuts Reference](#keyboard-shortcuts-reference)
9. [Tips & Best Practices](#tips--best-practices)

---

## What is GitHub Copilot?

GitHub Copilot is an AI pair programmer powered by OpenAI Codex and GPT-4. It integrates into your editor, CLI, and GitHub.com to assist with code generation, explanation, refactoring, testing, and more.

**Modes available:**
- **Inline Completions** — auto-suggests code as you type
- **Copilot Chat** — conversational AI inside the editor
- **Copilot CLI** — AI-powered terminal assistance
- **Copilot on GitHub.com** — PR summaries, code reviews

---

## Setup & Installation

### Prerequisites
- GitHub account with Copilot subscription (Individual / Business / Enterprise)
- VS Code (recommended), JetBrains IDE, Neovim, or Visual Studio

### Install in VS Code

```bash
# Install the extensions from VS Code marketplace
# Search and install:
# 1. GitHub Copilot
# 2. GitHub Copilot Chat
```

### Install Copilot CLI

```bash
# Install GitHub CLI first
brew install gh                     # macOS
winget install GitHub.cli           # Windows
sudo apt install gh                 # Ubuntu/Debian

# Authenticate
gh auth login

# Install Copilot CLI extension
gh extension install github/gh-copilot

# Verify installation
gh copilot --version
```

### Enable / Disable Copilot

```
VS Code Command Palette (Ctrl+Shift+P / Cmd+Shift+P):
  > GitHub Copilot: Enable
  > GitHub Copilot: Disable
  > GitHub Copilot: Enable for this Language
  > GitHub Copilot: Disable for this Language
```

---

## Beginner — Core Completions

These are the foundational interactions with GitHub Copilot through inline suggestions.

### How Inline Completions Work

Copilot reads your current file context, open tabs, and comments to predict and suggest code. Suggestions appear as **gray ghost text**.

### Accepting & Rejecting Suggestions

| Action | Windows/Linux | macOS |
|---|---|---|
| Accept full suggestion | `Tab` | `Tab` |
| Reject suggestion | `Esc` | `Esc` |
| Accept word by word | `Ctrl + →` | `Cmd + →` |
| Next suggestion | `Alt + ]` | `Option + ]` |
| Previous suggestion | `Alt + [` | `Option + [` |
| Open suggestion panel | `Ctrl + Enter` | `Ctrl + Enter` |

### Triggering Suggestions via Comments

Write a natural language comment and let Copilot generate the code below it.

```javascript
// Function to validate an email address using regex
function validateEmail(email) {
  // Copilot will generate the implementation here
}
```

```python
# Read a CSV file and return the average of the 'salary' column
def get_average_salary(filepath):
    pass  # Copilot fills this in
```

```typescript
// Sort an array of objects by a given key in ascending order
```

### Function Name Completion

Simply typing a descriptive function name triggers Copilot:

```javascript
function generateRandomPassword(length) { // Copilot auto-completes the body
```

```python
def convert_celsius_to_fahrenheit(celsius):
```

### Docstring / JSDoc Auto-generation

Write a comment above a function and Copilot generates the doc block:

```typescript
/**
 * Copilot will auto-complete JSDoc for the function below
 */
function debounce(fn: Function, delay: number): Function {
```

---

## Intermediate — Copilot Chat Commands

Copilot Chat is a conversational interface embedded in VS Code. Open it with `Ctrl+Alt+I` (Windows) or `Cmd+I` (macOS), or click the chat icon in the sidebar.

### Chat Panel vs Inline Chat

| Mode | Shortcut | Use Case |
|---|---|---|
| Chat Panel (sidebar) | `Ctrl+Alt+I` | Multi-turn conversations, broad questions |
| Inline Chat | `Ctrl+I` | Quick edits on selected code |
| Quick Chat | `Ctrl+Shift+I` | Lightweight single questions |

### Basic Chat Prompts

```
What does this code do?
Explain this function line by line.
Why is this causing an error?
How can I optimize this?
Write unit tests for this function.
Add error handling to this code.
Convert this JavaScript to TypeScript.
Translate this Python code to Node.js.
```

### Using Context — `#` References

```
#file:src/api.ts — What does the fetchUser function return?
#selection — Refactor this selected code to use async/await.
#codebase — Where is the authentication logic in this project?
#editor — Explain what's currently open in my editor.
#terminalLastCommand — Why did my last terminal command fail?
```

### `@` Workspace Agents

```
@workspace — Ask questions about your entire project
@vscode    — Ask about VS Code settings and commands
@terminal  — Ask about terminal commands and shell scripts
@github    — Ask about GitHub repos, PRs, issues (enterprise)
```

**Examples:**

```
@workspace How is authentication handled in this project?
@workspace Find all places where the user object is mutated.
@vscode How do I configure auto-format on save?
@terminal How do I find all files modified in the last 7 days?
@github Summarize open pull requests for this repo.
```

### Slash Commands in Chat

| Command | Description |
|---|---|
| `/explain` | Explain selected code or entire file |
| `/fix` | Detect and fix bugs in selected code |
| `/tests` | Generate unit tests for selected code |
| `/doc` | Generate documentation/comments |
| `/simplify` | Simplify complex code |
| `/new` | Scaffold a new file or project |
| `/newNotebook` | Create a Jupyter notebook |
| `/clear` | Clear the current chat context |
| `/help` | Show Copilot Chat help |

**Usage examples:**

```
/explain this recursive function
/fix the null pointer exception in this block
/tests for the CartService class
/doc add JSDoc to all exported functions
/simplify this nested ternary logic
/new React component for a user profile card
```

---

## Advanced — Slash Commands & Agents

### Advanced `/fix` Patterns

```
/fix and explain what was wrong
/fix using only ES5 syntax
/fix without changing the function signature
/fix and add proper TypeScript types
```

### Advanced `/tests` Patterns

```
/tests using Jest and React Testing Library
/tests include edge cases and error states
/tests with 100% branch coverage
/tests for async functions with mocked API calls
/tests following AAA pattern (Arrange, Act, Assert)
```

### Advanced `/explain` Patterns

```
/explain like I'm a junior developer
/explain the time complexity of this algorithm
/explain what design pattern this follows
/explain potential security vulnerabilities here
```

### Smart Actions (Right-click Menu)

In VS Code, right-click any selected code to access:

```
Copilot → Explain This
Copilot → Fix This
Copilot → Generate Tests
Copilot → Generate Docs
Copilot → Start Inline Chat
```

### Inline Chat Advanced Usage

Select a block of code, press `Ctrl+I`, then type:

```
Refactor this using the Strategy pattern.
Make this function pure with no side effects.
Rewrite this using functional programming style.
Extract this into a reusable custom hook.
Add input validation and error boundaries.
Convert this class component to a functional component.
Memoize expensive computations in this component.
```

### Multi-file Context

```
@workspace How is the Redux store structured across the project?
@workspace List all API endpoints defined in the codebase.
@workspace Are there any circular dependencies in this project?
@workspace What environment variables are used across the app?
```

---

## Super Advanced — Copilot CLI & API

### GitHub Copilot CLI Commands

```bash
# Suggest a shell command
gh copilot suggest "find all node_modules folders and delete them"
gh copilot suggest "compress all .log files older than 30 days"
gh copilot suggest "set up a cron job to run a script every midnight"

# Explain a shell command
gh copilot explain "grep -rn 'TODO' ./src --include='*.ts'"
gh copilot explain "awk '{sum += $3} END {print sum}' data.csv"
gh copilot explain "ps aux | sort -k3 -rn | head -10"

# Aliases for faster usage
gh copilot suggest -t shell "restart nginx and check status"
gh copilot suggest -t git "undo the last 3 commits but keep the changes"
gh copilot suggest -t gh "create a pull request with a draft label"
```

### Git-Specific Suggestions

```bash
gh copilot suggest -t git "squash the last 5 commits into one"
gh copilot suggest -t git "cherry-pick a commit from feature branch to main"
gh copilot suggest -t git "find which commit introduced a specific bug"
gh copilot suggest -t git "rebase interactively and reword commit messages"
```

### Copilot for Pull Requests (GitHub.com)

On GitHub.com with Copilot Enterprise:

```
# In a PR description box:
Copilot: Summarize this PR
Copilot: What are the risks of this change?
Copilot: Generate a test plan for this PR

# In PR review comments:
Copilot: Explain this change
Copilot: Suggest an improvement
Copilot: Is there a performance issue here?
```

### Copilot Extensions (Beta)

Custom Copilot Extensions can be invoked in chat:

```
@your-extension-name <prompt>

# Examples with published extensions:
@docker How do I optimize my Dockerfile for smaller image size?
@mongodb Write an aggregation pipeline to group sales by region.
@azure What is the cheapest VM tier for a Node.js API?
```

### Using Copilot via API (Programmatic Access)

```javascript
// Using OpenAI-compatible GitHub Copilot API
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://models.inference.ai.azure.com",
  apiKey: process.env.GITHUB_TOKEN,
});

const response = await client.chat.completions.create({
  model: "gpt-4o",
  messages: [
    { role: "system", content: "You are an expert TypeScript developer." },
    { role: "user", content: "Write a generic debounce hook for React." },
  ],
  temperature: 0.2,
  max_tokens: 1000,
});

console.log(response.choices[0].message.content);
```

### Copilot Workspace (Experimental)

Copilot Workspace is a task-centric development environment on GitHub:

```
1. Open a GitHub Issue
2. Click "Open in Copilot Workspace"
3. Copilot proposes:
   - A plan to fix the issue
   - Files to change
   - Code diffs
4. Review, iterate, and commit directly
```

---

## Custom Instructions & Prompt Engineering

### VS Code Custom Instructions File

Create `.github/copilot-instructions.md` in your project root:

```markdown
## Project: My React App

### Tech Stack
- React 18, TypeScript, Vite
- Zustand for state management
- React Query for data fetching
- Tailwind CSS for styling

### Code Style
- Always use functional components with hooks
- Prefer named exports over default exports
- Use `const` for all variables
- Always add TypeScript return types to functions
- Write JSDoc for all exported functions

### Testing
- Use Vitest and React Testing Library
- Follow AAA pattern: Arrange, Act, Assert
- Mock external APIs with MSW

### File Structure
- Components go in src/components/
- Hooks go in src/hooks/
- API calls go in src/services/
```

### VS Code User-Level Instructions

In VS Code Settings (`settings.json`):

```json
{
  "github.copilot.chat.codeGeneration.instructions": [
    {
      "text": "Always use TypeScript. Prefer functional programming patterns. Add error handling to all async functions."
    }
  ],
  "github.copilot.chat.testGeneration.instructions": [
    {
      "text": "Use Jest and React Testing Library. Follow AAA pattern. Include edge case tests."
    }
  ],
  "github.copilot.chat.reviewSelection.instructions": [
    {
      "text": "Check for performance issues, security vulnerabilities, and adherence to SOLID principles."
    }
  ]
}
```

### Power Prompting Techniques

**Specify output format:**
```
Generate a TypeScript interface for a User object.
Return only the interface, no explanation.
Include JSDoc for every property.
```

**Role-based prompting:**
```
Act as a senior Node.js backend engineer with expertise in security.
Review this Express middleware for vulnerabilities.
```

**Constraint-based:**
```
Refactor this function with these constraints:
- No external libraries
- Must run in O(n log n) time
- Must be pure (no side effects)
- Must handle null and undefined inputs
```

**Iterative refinement:**
```
First attempt: /fix this function

Follow up: Now add TypeScript generics to make it reusable.
Follow up: Add JSDoc with @param and @returns.
Follow up: Write 5 unit tests for edge cases.
```

---

## Keyboard Shortcuts Reference

### VS Code — Complete Shortcut Table

| Action | Windows/Linux | macOS |
|---|---|---|
| Accept suggestion | `Tab` | `Tab` |
| Dismiss suggestion | `Esc` | `Esc` |
| Accept next word | `Ctrl + →` | `Cmd + →` |
| Show next suggestion | `Alt + ]` | `Option + ]` |
| Show previous suggestion | `Alt + [` | `Option + [` |
| Open all suggestions panel | `Ctrl + Enter` | `Ctrl + Enter` |
| Open Copilot Chat panel | `Ctrl + Alt + I` | `Ctrl + Cmd + I` |
| Open Inline Chat | `Ctrl + I` | `Cmd + I` |
| Open Quick Chat | `Ctrl + Shift + I` | `Shift + Cmd + I` |
| Toggle Copilot on/off | Via Command Palette | Via Command Palette |

---

## Tips & Best Practices

### Write Better Comments for Better Suggestions

```javascript
// ❌ Bad — too vague
// get user

// ✅ Good — clear intent
// Fetch user by ID from REST API, handle 404 with null return, log errors
async function getUserById(id: string): Promise<User | null> {
```

### Name Functions Descriptively

```typescript
// ❌ Copilot guesses wrong
function process(data) {}

// ✅ Copilot generates the right logic
function filterActiveUsersAndSortByCreatedAt(users: User[]): User[] {}
```

### Use Open Tabs as Context

Copilot reads your **open tabs** as additional context. Keep relevant files open:
- Your types/interfaces file
- The service file related to current work
- A test file for style reference

### Copilot for Code Reviews

```
/explain the performance implications of this React re-render
/fix and explain the memory leak in this useEffect
Identify potential race conditions in this async function.
Does this code follow the SOLID principles? What's missing?
What security vulnerabilities exist in this authentication handler?
```

### Copilot for Learning

```
Explain this algorithm step by step with a visual example.
What design pattern does this code use and why?
Show me 3 alternative ways to implement this.
What are the trade-offs between this approach and using a Map?
Explain the Big O complexity of this sort implementation.
```

### Copilot for Documentation

```
/doc generate a full README for this project
Write a CHANGELOG entry for these changes.
Generate OpenAPI/Swagger docs for these Express routes.
Create a architecture diagram description for this module.
```

### Avoiding Common Pitfalls

```
❌ Don't blindly accept completions — always review
❌ Don't use Copilot for secrets, API keys, or credentials
❌ Avoid overly large files — split into focused modules
❌ Don't rely on Copilot for security-critical logic without review

✅ Treat suggestions as a starting point, not finished code
✅ Keep context focused — close unrelated tabs
✅ Use specific, detailed prompts for better results
✅ Use /fix iteratively, not just once
✅ Review generated tests — they may miss real edge cases
```

---

## Quick Reference Card

```
INLINE COMPLETIONS
  Tab          → Accept
  Esc          → Reject
  Alt+]        → Next suggestion
  Ctrl+Enter   → Open suggestions panel

CHAT TRIGGERS
  /explain     → Understand code
  /fix         → Fix bugs
  /tests       → Generate tests
  /doc         → Generate docs
  /simplify    → Clean up code
  /new         → Scaffold files

CONTEXT REFERENCES
  #file        → Reference a specific file
  #selection   → Reference selected code
  #codebase    → Search entire project

AGENTS
  @workspace   → Project-wide questions
  @vscode      → Editor settings
  @terminal    → Shell command help
  @github      → Repo/PR/Issue help

CLI
  gh copilot suggest "<task>"
  gh copilot explain "<command>"
```

---

> **Last Updated:** 2025  
> **Copilot Version:** Supports Copilot Individual, Business, and Enterprise  
> **Editor:** Primarily VS Code; most Chat features also available in JetBrains, Neovim
