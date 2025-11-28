# Understanding the Claude Code Infrastructure Showcase

This guide explains the architecture, core concepts, and breakthrough patterns that make this showcase repository work.

**Time to complete:** 20-30 minutes reading, 1 hour with hands-on exploration

---

## Table of Contents

1. [What This Repo Is](#what-this-repo-is)
2. [The Problem It Solves](#the-problem-it-solves)
3. [The Auto-Activation System](#the-auto-activation-system)
4. [Progressive Disclosure Pattern](#progressive-disclosure-pattern)
5. [The Five Component Types](#the-five-component-types)
6. [How Components Work Together](#how-components-work-together)
7. [Architecture Diagrams](#architecture-diagrams)
8. [Key Insights](#key-insights)

---

## What This Repo Is

### A Reference Library, Not an Application

**This is NOT:**
- ❌ A working blog application
- ❌ A starter template to clone
- ❌ A framework to install

**This IS:**
- ✅ A curated collection of production patterns
- ✅ Examples you copy into your projects
- ✅ A showcase you can extend with new examples
- ✅ Documentation of what works in production

### Born from Real Production Use

**6 months of iteration on:**
- 6 TypeScript microservices
- 50,000+ lines of code
- React frontend with complex data grids
- Sophisticated workflow engine
- Daily Claude Code usage

**The patterns here solved real problems.**

---

## The Problem It Solves

### Before: Skills Just Sit There

You create a skill file:
```
.claude/skills/my-skill/SKILL.md
```

**Problem:** Claude doesn't know when to use it.

You have to:
1. Remember the skill exists
2. Manually invoke it every time
3. Hope Claude loads it

**Result:** Skills are rarely used, even when they'd help.

---

### The Auto-Activation Breakthrough

**Solution:** Hooks + skill-rules.json

```
User types prompt
     ↓
Hook analyzes prompt
     ↓
skill-rules.json matches patterns
     ↓
Claude sees suggestion
     ↓
Skill loads automatically
```

**Result:** Skills activate when you need them, not when you remember them.

---

## The Auto-Activation System

### How It Works

**1. UserPromptSubmit Hook**

When you submit a prompt, a hook runs BEFORE Claude processes it:

```bash
# .claude/hooks/skill-activation-prompt.sh
# Receives your prompt as JSON
# Loads skill-rules.json
# Matches patterns
# Outputs suggestions
```

**2. skill-rules.json Configuration**

Defines when each skill should activate:

```json
{
  "frontend-dev-guidelines": {
    "type": "domain",
    "promptTriggers": {
      "keywords": ["component", "React", "MUI", "Grid"],
      "intentPatterns": ["(create|add).*component"]
    },
    "fileTriggers": {
      "pathPatterns": ["frontend/src/**/*.tsx"],
      "contentPatterns": ["from '@mui/material'"]
    }
  }
}
```

**3. Trigger Types**

Four ways to activate a skill:

**A. Keywords** (Explicit)
- User mentions "component" → triggers frontend-dev-guidelines
- Simple substring matching
- Case-insensitive

**B. Intent Patterns** (Implicit)
- User says "create a new controller" → matches `(create).*controller`
- Regex-based
- Detects what user wants to do

**C. File Path Patterns** (Location)
- Editing `frontend/src/components/MyComponent.tsx`
- Glob patterns match file paths
- Context-aware activation

**D. Content Patterns** (Technology)
- File contains `import { Sentry }`
- Regex matches code content
- Tech stack detection

---

### Complete Auto-Activation Flow

```
┌─────────────────────────────────────┐
│ User: "Create a React component     │
│        with MUI Grid"               │
└──────────────┬──────────────────────┘
               ↓
┌──────────────────────────────────────┐
│ UserPromptSubmit Hook Fires          │
│ (.claude/hooks/skill-activation-     │
│  prompt.sh executes)                 │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│ TypeScript Logic Loads               │
│ skill-rules.json                     │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│ Pattern Matching:                    │
│ ✓ Keywords: "component", "React",    │
│             "MUI", "Grid"            │
│ ✓ Intent: create.*component          │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│ Hook Outputs to stdout:              │
│ "📚 RECOMMENDED SKILLS:              │
│    → frontend-dev-guidelines"        │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│ Claude Receives Combined Context:    │
│ [skill suggestion] + [user prompt]   │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│ Claude Loads Skill:                  │
│ .claude/skills/frontend-dev-         │
│ guidelines/SKILL.md                  │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│ Claude Creates Component Using       │
│ Best Practices from Skill            │
└──────────────────────────────────────┘
```

**The magic:** All automatic, no manual skill invocation needed!

---

## Progressive Disclosure Pattern

### The 500-Line Rule

**Problem:** Large skills overwhelm Claude's context window.

**Example - Monolithic Skill:**
```
backend-dev-guidelines/SKILL.md
↓
5,000 lines of patterns, examples, and docs
↓
Loads ALL at once
↓
Context window full!
```

**Solution:** Split into main + resources.

---

### Modular Structure

```
.claude/skills/backend-dev-guidelines/
├── SKILL.md                          <500 lines (main file)
└── resources/
    ├── architecture-overview.md      ~400 lines
    ├── routing-and-controllers.md    ~450 lines
    ├── services-and-repositories.md  ~420 lines
    ├── validation-patterns.md        ~380 lines
    ├── sentry-and-monitoring.md      ~390 lines
    ├── middleware-guide.md           ~350 lines
    ├── database-patterns.md          ~440 lines
    ├── configuration.md              ~280 lines
    ├── async-and-errors.md           ~380 lines
    ├── testing-guide.md              ~450 lines
    └── complete-examples.md          ~460 lines
```

**Total:** 302 lines (main) + 4,400 lines (resources) = 4,702 lines

**But loaded progressively!**

---

### How Progressive Disclosure Works

**Step 1: Initial Load**
```markdown
# Backend Dev Guidelines SKILL.md

## When to Use
Creating backend APIs with Node.js/Express...

## Quick Reference
- Controllers extend BaseController
- Use Zod for validation
- All errors to Sentry

## Navigation
For detailed information:
- Architecture → resources/architecture-overview.md
- Routing → resources/routing-and-controllers.md
- Services → resources/services-and-repositories.md
...
```

Claude loads ~300 lines, gets overview + navigation.

**Step 2: Deep Dive (Only When Needed)**
```
Claude sees: "For controller details, see resources/routing-and-controllers.md"
↓
Claude reads that specific resource
↓
Loads 450 lines (not 4,700!)
↓
Total context: 300 + 450 = 750 lines
```

**Benefit:** Load what you need, when you need it.

---

### Progressive Disclosure in Action

**Scenario:** User asks about Sentry integration

**Without Progressive Disclosure:**
```
Load entire skill → 4,700 lines
Find Sentry section → Buried on line 3,200
Use 4,700 lines of context for 200 lines of info
```

**With Progressive Disclosure:**
```
Load main SKILL.md → 302 lines
See navigation: "Sentry → resources/sentry-and-monitoring.md"
Load that resource → 390 lines
Total context: 692 lines (7x less!)
```

---

## The Five Component Types

### 1. Skills - Domain Knowledge

**What:** Structured guidance for specific domains or technologies

**Types:**
- **Domain skills** (suggest) - Best practices, guidance
- **Guardrail skills** (block) - Prevent critical errors

**Examples:**
- `backend-dev-guidelines` - Express/Prisma patterns
- `frontend-dev-guidelines` - React/MUI v7 patterns
- `skill-developer` - Meta-skill for creating skills

**When to use:** Encoding best practices and domain patterns

**File:** `.claude/skills/[name]/SKILL.md` + optional `resources/`

---

### 2. Hooks - Automation

**What:** Scripts that run at specific lifecycle events

**Events:**
- `UserPromptSubmit` - Before prompt processed
- `PreToolUse` - Before tool executes
- `PostToolUse` - After tool completes
- `Stop` - When user stops Claude
- `SessionStart` - Session begins
- `SubagentStop` - Agent completes
- `PreCompaction` - Before context reset
- `UserMessageRequest` - Claude asks for input

**Examples:**
- `skill-activation-prompt` - Auto-suggests skills
- `post-tool-use-tracker` - Tracks edited files
- `tsc-check` - TypeScript validation on stop

**When to use:** Deterministic automation and validation

**Files:** `.claude/hooks/[name].sh` or `.ts`

---

### 3. Agents - Complex Tasks

**What:** Specialized Claude instances for multi-step work

**Complexity Levels:**
- **Low** - Focused, single-purpose (plan-reviewer)
- **Medium** - Multi-step with context (code-architecture-reviewer)
- **High** - Comprehensive with dependencies (code-refactor-master)

**Examples:**
- `code-architecture-reviewer` - Review code for best practices
- `documentation-architect` - Generate comprehensive docs
- `frontend-error-fixer` - Debug frontend errors

**When to use:** Complex tasks requiring multiple steps and decisions

**File:** `.claude/agents/[name].md` with YAML frontmatter

---

### 4. Commands - Shortcuts

**What:** Slash commands that expand to prompts

**Structure:** YAML frontmatter + prompt template

**Examples:**
- `/dev-docs` - Create dev docs structure
- `/dev-docs-update` - Update docs before reset
- `/route-research-for-testing` - Map routes for testing

**When to use:** Common workflows and task templates

**File:** `.claude/commands/[name].md`

---

### 5. Dev Docs - Context Preservation

**What:** Three-file methodology for surviving context resets

**Files:**
- `[task]-plan.md` - Strategic plan
- `[task]-context.md` - Key decisions & progress
- `[task]-tasks.md` - Checklist format

**Examples:** See `dev/active/public-infrastructure-repo/`

**When to use:** Multi-session complex tasks

**Location:** `dev/active/[task-name]/`

---

## How Components Work Together

### Integration Example: Creating a Backend Controller

**Step 1: User Types Prompt**
```
User: "Create a new controller for user authentication"
```

**Step 2: Hook Activates Skill**
```
UserPromptSubmit hook → Matches "controller" keyword
                     → Suggests backend-dev-guidelines
```

**Step 3: Claude Uses Skill**
```
Loads backend-dev-guidelines/SKILL.md
Sees: Controllers extend BaseController
      Use Zod for validation
      All errors to Sentry
```

**Step 4: Claude Creates File**
```typescript
// Claude writes UserAuthController.ts
import { BaseController } from './BaseController';
// ... uses patterns from skill
```

**Step 5: PostToolUse Hook Tracks**
```
Edit tool completes
↓
PostToolUse hook fires
↓
Records: backend/src/controllers/UserAuthController.ts
↓
Stores build command for later
```

**Step 6: User Clicks Stop**
```
Stop hook fires
↓
Runs TypeScript check on edited files
↓
Reports any errors to Claude
```

**Step 7: If Complex, Use Agent**
```
User: "Review this controller for best practices"
↓
Claude invokes code-architecture-reviewer agent
↓
Agent reads file + backend-dev-guidelines
↓
Provides detailed review
```

**Step 8: Long Task? Use Dev Docs**
```
User: "/dev-docs add user authentication"
↓
Creates three files in dev/active/
↓
Tracks progress across sessions
↓
Survives context resets
```

---

## Architecture Diagrams

### High-Level Architecture

```
┌─────────────────────────────────────────────────┐
│                  Claude Code                    │
│                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐ │
│  │  Skills  │  │  Agents  │  │   Commands   │ │
│  │          │  │          │  │              │ │
│  │ Domain   │  │ Complex  │  │  Shortcuts   │ │
│  │Knowledge │  │  Tasks   │  │              │ │
│  └────┬─────┘  └────┬─────┘  └──────┬───────┘ │
│       │             │                │         │
│       └─────────────┴────────────────┘         │
│                     ↓                           │
│              ┌─────────────┐                   │
│              │    Hooks    │                   │
│              │             │                   │
│              │ Automation  │                   │
│              │ & Triggers  │                   │
│              └─────────────┘                   │
│                                                 │
│         All preserved by Dev Docs               │
└─────────────────────────────────────────────────┘
```

---

### Auto-Activation System Architecture

```
User Input Layer
       ↓
┌─────────────────────┐
│ UserPromptSubmit    │
│ Hook                │
└──────┬──────────────┘
       ↓
┌─────────────────────┐
│ skill-rules.json    │
│                     │
│ Pattern Matching:   │
│ • Keywords          │
│ • Intent patterns   │
│ • File paths        │
│ • Content patterns  │
└──────┬──────────────┘
       ↓
┌─────────────────────┐
│ Skill Suggestion    │
│ (stdout)            │
└──────┬──────────────┘
       ↓
┌─────────────────────┐
│ Claude Context      │
│ (Suggestion +       │
│  User Prompt)       │
└──────┬──────────────┘
       ↓
┌─────────────────────┐
│ Skill Loaded        │
│ SKILL.md            │
└─────────────────────┘
```

---

### Progressive Disclosure Flow

```
┌──────────────────────────┐
│ Initial Request          │
│ "How do I create a       │
│  controller?"            │
└────────┬─────────────────┘
         ↓
┌────────────────────────────┐
│ Load Main SKILL.md         │
│ (~300 lines)               │
│                            │
│ Quick Reference:           │
│ • Extend BaseController    │
│ • Use Zod validation       │
│                            │
│ For details:               │
│ → resources/routing-and-   │
│   controllers.md           │
└────────┬───────────────────┘
         ↓
┌────────────────────────────┐
│ Claude Sees Navigation     │
│ "I need more controller    │
│  details"                  │
└────────┬───────────────────┘
         ↓
┌────────────────────────────┐
│ Load Resource File         │
│ (~450 lines)               │
│                            │
│ Total Context:             │
│ 300 + 450 = 750 lines      │
│                            │
│ (Not 4,700!)               │
└────────────────────────────┘
```

---

## Key Insights

### 1. Context is Precious

**Problem:** Claude has limited context window

**Solutions:**
- Progressive disclosure (load incrementally)
- Auto-activation (load only relevant skills)
- Dev docs (persist across resets)

**Result:** More effective use of available context

---

### 2. Deterministic + LLM = Powerful

**Hooks provide determinism:**
- Always run at specific events
- Predictable behavior
- No LLM uncertainty

**Skills provide intelligence:**
- LLM decides how to apply patterns
- Adapts to context
- Creative solutions

**Together:** Reliable automation + intelligent application

---

### 3. Modular Beats Monolithic

**Monolithic approach:**
- One huge skill file
- Load everything or nothing
- Context overwhelm

**Modular approach:**
- Main file + resources
- Load incrementally
- Scale indefinitely

**This repo has 5,000+ lines per skill - all usable!**

---

### 4. The Blog Domain Pattern

**Why Post/Comment/User examples?**
- Universal concepts (everyone understands blogs)
- Maps to any domain (e-commerce, SaaS, etc.)
- Keeps examples consistent
- Easy to learn patterns

**Use in your domain:**
```
Post → Product
Comment → Review
User → Customer
```

Patterns stay the same!

---

### 5. Production-Tested Matters

**These patterns are NOT theoretical:**
- ✅ Solved real production problems
- ✅ Iterated over 6 months
- ✅ Used daily in complex codebase
- ✅ Proven to work at scale

**Trust the patterns - they work.**

---

## Next Steps

Now that you understand the architecture:

1. **[Skills Guide →](SKILLS_GUIDE.md)** - Deep dive on skills
2. **[Hooks Guide →](HOOKS_GUIDE.md)** - Deep dive on hooks
3. **[Testing Guide →](TESTING_GUIDE.md)** - Validate components
4. **[Extension Ideas →](EXTENSION_IDEAS.md)** - Add to showcase

---

## Quick Reference

### Component Locations

- **Skills:** `.claude/skills/[name]/SKILL.md`
- **Hooks:** `.claude/hooks/[name].sh`
- **Agents:** `.claude/agents/[name].md`
- **Commands:** `.claude/commands/[name].md`
- **Dev Docs:** `dev/active/[task]/`
- **Config:** `.claude/skills/skill-rules.json`
- **Settings:** `.claude/settings.json`

### Key Files to Read

- `README.md` - Repo overview
- `.claude/skills/skill-rules.json` - Auto-activation config
- `.claude/skills/skill-developer/SKILL.md` - Meta-skill
- `dev/README.md` - Dev docs pattern

---

**You now understand how it all works! Ready to explore specific components.**
