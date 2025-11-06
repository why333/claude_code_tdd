# Claude Code TDD Workflow - Complete Guide

## Overview

This TDD (Test-Driven Development) workflow provides an end-to-end system for building features using specialized AI agents that enforce strict test-first development practices.

**Key Principle**: Tests are ALWAYS written before implementation code.

---

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    USER REQUEST                                 │
│          "Build a geometry comparison tool"                     │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  PHASE 1: Requirements Gathering                                │
│  Agent: tdd-product-manager                                     │
│                                                                 │
│  ✓ Ask clarifying questions                                     │
│  ✓ Determine tech stack (Node.js/Java/Python)                   │
│  ✓ Define testing framework (Jest/JUnit/PyTest)                 │
│  ✓ Create comprehensive GitHub issue                            │
│                                                                 │
│  Output: GitHub Issue #XX with full specifications              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
                    ┌────────────────┐
                    │  Greenfield    │
                    │  Project?      │
                    └───┬────────┬───┘
                  YES   │        │   NO
                        │        │
                        ▼        └───────────────┐
┌──────────────────────────────────────────┐     │
│  PHASE 2: Project Initialization         │     │
│  Agent: tdd-project-initializer          │     │
│                                          │     │
│  ✓ Create directory structure            │     │
│  ✓ Generate configuration files          │     │
│  ✓ Install dependencies                  │     │
│  ✓ Set up testing framework              │     │
│  ✓ Verify initial test runs              │     │
│                                          │     │
│  Output: Working project structure       │     │
└────────────────┬─────────────────────────┘     │
                 │                               │
                 └──────────────┬────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────────┐
│  PHASE 3: Test Writing (RED Phase)                               │
│  Agent: tdd-qa-engineer                                          │
│                                                                  │
│  ✓ Read GitHub issue requirements                                │
│  ✓ Write comprehensive unit tests                                │
│  ✓ Write integration tests                                       │
│  ✓ Write edge case tests                                         │
│  ✓ Write error handling tests                                    │
│  ✓ Verify tests FAIL (expected - no implementation yet)          │
│                                                                  │
│  Output: Complete test suite (ALL FAILING - RED)                 │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│  PHASE 4: Implementation (GREEN Phase)                           │
│  Agent: tdd-software-engineer                                    │
│                                                                  │
│  ✓ Read failing tests                                            │
│  ✓ Read GitHub issue                                             │
│  ✓ Implement minimal code to pass tests                          │
│  ✓ Follow DRY, KISS, Code Reuse principles                       │
│  ✓ Add meaningful comments (WHY not WHAT)                        │
│  ✓ Add docblocks for non-obvious types                           │
│                                                                  │
│  Output: Implementation code in src/                             │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   Run Tests     │
                    │   npm test      │
                    └────┬────────┬───┘
                    PASS │        │ FAIL
                         │        │
                         │        ▼
                         │ ┌───────────────────────────────────────┐
                         │ │  PHASE 5: Debug Loop                  │
                         │ │  Agent: tdd-software-debugger         │
                         │ │                                       │
                         │ │  ✓ Analyze test failures              │
                         │ │  ✓ Identify root cause                │
                         │ │  ✓ Apply minimal fix                  │
                         │ │  ✓ Re-run tests                       │
                         │ │  ✓ Loop until all pass                │
                         │ │                                       │
                         │ │  Max 5 iterations, then escalate      │
                         │ └──────────┬────────────────────────────┘
                         │            │
                         │            │ (Loop back to test)
                         │            │
                         │◄───────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│  PHASE 6: Build & Integration Testing                            │
│  Agent: build-release-engineer                                   │
│                                                                  │
│  ✓ Run full build (npm run build, mvn package)                   │
│  ✓ Execute integration tests                                     │
│  ✓ Generate coverage report                                      │
│  ✓ Verify coverage thresholds (80%+)                             │
│  ✓ Check for build warnings                                      │
│                                                                  │
│  Output: Build report + coverage metrics                         │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│  PHASE 7: Code Review                                            │
│  Agent: code-reviewer                                            │
│                                                                  │
│  ✓ Review code quality                                           │
│  ✓ Check security vulnerabilities                                │
│  ✓ Verify error handling                                         │
│  ✓ Assess test coverage                                          │
│  ✓ Check adherence to principles (DRY, KISS)                     │
│  ✓ Verify comment quality                                        │
│                                                                  │
│  Output: Review feedback (Critical/Warning/Suggestion)           │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Critical       │
                    │  Issues?        │
                    └───┬────────┬────┘
                   YES  │        │  NO
                        │        │
         ┌──────────────┘        └──────────────┐
         │                                      │
         ▼                                      ▼
