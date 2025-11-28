# Hooks Guide

Deep dive into Claude Code hooks - the automation layer that enables skill auto-activation and workflow enhancement.

**Time to complete:** 30-45 minutes

---

## Table of Contents

1. [What Are Hooks?](#what-are-hooks)
2. [The 8 Hook Lifecycle Events](#the-8-hook-lifecycle-events)
3. [Essential vs Optional Hooks](#essential-vs-optional-hooks)
4. [TypeScript vs Shell Patterns](#typescript-vs-shell-patterns)
5. [Auto-Activation Deep Dive](#auto-activation-deep-dive)
6. [Testing Hooks](#testing-hooks)
7. [Hands-On Examples](#hands-on-examples)
8. [Exercise Checklist](#exercise-checklist)

---

## What Are Hooks?

**Hooks** are scripts that run at specific lifecycle events in Claude Code, providing deterministic control over Claude's behavior.

**Think of hooks as:**
- ⚡ Event listeners
- 🤖 Automation scripts
- 🛡️ Validation gatekeepers
- 📊 Context trackers

**Location:** `.claude/hooks/[hook-name].sh` or `.ts`

**Key insight:** Hooks are DETERMINISTIC (not LLM-based), so they run predictably every time.

---

## The 8 Hook Lifecycle Events

### 1. UserPromptSubmit
**When:** User submits a prompt (BEFORE Claude processes it)

**Use cases:**
- Skill auto-activation ⭐
- Prompt enhancement
- Context injection

**Input:** User's prompt, session ID, current directory

**Example:** `skill-activation-prompt.sh`

---

### 2. PreToolUse
**When:** BEFORE any tool executes (Edit, Write, Bash, etc.)

**Use cases:**
- Validation before file edits
- Guardrail enforcement
- Permission checks

**Input:** Tool name, parameters, file paths

**Exit codes:**
- `0` = Allow tool execution
- `2` = Block tool execution (send feedback to Claude)

**Example:** Guardrail enforcement (frontend-dev-guidelines)

---

### 3. PostToolUse
**When:** AFTER a tool completes successfully

**Use cases:**
- Track edited files ⭐
- Generate build commands
- Update context

**Input:** Tool name, parameters, results

**Example:** `post-tool-use-tracker.sh`

---

### 4. Stop
**When:** User clicks Stop or Claude finishes responding

**Use cases:**
- Run TypeScript checks
- Build validation
- Error reporting
- Reminder messages

**Input:** Session ID, edited files

**Examples:** `tsc-check.sh`, `stop-build-check-enhanced.sh`, `trigger-build-resolver.sh`

---

### 5. SessionStart
**When:** Session starts or resumes

**Use cases:**
- Welcome messages
- Project context loading
- Setup verification

**Input:** Session ID, project directory

---

### 6. SubagentStop
**When:** A subagent (Task tool) completes

**Use cases:**
- Log agent completion
- Aggregate agent results
- Trigger follow-up actions

**Input:** Agent name, results

---

### 7. PreCompaction
**When:** BEFORE context gets compacted (reset)

**Use cases:**
- Save important context
- Update dev docs
- Backup state

**Input:** Session ID, context size

---

### 8. UserMessageRequest
**When:** Claude requests input from user

**Use cases:**
- Enhance input prompts
- Add context to questions
- Suggest answers

**Input:** Claude's question

---

## Essential vs Optional Hooks

### Essential Hooks (Required for Auto-Activation)

#### 1. skill-activation-prompt (UserPromptSubmit)

**Files:**
- `.claude/hooks/skill-activation-prompt.sh` (wrapper)
- `.claude/hooks/skill-activation-prompt.ts` (logic)

**What it does:**
1. Receives user prompt
2. Loads `skill-rules.json`
3. Matches keywords and intent patterns
4. Outputs skill suggestions
5. Claude sees suggestions with prompt

**Configuration:** `.claude/settings.json`
```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "hooks": [{
        "type": "command",
        "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/skill-activation-prompt.sh"
      }]
    }]
  }
}
```

**No customization needed!** Works out of the box.

---

#### 2. post-tool-use-tracker (PostToolUse)

**File:** `.claude/hooks/post-tool-use-tracker.sh`

**What it does:**
1. Detects which files were edited
2. Identifies repository (frontend, backend, etc.)
3. Generates build & TypeScript commands
4. Stores in session cache
5. Stop hooks use this data

**Configuration:**
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|MultiEdit|Write",
      "hooks": [{
        "type": "command",
        "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/post-tool-use-tracker.sh"
      }]
    }]
  }
}
```

**No customization needed!** Auto-detects project structure.

---

### Optional Hooks (Project-Specific)

#### 3. tsc-check (Stop)

**File:** `.claude/hooks/tsc-check.sh`

**What it does:**
- Runs TypeScript compiler on edited files
- Reports compilation errors
- Configured for multi-service monorepo

**Customization needed:**
- Service directory detection (line ~28)
- TypeScript config paths

**Use if:** Multi-service TypeScript monorepo

**Skip if:** Single-service project

---

#### 4. stop-build-check-enhanced (Stop)

**File:** `.claude/hooks/stop-build-check-enhanced.sh`

**What it does:**
- Reads affected repos from cache
- Runs TSC checks on each
- Aggregates errors
- Recommends auto-error-resolver if ≥5 errors

**Customization:** Minimal (relies on post-tool-use-tracker)

---

#### 5. trigger-build-resolver (Stop)

**File:** `.claude/hooks/trigger-build-resolver.sh`

**What it does:**
- Auto-launches build-error-resolver agent
- On TypeScript compilation failure

**Depends on:** tsc-check working correctly

**Customization:** None (but tsc-check must work first)

---

#### 6. error-handling-reminder (Stop)

**Files:**
- `.claude/hooks/error-handling-reminder.sh` (wrapper)
- `.claude/hooks/error-handling-reminder.ts` (logic)

**What it does:**
- Analyzes edited files
- Categorizes (backend/frontend/database)
- Shows targeted reminders (Sentry, error boundaries)

**Customization:** Moderate (file category patterns)

---

## TypeScript vs Shell Patterns

### Hybrid Architecture

**Why both TypeScript and Shell?**

**TypeScript for:**
- ✅ JSON parsing/manipulation
- ✅ Complex pattern matching (regex)
- ✅ Type safety
- ✅ Easier to maintain complex logic

**Shell for:**
- ✅ Direct system integration (git, npm, tsc)
- ✅ File system operations
- ✅ Process execution
- ✅ Performance (no Node.js startup)

---

### Wrapper Pattern

**Shell wrapper → TypeScript logic:**

```bash
# .claude/hooks/skill-activation-prompt.sh

#!/usr/bin/env bash
export CLAUDE_PROJECT_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}"
npx tsx "$CLAUDE_PROJECT_DIR/.claude/hooks/skill-activation-prompt.ts"
```

**Flow:**
1. Shell script sets environment
2. Calls TypeScript via `npx tsx`
3. Pipes stdin → TypeScript → stdout
4. TypeScript handles JSON and logic

---

### Dependencies

**File:** `.claude/hooks/package.json`

```json
{
  "name": "claude-hooks",
  "type": "module",
  "dependencies": {
    "@types/node": "^20.11.0",
    "tsx": "^4.7.0",
    "typescript": "^5.3.3"
  }
}
```

**Install:**
```bash
cd .claude/hooks
npm install
```

**Minimal footprint** - no external runtime dependencies!

---

## Auto-Activation Deep Dive

### skill-activation-prompt.ts Logic

**Input (stdin):**
```json
{
  "type": "UserPromptSubmit",
  "prompt": "Create a React component",
  "session_id": "abc123",
  "cwd": "/path/to/project"
}
```

**Processing:**
1. Parse JSON input
2. Load `skill-rules.json`
3. For each skill:
   - Check keywords (case-insensitive substring)
   - Check intent patterns (regex)
   - Assign priority
4. Group matches by priority
5. Format output

**Output (stdout):**
```
📚 RECOMMENDED SKILLS:

HIGH:
  → frontend-dev-guidelines
    Triggered by: keywords [component, React]
```

**Claude sees this injected BEFORE the user's prompt!**

---

### Pattern Matching Examples

**Keywords matching:**
```typescript
const keywords = ["component", "React", "MUI"];
const prompt = "Create a React component with MUI Grid";

// Simple case-insensitive substring check
keywords.filter(kw => prompt.toLowerCase().includes(kw.toLowerCase()));
// Result: ["component", "React", "MUI"] - all match!
```

**Intent pattern matching:**
```typescript
const patterns = [
  "(create|add|build).*component",
  "(refactor|update).*controller"
];
const prompt = "create a new component for users";

// Regex test
patterns.some(p => new RegExp(p, 'i').test(prompt));
// Result: true - matches "(create).*component"
```

---

### Session Tracking

**Why:** Prevent nagging after skill is used once

**State file:**
```
.claude/hooks/state/skills-used-{session_id}.json
```

**Content:**
```json
{
  "frontend-dev-guidelines": true,
  "backend-dev-guidelines": false
}
```

**Logic:**
```typescript
if (sessionState[skillName]) {
  // Skill already used this session - skip suggestion
  continue;
}
```

---

## Testing Hooks

### Test with Mock JSON

**Create mock UserPromptSubmit payload:**
```bash
cat > mock-prompt.json <<'EOF'
{
  "type": "UserPromptSubmit",
  "prompt": "Create a new backend controller for users",
  "session_id": "test-session-123",
  "cwd": "/Users/you/project"
}
EOF
```

**Test the hook:**
```bash
export CLAUDE_PROJECT_DIR=$(pwd)
cat mock-prompt.json | .claude/hooks/skill-activation-prompt.sh
```

**Expected output:**
```
📚 RECOMMENDED SKILLS:

HIGH:
  → backend-dev-guidelines
    Triggered by: keywords [backend, controller]
```

**✅ Visual Checkpoint:** Hook outputs skill suggestion

---

### Test PostToolUse Hook

**Create mock Edit payload:**
```bash
cat > mock-edit.json <<'EOF'
{
  "type": "PostToolUse",
  "tool": "Edit",
  "file_path": "/path/to/backend/src/controllers/UserController.ts",
  "session_id": "test-session-123"
}
EOF
```

**Test the hook:**
```bash
cat mock-edit.json | .claude/hooks/post-tool-use-tracker.sh
```

**Check cache created:**
```bash
ls -la .claude/tsc-cache/test-session-123/
# Should see edited-files.log and build commands
```

**✅ Visual Checkpoint:** Cache directory created with tracked files

---

## Hands-On Examples

### Example 1: Read Hook Implementation

```bash
# Read the TypeScript auto-activation logic
cat .claude/hooks/skill-activation-prompt.ts

# Key sections to find:
# 1. JSON input parsing
# 2. skill-rules.json loading
# 3. Keyword matching logic
# 4. Intent pattern matching logic
# 5. Priority grouping
# 6. Output formatting
```

**✅ Visual Checkpoint:** Understand the complete flow

---

### Example 2: Trace Hook Execution

```bash
# Add debug logging
cat .claude/hooks/skill-activation-prompt.sh

# See how it:
# 1. Sets CLAUDE_PROJECT_DIR
# 2. Calls npx tsx
# 3. Passes stdin through
```

**✅ Visual Checkpoint:** Understand wrapper pattern

---

### Example 3: Test Multiple Prompts

```bash
# Create test prompts
echo "Create a React component" | \
  jq -R '{type: "UserPromptSubmit", prompt: ., session_id: "test", cwd: "."}' | \
  .claude/hooks/skill-activation-prompt.sh

echo "Add a backend API route" | \
  jq -R '{type: "UserPromptSubmit", prompt: ., session_id: "test", cwd: "."}' | \
  .claude/hooks/skill-activation-prompt.sh

echo "Fix a utility function bug" | \
  jq -R '{type: "UserPromptSubmit", prompt: ., session_id: "test", cwd: "."}' | \
  .claude/hooks/skill-activation-prompt.sh
```

**Expected:**
- Prompt 1: Matches frontend-dev-guidelines
- Prompt 2: Matches backend-dev-guidelines
- Prompt 3: No matches (no relevant keywords)

**✅ Visual Checkpoint:** See different skills activate for different prompts

---

### Example 4: Check Hook Configuration

```bash
# Read settings.json
cat .claude/settings.json | jq '.hooks'

# See which hooks are registered for which events
```

**✅ Visual Checkpoint:** Understand hook registration

---

## Exercise Checklist

**Understanding Hook Types:**
- [ ] List all 8 lifecycle events
- [ ] Understand when each event fires
- [ ] Identify use cases for each event
- [ ] Know which hooks are essential vs optional

**Essential Hooks:**
- [ ] Read skill-activation-prompt.sh
- [ ] Read skill-activation-prompt.ts
- [ ] Understand the wrapper pattern
- [ ] Read post-tool-use-tracker.sh
- [ ] Understand file tracking logic

**Testing Hooks:**
- [ ] Create mock UserPromptSubmit JSON
- [ ] Test skill-activation-prompt hook
- [ ] Verify skill suggestion output
- [ ] Create mock PostToolUse JSON
- [ ] Test post-tool-use-tracker hook
- [ ] Verify cache directory created

**Auto-Activation Flow:**
- [ ] Trace complete flow from prompt → suggestion
- [ ] Understand keyword matching
- [ ] Understand intent pattern matching
- [ ] Understand priority ordering
- [ ] Understand session tracking

**Configuration:**
- [ ] Read .claude/settings.json hooks section
- [ ] Understand hook registration
- [ ] Identify matcher patterns
- [ ] Know how to add new hooks

---

## Key Takeaways

1. **Hooks = Deterministic Automation**
   - Predictable behavior (not LLM-based)
   - Run at specific lifecycle events
   - Enable workflow enhancement

2. **8 Lifecycle Events Cover Full Workflow**
   - Before (UserPromptSubmit, PreToolUse, PreCompaction)
   - During (PostToolUse)
   - After (Stop, SubagentStop, SessionStart, UserMessageRequest)

3. **2 Essential Hooks Enable Auto-Activation**
   - skill-activation-prompt (suggests skills)
   - post-tool-use-tracker (tracks context)

4. **Hybrid TypeScript + Shell = Best of Both**
   - TypeScript for logic and JSON
   - Shell for system integration
   - Wrapper pattern connects them

5. **Testing with Mock JSON = Easy Validation**
   - Create test payloads
   - Pipe to hook scripts
   - Verify output

---

## Next Steps

Now that you understand hooks:

1. **[Agents Guide →](AGENTS_GUIDE.md)** - Complex task automation
2. **[Testing Guide →](TESTING_GUIDE.md)** - Test hooks thoroughly
3. **[Extension Ideas →](EXTENSION_IDEAS.md)** - Add a 7th hook to showcase

---

**You're now a hooks expert! Time to explore agents.**
