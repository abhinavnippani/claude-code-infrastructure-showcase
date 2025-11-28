# Extension Ideas

10 concrete projects to extend the Claude Code Infrastructure Showcase repository.

**Each project:** 30-45 minutes | Clear goals | Success criteria | Todo checklists

---

## Table of Contents

**Quick Projects (30 min):**
1. [Add a 6th Skill](#extension-1-add-a-6th-skill)
2. [Add an 11th Agent](#extension-2-add-an-11th-agent)
3. [Add a 4th Slash Command](#extension-5-add-a-4th-slash-command)
4. [Add Skill Activation Tests](#extension-7-add-skill-activation-tests)
5. [Create Agent Testing Guide](#extension-8-create-agent-testing-guide)
6. [Create Troubleshooting Examples](#extension-10-create-troubleshooting-examples)

**Medium Projects (35-45 min):**
7. [Add Resource File to Skill](#extension-3-add-resource-file)
8. [Add a 7th Hook Example](#extension-4-add-a-7th-hook)
9. [Create Hook Test Suite](#extension-6-create-hook-test-suite)
10. [Add Validation Scripts](#extension-9-add-validation-scripts)

---

## Extension 1: Add a 6th Skill

**Time:** 30-45 minutes
**Difficulty:** Beginner
**Learn:** Skill creation, skill-rules.json, documentation

### Goal
Add a new example skill to the showcase repository demonstrating the skill pattern.

### Suggested Skills to Add

**Option 1: docker-patterns**
- Dockerfile best practices
- docker-compose patterns
- Multi-stage builds
- Container optimization

**Option 2: git-workflow**
- Branching strategies (Git Flow, GitHub Flow)
- Commit message conventions
- PR best practices
- Merge strategies

**Option 3: api-design**
- RESTful API principles
- GraphQL patterns
- API versioning
- Error response formats

**Option 4: database-optimization**
- SQL query optimization
- Index strategies
- N+1 query prevention
- Query performance analysis

**Option 5: testing-patterns**
- Unit test structure
- Integration test patterns
- E2E testing strategies
- Test data management

---

### Todo Checklist

**Planning:**
- [ ] Choose skill topic from suggestions or create your own
- [ ] Research 8-12 key patterns for that topic
- [ ] Gather 5-7 code examples (use blog domain: Post/Comment/User)
- [ ] Identify common anti-patterns

**Create Skill File:**
- [ ] Create `.claude/skills/[skill-name]/` directory
- [ ] Create `SKILL.md` in that directory
- [ ] Add title and description
- [ ] Add "When to Use" section (3-5 scenarios)
- [ ] Add "Quick Reference" section (8-12 patterns)
- [ ] Add 5-7 code examples using blog domain
- [ ] Add "Anti-Patterns" section (3-5 examples)
- [ ] Verify file is <500 lines: `wc -l .claude/skills/[skill-name]/SKILL.md`

**Configure Triggers:**
- [ ] Open `.claude/skills/skill-rules.json`
- [ ] Add new skill entry with type: "domain"
- [ ] Add 5-8 keywords related to your topic
- [ ] Add 2-3 intent patterns (regex for common actions)
- [ ] Set priority: "medium"
- [ ] Set enforcement: "suggest"

**Update Documentation:**
- [ ] Open `.claude/skills/README.md`
- [ ] Add row to skills table with your new skill
- [ ] Update skill count (5 → 6 skills)
- [ ] Add brief description
- [ ] Open main `README.md`
- [ ] Add to skills list in "What's Inside" section
- [ ] Update statistics (5 skills → 6 skills)

**Testing:**
- [ ] Create test prompt with your keywords
- [ ] Pipe to skill-activation-prompt hook
- [ ] Verify your skill is suggested
- [ ] Test with Claude directly

---

### Success Criteria

- ✅ Skill file exists and is <500 lines
- ✅ Contains all required sections
- ✅ Uses blog domain in examples (Post/Comment/User)
- ✅ Entry in skill-rules.json with triggers
- ✅ Activates when keywords mentioned
- ✅ Listed in skills catalog (README files)
- ✅ Follows same format as existing skills

---

### Example Structure

```markdown
# Docker Patterns

Best practices for Docker containerization and orchestration.

## When to Use

Use this skill when:
- Creating Dockerfiles
- Setting up docker-compose
- Optimizing container images
- Debugging container issues

## Quick Reference

### Multi-Stage Builds
```dockerfile
# Build stage
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY package*.json ./
RUN npm ci --production
CMD ["node", "dist/index.js"]
```

### Docker Compose for Blog App
```yaml
version: '3.8'
services:
  blog-api:
    build: ./blog-api
    ports:
      - "3000:3000"
    depends_on:
      - postgres
    environment:
      DATABASE_URL: postgres://blog:password@postgres:5432/blog

  postgres:
    image: postgres:15
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: blog
      POSTGRES_USER: blog
      POSTGRES_PASSWORD: password

volumes:
  postgres-data:
```

[... more patterns ...]

## Examples

### Example 1: Blog API Dockerfile
[Complete example...]

### Example 2: Microservices with Docker Compose
[Complete example...]

## Anti-Patterns

❌ **Running as root:**
```dockerfile
# Bad
FROM node:18
# Runs as root
```

✅ **Use non-root user:**
```dockerfile
# Good
FROM node:18
USER node
```
```

---

## Extension 2: Add an 11th Agent

**Time:** 30 minutes
**Difficulty:** Beginner
**Learn:** Agent structure, YAML frontmatter

### Goal
Add a new specialized agent to the showcase repository.

### Suggested Agents

**Option 1: dependency-analyzer**
- Analyzes package.json dependencies
- Identifies outdated packages
- Checks for security vulnerabilities
- Suggests upgrades

**Option 2: changelog-generator**
- Reads git history
- Groups commits by type (feat/fix/refactor)
- Generates CHANGELOG.md
- Follows conventional commits

**Option 3: api-contract-validator**
- Validates routes match documentation
- Checks request/response schemas
- Identifies undocumented endpoints
- Reports discrepancies

**Option 4: test-coverage-reporter**
- Analyzes test coverage
- Identifies untested files
- Suggests test cases
- Generates coverage report

**Option 5: schema-migration-generator**
- Analyzes schema changes
- Generates Prisma migrations
- Checks for breaking changes
- Suggests rollback strategies

**Option 6: performance-profiler**
- Profiles code performance
- Identifies bottlenecks
- Suggests optimizations
- Analyzes bundle sizes

---

### Todo Checklist

**Planning:**
- [ ] Choose agent purpose from suggestions or create your own
- [ ] Define clear task agent will perform
- [ ] Determine complexity level (low/medium/high)
- [ ] Choose appropriate model (sonnet for most)
- [ ] Pick unused color for UI

**Create Agent File:**
- [ ] Create `.claude/agents/[agent-name].md`
- [ ] Add YAML frontmatter with:
  - [ ] name (kebab-case)
  - [ ] description (when to use + 2-3 examples)
  - [ ] model (sonnet recommended)
  - [ ] color (choose unused: orange, pink, brown, etc.)
- [ ] Write agent prompt with:
  - [ ] Clear role definition
  - [ ] Step-by-step process (numbered list)
  - [ ] Specific output format
  - [ ] Error handling approach
  - [ ] Example usage scenarios

**Update Documentation:**
- [ ] Open `.claude/agents/README.md`
- [ ] Add to agents table
- [ ] Include complexity level
- [ ] Update agent count (10 → 11)
- [ ] Open main `README.md`
- [ ] Update agent count in statistics

**Testing:**
- [ ] Test agent invocation in Claude
- [ ] Verify output format
- [ ] Check process steps work
- [ ] Validate error handling

---

### Success Criteria

- ✅ Agent file created with valid YAML
- ✅ All required YAML fields present
- ✅ Clear agent prompt with steps
- ✅ Specific output format defined
- ✅ Listed in agents catalog
- ✅ Successfully completes test task

---

### Example Agent

```markdown
---
name: dependency-analyzer
description: Use this agent when you need to analyze project dependencies for outdated packages, security vulnerabilities, or optimization opportunities. Examples: <example>User: "Can you analyze our package.json and tell me which dependencies are outdated?" assistant: "I'll use the dependency-analyzer agent to check all dependencies and provide a comprehensive report."</example> <example>User: "We need to audit our dependencies for security issues before the release" assistant: "Let me use the dependency-analyzer agent to scan for vulnerabilities and suggest fixes."</example>
model: sonnet
color: orange
---

You are a Dependency Analysis Specialist with deep expertise in npm, security auditing, and package management best practices.

**Your Process:**
1. **Read package.json** - Analyze all dependencies and devDependencies
2. **Check versions** - Compare installed versions with latest available
3. **Security audit** - Identify known vulnerabilities
4. **Analyze usage** - Determine if packages are actually used
5. **Generate report** - Structured markdown report with recommendations

**Output Format:**
Create: `./dependency-analysis-report.md`

## Dependency Analysis Report

### Summary
- Total dependencies: X
- Outdated packages: Y
- Security vulnerabilities: Z
- Unused packages: W

### Outdated Packages
| Package | Current | Latest | Breaking Changes |
|---------|---------|--------|------------------|
| ... | ... | ... | Yes/No |

### Security Vulnerabilities
[List with severity and recommended fixes]

### Recommendations
[Prioritized list of actions]

**Error Handling:**
- If package.json missing: Report clear error
- If npm registry unreachable: Note and continue
- Handle private packages gracefully
```

---

## Extension 3: Add Resource File

**Time:** 45 minutes
**Difficulty:** Beginner-Intermediate
**Learn:** Progressive disclosure, modular structure

### Goal
Extend an existing skill with new detailed reference content.

### Suggested Resource Files

**For backend-dev-guidelines:**
- `caching-strategies.md` - Redis, in-memory, cache invalidation
- `background-jobs.md` - Queue patterns, cron jobs, job processors
- `websockets.md` - Real-time communication patterns
- `file-uploads.md` - Multer, S3 integration, validation

**For frontend-dev-guidelines:**
- `animation-patterns.md` - MUI animations, framer-motion, transitions
- `accessibility.md` - ARIA, keyboard navigation, screen readers
- `internationalization.md` - i18n setup, translations, localization
- `form-patterns.md` - Advanced form handling, validation, submission

**For skill-developer:**
- `REAL_WORLD_EXAMPLES.md` - Real skills from production
- `MIGRATION_GUIDE.md` - Migrating from old to new patterns
- `PERFORMANCE_OPTIMIZATION.md` - Optimizing skill loading

---

### Todo Checklist

**Planning:**
- [ ] Choose skill to extend
- [ ] Identify missing/underrepresented topic
- [ ] Research 6-10 patterns for that topic
- [ ] Gather code examples using blog domain

**Create Resource File:**
- [ ] Create `resources/[topic].md` in skill directory
- [ ] Add table of contents (if >100 lines)
- [ ] Write content with:
  - [ ] 6-10 code examples (blog domain: Post/Comment/User)
  - [ ] Best practices section
  - [ ] Common patterns
  - [ ] Anti-patterns to avoid
  - [ ] When to use / not use
  - [ ] Real-world scenarios
- [ ] Keep under 800 lines: `wc -l resources/[topic].md`

**Update Main Skill:**
- [ ] Open main `SKILL.md` file
- [ ] Add navigation link in appropriate section
- [ ] Add brief description of new resource
- [ ] Verify navigation format matches others

**Verify Integration:**
- [ ] Total line count still modular
- [ ] Resource fits skill structure
- [ ] Examples consistent with other resources
- [ ] Navigation clear and helpful

---

### Success Criteria

- ✅ Resource file under 800 lines
- ✅ Well-integrated navigation in main SKILL.md
- ✅ Consistent style with existing resources
- ✅ Uses blog domain examples
- ✅ Clear table of contents (if needed)
- ✅ Complements existing skill content

---

### Example Resource

```markdown
# Caching Strategies

Comprehensive guide to caching patterns for backend APIs.

## Table of Contents
1. [In-Memory Caching](#in-memory-caching)
2. [Redis Patterns](#redis-patterns)
3. [Cache Invalidation](#cache-invalidation)
4. [Best Practices](#best-practices)

---

## In-Memory Caching

### Pattern 1: Service-Level Cache

```typescript
// PostService.ts (blog domain)
export class PostService {
  private cache = new Map<string, Post>();

  async findById(id: string): Promise<Post | null> {
    // Check cache first
    if (this.cache.has(id)) {
      return this.cache.get(id)!;
    }

    // Cache miss - fetch from database
    const post = await prisma.post.findUnique({ where: { id } });

    // Store in cache
    if (post) {
      this.cache.set(id, post);
    }

    return post;
  }

  async update(id: string, data: UpdatePostDto): Promise<Post> {
    const post = await prisma.post.update({
      where: { id },
      data,
    });

    // Invalidate cache
    this.cache.delete(id);

    return post;
  }
}
```

[... more patterns ...]
```

---

## Extension 4: Add a 7th Hook

**Time:** 45 minutes
**Difficulty:** Intermediate
**Learn:** Hook lifecycle, bash/TypeScript

### Goal
Add a new example hook to demonstrate additional hook lifecycle events.

### Suggested Hooks

**Option 1: SessionStart Hook**
- Welcome message with project context
- Display recent file changes
- Show active dev docs
- Suggest next steps

**Option 2: PreCompaction Hook**
- Save important context before compaction
- Update dev docs automatically
- Archive session state
- Generate context summary

**Option 3: PreToolUse Hook (Advanced)**
- Validate file edits before execution
- Check linting rules
- Verify imports/exports
- Block edits if validation fails

**Option 4: UserMessageRequest Hook**
- Enhance user input requests
- Add context to questions
- Suggest common answers
- Format prompts better

**Option 5: SubagentStop Hook**
- Log agent completion
- Aggregate agent results
- Trigger follow-up actions
- Update task tracking

---

### Todo Checklist

**Planning:**
- [ ] Choose hook type and lifecycle event
- [ ] Define clear purpose
- [ ] Determine input/output format
- [ ] Choose shell vs TypeScript implementation

**Create Hook File:**
- [ ] Create `.claude/hooks/[hook-name].sh`
- [ ] Make executable: `chmod +x .claude/hooks/[hook-name].sh`
- [ ] Add shebang: `#!/usr/bin/env bash`
- [ ] Implement logic:
  - [ ] Read JSON from stdin
  - [ ] Process hook payload
  - [ ] Output to stdout (if needed)
  - [ ] Exit with correct code (0 or 2)

**Configuration:**
- [ ] Add example to `.claude/settings.json` (commented out)
- [ ] Document hook type and matcher (if applicable)
- [ ] Show example payload format

**Documentation:**
- [ ] Document in `.claude/hooks/README.md`
- [ ] Add hook description
- [ ] Include usage example
- [ ] Show input/output format
- [ ] Explain exit codes

**Create Test Data:**
- [ ] Create mock JSON payload
- [ ] Test hook with mock data
- [ ] Verify expected output
- [ ] Test edge cases

---

### Success Criteria

- ✅ Hook file executable and functional
- ✅ Handles JSON input correctly
- ✅ Produces expected output
- ✅ Uses correct exit codes
- ✅ Documented with examples
- ✅ Example in settings.json (commented)
- ✅ Tested with mock data

---

### Example Hook

```bash
#!/usr/bin/env bash
# session-start-welcome.sh
# Displays welcome message and project context on session start

# Read JSON input
input=$(cat)

# Extract session info
session_id=$(echo "$input" | jq -r '.session_id')
cwd=$(echo "$input" | jq -r '.cwd // "."')

# Build welcome message
cat << EOF
🚀 Session Started

Session ID: $session_id
Project: $(basename "$cwd")

📂 Recent Changes:
$(git log --oneline -5 2>/dev/null || echo "No git history available")

📝 Active Dev Docs:
$(ls -1 dev/active/ 2>/dev/null || echo "No active dev docs")

💡 Tip: Use /dev-docs to create structured plans for complex tasks

---
EOF

# Exit success (non-blocking)
exit 0
```

---

## Extension 5: Add a 4th Slash Command

**Time:** 30 minutes
**Difficulty:** Beginner
**Learn:** Command structure, prompt expansion

### Goal
Add a new slash command to demonstrate command patterns.

### Suggested Commands

**Option 1: /commit-prep**
- Lists changed files
- Suggests commit message based on changes
- Runs pre-commit checks
- Shows git status

**Option 2: /test-coverage**
- Analyzes test coverage
- Identifies untested files
- Suggests test cases
- Generates coverage report

**Option 3: /api-summary**
- Lists all API endpoints
- Shows routes and methods
- Includes request/response formats
- Generates API documentation

**Option 4: /deps-audit**
- Audits dependencies
- Checks for updates
- Identifies security issues
- Suggests upgrades

**Option 5: /perf-check**
- Performance checklist
- Bundle size analysis
- Optimization suggestions
- Profiling guide

---

### Todo Checklist

**Planning:**
- [ ] Choose command purpose
- [ ] Define what $ARGUMENTS represents
- [ ] Determine output format
- [ ] Decide if tools should be restricted

**Create Command File:**
- [ ] Create `.claude/commands/[command-name].md`
- [ ] Add YAML frontmatter:
  - [ ] description (clear, concise)
  - [ ] argument-hint (what to type after command)
  - [ ] allowed-tools (optional, if restricting)
  - [ ] model (optional, if specific model needed)
- [ ] Write command prompt:
  - [ ] Use $ARGUMENTS variable
  - [ ] Clear instructions
  - [ ] Specific output format
  - [ ] Error handling

**Documentation:**
- [ ] Add to commands README (if exists)
- [ ] Update main README with command count
- [ ] Document usage examples

**Testing:**
- [ ] Test command expansion in Claude
- [ ] Verify $ARGUMENTS substitution
- [ ] Check output format
- [ ] Test with different arguments

---

### Success Criteria

- ✅ Command file created with valid YAML
- ✅ Description clear and helpful
- ✅ Prompt template well-structured
- ✅ $ARGUMENTS used correctly
- ✅ Command expands properly in Claude
- ✅ Performs intended task
- ✅ Documented in catalog

---

### Example Command

```markdown
---
description: Prepare for commit with change analysis and message suggestion
argument-hint: Optional - specific files or directories to focus on
model: sonnet
---

You are a Git Commit Assistant. Analyze changes and prepare for commit: $ARGUMENTS

## Your Task:
1. **Show git status** - List changed, staged, and untracked files
2. **Analyze changes** - Understand what was modified
3. **Suggest commit message** - Following conventional commits format
4. **Run checks** - Verify tests pass, linting clean
5. **Provide summary** - Ready-to-use commit command

## Output Format:

### Changed Files
[List with status indicators]

### Change Summary
[High-level description of changes]

### Suggested Commit Message
```
type(scope): subject

body (optional)

footer (optional)
```

### Pre-Commit Checklist
- [ ] Tests passing
- [ ] Linting clean
- [ ] No console.logs
- [ ] Types correct

### Ready to Commit
```bash
git add .
git commit -m "suggested message here"
```
```

---

## Extension 6: Create Hook Test Suite

**Time:** 45 minutes
**Difficulty:** Intermediate
**Learn:** TypeScript testing, hook validation

### Goal
Add Jest or Vitest tests for TypeScript hooks.

### Todo Checklist

**Setup:**
- [ ] Create `.claude/hooks/tests/` directory
- [ ] Install test framework: `cd .claude/hooks && npm install --save-dev jest @types/jest ts-jest` OR `vitest`
- [ ] Configure TypeScript for tests
- [ ] Add test script to package.json: `"test": "jest"` or `"test": "vitest"`
- [ ] Create jest.config.js or vitest.config.ts

**Create skill-activation-prompt tests:**
- [ ] Create `tests/skill-activation-prompt.test.ts`
- [ ] Test keyword matching:
  - [ ] Matches single keyword
  - [ ] Matches multiple keywords
  - [ ] Case-insensitive matching
  - [ ] No false positives
- [ ] Test intent pattern matching:
  - [ ] Matches create action
  - [ ] Matches update action
  - [ ] Matches refactor action
  - [ ] No matches for wrong patterns
- [ ] Test priority ordering:
  - [ ] Critical skills first
  - [ ] High before medium
  - [ ] Medium before low
- [ ] Test edge cases:
  - [ ] Empty prompt
  - [ ] Very long prompt
  - [ ] Special characters
  - [ ] Invalid JSON input

**Create error-handling-reminder tests:**
- [ ] Create `tests/error-handling-reminder.test.ts`
- [ ] Test file categorization:
  - [ ] Detects backend files
  - [ ] Detects frontend files
  - [ ] Detects database files
- [ ] Test pattern detection:
  - [ ] Identifies async functions
  - [ ] Identifies try/catch blocks
  - [ ] Identifies Prisma queries
  - [ ] Identifies API calls
- [ ] Test reminder generation:
  - [ ] Shows Sentry reminders for backend
  - [ ] Shows error boundary reminders for frontend
  - [ ] Shows transaction reminders for database

**Run tests:**
- [ ] Run: `cd .claude/hooks && npm test`
- [ ] All tests pass
- [ ] Check coverage: `npm test -- --coverage`
- [ ] Aim for >80% coverage

**Documentation:**
- [ ] Create tests/README.md
- [ ] Document testing approach
- [ ] Explain how to run tests
- [ ] Add examples of adding new tests

---

### Success Criteria

- ✅ Test framework installed and configured
- ✅ At least 10 test cases total
- ✅ All tests passing
- ✅ Coverage >80% for tested hooks
- ✅ Clear test documentation
- ✅ Easy to add new tests

---

### Example Test

```typescript
// tests/skill-activation-prompt.test.ts
import { matchKeywords, matchIntentPatterns } from '../skill-activation-prompt';

describe('Skill Activation - Keyword Matching', () => {
  it('should match single keyword', () => {
    const keywords = ['component'];
    const prompt = 'Create a new component';

    const matches = matchKeywords(prompt, keywords);

    expect(matches).toContain('component');
  });

  it('should be case-insensitive', () => {
    const keywords = ['Component'];
    const prompt = 'create a new component';

    const matches = matchKeywords(prompt, keywords);

    expect(matches).toContain('Component');
  });

  it('should match multiple keywords', () => {
    const keywords = ['React', 'component', 'MUI'];
    const prompt = 'Create a React component with MUI Grid';

    const matches = matchKeywords(prompt, keywords);

    expect(matches).toHaveLength(3);
    expect(matches).toContain('React');
    expect(matches).toContain('component');
    expect(matches).toContain('MUI');
  });

  it('should not match when keyword absent', () => {
    const keywords = ['controller'];
    const prompt = 'Create a React component';

    const matches = matchKeywords(prompt, keywords);

    expect(matches).toHaveLength(0);
  });
});

describe('Skill Activation - Intent Patterns', () => {
  it('should match create action', () => {
    const patterns = ['(create|add).*component'];
    const prompt = 'create a new component';

    const matches = matchIntentPatterns(prompt, patterns);

    expect(matches).toBeTruthy();
  });

  it('should match different verbs', () => {
    const patterns = ['(create|add|build).*component'];

    expect(matchIntentPatterns('create a component', patterns)).toBeTruthy();
    expect(matchIntentPatterns('add a component', patterns)).toBeTruthy();
    expect(matchIntentPatterns('build a component', patterns)).toBeTruthy();
  });
});
```

---

## Extension 7: Add Skill Activation Tests

**Time:** 30 minutes
**Difficulty:** Beginner
**Learn:** Trigger testing, validation

### Goal
Create test cases that demonstrate and validate skill activation.

### Todo Checklist

**Create Test Structure:**
- [ ] Create `.claude/skills/tests/` directory
- [ ] Create `activation-test-cases.md`
- [ ] Create `test-prompts.txt`
- [ ] Create `validate-triggers.sh`

**Document Test Cases:**
- [ ] For each skill:
  - [ ] List 5 test prompts that should trigger
  - [ ] List 3 prompts that should NOT trigger
  - [ ] Document expected triggers (keyword/intent/file/content)
  - [ ] Note edge cases
- [ ] Include false positive examples
- [ ] Include false negative examples

**Create Test Prompts File:**
- [ ] 15-20 sample prompts
- [ ] Mix of skills
- [ ] Mix of trigger types
- [ ] Document expected skill matches

**Create Validation Script:**
- [ ] Read test-prompts.txt
- [ ] For each prompt:
  - [ ] Run through skill-activation logic
  - [ ] Report which skills matched
  - [ ] Compare with expected results
- [ ] Generate summary report
- [ ] Exit with appropriate code

**Documentation:**
- [ ] Create tests/README.md
- [ ] Explain how to run tests
- [ ] Document test format
- [ ] Show example results

---

### Success Criteria

- ✅ Test cases cover all 5 (or 6!) skills
- ✅ Validation script works
- ✅ Can identify trigger issues
- ✅ Clear documentation
- ✅ Easy to add new test cases

---

### Example Files

**activation-test-cases.md:**
```markdown
# Skill Activation Test Cases

## frontend-dev-guidelines

### Should Trigger:
1. "Create a React component" - keyword: component, React
2. "Add MUI Grid to the page" - keyword: MUI, Grid
3. "Build a frontend feature" - keyword: frontend
4. Editing: frontend/src/components/MyComponent.tsx - file path
5. File contains: import { Grid } from '@mui/material' - content

### Should NOT Trigger:
1. "Fix a backend bug" - no frontend keywords
2. "Update README" - no frontend keywords
3. "Create a database migration" - different domain

### Edge Cases:
- "Component with TypeScript" - keyword match (component)
- "Refactor component structure" - keyword + intent match
```

**test-prompts.txt:**
```
Create a React component with MUI Grid|frontend-dev-guidelines
Add a backend controller|backend-dev-guidelines
Implement Sentry error tracking|error-tracking
Fix typo in README|none
Create Prisma migration|backend-dev-guidelines
Test authenticated route|route-tester
Build a new skill|skill-developer
Update MUI Grid layout|frontend-dev-guidelines
Refactor backend service|backend-dev-guidelines
Add real-time notifications|none
```

**validate-triggers.sh:**
```bash
#!/bin/bash
# Read test prompts and validate triggers

while IFS='|' read -r prompt expected; do
  echo "Testing: $prompt"
  echo "Expected: $expected"

  # Test with hook (mock)
  actual=$(echo "{\"prompt\":\"$prompt\"}" | \
    .claude/hooks/skill-activation-prompt.sh 2>/dev/null | \
    grep -oP '→ \K[a-z-]+' | head -1)

  echo "Actual: $actual"

  if [ "$actual" == "$expected" ]; then
    echo "✓ PASS"
  else
    echo "✗ FAIL"
  fi
  echo ""
done < test-prompts.txt
```

---

## Extension 8: Create Agent Testing Guide

**Time:** 30 minutes
**Difficulty:** Beginner-Intermediate
**Learn:** Agent invocation, validation

### Goal
Document how to test each agent type with examples.

### Todo Checklist

**Create Documentation:**
- [ ] Create `.claude/agents/TESTING.md`
- [ ] Add introduction explaining agent testing
- [ ] Structure by complexity level

**Low Complexity Agents (3):**
- [ ] For each (auto-error-resolver, plan-reviewer, web-research-specialist):
  - [ ] Setup instructions
  - [ ] Test invocation command
  - [ ] Expected input format
  - [ ] Expected output format
  - [ ] Validation checklist
  - [ ] Example test scenario

**Medium Complexity Agents (6):**
- [ ] For each agent:
  - [ ] Same as above
  - [ ] Include context gathering validation
  - [ ] Multi-step verification
  - [ ] Output file validation

**High Complexity Agent (1):**
- [ ] code-refactor-master:
  - [ ] Detailed test scenario
  - [ ] Dependency tracking validation
  - [ ] Quality metrics verification
  - [ ] Complete workflow test

**Add Troubleshooting:**
- [ ] Common issues section
- [ ] Agent doesn't start
- [ ] Agent fails mid-execution
- [ ] Output format wrong
- [ ] Context issues

**Add Examples:**
- [ ] 3-5 complete test scenarios
- [ ] Input → Process → Output
- [ ] Success criteria for each

**Link from README:**
- [ ] Update agents/README.md
- [ ] Add link to TESTING.md
- [ ] Mention in main README

---

### Success Criteria

- ✅ Clear test instructions for all 10 agents
- ✅ Reproducible test scenarios
- ✅ Validation criteria defined
- ✅ Troubleshooting section
- ✅ Example test cases
- ✅ Linked from main docs

---

### Example Content

```markdown
# Agent Testing Guide

## Testing Low Complexity Agents

### plan-reviewer

**Purpose:** Review development plans before implementation

**Setup:**
1. Create a sample plan file: `test-plans/sample-auth-plan.md`
2. Include intentional issues (missing error handling, etc.)

**Invocation:**
In Claude: "Use the plan-reviewer agent to review test-plans/sample-auth-plan.md"

**Expected Behavior:**
1. Agent reads plan file
2. Identifies missing considerations
3. Suggests improvements
4. Returns detailed review

**Validation Checklist:**
- [ ] Agent read the plan file
- [ ] Identified at least 3 issues
- [ ] Suggested specific improvements
- [ ] Review is actionable

**Example Test Scenario:**

*Input Plan (with issues):*
```markdown
# Authentication Implementation

## Phase 1
- Install passport.js
- Create login route

## Phase 2
- Add JWT tokens
- Store in cookies
```

*Expected Agent Findings:*
- Missing error handling strategy
- No rate limiting mentioned
- Password hashing not specified
- Session management unclear
- No rollback strategy
- Security considerations missing

**Success Criteria:** Agent identifies 4+ missing considerations
```

---

## Extension 9: Add Validation Scripts

**Time:** 45 minutes
**Difficulty:** Intermediate
**Learn:** Automation, quality checks

### Goal
Create scripts to validate showcase repository integrity.

### Todo Checklist

**Create Scripts Directory:**
- [ ] Create `scripts/` directory in repo root
- [ ] Create `scripts/README.md`

**Create validate-skills.sh:**
- [ ] Check all main SKILL.md files <500 lines
- [ ] Verify skill-rules.json has entry for each skill
- [ ] Check for broken navigation links
- [ ] Validate no duplicate skill names
- [ ] Report issues clearly
- [ ] Exit with appropriate code

**Create validate-agents.sh:**
- [ ] Check YAML frontmatter valid in all agents
- [ ] Verify required fields present (name, description, model)
- [ ] Check color uniqueness (no duplicates)
- [ ] Validate description format
- [ ] Report issues clearly
- [ ] Exit with appropriate code

**Create validate-hooks.sh:**
- [ ] Check all .sh files executable
- [ ] Verify settings.json references valid hooks
- [ ] Check for syntax errors (basic shellcheck)
- [ ] Validate hook names consistent
- [ ] Report issues clearly
- [ ] Exit with appropriate code

**Create run-all-validations.sh:**
- [ ] Run all 3 validation scripts
- [ ] Aggregate results
- [ ] Show summary
- [ ] Exit with combined status

**Make Executable:**
- [ ] chmod +x scripts/*.sh
- [ ] Test each script
- [ ] Verify exit codes

**Documentation:**
- [ ] Document in scripts/README.md
- [ ] Usage instructions
- [ ] What each script checks
- [ ] How to add new validations
- [ ] Add to .gitignore if needed (for outputs)

---

### Success Criteria

- ✅ All validation scripts work
- ✅ Catch common errors
- ✅ Clear error messages
- ✅ Appropriate exit codes
- ✅ Easy to run
- ✅ Well documented

---

### Example Script

```bash
#!/bin/bash
# scripts/validate-skills.sh

echo "=== Skill Validation ==="
echo ""

errors=0

# Check 1: Main files under 500 lines
echo "Checking skill file line counts..."
for skill_dir in .claude/skills/*/; do
  skill_name=$(basename "$skill_dir")

  # Skip if not a directory
  [ ! -d "$skill_dir" ] && continue

  skill_file="$skill_dir/SKILL.md"

  if [ -f "$skill_file" ]; then
    lines=$(wc -l < "$skill_file")

    if [ "$lines" -lt 500 ]; then
      echo "  ✓ $skill_name: $lines lines"
    else
      echo "  ✗ $skill_name: $lines lines (EXCEEDS 500)"
      ((errors++))
    fi
  else
    echo "  ✗ $skill_name: SKILL.md not found"
    ((errors++))
  fi
done

echo ""

# Check 2: skill-rules.json entries
echo "Checking skill-rules.json entries..."
for skill_dir in .claude/skills/*/; do
  skill_name=$(basename "$skill_dir")

  # Skip non-directories and special dirs
  [ ! -d "$skill_dir" ] || [ "$skill_name" == "tests" ] && continue

  if cat .claude/skills/skill-rules.json | jq -e ".\"$skill_name\"" > /dev/null 2>&1; then
    echo "  ✓ $skill_name: configured"
  else
    echo "  ✗ $skill_name: NOT in skill-rules.json"
    ((errors++))
  fi
done

echo ""
echo "=== Summary ==="
if [ $errors -eq 0 ]; then
  echo "✓ All skills passed validation"
  exit 0
else
  echo "✗ $errors error(s) found"
  exit 1
fi
```

---

## Extension 10: Create Troubleshooting Examples

**Time:** 30 minutes
**Difficulty:** Beginner
**Learn:** Debugging, documentation

### Goal
Add real troubleshooting scenarios and solutions.

### Todo Checklist

**Create Documentation:**
- [ ] Create `TROUBLESHOOTING.md` in repo root
- [ ] Add introduction
- [ ] Structure by component type

**Skills Not Activating:**
- [ ] Scenario 1: Keywords not matching
  - [ ] Symptoms
  - [ ] Diagnostic steps
  - [ ] Solution
- [ ] Scenario 2: skill-rules.json syntax error
  - [ ] Symptoms
  - [ ] How to diagnose (jq validation)
  - [ ] Solution
- [ ] Scenario 3: File path patterns wrong
  - [ ] Symptoms
  - [ ] How to test patterns
  - [ ] Solution
- [ ] Add 3-5 more scenarios

**Hooks Not Running:**
- [ ] Scenario 1: Permission denied
  - [ ] Symptoms
  - [ ] Check: ls -la .claude/hooks/
  - [ ] Solution: chmod +x
- [ ] Scenario 2: Hook script errors
  - [ ] Symptoms
  - [ ] Check error logs
  - [ ] Solution
- [ ] Scenario 3: JSON parsing errors
  - [ ] Symptoms
  - [ ] Validate JSON with jq
  - [ ] Solution
- [ ] Add 2-3 more scenarios

**Agents Failing:**
- [ ] Scenario 1: Customization needed
  - [ ] Which agents need it
  - [ ] What to customize
  - [ ] How to identify issues
- [ ] Scenario 2: Missing dependencies
  - [ ] Symptoms
  - [ ] Check package.json
  - [ ] Solution: npm install
- [ ] Scenario 3: Hardcoded paths
  - [ ] How to find them
  - [ ] How to fix
- [ ] Add 2-3 more scenarios

**General Issues:**
- [ ] Context limits reached
  - [ ] Symptoms
  - [ ] Use dev docs pattern
  - [ ] Progressive disclosure
- [ ] Performance slow
  - [ ] Too many large skills
  - [ ] Optimize hook scripts
  - [ ] Solutions
- [ ] Add 2-3 more scenarios

**Add Debugging Commands:**
- [ ] Common diagnostic commands
- [ ] Validation commands
- [ ] Test commands

**Link from Main Docs:**
- [ ] Update README.md
- [ ] Add to component READMEs
- [ ] Link from relevant guides

---

### Success Criteria

- ✅ Covers common issues (15-20 scenarios)
- ✅ Clear diagnostic steps for each
- ✅ Actionable solutions
- ✅ Includes debugging commands
- ✅ Linked from main documentation
- ✅ Easy to navigate

---

### Example Content

```markdown
# Troubleshooting Guide

## Skills Not Activating

### Issue 1: Skill Suggested But Not Loading

**Symptoms:**
- Hook suggests skill in output
- Claude doesn't seem to use skill patterns
- Responses don't follow skill guidelines

**Diagnosis:**
1. Verify skill was actually suggested:
```bash
echo '{"prompt":"create a controller"}' | \
  .claude/hooks/skill-activation-prompt.sh
```

2. Check if skill file exists and is readable:
```bash
ls -la .claude/skills/backend-dev-guidelines/SKILL.md
```

3. Verify file size isn't too large:
```bash
wc -l .claude/skills/backend-dev-guidelines/SKILL.md
# Should be <500 for main file
```

**Solution:**
- If file missing: Skill directory incomplete
- If too large: Split into main + resources
- If present and correct: Claude may need explicit instruction to use it

---

### Issue 2: Keywords Not Matching

**Symptoms:**
- Skill should activate but doesn't
- Testing shows no match

**Diagnosis:**
```bash
# Check keywords in skill-rules.json
cat .claude/skills/skill-rules.json | \
  jq '.["skill-name"].promptTriggers.keywords'

# Test prompt against keywords manually
prompt="your test prompt"
keywords=("keyword1" "keyword2")
for kw in "${keywords[@]}"; do
  if echo "$prompt" | grep -iq "$kw"; then
    echo "✓ Matched: $kw"
  fi
done
```

**Solution:**
1. Add missing keywords to skill-rules.json
2. Make keywords more general (e.g., "API" instead of "REST API")
3. Add intent patterns as backup

---

### Issue 3: skill-rules.json Syntax Error

**Symptoms:**
- Hook errors
- No skills suggested
- JSON parse errors

**Diagnosis:**
```bash
# Validate JSON syntax
cat .claude/skills/skill-rules.json | jq empty

# If error, find line:
jq . .claude/skills/skill-rules.json
```

**Common Errors:**
- Missing comma
- Trailing comma
- Unescaped quotes in strings
- Missing closing brace

**Solution:**
1. Fix JSON syntax error
2. Re-validate with jq
3. Test hook again
```

---

## Summary

**Quick Projects (30 min):** 1, 2, 5, 7, 8, 10
**Medium Projects (35-45 min):** 3, 4, 6, 9

**All projects teach:**
- How the showcase is structured
- Patterns used throughout
- How to validate components
- How to extend effectively

**After completing 3+ projects:**
- You'll deeply understand the infrastructure
- You can contribute improvements
- You can adapt patterns to your needs

---

## Next Steps

Pick a project and start building!

1. Choose based on your interest
2. Follow the todo checklist
3. Meet the success criteria
4. Share your extension (optional)

**Contributing:**
- Fork the repo
- Add your extension
- Open a pull request
- Help others learn!

---

**Ready to extend the showcase? Pick a project and build!**