┌──────────────────┐              ┌──────────────────────────────────┐
│  Fix Issues      │              │  PHASE 8: Commit Changes         │
│  (Loop back to   │              │  Agent: git-commit-summarizer    │
│  Phase 4)        │              │                                  │
└──────────────────┘              │  ✓ Analyze changes (git diff)    │
                                  │  ✓ Generate commit message       │
                                  │  ✓ Stage changes                 │
                                  │  ✓ Create commit                 │
                                  │  ✓ Exclude CLAUDE.md             │
                                  │                                  │
                                  │  Output: Git commit              │
                                  └──────────────┬───────────────────┘
                                                 │
                                                 ▼
                                    ┌────────────────────┐
                                    │  [OPTIONAL]        │
                                    │  Documentation     │
                                    │  Requested?        │
                                    └────┬────────────┬──┘
                                    YES  │            │  NO
                                         │            │
                                         ▼            │
                    ┌───────────────────────────────┐ │
                    │  PHASE 9: Documentation       │ │
                    │  Agent: tdd-documentation-    │ │
                    │  engineer                     │ │
                    │                               │ │
                    │  ✓ Generate README.md         │ │
                    │  ✓ Create API docs            │ │
                    │  ✓ Write usage guides         │ │
                    │  ✓ Extract code examples      │ │
                    │                               │ │
                    │  Output: Complete docs        │ │
                    └───────────────┬───────────────┘ │
                                    │                 │
                                    └────────┬────────┘
                                             │
                                             ▼
                                ┌──────────────────────┐
                                │   FEATURE COMPLETE   │
                                           ✅            
                                └──────────────────────┘
```

---

## Agents Reference

### 1. tdd-product-manager
**Purpose**: Requirements gathering and GitHub issue creation
**When**: First step for any new feature
**Input**: User's feature description
**Output**: Comprehensive GitHub issue with specifications
**Tools**: Bash, Read, Grep, Glob, Write, AskUserQuestion

**Key Responsibilities**:
- Ask clarifying questions
- Determine tech stack and testing framework
- Create detailed user stories
- Define acceptance criteria
- Specify input/output formats
- Document edge cases and error handling

---

### 2. tdd-project-initializer
**Purpose**: Set up project structure for new projects
**When**: After PM creates GitHub issue, if project doesn't exist
**Input**: GitHub issue with tech stack decisions
**Output**: Working project with dependencies installed
**Tools**: Write, Bash, Read, Grep, Glob

**Key Responsibilities**:
- Create directory structure (src/, tests/)
- Generate configuration files (package.json, tsconfig.json, jest.config.js, etc.)
- Install dependencies
- Configure testing framework
- Create initial placeholder files
- Verify setup with test run

---

### 3. tdd-qa-engineer
**Purpose**: Write comprehensive tests BEFORE implementation
**When**: After project setup, before any implementation
**Input**: GitHub issue with requirements
**Output**: Complete test suite (all failing - RED phase)
**Tools**: Read, Write, Edit, Bash, Grep, Glob

**Key Responsibilities**:
- Write unit tests for all functions
- Create integration tests
- Design edge case tests
- Write error handling tests
- Organize tests properly
- Ensure tests initially fail (RED)

---

### 4. tdd-software-engineer
**Purpose**: Implement code to make tests pass
**When**: After tests are written
**Input**: Failing tests + GitHub issue
**Output**: Implementation code (GREEN phase)
**Tools**: Read, Edit, Bash, Grep, Glob, Task, Write, WebFetch, WebSearch

**Key Responsibilities**:
- Read and understand all tests
- Implement minimal code to pass tests
- Follow DRY, KISS, Code Reuse principles
- Add meaningful comments (WHY not WHAT)
- Include proper docblocks
- Reuse existing code where possible

---

### 5. tdd-software-debugger
**Purpose**: Fix test failures and bugs
**When**: When tests fail after implementation
**Input**: Test failure output + stack traces
**Output**: Fixed code with all tests passing
**Tools**: Read, Edit, Bash, Grep, Glob, Task, Write

**Key Responsibilities**:
- Analyze test failure patterns
- Identify root causes
- Implement minimal fixes
- Verify no regressions
- Loop until all tests pass
- Maximum 5 iterations before escalation

---

### 6. build-release-engineer
**Purpose**: Build project and run integration tests
**When**: After all unit tests pass
**Input**: Completed implementation
**Output**: Build report with coverage metrics
**Tools**: Read, Write, Bash, Grep, Glob

**Key Responsibilities**:
- Run full build process
- Execute integration tests
- Generate coverage reports
- Verify coverage thresholds (80%+)
- Check for build warnings
- Create build report

---

### 7. code-reviewer
**Purpose**: Review code quality and security
**When**: After successful build
**Input**: Implemented code
**Output**: Review feedback (Critical/Warning/Suggestion)
**Tools**: Read, Grep, Glob, Bash

**Key Responsibilities**:
- Review code quality and readability
- Check security vulnerabilities
- Verify error handling
- Assess test coverage adequacy
- Check adherence to principles
- Verify comment quality

---

### 8. git-commit-summarizer
**Purpose**: Create meaningful git commits
**When**: After code review passes
**Input**: Code changes (git diff)
**Output**: Git commit with proper message
**Tools**: Bash, Read, Grep

**Key Responsibilities**:
- Analyze code changes
- Generate conventional commit message
- Stage changes
- Create commit
- Exclude CLAUDE.md
- Follow commit message standards

---

### 9. tdd-documentation-engineer (Optional)
**Purpose**: Generate documentation
**When**: ONLY when explicitly requested
**Input**: Completed implementation + tests
**Output**: README, API docs, usage guides
**Tools**: Read, Write, Grep, Glob, Bash

**Key Responsibilities**:
- Generate README.md
- Create API documentation
- Write usage guides
- Extract code examples from tests
- Document project structure
- Create getting started guide

---

## Usage Examples

### Example 1: Complete Feature Development

```bash
# User request
"Build a geometry comparison tool using TDD"

