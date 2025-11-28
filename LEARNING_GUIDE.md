# Learning Guide - Claude Code Infrastructure Showcase

**Welcome!** This guide will help you understand, test, and extend the Claude Code Infrastructure Showcase repository.

> This is a reference library of production-tested patterns, not a working application. These guides teach you how to explore and extend the showcase itself.

---

## What You'll Learn

This guide teaches you:
1. **Understand** - How each component works through hands-on exploration
2. **Test** - How to validate components with concrete examples
3. **Extend** - How to add new components to this showcase (30-45 min projects)

---

## Quick Start Paths

Choose your learning path based on your goal:

### 🎯 I want to understand the auto-activation breakthrough
**Start here:** [Understanding Guide](guides/UNDERSTANDING.md)
- See how skills activate automatically
- Learn the hooks + skill-rules.json system
- Understand the 500-line rule (progressive disclosure)

**Then:** [Skills Guide](guides/SKILLS_GUIDE.md) → [Hooks Guide](guides/HOOKS_GUIDE.md)

---

### 🛠️ I want to add a new skill/agent/hook to the showcase
**Start here:** [Extension Ideas](guides/EXTENSION_IDEAS.md)
- 10 concrete projects (30-45 min each)
- Add 6th skill, 11th agent, 7th hook
- Create test suites and validation scripts

**Supporting guides:**
- [Skills Guide](guides/SKILLS_GUIDE.md) - Before adding a skill
- [Agents Guide](guides/AGENTS_GUIDE.md) - Before adding an agent
- [Hooks Guide](guides/HOOKS_GUIDE.md) - Before adding a hook

---

### 🧪 I want to test and validate components
**Start here:** [Testing Guide](guides/TESTING_GUIDE.md)
- Test skill activation with mock prompts
- Test hooks with JSON payloads
- Validate agents and commands
- Create validation scripts

**Then:** [Extension Ideas](guides/EXTENSION_IDEAS.md) - Add test infrastructure projects

---

### 📚 I want to understand each component type
**Progressive path:**

1. **[Understanding Guide](guides/UNDERSTANDING.md)** - Core concepts first
2. **[Skills Guide](guides/SKILLS_GUIDE.md)** - Most important component
3. **[Hooks Guide](guides/HOOKS_GUIDE.md)** - Enables auto-activation
4. **[Agents Guide](guides/AGENTS_GUIDE.md)** - Complex task automation
5. **[Commands Guide](guides/COMMANDS_GUIDE.md)** - Shortcuts & dev docs pattern
6. **[Testing Guide](guides/TESTING_GUIDE.md)** - Validate everything

---

## The Guides

### [Understanding Guide](guides/UNDERSTANDING.md)
**What you'll learn:** Architecture and core concepts

**Topics:**
- The auto-activation system (why this repo exists)
- Progressive disclosure pattern (500-line rule)
- The 5 component types and how they work together
- Complete flow diagrams

**Time:** 20-30 minutes to read, 1 hour with hands-on

---

### [Skills Guide](guides/SKILLS_GUIDE.md)
**What you'll learn:** How skills work and how to create them

**Topics:**
- Skill structure and anatomy
- Progressive disclosure in practice
- skill-rules.json configuration
- Trigger types (keywords, intent, file paths, content)
- Domain vs guardrail skills
- Hands-on examples with all 5 existing skills

**Time:** 30-45 minutes

---

### [Hooks Guide](guides/HOOKS_GUIDE.md)
**What you'll learn:** How hooks enable automation

**Topics:**
- Hook lifecycle events (8 types)
- Essential vs optional hooks
- TypeScript vs shell script patterns
- Testing hooks with mock JSON data
- Auto-activation mechanism deep dive
- Hands-on examples

**Time:** 30-45 minutes

---

### [Agents Guide](guides/AGENTS_GUIDE.md)
**What you'll learn:** How specialized agents work

**Topics:**
- Agent complexity levels (low, medium, high)
- YAML frontmatter structure
- When to use agents vs skills
- All 10 agents explained
- Testing agent invocation
- Hands-on examples

**Time:** 20-30 minutes

---

### [Commands Guide](guides/COMMANDS_GUIDE.md)
**What you'll learn:** Slash commands and dev docs pattern

**Topics:**
- Slash command structure
- YAML frontmatter for commands
- Dev docs three-file pattern (plan, context, tasks)
- Workflow with dev docs
- All 3 commands explained
- Hands-on examples

**Time:** 20-30 minutes

---

### [Testing Guide](guides/TESTING_GUIDE.md)
**What you'll learn:** How to test and validate each component type

**Topics:**
- Testing skill activation (trigger validation)
- Testing hooks (mock JSON payloads)
- Testing agents (invocation & output validation)
- Testing commands (expansion verification)
- Creating mock data
- Writing validation scripts
- Complete testing checklist

**Time:** 45-60 minutes

---

### [Extension Ideas](guides/EXTENSION_IDEAS.md)
**What you'll learn:** How to extend this showcase repo

