# Testing Guide

Comprehensive guide to testing and validating all component types in the showcase repository.

**Time to complete:** 45-60 minutes

---

## Table of Contents

1. [Why Testing Matters](#why-testing-matters)
2. [Testing Skills](#testing-skills)
3. [Testing Hooks](#testing-hooks)
4. [Testing Agents](#testing-agents)
5. [Testing Commands](#testing-commands)
6. [Creating Mock Data](#creating-mock-data)
7. [Validation Scripts](#validation-scripts)
8. [Complete Testing Checklist](#complete-testing-checklist)

---

## Why Testing Matters

**Testing ensures:**
- ✅ Components work as intended
- ✅ Triggers activate correctly
- ✅ Hooks process input properly
- ✅ Agents complete tasks successfully
- ✅ No regressions when updating

**This guide teaches you:**
- How to test each component type
- How to create mock data
- How to write validation scripts
- How to verify showcase integrity

---

## Testing Skills

### Test 1: Manual Trigger Testing

**Goal:** Verify skill activation with different prompts

**Create test prompts:**
```bash
# Test prompts file
cat > test-prompts.txt <<'EOF'
Create a React component with MUI Grid
Add a new backend controller for users
Implement Sentry error tracking
Fix a utility function bug
Create a database migration with Prisma
EOF
```

**Expected matches:**
- Prompt 1 → `frontend-dev-guidelines` (keywords: component, React, MUI, Grid)
- Prompt 2 → `backend-dev-guidelines` (keywords: backend, controller)
- Prompt 3 → `error-tracking` (keywords: Sentry, error, tracking)
- Prompt 4 → None (no relevant keywords)
- Prompt 5 → `backend-dev-guidelines` (keywords: database, Prisma)

**✅ Visual Checkpoint:** Understand which prompts trigger which skills

---

### Test 2: Keyword Matching Validation

**Goal:** Test keyword triggers from skill-rules.json

**Test script:**
```bash
#!/bin/bash
# test-keyword-matching.sh

# Function to test keyword matching
test_keywords() {
  local skill=$1
  local prompt=$2

  # Extract keywords for this skill
  keywords=$(cat .claude/skills/skill-rules.json | \
    jq -r ".\"$skill\".promptTriggers.keywords[]")

  # Check if prompt contains any keyword
  echo "Testing: $prompt"
  echo "Skill: $skill"

  for keyword in $keywords; do
    if echo "$prompt" | grep -iq "$keyword"; then
      echo "  ✓ Matched keyword: $keyword"
    fi
  done
  echo ""
}

# Test examples
test_keywords "frontend-dev-guidelines" "Create a React component"
test_keywords "backend-dev-guidelines" "Add a controller for users"
test_keywords "error-tracking" "Implement Sentry error tracking"
```

**Run:**
```bash
chmod +x test-keyword-matching.sh
./test-keyword-matching.sh
```

**✅ Visual Checkpoint:** See which keywords match in test prompts

---

### Test 3: Intent Pattern Validation

**Goal:** Test regex intent patterns

**Test script:**
```bash
#!/bin/bash
# test-intent-patterns.sh

# Extract intent patterns for a skill
skill="backend-dev-guidelines"
patterns=$(cat .claude/skills/skill-rules.json | \
  jq -r ".\"$skill\".promptTriggers.intentPatterns[]")

# Test prompts
prompts=(
  "create a new controller"
  "add a service for users"
  "refactor the backend API"
  "fix a bug in the database"
)

echo "Testing intent patterns for: $skill"
echo "Patterns:"
echo "$patterns"
echo ""

for prompt in "${prompts[@]}"; do
  echo "Prompt: $prompt"

  # Test each pattern (simplified - use proper regex tool)
  if echo "$prompt" | grep -Eiq "(create|add|implement).*?(controller|service|API)"; then
    echo "  ✓ Matches action pattern"
  fi

  if echo "$prompt" | grep -Eiq "(refactor|update).*?(backend|API|controller)"; then
    echo "  ✓ Matches refactor pattern"
  fi
  echo ""
done
```

**✅ Visual Checkpoint:** See intent patterns matching user actions

---

### Test 4: File Path Trigger Testing

**Goal:** Verify file path patterns work

**Test:**
```bash
# Create test files in trigger paths
mkdir -p test-frontend/src/components
mkdir -p test-backend/src/controllers

touch test-frontend/src/components/TestComponent.tsx
touch test-backend/src/controllers/UserController.ts

# Check if paths match patterns
skill="frontend-dev-guidelines"
path_pattern="frontend/src/**/*.tsx"

echo "Skill: $skill"
echo "Pattern: $path_pattern"
echo "Test file: test-frontend/src/components/TestComponent.tsx"

# Manual check - would trigger if edited in Claude
if [[ "test-frontend/src/components/TestComponent.tsx" == *"tsx"* ]]; then
  echo "✓ Would trigger $skill"
fi
```

**In Claude:**
- Edit `test-frontend/src/components/TestComponent.tsx`
- frontend-dev-guidelines should suggest/block

**✅ Visual Checkpoint:** File path patterns work correctly

---

### Test 5: Content Pattern Testing

**Goal:** Verify content-based triggers

**Test:**
```bash
# Create files with specific content
cat > test-file-mui.tsx <<'EOF'
import { Button, Grid } from '@mui/material';

export const MyComponent = () => {
  return <Grid size={{ xs: 12 }}>Content</Grid>;
};
EOF

cat > test-file-sentry.ts <<'EOF'
import * as Sentry from '@sentry/node';

Sentry.captureException(error);
EOF

cat > test-file-prisma.ts <<'EOF'
import { prisma } from './db';

await prisma.user.findMany();
EOF

# Check content patterns
echo "File with MUI imports:"
grep -n "from '@mui/material'" test-file-mui.tsx
echo "→ Should trigger frontend-dev-guidelines"
echo ""

echo "File with Sentry:"
grep -n "Sentry\." test-file-sentry.ts
echo "→ Should trigger error-tracking"
echo ""

echo "File with Prisma:"
grep -n "prisma\." test-file-prisma.ts
echo "→ Should trigger backend-dev-guidelines"
```

**✅ Visual Checkpoint:** Content patterns detect technology usage

---

## Testing Hooks

### Test 1: UserPromptSubmit Hook with Mock Data

**Goal:** Test skill-activation-prompt hook

**Create mock input:**
```bash
cat > mock-prompt.json <<'EOF'
{
  "type": "UserPromptSubmit",
  "prompt": "Create a React component with MUI Grid for displaying user cards",
  "session_id": "test-session-001",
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

CRITICAL:
  → frontend-dev-guidelines
    Triggered by: keywords [component, React, MUI, Grid]
```

**✅ Visual Checkpoint:** Hook outputs skill suggestions correctly

---

### Test 2: PostToolUse Hook with Mock Data

**Goal:** Test file tracking

**Create mock Edit payload:**
```bash
cat > mock-edit.json <<'EOF'
{
  "type": "PostToolUse",
  "tool": "Edit",
  "file_path": "/Users/you/project/backend/src/controllers/UserController.ts",
  "session_id": "test-session-002",
  "old_string": "oldCode",
  "new_string": "newCode"
}
EOF
```

**Test the hook:**
```bash
cat mock-edit.json | .claude/hooks/post-tool-use-tracker.sh
```

**Verify cache created:**
```bash
ls -la .claude/tsc-cache/test-session-002/

# Should see:
# - edited-files.log
# - build-commands.sh
# - tsc-commands.txt
```

**Check contents:**
```bash
cat .claude/tsc-cache/test-session-002/edited-files.log
# Should contain: backend/src/controllers/UserController.ts

cat .claude/tsc-cache/test-session-002/build-commands.sh
# Should contain: npm run build (or similar)
```

**✅ Visual Checkpoint:** Hook tracks files and generates commands

---

### Test 3: Stop Hook Testing

**Goal:** Test tsc-check hook

**Setup:**
```bash
# Create a TypeScript file with errors
mkdir -p test-backend/src
cat > test-backend/src/test-errors.ts <<'EOF'
export const testFunction = (name: string) {
  const result: number = name; // Type error!
  return result;
};

export const anotherError = () => {
  const x: string = 123; // Type error!
};
EOF
```

**Mock Stop event:**
```bash
cat > mock-stop.json <<'EOF'
{
  "type": "Stop",
  "session_id": "test-session-003"
}
EOF
```

**Test (if tsc configured):**
```bash
# This would run TypeScript compiler
cat mock-stop.json | .claude/hooks/tsc-check.sh
```

**Expected:** Reports TypeScript errors found

**✅ Visual Checkpoint:** Stop hook validates code

---

### Test 4: Hook Exit Codes

**Goal:** Understand exit code behavior

**Test different exit codes:**
```bash
# Create test hook
cat > test-hook-exit-codes.sh <<'EOF'
#!/bin/bash

case $1 in
  0)
    echo "Success - non-blocking"
    exit 0
    ;;
  2)
    echo "Feedback for Claude"
    exit 2
    ;;
  *)
    echo "Unknown"
    exit 1
    ;;
esac
EOF

chmod +x test-hook-exit-codes.sh

# Test exit codes
./test-hook-exit-codes.sh 0
echo "Exit code: $?"  # 0

./test-hook-exit-codes.sh 2
echo "Exit code: $?"  # 2
```

**Exit code meanings:**
- `0` = Success, continue
- `2` = Send output to Claude (for feedback)
- Other = Error

**✅ Visual Checkpoint:** Understand hook exit codes

---

## Testing Agents

### Test 1: Agent Invocation (Conceptual)

**Goal:** Understand agent invocation flow

**In Claude, you would test:**
```
User: "Use the plan-reviewer agent to review this plan"

Claude invokes Task tool:
{
  "subagent_type": "plan-reviewer",
  "prompt": "Review the plan in test-plan.md"
}

Agent executes:
1. Reads test-plan.md
2. Analyzes for issues
3. Returns review

Claude receives agent output and shows user
```

**Note:** Agents run within Claude, not standalone

---

### Test 2: Agent Output Validation

**Goal:** Create test plan and validate agent review

**Create test plan:**
```bash
mkdir -p test-plans
cat > test-plans/sample-plan.md <<'EOF'
# Sample Authentication Plan

## Phase 1: Setup
- Install passport.js
- Configure JWT

## Phase 2: Implementation
- Create login endpoint
- Create registration endpoint

## Issues (intentional for testing):
- Missing error handling
- No rate limiting mentioned
- No password hashing strategy
- Missing session management
EOF
```

**Test in Claude:**
```
Use the plan-reviewer agent to review test-plans/sample-plan.md
```

**Expected agent response:**
- Identifies missing error handling
- Notes lack of rate limiting
- Questions password strategy
- Suggests session management approach

**✅ Visual Checkpoint:** Agent identifies issues correctly

---

### Test 3: Agent YAML Validation

**Goal:** Verify all agents have valid YAML

**Validation script:**
```bash
#!/bin/bash
# validate-agent-yaml.sh

echo "Validating agent YAML frontmatter..."

for agent in .claude/agents/*.md; do
  echo "Checking: $(basename $agent)"

  # Extract YAML frontmatter
  yaml=$(sed -n '/^---$/,/^---$/p' "$agent" | sed '1d;$d')

  # Check required fields
  if ! echo "$yaml" | grep -q "name:"; then
    echo "  ✗ Missing 'name' field"
  else
    echo "  ✓ Has 'name'"
  fi

  if ! echo "$yaml" | grep -q "description:"; then
    echo "  ✗ Missing 'description' field"
  else
    echo "  ✓ Has 'description'"
  fi

  if ! echo "$yaml" | grep -q "model:"; then
    echo "  ✗ Missing 'model' field"
  else
    model=$(echo "$yaml" | grep "model:" | cut -d: -f2 | tr -d ' ')
    echo "  ✓ Model: $model"
  fi

  echo ""
done
```

**Run:**
```bash
chmod +x validate-agent-yaml.sh
./validate-agent-yaml.sh
```

**✅ Visual Checkpoint:** All agents have valid YAML

---

## Testing Commands

### Test 1: Command Expansion (Conceptual)

**Goal:** Understand how commands expand

**In Claude:**
```
User types: /dev-docs implement caching

Expands to:
"You are an elite strategic planning specialist. Create a comprehensive, actionable plan for: implement caching

[... full command template ...]"
```

**Test manually:**
```bash
# Read command file
cat .claude/commands/dev-docs.md

# Find $ARGUMENTS variable
grep -n "ARGUMENTS" .claude/commands/dev-docs.md

# Understand substitution
# $ARGUMENTS = "implement caching"
```

**✅ Visual Checkpoint:** Understand command expansion

---

### Test 2: Command Output Validation

**Goal:** Verify /dev-docs creates correct structure

**Test in Claude:**
```
/dev-docs test-feature-implementation
```

**Expected output:**
```
dev/active/test-feature-implementation/
├── test-feature-implementation-plan.md
├── test-feature-implementation-context.md
└── test-feature-implementation-tasks.md
```

**Validate:**
```bash
ls -la dev/active/test-feature-implementation/

# Check each file exists
test -f dev/active/test-feature-implementation/test-feature-implementation-plan.md && echo "✓ plan.md exists"
test -f dev/active/test-feature-implementation/test-feature-implementation-context.md && echo "✓ context.md exists"
test -f dev/active/test-feature-implementation/test-feature-implementation-tasks.md && echo "✓ tasks.md exists"

# Check they have content
wc -l dev/active/test-feature-implementation/*.md
```

**✅ Visual Checkpoint:** Command creates complete structure

---

### Test 3: Command YAML Validation

**Goal:** Verify command frontmatter

**Script:**
```bash
#!/bin/bash
# validate-commands.sh

for cmd in .claude/commands/*.md; do
  echo "Checking: $(basename $cmd)"

  # Extract YAML
  yaml=$(sed -n '/^---$/,/^---$/p' "$cmd" | sed '1d;$d')

  # Check description
  if echo "$yaml" | grep -q "description:"; then
    desc=$(echo "$yaml" | grep "description:" | cut -d: -f2-)
    echo "  ✓ Description: $desc"
  else
    echo "  ✗ Missing description"
  fi

  echo ""
done
```

**✅ Visual Checkpoint:** All commands have descriptions

---

## Creating Mock Data

### Mock UserPromptSubmit Payloads

**Template:**
```json
{
  "type": "UserPromptSubmit",
  "prompt": "YOUR_TEST_PROMPT_HERE",
  "session_id": "test-session-xxx",
  "cwd": "/path/to/project"
}
```

**Examples:**
```bash
# Frontend trigger
echo '{"type":"UserPromptSubmit","prompt":"Create React component","session_id":"test-001","cwd":"."}' > mock-frontend.json

# Backend trigger
echo '{"type":"UserPromptSubmit","prompt":"Add backend controller","session_id":"test-002","cwd":"."}' > mock-backend.json

# No trigger
echo '{"type":"UserPromptSubmit","prompt":"Fix typo in README","session_id":"test-003","cwd":"."}' > mock-none.json
```

---

### Mock PostToolUse Payloads

**Template:**
```json
{
  "type": "PostToolUse",
  "tool": "Edit|Write|MultiEdit",
  "file_path": "/absolute/path/to/file",
  "session_id": "test-session-xxx"
}
```

**Examples:**
```bash
# Edit event
cat > mock-edit-controller.json <<'EOF'
{
  "type": "PostToolUse",
  "tool": "Edit",
  "file_path": "/project/backend/src/controllers/UserController.ts",
  "session_id": "test-edit-001"
}
EOF

# Write event
cat > mock-write-component.json <<'EOF'
{
  "type": "PostToolUse",
  "tool": "Write",
  "file_path": "/project/frontend/src/components/UserCard.tsx",
  "session_id": "test-write-001"
}
EOF
```

---

### Mock Stop Payloads

**Template:**
```json
{
  "type": "Stop",
  "session_id": "test-session-xxx"
}
```

**Example:**
```bash
cat > mock-stop.json <<'EOF'
{
  "type": "Stop",
  "session_id": "test-stop-001"
}
EOF
```

---

## Validation Scripts

### Script 1: Validate Skill Files

**Purpose:** Ensure all skills under 500 lines

```bash
#!/bin/bash
# validate-skills.sh

echo "Validating skill files (main SKILL.md must be <500 lines)..."
errors=0

for skill_dir in .claude/skills/*/; do
  skill_name=$(basename "$skill_dir")
  skill_file="$skill_dir/SKILL.md"

  if [ -f "$skill_file" ]; then
    lines=$(wc -l < "$skill_file")

    if [ "$lines" -lt 500 ]; then
      echo "✓ $skill_name: $lines lines (OK)"
    else
      echo "✗ $skill_name: $lines lines (EXCEEDS 500!)"
      ((errors++))
    fi
  fi
done

if [ $errors -eq 0 ]; then
  echo "✓ All skills pass validation"
  exit 0
else
  echo "✗ $errors skill(s) failed validation"
  exit 1
fi
```

**Run:**
```bash
chmod +x validate-skills.sh
./validate-skills.sh
```

**✅ Visual Checkpoint:** All skills under 500 lines

---

### Script 2: Validate skill-rules.json

**Purpose:** Ensure all skills have configuration

```bash
#!/bin/bash
# validate-skill-rules.sh

echo "Validating skill-rules.json..."

# Get skill directories
skills=$(ls -d .claude/skills/*/ | xargs -n 1 basename | grep -v "^tests$")

# Get configured skills
configured=$(cat .claude/skills/skill-rules.json | jq -r 'keys[]')

echo "Skills in filesystem:"
echo "$skills"
echo ""
echo "Skills in skill-rules.json:"
echo "$configured"
echo ""

# Check each filesystem skill has config
for skill in $skills; do
  if echo "$configured" | grep -q "^$skill$"; then
    echo "✓ $skill: configured"
  else
    echo "✗ $skill: NOT configured"
  fi
done
```

**✅ Visual Checkpoint:** All skills are configured

---

### Script 3: Validate Hook Permissions

**Purpose:** Ensure all hooks are executable

```bash
#!/bin/bash
# validate-hooks.sh

echo "Validating hook permissions..."
errors=0

for hook in .claude/hooks/*.sh; do
  if [ -x "$hook" ]; then
    echo "✓ $(basename $hook): executable"
  else
    echo "✗ $(basename $hook): NOT executable"
    ((errors++))
  fi
done

if [ $errors -eq 0 ]; then
  echo "✓ All hooks have correct permissions"
  exit 0
else
  echo "✗ $errors hook(s) missing execute permission"
  echo "Run: chmod +x .claude/hooks/*.sh"
  exit 1
fi
```

**✅ Visual Checkpoint:** All hooks executable

---

### Script 4: Validate Agent Structure

**Purpose:** Check agent YAML and prompt

```bash
#!/bin/bash
# validate-agents.sh

echo "Validating agents..."
errors=0

for agent in .claude/agents/*.md; do
  agent_name=$(basename "$agent" .md)

  # Check YAML frontmatter exists
  if ! grep -q "^---$" "$agent"; then
    echo "✗ $agent_name: No YAML frontmatter"
    ((errors++))
    continue
  fi

  # Check required fields
  yaml=$(sed -n '/^---$/,/^---$/p' "$agent" | sed '1d;$d')

  for field in name description model; do
    if ! echo "$yaml" | grep -q "$field:"; then
      echo "✗ $agent_name: Missing '$field' field"
      ((errors++))
    fi
  done

  if [ $errors -eq 0 ]; then
    echo "✓ $agent_name: valid"
  fi
done

echo ""
if [ $errors -eq 0 ]; then
  echo "✓ All agents validated successfully"
  exit 0
else
  echo "✗ $errors validation error(s)"
  exit 1
fi
```

**✅ Visual Checkpoint:** All agents have valid structure

---

## Complete Testing Checklist

### Skill Testing
- [ ] Test keyword matching for all 5 skills
- [ ] Test intent pattern matching
- [ ] Test file path triggers
- [ ] Test content pattern triggers
- [ ] Verify skills under 500 lines
- [ ] Check skill-rules.json has all skills
- [ ] Validate trigger configurations

### Hook Testing
- [ ] Test UserPromptSubmit with mock data (3+ prompts)
- [ ] Test PostToolUse with mock data (Edit, Write)
- [ ] Verify cache directory creation
- [ ] Test Stop hook (if applicable)
- [ ] Understand exit codes (0, 2)
- [ ] Verify all hooks executable
- [ ] Test hook with different inputs

### Agent Testing
- [ ] Understand agent invocation flow
- [ ] Test plan-reviewer agent
- [ ] Test code-architecture-reviewer agent
- [ ] Validate all agent YAML frontmatter
- [ ] Check required fields present
- [ ] Verify model selections appropriate
- [ ] Test agent output format

### Command Testing
- [ ] Understand command expansion
- [ ] Test /dev-docs command
- [ ] Verify three-file structure created
- [ ] Test /dev-docs-update command
- [ ] Validate command YAML frontmatter
- [ ] Check $ARGUMENTS substitution

### Validation Scripts
- [ ] Run validate-skills.sh
- [ ] Run validate-skill-rules.sh
- [ ] Run validate-hooks.sh
- [ ] Run validate-agents.sh
- [ ] All scripts pass
- [ ] Fix any issues found

### Mock Data
- [ ] Create mock UserPromptSubmit payloads
- [ ] Create mock PostToolUse payloads
- [ ] Create mock Stop payloads
- [ ] Test hooks with mock data
- [ ] Verify expected outputs

---

## Key Takeaways

1. **Testing Validates Everything Works**
   - Skills activate correctly
   - Hooks process input properly
   - Agents complete tasks
   - Commands expand correctly

2. **Mock Data Enables Hook Testing**
   - Create JSON payloads
   - Pipe to hook scripts
   - Verify output and behavior

3. **Validation Scripts Catch Issues**
   - Line count compliance
   - Configuration completeness
   - Permission problems
   - Structure validation

4. **Four Component Types, Four Test Approaches**
   - Skills: Trigger matching
   - Hooks: Mock JSON input
   - Agents: Task invocation
   - Commands: Expansion verification

5. **Regular Testing Prevents Regressions**
   - Run validation scripts
   - Test after changes
   - Verify showcase integrity

---

## Next Steps

Now that you know how to test:

1. **[Extension Ideas →](EXTENSION_IDEAS.md)** - Add test infrastructure projects
2. **Practice** - Run all validation scripts
3. **Contribute** - Add more test examples

---

**You're now a testing expert! Ready to extend the showcase.**