# Step 1: Run orchestration command
/tdd-build-feature

# The workflow will automatically:
# 1. Launch tdd-product-manager → Ask questions, create GitHub issue
# 2. Launch tdd-project-initializer → Set up Node.js project (if new)
# 3. Launch tdd-qa-engineer → Write all tests first
# 4. Launch tdd-software-engineer → Implement code
# 5. Launch tdd-software-debugger → Fix any failures (loop)
# 6. Launch build-release-engineer → Build and verify
# 7. Launch code-reviewer → Review code
# 8. Launch git-commit-summarizer → Commit changes

# Optional: Generate documentation
# User: "Generate documentation"
# → tdd-documentation-engineer creates README and API docs
```

### Example 2: Manual Step-by-Step

```bash
# Step 1: Requirements
"I need a geometry comparison tool"
# → tdd-product-manager agent runs

# Step 2: Confirm tech stack from GitHub issue
# Issue says: Node.js + TypeScript + Jest

# Step 3: Initialize project (if new)
# → tdd-project-initializer agent runs

# Step 4: Write tests
# → tdd-qa-engineer agent runs

# Step 5: Implement
# → tdd-software-engineer agent runs

# Step 6: Debug (if needed)
# Tests fail? → tdd-software-debugger agent runs

# Step 7: Build
# → build-release-engineer agent runs

# Step 8: Review
# → code-reviewer agent runs