**10 Extension Projects (30-45 min each):**
1. Add a 6th skill to the showcase
2. Add an 11th agent
3. Add resource file to existing skill
4. Add a 7th hook example
5. Add a 4th slash command
6. Create hook test suite (Jest/Vitest)
7. Add skill activation test examples
8. Create agent testing guide
9. Add validation scripts
10. Create troubleshooting examples

**Each includes:**
- Clear goal and what you'll learn
- Todo checklist
- Success criteria
- Time estimate and difficulty

**Time:** 30-45 minutes per project

---

## Prerequisites

Before starting, you should have:

- ✅ Read the [main README.md](README.md) for repository overview
- ✅ Basic understanding of:
  - TypeScript and Node.js
  - Git and command line
  - Markdown
- ✅ Claude Code installed (for testing)
- ⚠️ **Not required:** You don't need a working project to explore this repo

---

## How to Use These Guides

### Progressive Learning (Recommended)

Follow this sequence:
1. **Understanding Guide** - Build mental model
2. **Skills Guide** - Most critical component
3. **Hooks Guide** - Enables magic
4. **Testing Guide** - Validate understanding
5. **Extension Ideas** - Apply knowledge

### Topic-Based Learning

Jump directly to what you need:
- Need to understand skills? → **Skills Guide**
- Want to test hooks? → **Testing Guide**
- Ready to add a component? → **Extension Ideas**

### Hands-On Learning

Every guide includes:
- 📖 **Concept** - What it is
- 🔍 **Example** - See it in action
- ✅ **Checkpoint** - Validate understanding
- ✏️ **Exercise** - Practice with checklist

---

## Visual Learning Roadmap

```
Start Here
    ↓
UNDERSTANDING GUIDE (Core Concepts)
    ↓
Choose Your Path:
    ↓
┌───────────────┬────────────────┬──────────────────┐
│               │                │                  │
SKILLS         HOOKS          AGENTS          COMMANDS
GUIDE          GUIDE          GUIDE           GUIDE
│               │                │                  │
└───────────────┴────────────────┴──────────────────┘
                        ↓
                 TESTING GUIDE
                        ↓
                EXTENSION IDEAS
                        ↓
              Add to Showcase!
```

---

## What Makes This Showcase Different?

### Production-Tested Patterns
- ✅ 6 months of real-world use
- ✅ 6 microservices in production
- ✅ 50,000+ lines of TypeScript
- ✅ Patterns that solved real problems

### The Auto-Activation Breakthrough
- ✅ Skills that activate when you need them
- ✅ Hooks + skill-rules.json system
- ✅ Context-aware suggestions

### Progressive Disclosure (500-Line Rule)
- ✅ Main skill files <500 lines
- ✅ Resource files for deep dives
- ✅ Load only what you need

### Modular & Copy-Paste Ready
- ✅ Each component standalone
- ✅ Clear integration paths
- ✅ Well-documented examples

---

## Learning Tips

### 1. Start Small
Don't try to understand everything at once:
- Day 1: Understanding Guide + Skills Guide
- Day 2: Hooks Guide + Testing Guide
- Day 3: Pick one Extension project

### 2. Learn by Doing
Every guide has hands-on examples:
- Run the bash commands
- Check the visual checkpoints
- Complete the exercise checklists

### 3. Use the Blog Domain
Examples use Post/Comment/User:
- Consistent across all guides
- Easy to understand
- Maps to any domain

### 4. Test Your Understanding
After each guide:
- Complete the exercise checklist
- Try one extension project
- Explain it to yourself

---

## Support & Resources

### Within This Repo
- [README.md](README.md) - Repository overview
- [CLAUDE_INTEGRATION_GUIDE.md](CLAUDE_INTEGRATION_GUIDE.md) - Integration guide
- [.claude/skills/README.md](.claude/skills/README.md) - Skills documentation
- [.claude/hooks/README.md](.claude/hooks/README.md) - Hooks documentation
- [.claude/agents/README.md](.claude/agents/README.md) - Agents documentation
- [dev/README.md](dev/README.md) - Dev docs pattern

### External Resources
- [Claude Code Official Docs](https://docs.claude.com/en/docs/claude-code/skills)
- [Anthropic Skills Blog](https://www.anthropic.com/news/skills)
- [Claude Skills Deep Dive](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/)

### Ask Questions
- Open an issue on GitHub
- Reference specific guide sections
- Include what you tried

---

## Next Steps

Ready to start learning?

1. **[Begin with Understanding Guide →](guides/UNDERSTANDING.md)**
2. **Or jump to [Extension Ideas](guides/EXTENSION_IDEAS.md) if you want to build**
3. **Or see [Testing Guide](guides/TESTING_GUIDE.md) to validate components**

---

## About These Guides

**Created:** Based on 6 months of production use
**Updated:** January 2025
**Purpose:** Help you understand and extend this showcase repository
**License:** MIT - Use freely in your projects

---

**Happy Learning! 🚀**

*Found these guides helpful? Star the repo and share your extensions!*
