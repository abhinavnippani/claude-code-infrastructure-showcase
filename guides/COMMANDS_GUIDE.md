# Commands & Dev Docs Guide

Deep dive into slash commands and the dev docs pattern for context preservation.

**Time to complete:** 20-30 minutes

---

## Table of Contents

1. [What Are Slash Commands?](#what-are-slash-commands)
2. [Command Structure](#command-structure)
3. [The 3 Commands Explained](#the-3-commands-explained)
4. [Dev Docs Pattern Deep Dive](#dev-docs-pattern-deep-dive)
5. [Workflow with Dev Docs](#workflow-with-dev-docs)
6. [Hands-On Examples](#hands-on-examples)
7. [Exercise Checklist](#exercise-checklist)

---

## What Are Slash Commands?

**Slash Commands** are shortcuts that expand to full prompts when you type them in Claude.

**Think of them as:**
- ⚡ Prompt templates
- 🎯 Workflow shortcuts
- 📝 Task automators
- 🔄 Repeatable patterns

**Location:** `.claude/commands/[command-name].md`

**Usage:** Type `/command-name` in Claude

---

## Command Structure

### Basic Format

```markdown
---
description: What this command does
argument-hint: Optional hint about arguments
allowed-tools: Bash(*), Read, Grep  # optional
model: sonnet  # optional
---

[Prompt template that expands when command is invoked]

$ARGUMENTS is replaced with what user types after command
```

**Two parts:**
1. **YAML frontmatter** (metadata)
2. **Prompt template** (what expands)

---

### YAML Frontmatter Fields

**Required:**
- `description` - Short description of what command does

**Optional:**
- `argument-hint` - Help text shown to user
- `allowed-tools` - Restrict which tools can be used
- `model` - Override model for this command

---

### Example Command File

```markdown
---
description: Analyze test coverage
argument-hint: Optional path to specific directory
model: sonnet
---

You are a Test Coverage Analyst. Analyze test coverage for: $ARGUMENTS

## Your Task:
1. Find all test files
2. Identify untested code
3. Calculate coverage percentage
4. Generate coverage report

## Output Format:
Provide a markdown report with:
- Overall coverage percentage
- Files with low coverage
- Recommendations for improvement
```

**When user types:** `/test-coverage src/`
**Expands to:** Full prompt with `$ARGUMENTS` = `src/`

---

## The 3 Commands Explained

### 1. /dev-docs

**Purpose:** Create comprehensive strategic plan with dev docs structure

**Usage:**
```
/dev-docs implement user authentication
```

**What it does:**
1. Analyzes the request
2. Examines relevant codebase files
3. Creates strategic plan
4. Generates three files in `dev/active/[task-name]/`:
   - `[task-name]-plan.md` - Comprehensive plan
   - `[task-name]-context.md` - Key files & decisions
   - `[task-name]-tasks.md` - Checklist format

**YAML frontmatter:**
```yaml
description: Create a comprehensive strategic plan with structured task breakdown
argument-hint: Describe what you need planned (e.g., "refactor authentication system", "implement microservices")
```

**Best for:**
- Complex multi-session tasks
- Features with many moving parts
- Tasks requiring careful planning
- Anything that might span context resets

**Example output structure:**
```
dev/active/implement-user-authentication/
├── implement-user-authentication-plan.md
├── implement-user-authentication-context.md
└── implement-user-authentication-tasks.md
```

---

### 2. /dev-docs-update

**Purpose:** Update dev docs before context reset

**Usage:**
```
/dev-docs-update
```

**Optional:** Can specify which context/tasks to focus on

**What it does:**
1. Finds active dev docs in `dev/active/`
2. Updates SESSION PROGRESS in context files
3. Marks completed tasks in tasks files
4. Captures current state
5. Prepares for context reset

**YAML frontmatter:**
```yaml
description: Update dev documentation before context compaction
argument-hint: Optional - specific context or tasks to focus on (leave empty for comprehensive update)
```

**When to use:**
- Approaching context limits
- Ending a work session
- Before taking a break
- Significant milestone completed

**Updates:**
- `[task]-context.md` → SESSION PROGRESS section
- `[task]-tasks.md` → Check off completed items
- Both → "Last Updated" timestamp

---

### 3. /route-research-for-testing

**Purpose:** Map edited routes and launch testing agent

**Usage:**
```
/route-research-for-testing /api/extra/path
```

**What it does:**
1. Reads auto-generated `edited-files.log`
2. Combines with user-specified routes
3. Extracts route patterns from edited files
4. Launches auth-route-tester agent

**YAML frontmatter:**
```yaml
description: Map edited routes & launch tests
argument-hint: "[/extra/path …]"
allowed-tools: Bash(cat:*), Bash(awk:*), Bash(grep:*), Bash(sort:*), Bash(xargs:*), Bash(sed:*)
model: sonnet
```

**Best for:**
- After implementing/modifying routes
- Testing authenticated endpoints
- Verifying route functionality

**Workflow:**
1. Edit route files
2. PostToolUse hook tracks them
3. Run `/route-research-for-testing`
4. Agent tests all affected routes

---

## Dev Docs Pattern Deep Dive

### The Problem

**Context resets lose everything:**
- ❌ What you were working on
- ❌ Implementation decisions
- ❌ Key files and their purposes
- ❌ Task progress
- ❌ Technical constraints discovered

**After reset:** Claude starts from scratch

---

### The Solution: Three-File Structure

```
dev/active/[task-name]/
├── [task-name]-plan.md      # Strategic plan
├── [task-name]-context.md   # Key decisions & progress
└── [task-name]-tasks.md     # Checklist format
```

**These files survive context resets!**

---

### File 1: [task]-plan.md

**Purpose:** Comprehensive strategic plan

**Contains:**
- Executive summary
- Current state analysis
- Proposed future state
- Implementation phases
- Detailed tasks with acceptance criteria
- Risk assessment
- Success metrics
- Timeline estimates

**When to create:** Start of complex task
**When to update:** Scope changes or new phases discovered

**Example structure:**
```markdown
# Feature Name - Implementation Plan

Last Updated: 2025-01-27

## Executive Summary
What we're building and why...

## Current State
Where we are now...

## Proposed Future State
Where we want to be...

## Implementation Phases

### Phase 1: Infrastructure (2 hours)
- Task 1.1: Set up database schema
  - **Acceptance:** Schema compiles, relationships correct
- Task 1.2: Create service structure
  - **Acceptance:** All directories created, builds successfully

### Phase 2: Core Functionality (3 hours)
...
```

---

### File 2: [task]-context.md

**Purpose:** Quick resume information

**Contains:**
- **SESSION PROGRESS** section (CRITICAL!)
- Key files and their purposes
- Important decisions made
- Technical constraints discovered
- Links to related files
- Quick resume instructions

**When to create:** Start of task
**When to update:** **FREQUENTLY** - After major decisions, completions, discoveries

**Example structure:**
```markdown
# Feature Name - Context

Last Updated: 2025-01-27

## SESSION PROGRESS

### ✅ COMPLETED
- Database schema created (User, Post, Comment models)
- PostController implemented with BaseController pattern
- Sentry integration working
- Unit tests written and passing

### 🟡 IN PROGRESS
- Creating PostService with business logic
- File: src/services/PostService.ts
- Next: Add caching layer

### ⚠️ BLOCKERS
- Need to decide on caching strategy (Redis vs in-memory)
- Waiting for API keys for email service

## Key Files

**src/controllers/PostController.ts**
- Extends BaseController
- Handles HTTP requests for posts
- Delegates to PostService
- Fully implemented and tested

**src/services/PostService.ts** (IN PROGRESS)
- Business logic for post operations
- Next: Add caching
- Then: Add email notifications

## Important Decisions

### Decision 1: Use Zod for Validation
- Rationale: Type-safe, good DX
- Alternative considered: Joi
- Chosen because: Better TypeScript integration

### Decision 2: Store Images in S3
- Rationale: Scalability, CDN integration
- Alternative considered: Local filesystem
- Chosen because: Production requirements

## Technical Constraints

- Must support legacy API v1 endpoints (deprecate in Q3)
- Email rate limit: 100/hour
- S3 bucket policy: images must be <5MB

## Quick Resume

To continue:
1. Read this file for current state
2. Continue PostService implementation
3. Add caching layer (decision needed)
4. See tasks.md for remaining work
```

**CRITICAL:** Update SESSION PROGRESS every time significant work is done!

---

### File 3: [task]-tasks.md

**Purpose:** Trackable checklist

**Contains:**
- Phases broken down by logical sections
- Tasks in checkbox format `[ ]`
- Status indicators (✅/🟡/⏳)
- Acceptance criteria
- Quick reference to progress

**When to create:** Start of task
**When to update:** After completing each task or discovering new tasks

**Example structure:**
```markdown
# Feature Name - Task Checklist

Last Updated: 2025-01-27

## Phase 1: Setup ✅ COMPLETE

- [x] Create database schema
  - Acceptance: Schema compiles, migrations run
- [x] Set up controllers directory structure
  - Acceptance: All directories created
- [x] Configure Sentry
  - Acceptance: Errors captured in dashboard

## Phase 2: Implementation 🟡 IN PROGRESS

- [x] Create PostController
  - Acceptance: All endpoints working
- [x] Write PostController tests
  - Acceptance: 100% coverage, all pass
- [ ] Create PostService (IN PROGRESS)
  - Acceptance: Business logic complete, tested
- [ ] Create PostRepository
  - Acceptance: Database queries working
- [ ] Add Zod validation
  - Acceptance: All inputs validated

## Phase 3: Testing ⏳ NOT STARTED

- [ ] Integration tests for create flow
- [ ] Integration tests for update flow
- [ ] Integration tests for delete flow
- [ ] Manual API testing with Postman
- [ ] Load testing (if needed)

## Phase 4: Documentation ⏳ NOT STARTED

- [ ] API documentation
- [ ] Update README
- [ ] Add inline comments for complex logic
```

---

## Workflow with Dev Docs

### Starting a New Task

**Step 1: Use /dev-docs command**
```
/dev-docs implement user authentication
```

**Step 2: Claude creates structure**
1. Analyzes requirements
2. Examines codebase
3. Creates comprehensive plan
4. Generates all three files

**Step 3: Review and adjust**
- Check if plan makes sense
- Add any missing considerations
- Adjust timeline estimates
- Customize for your context

---

### During Implementation

**Best practices:**

1. **Refer to plan.md** for overall strategy
2. **Update context.md FREQUENTLY:**
   - After each major milestone
   - When making important decisions
   - When discovering constraints
   - When completing significant work
3. **Check off tasks.md** as you complete them
4. **Add new tasks** when you discover them

**Example update workflow:**
```
1. Complete PostController implementation
2. Immediately update context.md:
   - Move to ✅ COMPLETED section
   - Note any decisions made
   - Document any issues encountered
3. Check off in tasks.md
4. Continue with next task
```

---

### Before Context Reset

**Step 1: Use /dev-docs-update**
```
/dev-docs-update
```

**Step 2: Claude updates files**
- SESSION PROGRESS in context.md
- Completed tasks in tasks.md
- Last Updated timestamps
- Current state captured

**Step 3: Context can now reset safely**
- All progress documented
- Decisions recorded
- Next steps clear

---

### After Context Reset

**Step 1: Claude reads all three files**
```
Automatically loads:
- plan.md (understands strategy)
- context.md (sees current state)
- tasks.md (knows what's done/pending)
```

**Step 2: Resumes exactly where you left off**
- No need to explain what you were doing
- All context preserved
- Can continue immediately

**Time saved:** Hours per context reset!

---

## Hands-On Examples

### Example 1: Examine a Command File

```bash
# Read the dev-docs command
cat .claude/commands/dev-docs.md

# Key parts to identify:
# 1. YAML frontmatter
# 2. Description and argument-hint
# 3. Prompt template
# 4. $ARGUMENTS variable
# 5. Instructions for creating three files
```

**✅ Visual Checkpoint:** See complete command structure

---

### Example 2: Explore Real Dev Docs

```bash
# See the real dev docs used to build this showcase!
ls -la dev/active/public-infrastructure-repo/

# Read the files:
cat dev/active/public-infrastructure-repo/public-infrastructure-repo-plan.md | head -100
cat dev/active/public-infrastructure-repo/public-infrastructure-repo-context.md | head -50
cat dev/active/public-infrastructure-repo/public-infrastructure-repo-tasks.md | head -50
```

**✅ Visual Checkpoint:** See production dev docs in action

---

### Example 3: Test Command Expansion (Conceptual)

**In Claude:**
```
User types: /dev-docs add real-time notifications

Claude sees expanded prompt:
"You are an elite strategic planning specialist. Create a comprehensive, actionable plan for: add real-time notifications
...
[full prompt template]
..."
```

---

### Example 4: Trace Dev Docs Workflow

**Complete scenario:**

1. **Start:** `/dev-docs implement caching`
   - Creates dev/active/implement-caching/
   - Three files generated

2. **Work:** Implement caching layer
   - Update context.md after each step
   - Check off tasks in tasks.md
   - Reference plan.md for strategy

3. **Approaching limit:** `/dev-docs-update`
   - SESSION PROGRESS updated
   - Completed tasks marked
   - State captured

4. **Context resets**

5. **Resume:** Claude reads three files
   - Understands full context
   - Continues exactly where left off

---

## Exercise Checklist

**Understanding Commands:**
- [ ] List all 3 slash commands
- [ ] Understand purpose of each
- [ ] Know when to use each
- [ ] Read all 3 command files

**Command Structure:**
- [ ] Identify YAML frontmatter in commands
- [ ] See $ARGUMENTS variable usage
- [ ] Understand allowed-tools restriction
- [ ] Know optional vs required fields

**Dev Docs Pattern:**
- [ ] Understand the three-file structure
- [ ] Know purpose of each file
- [ ] Read dev/README.md
- [ ] Examine real dev docs example
- [ ] Understand when to use dev docs

**Three-File Deep Dive:**
- [ ] Read a complete plan.md file
- [ ] Read a complete context.md file
- [ ] Read a complete tasks.md file
- [ ] Understand SESSION PROGRESS section
- [ ] See how files work together

**Workflow:**
- [ ] Understand /dev-docs workflow
- [ ] Understand /dev-docs-update workflow
- [ ] Know when to update each file
- [ ] Understand context reset recovery

---

## Key Takeaways

1. **Slash Commands = Prompt Templates**
   - Quick shortcuts for common tasks
   - Expand to full prompts
   - Can restrict tools and override model

2. **Dev Docs = Context Preservation**
   - Three-file methodology
   - Survives context resets
   - Enables seamless resumption

3. **Three Files Serve Different Purposes**
   - plan.md: Strategic roadmap
   - context.md: Current state (update frequently!)
   - tasks.md: Progress tracking

4. **SESSION PROGRESS is Critical**
   - Update after every milestone
   - Shows ✅ COMPLETED, 🟡 IN PROGRESS, ⚠️ BLOCKERS
   - First thing to read after context reset

5. **/dev-docs-update Before Resets**
   - Captures current state
   - Prevents information loss
   - Enables perfect resumption

---

## Next Steps

Now that you understand commands and dev docs:

1. **[Testing Guide →](TESTING_GUIDE.md)** - Test all components
2. **[Extension Ideas →](EXTENSION_IDEAS.md)** - Add a 4th command to showcase

---

**You're now a commands & dev docs expert! Time to learn testing.**
