# Agents Guide

Deep dive into specialized Claude Code agents for complex, multi-step tasks.

**Time to complete:** 20-30 minutes

---

## Table of Contents

1. [What Are Agents?](#what-are-agents)
2. [Agent Structure](#agent-structure)
3. [Complexity Levels](#complexity-levels)
4. [The 10 Agents Explained](#the-10-agents-explained)
5. [When to Use Agents vs Skills](#when-to-use-agents-vs-skills)
6. [YAML Frontmatter Guide](#yaml-frontmatter-guide)
7. [Hands-On Examples](#hands-on-examples)
8. [Exercise Checklist](#exercise-checklist)

---

## What Are Agents?

**Agents** are specialized Claude instances that run as autonomous subprocesses for complex, multi-step work.

**Think of agents as:**
- 🤖 Specialized experts
- 🔄 Multi-step task handlers
- 🎯 Autonomous workers
- 📊 Context-aware processors

**Location:** `.claude/agents/[agent-name].md`

**Key difference from skills:**
- Skills = Knowledge reference
- Agents = Active task execution

---

## Agent Structure

### Basic File Format

```markdown
---
name: agent-name
description: When to use with examples
model: sonnet|opus|haiku|inherit
color: blue|green|yellow|red|purple|cyan
tools: Read, Write, Edit, MultiEdit, Bash  # optional
---

[Agent prompt with specific instructions]

The agent will:
1. Do step 1
2. Do step 2
3. Return results
```

**Two parts:**
1. **YAML frontmatter** (metadata)
2. **Agent prompt** (instructions)

---

### YAML Frontmatter Fields

**Required:**
- `name` - Agent identifier (kebab-case)
- `description` - When to use + examples
- `model` - Which Claude model to use
- `color` - UI display color

**Optional:**
- `tools` - Allowed tools (defaults to all)

---

### Agent Prompt Structure

**Good agent prompts:**
1. Clear role definition
2. Step-by-step process
3. Specific output format
4. Error handling approach
5. Example usage

**Example:**
```markdown
You are a Senior Technical Reviewer...

**Your Process:**
1. Gather context from codebase
2. Analyze patterns
3. Identify issues
4. Generate review document

**Output Format:**
Save review to: ./dev/active/[task]/code-review.md
```

---

## Complexity Levels

### Low Complexity (Focused, Single-Purpose)

**Characteristics:**
- 1-3 steps
- Narrow scope
- Deterministic output
- Quick execution

**Examples:**
- `auto-error-resolver` - Fix TypeScript errors
- `plan-reviewer` - Review a plan file
- `web-research-specialist` - Search and summarize

**Typical model:** sonnet or haiku

---

### Medium Complexity (Multi-Step with Context)

**Characteristics:**
- 4-8 steps
- Moderate context gathering
- Multiple decision points
- Structured output

**Examples:**
- `code-architecture-reviewer` - Review code architecture
- `documentation-architect` - Generate comprehensive docs
- `frontend-error-fixer` - Debug frontend errors
- `refactor-planner` - Create refactoring strategy
- `auth-route-tester` - Test authenticated endpoints
- `auth-route-debugger` - Debug auth issues

**Typical model:** sonnet

---

### High Complexity (Comprehensive with Dependencies)

**Characteristics:**
- 10+ steps
- Extensive context gathering
- Dependency tracking
- Quality metrics
- Verification steps

**Examples:**
- `code-refactor-master` - Plan and execute refactoring

**Typical model:** opus (needs highest reasoning)

---

## The 10 Agents Explained

### 1. auto-error-resolver (Low)

**Purpose:** Automatically fix TypeScript compilation errors

**When to use:** After editing code with TypeScript errors

**Process:**
1. Read error cache from `~/.claude/tsc-cache/`
2. Fix errors one by one
3. Re-run TypeScript check
4. Repeat until all fixed

**Model:** sonnet  
**Color:** red  
**File size:** ~3.3K

**Customization needed:** Update hardcoded cache path

---

### 2. plan-reviewer (Low)

**Purpose:** Review development plans before implementation

**When to use:** Have a plan file that needs review

**Process:**
1. Read plan file
2. Identify potential issues
3. Suggest improvements
4. Check for missing considerations

**Model:** opus (needs deep reasoning)  
**Color:** yellow  
**File size:** ~5.4K

**Customization needed:** None

---

### 3. web-research-specialist (Low)

**Purpose:** Research technical issues online

**When to use:** Need to find solutions, documentation, or community answers

**Process:**
1. Generate 5-10 search queries
2. Search web
3. Synthesize findings
4. Provide structured summary

**Model:** inherit  
**Color:** Not specified  
**File size:** ~5.7K

**Customization needed:** None

---

### 4. code-architecture-reviewer (Medium)

**Purpose:** Review code for architectural consistency and best practices

**When to use:** After writing significant code

**Process:**
1. Gather context from memory and files
2. Review code against best practices
3. Identify architectural issues
4. Save review to `dev/active/[task]/code-review.md`
5. Wait for approval before fixing

**Model:** sonnet  
**Color:** blue  
**File size:** ~6.2K

**Customization needed:** None

---

### 5. documentation-architect (Medium)

**Purpose:** Generate comprehensive documentation

**When to use:** Need to document code, APIs, data flows, or architecture

**Process:**
1. Query memory MCP for context
2. Read related files
3. Generate structured documentation
4. Save to appropriate location

**Model:** inherit  
**Color:** Not specified  
**File size:** ~5.5K

**Customization needed:** None

---

### 6. frontend-error-fixer (Medium)

**Purpose:** Debug frontend errors (build or runtime)

**When to use:** Encountering TypeScript, bundling, or browser console errors

**Process:**
1. Identify error type
2. Gather context
3. Debug systematically
4. Fix issues
5. Verify resolution

**Model:** Not specified  
**Color:** Not specified  
**File size:** ~5.1K

**Customization needed:** Screenshot paths (if referenced)

---

### 7. refactor-planner (Medium)

**Purpose:** Create comprehensive refactoring strategies

**When to use:** PROACTIVELY for any refactoring request

**Process:**
1. Analyze current code structure
2. Identify improvement opportunities
3. Create step-by-step plan
4. Assess risks
5. Define success criteria

**Model:** sonnet  
**Color:** purple  
**File size:** ~5.3K

**Customization needed:** None

---

### 8. auth-route-tester (Medium)

**Purpose:** Test authenticated API endpoints

**When to use:** After implementing/modifying routes

**Process:**
1. Test route functionality
2. Verify database changes
3. Check response format
4. Review implementation
5. Provide feedback

**Model:** sonnet  
**Color:** green  
**File size:** ~5.6K

**Customization needed:** JWT cookie authentication setup

---

### 9. auth-route-debugger (Medium)

**Purpose:** Debug authentication issues with API routes

**When to use:** 401/403 errors, cookie issues, routes not found

**Process:**
1. Diagnose auth problem
2. Check route registration
3. Verify cookie/JWT setup
4. Test endpoint
5. Provide fix

**Model:** Not specified  
**Color:** Not specified  
**File size:** ~6.5K

**Customization needed:** Keycloak/cookie-based auth patterns

---

### 10. code-refactor-master (High)

**Purpose:** Plan and execute comprehensive refactoring

**When to use:** Large-scale code reorganization

**Process:**
1. Analyze current structure
2. Create detailed plan
3. Track dependencies before moves
4. Execute refactoring
5. Update imports
6. Verify quality metrics
7. Run tests

**Model:** opus (highest complexity)  
**Color:** cyan  
**File size:** ~6.7K

**Customization needed:** None

---

## When to Use Agents vs Skills

### Use Skills When:
- ✅ You need reference knowledge
- ✅ Claude should apply patterns
- ✅ Ongoing guidance throughout conversation
- ✅ Want auto-activation

**Example:** "Creating a new controller" → Use backend-dev-guidelines skill

---

### Use Agents When:
- ✅ Complex multi-step task
- ✅ Autonomous execution needed
- ✅ Specific output format required
- ✅ Separate context beneficial

**Example:** "Review my refactoring plan" → Use plan-reviewer agent

---

### Combined Use:
Often use both!

```
1. Skill provides patterns (backend-dev-guidelines)
2. Claude writes controller using patterns
3. Agent reviews the code (code-architecture-reviewer)
4. Agent provides detailed review
```

---

## YAML Frontmatter Guide

### Model Selection

**haiku:**
- Fastest, cheapest
- Simple tasks
- Deterministic operations
- Use sparingly in this showcase (none currently)

**sonnet:**
- Balanced performance/cost
- Most agents use this
- Good for complex reasoning
- Default choice

**opus:**
- Highest reasoning capability
- Most expensive
- Use for very complex tasks
- Examples: plan-reviewer, code-refactor-master

**inherit:**
- Uses parent conversation model
- Good for consistency
- Examples: documentation-architect, web-research-specialist

---

### Color Selection

**Available colors:**
- blue, green, yellow, red, purple, cyan

**Best practice:**
- Choose unique color per agent (avoid duplicates)
- Helps visual identification
- No functional impact

**Current usage:**
- blue: code-architecture-reviewer
- green: auth-route-tester
- yellow: plan-reviewer
- purple: refactor-planner
- cyan: code-refactor-master
- red: auto-error-resolver

---

### Tools Specification

**Optional field - defaults to all tools if omitted**

**Example:**
```yaml
tools: Read, Write, Edit, MultiEdit, Bash
```

**Use when:**
- Want to restrict agent capabilities
- Security concerns
- Prevent unintended modifications

**Most agents:** Omit this field (use all tools)

---

## Hands-On Examples

### Example 1: Examine Agent Structure

```bash
# Read a simple agent
cat .claude/agents/plan-reviewer.md

# Key parts to identify:
# 1. YAML frontmatter (---...---)
# 2. name, description, model, color
# 3. Agent prompt/instructions
# 4. Process steps
# 5. Output format
```

**✅ Visual Checkpoint:** See complete agent structure

---

### Example 2: Compare Complexity Levels

```bash
# Low complexity
ls -lh .claude/agents/auto-error-resolver.md
# ~3.3K

# Medium complexity
ls -lh .claude/agents/code-architecture-reviewer.md
# ~6.2K

# High complexity
ls -lh .claude/agents/code-refactor-master.md
# ~6.7K
```

**✅ Visual Checkpoint:** File size correlates with complexity

---

### Example 3: Extract YAML Frontmatter

```bash
# Extract frontmatter from all agents
for file in .claude/agents/*.md; do
  echo "=== $(basename $file) ==="
  sed -n '/^---$/,/^---$/p' "$file" | head -10
done
```

**✅ Visual Checkpoint:** See model and color choices

---

### Example 4: Test Agent Invocation (Conceptual)

**In Claude, you would:**
```
User: "Use the plan-reviewer agent to review my authentication plan"

Claude: [Invokes Task tool with subagent_type='plan-reviewer']
        [Agent reads plan, analyzes, provides review]
        [Returns review to Claude]
        
Claude: [Summarizes agent's findings for user]
```

**Note:** Actual invocation happens through Claude, not command line

---

## Exercise Checklist

**Understanding Agents:**
- [ ] Read agents/README.md
- [ ] List all 10 agents
- [ ] Understand agent vs skill difference
- [ ] Know when to use each

**Complexity Levels:**
- [ ] Identify 3 low complexity agents
- [ ] Identify 6 medium complexity agents
- [ ] Identify 1 high complexity agent
- [ ] Understand complexity criteria

**Agent Structure:**
- [ ] Read 1 agent file completely
- [ ] Identify YAML frontmatter
- [ ] Identify agent prompt section
- [ ] Understand process steps
- [ ] See output format specification

**YAML Frontmatter:**
- [ ] Extract frontmatter from all agents
- [ ] List model choices made
- [ ] List color assignments
- [ ] Understand model selection rationale

**Customization:**
- [ ] Identify which agents need customization
- [ ] Understand why customization is needed
- [ ] Know which agents work as-is

**Practical Understanding:**
- [ ] Know when to use plan-reviewer
- [ ] Know when to use code-architecture-reviewer
- [ ] Know when to use refactor-planner
- [ ] Understand agent invocation flow

---

## Key Takeaways

1. **Agents = Autonomous Task Execution**
   - Run as separate Claude instances
   - Multi-step workflows
   - Specific output formats

2. **3 Complexity Levels Guide Model Choice**
   - Low → sonnet/haiku
   - Medium → sonnet
   - High → opus

3. **YAML Frontmatter Defines Behavior**
   - Model selection affects reasoning
   - Color aids visual identification
   - Tools can be restricted if needed

4. **Combine with Skills for Best Results**
   - Skills provide patterns
   - Agents execute complex tasks
   - Together = powerful workflow

5. **Most Agents Work As-Is**
   - Copy to your project
   - Only 3-4 need customization
   - Well-documented and tested

---

## Next Steps

Now that you understand agents:

1. **[Commands Guide →](COMMANDS_GUIDE.md)** - Slash commands & dev docs
2. **[Testing Guide →](TESTING_GUIDE.md)** - Test agent invocation
3. **[Extension Ideas →](EXTENSION_IDEAS.md)** - Add an 11th agent to showcase

---

**You're now an agents expert! Time to explore commands and dev docs.**
