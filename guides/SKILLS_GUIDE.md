# Skills Guide

Deep dive into understanding, creating, and configuring Claude Code skills with hands-on examples.

**Time to complete:** 30-45 minutes

---

## Table of Contents

1. [What Are Skills?](#what-are-skills)
2. [Skill Anatomy](#skill-anatomy)
3. [The Two Skill Types](#the-two-skill-types)
4. [Progressive Disclosure in Practice](#progressive-disclosure-in-practice)
5. [skill-rules.json Configuration](#skill-rulesjson-configuration)
6. [Trigger Types Explained](#trigger-types-explained)
7. [Hands-On Exploration](#hands-on-exploration)
8. [Exercise Checklist](#exercise-checklist)

---

## What Are Skills?

**Skills** are structured domain knowledge that Claude can reference when working on tasks.

**Think of skills as:**
- 📚 Reference manuals
- 🎯 Best practices guides
- 🛡️ Guardrails against errors
- 🗺️ Navigation to detailed resources

**Location:** `.claude/skills/[skill-name]/`

---

## Skill Anatomy

### Basic Structure

```
.claude/skills/my-skill/
├── SKILL.md              # Main file (<500 lines)
└── resources/            # Optional detailed docs
    ├── topic-1.md
    ├── topic-2.md
    └── topic-3.md
```

### Main SKILL.md Sections

**Required sections:**
1. **Title & Description** - What this skill does
2. **When to Use** - Scenarios for activation
3. **Quick Reference** - Key patterns/rules
4. **Examples** - Code snippets

**Optional sections:**
5. **Anti-Patterns** - What to avoid
6. **Navigation** - Links to resources/
7. **Integration** - How it works with other skills

---

### Example: Minimal Skill Structure

```markdown
# My Skill Name

Brief description of what this skill helps with.

## When to Use

Use this skill when:
- Scenario 1
- Scenario 2
- Scenario 3

## Quick Reference

### Pattern 1
```typescript
// Example code
```

### Pattern 2
```typescript
// Example code
```

## Examples

### Example 1: Common Use Case
Full working example...

### Example 2: Advanced Use Case
Full working example...

## Anti-Patterns

❌ **Don't do this:**
```typescript
// Bad example
```

✅ **Do this instead:**
```typescript
// Good example
```
```

---

## The Two Skill Types

### Domain Skills (Suggest)

**Purpose:** Provide best practices and guidance

**Enforcement:** `suggest` (non-blocking)

**Examples:**
- `backend-dev-guidelines` - Express/Prisma patterns
- `frontend-dev-guidelines` - React/MUI patterns
- `route-tester` - Testing authenticated routes

**When activated:**
- Claude sees suggestion
- Can choose to use or ignore
- Advisory only

**Configuration:**
```json
{
  "backend-dev-guidelines": {
    "type": "domain",
    "enforcement": "suggest"
  }
}
```

---

### Guardrail Skills (Block)

**Purpose:** Prevent critical errors

**Enforcement:** `block` (stops edits)

**Example:**
- `frontend-dev-guidelines` - Blocks to prevent MUI v6/v7 incompatibility

**When activated:**
- Edit blocked until skill used
- Forces adherence to patterns
- Prevents breaking changes

**Configuration:**
```json
{
  "frontend-dev-guidelines": {
    "type": "guardrail",
    "enforcement": "block",
    "blockMessage": "⚠️ This skill prevents MUI v6/v7 incompatibilities..."
  }
}
```

**Use sparingly!** Only for preventing serious breakage.

---

## Progressive Disclosure in Practice

### The 500-Line Rule

**Main SKILL.md must be <500 lines**

Why?
- Loads quickly
- Doesn't overwhelm context
- Forces clear organization

**Check line count:**
```bash
wc -l .claude/skills/*/SKILL.md

# Output:
     302 backend-dev-guidelines/SKILL.md    ✅
     375 error-tracking/SKILL.md            ✅
     388 route-tester/SKILL.md              ✅
     398 frontend-dev-guidelines/SKILL.md   ✅
     426 skill-developer/SKILL.md           ✅
```

All under 500 lines!

---

### Single-File vs Modular Skills

**Single-File Skill** (Simple topics):
```
.claude/skills/route-tester/
└── SKILL.md (388 lines)
```

**Use when:**
- Topic is focused and simple
- <500 lines covers everything
- No need for deep dives

**Examples:** route-tester, error-tracking

---

**Modular Skill** (Complex topics):
```
.claude/skills/backend-dev-guidelines/
├── SKILL.md (302 lines)          # Overview + navigation
└── resources/
    ├── architecture-overview.md   (400 lines)
    ├── routing-and-controllers.md (450 lines)
    ├── services-and-repositories.md (420 lines)
    ├── validation-patterns.md     (380 lines)
    ├── sentry-and-monitoring.md   (390 lines)
    ├── middleware-guide.md        (350 lines)
    ├── database-patterns.md       (440 lines)
    ├── configuration.md           (280 lines)
    ├── async-and-errors.md        (380 lines)
    ├── testing-guide.md           (450 lines)
    └── complete-examples.md       (460 lines)
```

**Total:** 4,702 lines across 12 files!

**Use when:**
- Topic is complex
- Multiple sub-topics
- Need deep dive docs

**Examples:** backend-dev-guidelines, frontend-dev-guidelines, skill-developer

---

### Navigation Pattern

**Main SKILL.md has navigation section:**

```markdown
## Resources

For detailed information, see:

### Architecture
- [Architecture Overview](resources/architecture-overview.md) - Layered architecture, request lifecycle
- [Services & Repositories](resources/services-and-repositories.md) - Business logic, DI, caching

### Implementation
- [Routing & Controllers](resources/routing-and-controllers.md) - Routes, BaseController pattern
- [Validation Patterns](resources/validation-patterns.md) - Zod schemas, DTO pattern

### Operations
- [Sentry & Monitoring](resources/sentry-and-monitoring.md) - Error tracking, performance
- [Testing Guide](resources/testing-guide.md) - Unit/integration tests
```

**Claude can:**
1. Read main file (302 lines)
2. See navigation
3. Load specific resource when needed
4. Total context: 302 + 450 = 752 lines (not 4,702!)

---

## skill-rules.json Configuration

### File Location

`.claude/skills/skill-rules.json`

### Complete Structure

```json
{
  "skill-name": {
    "type": "domain" | "guardrail",
    "enforcement": "suggest" | "block" | "warn",
    "priority": "critical" | "high" | "medium" | "low",
    "promptTriggers": {
      "keywords": ["word1", "word2"],
      "intentPatterns": ["regex1", "regex2"]
    },
    "fileTriggers": {
      "pathPatterns": ["glob/pattern/**/*.ts"],
      "pathExclusions": ["**/*.test.ts"],
      "contentPatterns": ["regex pattern"]
    },
    "blockMessage": "...",  // For guardrails only
    "skipConditions": {
      "fileMarkers": ["// @skip-validation"],
      "sessionTracking": true
    }
  }
}
```

---

### Real Example: backend-dev-guidelines

```json
{
  "backend-dev-guidelines": {
    "type": "domain",
    "enforcement": "suggest",
    "priority": "high",
    "promptTriggers": {
      "keywords": [
        "backend",
        "API",
        "controller",
        "service",
        "repository",
        "route",
        "endpoint",
        "Prisma",
        "database",
        "middleware"
      ],
      "intentPatterns": [
        "(create|add|implement|build).*?(controller|service|repository|API|route|endpoint)",
        "(refactor|update|modify).*?(backend|API|controller|service)",
        "how.*(controller|service|repository|middleware)",
        "(prisma|database).*(query|transaction|model)"
      ]
    },
    "fileTriggers": {
      "pathPatterns": [
        "**/src/controllers/**/*.ts",
        "**/src/services/**/*.ts",
        "**/src/repositories/**/*.ts",
        "**/src/routes/**/*.ts",
        "**/src/middleware/**/*.ts"
      ],
      "contentPatterns": [
        "extends BaseController",
        "router\\.",
        "export.*Controller",
        "prisma\\.",
        "@sentry"
      ]
    }
  }
}
```

**This skill activates when:**
- User mentions "controller", "service", "API", etc.
- User says "create a new controller"
- Editing files in controllers/services/repositories
- File contains `extends BaseController` or `prisma.`

---

### Real Example: frontend-dev-guidelines (Guardrail)

```json
{
  "frontend-dev-guidelines": {
    "type": "guardrail",
    "enforcement": "block",
    "priority": "critical",
    "promptTriggers": {
      "keywords": [
        "component",
        "React",
        "MUI",
        "Grid",
        "frontend",
        "UI",
        "DataGrid"
      ],
      "intentPatterns": [
        "(create|add|build).*component",
        "(use|implement).*Grid",
        "MUI.*component"
      ]
    },
    "fileTriggers": {
      "pathPatterns": [
        "frontend/src/**/*.tsx",
        "src/components/**/*.tsx",
        "src/features/**/*.tsx"
      ],
      "contentPatterns": [
        "from '@mui/material'",
        "<Grid\\s",
        "Grid2",
        "useSuspenseQuery"
      ]
    },
    "blockMessage": "⚠️ Frontend Development Guardrails Active\n\nThis skill prevents common MUI v6/v7 incompatibilities...",
    "skipConditions": {
      "fileMarkers": ["// @skip-frontend-validation"],
      "sessionTracking": true
    }
  }
}
```

**This skill blocks edits to:**
- `.tsx` files in frontend/
- Files with MUI imports
- Until skill is used in session

---

## Trigger Types Explained

### 1. Keywords (Simple Matching)

**What:** Case-insensitive substring matching

**Example:**
```json
"keywords": ["component", "React", "MUI"]
```

**Matches:**
- "Create a React component"
- "I need a new MUI component"
- "Update the Component file"

**Doesn't match:**
- "Create a new class" (no keywords present)

**Best for:** Explicit topic mentions

---

### 2. Intent Patterns (Action Detection)

**What:** Regex patterns to detect user's intent

**Example:**
```json
"intentPatterns": [
  "(create|add|build).*component",
  "(refactor|update).*controller"
]
```

**Matches:**
- "create a new component" → `(create).*component`
- "add component for users" → `(add).*component`
- "refactor the user controller" → `(refactor).*controller`

**Doesn't match:**
- "what is a component" (no action verb)

**Best for:** Detecting what user wants to DO

**Pattern tips:**
- Use `(verb1|verb2|verb3)` for alternatives
- Use `.*` to match anything between
- Use `?` to make parts optional

---

### 3. File Path Patterns (Location-Based)

**What:** Glob patterns matching file paths

**Example:**
```json
"pathPatterns": [
  "frontend/src/**/*.tsx",
  "**/controllers/**/*.ts"
]
```

**Matches:**
- `frontend/src/components/UserCard.tsx` ✓
- `backend/src/controllers/UserController.ts` ✓

**Doesn't match:**
- `frontend/src/utils/helpers.ts` (not .tsx)
- `backend/src/services/UserService.ts` (not in controllers/)

**Best for:** Context-aware activation based on file location

**Glob syntax:**
- `*` = any characters
- `**` = any directories
- `*.tsx` = any .tsx file
- `**/controllers/**/*.ts` = any .ts file under controllers/

---

### 4. Content Patterns (Technology Detection)

**What:** Regex patterns matching file contents

**Example:**
```json
"contentPatterns": [
  "from '@mui/material'",
  "extends BaseController",
  "prisma\\."
]
```

**Matches files containing:**
- `import { Button } from '@mui/material';`
- `export class UserController extends BaseController`
- `await prisma.user.findMany()`

**Best for:** Detecting specific technologies/frameworks

**Pattern tips:**
- Escape special regex characters: `\\.` for `.`
- Use `.*` for flexible matching
- Keep patterns specific to avoid false positives

---

### Priority Levels

```json
"priority": "critical" | "high" | "medium" | "low"
```

**Determines suggestion order:**
1. Critical (guardrails)
2. High (important domains)
3. Medium (nice-to-have)
4. Low (optional)

**Example:**
```
📚 RECOMMENDED SKILLS (by priority):

CRITICAL:
  → frontend-dev-guidelines (guardrail)

HIGH:
  → backend-dev-guidelines (domain)

MEDIUM:
  → skill-developer (domain)
```

---

## Hands-On Exploration

### Exercise 1: Explore a Single-File Skill

**Goal:** Understand simple skill structure

```bash
# Step 1: Read the skill
cat .claude/skills/route-tester/SKILL.md

# Step 2: Check line count
wc -l .claude/skills/route-tester/SKILL.md
# Expected: 388 lines (under 500 ✓)

# Step 3: Identify sections
# Look for:
# - When to Use
# - Examples
# - Testing patterns
```

**✅ Visual Checkpoint:** You should see a clear, focused skill under 500 lines

---

### Exercise 2: Explore a Modular Skill

**Goal:** Understand progressive disclosure

```bash
# Step 1: Read main skill file
cat .claude/skills/backend-dev-guidelines/SKILL.md

# Step 2: Check line count
wc -l .claude/skills/backend-dev-guidelines/SKILL.md
# Expected: 302 lines (under 500 ✓)

# Step 3: List resources
ls -lh .claude/skills/backend-dev-guidelines/resources/

# Step 4: Count total lines
find .claude/skills/backend-dev-guidelines -name "*.md" -exec wc -l {} + | tail -1
# Expected: 4,700+ lines total!

# Step 5: Read one resource
cat .claude/skills/backend-dev-guidelines/resources/routing-and-controllers.md | head -50
```

**✅ Visual Checkpoint:** Main file is compact, resources have deep dives

---

### Exercise 3: Examine skill-rules.json

**Goal:** Understand trigger configuration

```bash
# Step 1: Read entire config
cat .claude/skills/skill-rules.json

# Step 2: Extract one skill's config
cat .claude/skills/skill-rules.json | jq '.["frontend-dev-guidelines"]'

# Step 3: See keywords
cat .claude/skills/skill-rules.json | jq '.["frontend-dev-guidelines"].promptTriggers.keywords'

# Step 4: See file path patterns
cat .claude/skills/skill-rules.json | jq '.["frontend-dev-guidelines"].fileTriggers.pathPatterns'
```

**✅ Visual Checkpoint:** See complete trigger configuration for each skill

---

### Exercise 4: Test Keyword Triggers

**Goal:** Validate skill activation

```bash
# Create test prompts
echo "I need to create a React component with MUI Grid" > test-prompt-1.txt
echo "Add a new backend controller for users" > test-prompt-2.txt
echo "Fix a bug in the utility function" > test-prompt-3.txt

# Manual check:
# Prompt 1 should match: frontend-dev-guidelines
# Keywords: "React", "component", "MUI", "Grid"

# Prompt 2 should match: backend-dev-guidelines
# Keywords: "backend", "controller"

# Prompt 3 should match: none
# No matching keywords
```

**✅ Visual Checkpoint:** Understand which prompts trigger which skills

---

### Exercise 5: Compare Domain vs Guardrail

**Goal:** Understand enforcement differences

```bash
# Domain skill (suggest)
cat .claude/skills/skill-rules.json | jq '.["backend-dev-guidelines"] | {type, enforcement}'
# Output: {"type": "domain", "enforcement": "suggest"}

# Guardrail skill (block)
cat .claude/skills/skill-rules.json | jq '.["frontend-dev-guidelines"] | {type, enforcement, blockMessage}'
# Output: {"type": "guardrail", "enforcement": "block", "blockMessage": "..."}
```

**✅ Visual Checkpoint:** See the difference in enforcement levels

---

## Exercise Checklist

Complete these to master skills:

**Understanding Structure:**
- [ ] Read route-tester/SKILL.md (single-file example)
- [ ] Read backend-dev-guidelines/SKILL.md (modular example)
- [ ] Read one resource file from backend-dev-guidelines/resources/
- [ ] Compare line counts (main <500, resources can be larger)
- [ ] Identify navigation pattern in modular skills

**Understanding Configuration:**
- [ ] Read entire skill-rules.json
- [ ] Examine triggers for all 5 skills
- [ ] Identify keyword triggers for each skill
- [ ] Identify intent patterns for each skill
- [ ] Identify file path patterns for each skill
- [ ] Identify content patterns (if any)

**Understanding Trigger Types:**
- [ ] Find 3 keyword examples
- [ ] Find 3 intent pattern examples
- [ ] Find 3 file path pattern examples
- [ ] Find 3 content pattern examples

**Domain vs Guardrail:**
- [ ] Identify which skills are domain type
- [ ] Identify which skills are guardrail type
- [ ] Understand when to use each type
- [ ] Read a guardrail's blockMessage

**Progressive Disclosure:**
- [ ] Calculate total lines for a modular skill
- [ ] Understand why main file is kept under 500
- [ ] See how navigation guides to resources
- [ ] Read navigation section in a modular skill

---

## Key Takeaways

1. **Skills = Structured Domain Knowledge**
   - Reference manuals for specific topics
   - Can be simple (single file) or complex (modular)

2. **Two Types: Domain (suggest) and Guardrail (block)**
   - Domain: advisory guidance
   - Guardrail: prevent errors

3. **Progressive Disclosure Scales Infinitely**
   - Main file <500 lines
   - Resources can be 300-800 lines each
   - Load what you need when you need it

4. **Four Trigger Types Work Together**
   - Keywords: explicit mentions
   - Intent patterns: action detection
   - File paths: location-based
   - Content patterns: technology detection

5. **skill-rules.json Powers Auto-Activation**
   - Centralized configuration
   - Flexible pattern matching
   - Priority ordering

---

## Next Steps

Now that you understand skills:

1. **[Hooks Guide →](HOOKS_GUIDE.md)** - See how hooks activate skills
2. **[Testing Guide →](TESTING_GUIDE.md)** - Test skill activation
3. **[Extension Ideas →](EXTENSION_IDEAS.md)** - Add a 6th skill to showcase

---

**You're now a skills expert! Time to explore hooks.**