# Step 9: Commit
# → git-commit-summarizer agent runs
```

---

## Commands Reference

### /tdd-build-feature
**Purpose**: Complete end-to-end TDD workflow orchestration
**Usage**: `/tdd-build-feature` (then describe your feature)
**What it does**: Runs all phases automatically in sequence

### /review-code-then-commit
**Purpose**: Review code and commit if approved
**Usage**: `/review-code-then-commit`
**What it does**: Runs code-reviewer, then git-commit-summarizer

---

## Best Practices

### 1. Always Start with Requirements
Never skip the tdd-product-manager step. Clear requirements are critical for TDD success.

### 2. Tests First, Always
The tdd-qa-engineer MUST write tests before tdd-software-engineer implements code. This is non-negotiable in TDD.

### 3. Minimal Implementation
The tdd-software-engineer should write the simplest code that makes tests pass. Don't over-engineer.

### 4. Loop on Failures
If tests fail, use tdd-software-debugger iteratively until all pass. Don't proceed with failing tests.

### 5. Respect the RED-GREEN-REFACTOR Cycle
- **RED**: Write failing tests (tdd-qa-engineer)
- **GREEN**: Make tests pass (tdd-software-engineer)
- **REFACTOR**: Improve code while keeping tests green (if needed)

### 6. Follow Project Principles
All agents adhere to CLAUDE.md principles:
- **DRY** (Don't Repeat Yourself)
- **KISS** (Keep It Simple, Stupid)
- **Code Reuse & Composition**
- **Maintainability First**
- **Quality Comments** (WHY not WHAT)
- **DocBlocks for Non-Obvious Types**

### 7. Documentation is Optional
Per CLAUDE.md, never proactively create documentation. Only use tdd-documentation-engineer when explicitly requested.

---

## Troubleshooting

### "Tests won't pass after 5 iterations"
- Review test expectations vs. implementation
- Check if test requirements match GitHub issue
- Verify test data is correct
- Consider if tests are too strict or implementation is fundamentally wrong

### "Build fails after tests pass"
- Check for TypeScript compilation errors
- Verify all imports are correct
- Ensure configuration files are valid
- Check for dependency issues

### "Code reviewer finds critical issues"
- Loop back to Phase 4 (tdd-software-engineer)
- Fix issues while maintaining test passage
- Re-run from Phase 5 onwards

### "Unsure which tech stack to use"
- tdd-product-manager will ask during Phase 1
- Provide preferences or accept recommendations
- Common options: Node.js/TypeScript/Jest, Java/Maven/JUnit, Python/PyTest

---

## Success Metrics

A successful TDD workflow completion means:

✅ **Requirements**: Clear, comprehensive GitHub issue
✅ **Project Setup**: Working structure with dependencies
✅ **Tests**: Comprehensive coverage (80%+ line coverage)
✅ **Implementation**: All tests passing (100% pass rate)
✅ **Build**: Clean build with no errors
✅ **Review**: No critical issues
✅ **Commit**: Changes committed with proper message
✅ **Principles**: DRY, KISS, Code Reuse followed
✅ **Documentation**: Generated if requested

---

## Workflow Comparison

### Traditional Development
```
Requirements → Code → Tests → Debug → Review → Commit
(Tests come AFTER code - may miss edge cases)
```

### TDD Workflow (This System)
```
Requirements → Tests → Code → Debug (until tests pass) → Build → Review → Commit
(Tests come BEFORE code - defines exact behavior needed)
```

**Key Difference**: In TDD, tests are written first and act as specifications. Implementation is driven by making tests pass.

---

## Advanced Topics

### Refactoring
After reaching GREEN phase, you can refactor code while keeping tests green. This is the "REFACTOR" part of RED-GREEN-REFACTOR.

### Integration Tests
build-release-engineer handles integration tests that verify multiple components work together.

### Coverage Thresholds
Default target: 80% line coverage. Adjust in test configuration files if needed.

### Multiple Features
Run the workflow multiple times for different features. Each feature gets its own GitHub issue and TDD cycle.

### Existing Projects
If project already exists, tdd-project-initializer is skipped. Workflow starts at Phase 3 (test writing).

---

## Quick Reference Card

| Phase | Agent | Input | Output | Can Skip? |
|-------|-------|-------|--------|-----------|
| 1 | tdd-product-manager | User request | GitHub issue | Never |
| 2 | tdd-project-initializer | GitHub issue | Project structure | If exists |
| 3 | tdd-qa-engineer | GitHub issue | Failing tests | Never |
| 4 | tdd-software-engineer | Tests + issue | Implementation | Never |
| 5 | tdd-software-debugger | Test failures | Fixed code | If tests pass |
| 6 | build-release-engineer | Code | Build report | Never |
| 7 | code-reviewer | Code | Review feedback | Never |
| 8 | git-commit-summarizer | Changes | Git commit | Never |
| 9 | tdd-documentation-engineer | Code + tests | Documentation | Unless requested |

---

## Support

For issues with the TDD workflow:
1. Check this documentation
2. Review agent-specific .md files in `.claude/agents/`
3. Verify you're following the correct phase sequence
4. Ensure you're using the `/tdd-build-feature` command correctly

---

**Last Updated**: 2025-11-06
**Version**: 1.0.0
**Maintained By**: Claude Code TDD Workflow Team
