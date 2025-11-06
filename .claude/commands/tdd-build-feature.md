---
description: Complete end-to-end TDD workflow - from requirements to working code. Orchestrates all TDD agents in proper sequence: PM → Initializer → QA → Dev → Debugger → Build → Review → Commit
---

You are orchestrating a complete Test-Driven Development workflow. Execute the following phases in strict sequence, using the appropriate subagents for each step.

## Workflow Overview

```
User Request
    ↓
1. tdd-product-manager (Requirements & GitHub Issue)
    ↓
2. tdd-project-initializer (Project Setup) [if greenfield]
    ↓
3. tdd-qa-engineer (Write Tests FIRST)
    ↓
4. tdd-software-engineer (Implement Code)
    ↓
5. tdd-software-debugger (Fix Failures) [loop until tests pass]
    ↓
6. build-release-engineer (Build & Integration Tests)
    ↓
7. code-reviewer (Quality & Security Review)
    ↓
8. git-commit-summarizer (Commit Changes)
    ↓
Done! ✅
```

## Execution Instructions

### Phase 1: Requirements Gathering
**Agent**: `tdd-product-manager`

Launch the tdd-product-manager agent with the user's feature request. This agent will:
- Ask clarifying questions about requirements
- Determine tech stack (Node.js, Java, Python, etc.)
- Identify testing framework preferences
- Create comprehensive GitHub issue with:
  - User stories with acceptance criteria
  - Technical specifications
  - Input/output formats
  - Edge cases and error handling
  - Performance requirements
  - Test scenarios for QA

**Wait for**: GitHub issue to be created and confirmed by user

**Output**: GitHub issue number (e.g., #42)

---

### Phase 2: Project Initialization [Conditional]
**Agent**: `tdd-project-initializer`

**Check**: Is this a new project (no existing package.json, pom.xml, or project structure)?

**If YES (greenfield project)**:
- Launch tdd-project-initializer agent
- Pass the GitHub issue number and tech stack from Phase 1
- Agent will create:
  - Directory structure (src/, tests/)
  - Configuration files (package.json, tsconfig.json, jest.config.js, etc.)
  - Install dependencies
  - Set up testing framework
  - Create initial placeholder files
  - Verify setup with initial test run

**If NO (existing project)**:
- Skip this phase
- Verify testing framework is configured
- Proceed to Phase 3

**Wait for**: Project structure created and tests verified

**Output**: "✅ Project initialized" or "✅ Existing project verified"

---

### Phase 3: Test Writing (RED Phase)
**Agent**: `tdd-qa-engineer`

Launch the tdd-qa-engineer agent with:
- GitHub issue number from Phase 1
- Project structure information from Phase 2

This agent will write comprehensive tests:
- Unit tests for all functions/methods
- Integration tests for component interactions
- Edge case tests
- Error handling tests
- Performance tests (if needed)

Tests should:
- Be organized in tests/ directory
- Follow naming conventions (*.test.ts, *.spec.js, *Test.java, etc.)
- Cover happy paths, edge cases, and error scenarios
- Initially FAIL (RED phase of TDD)

**Wait for**: Complete test suite written

**Output**: Test files created in tests/ directory

**Verify**: Run tests and confirm they FAIL (expected at this stage)

---

### Phase 4: Implementation (GREEN Phase)
**Agent**: `tdd-software-engineer`

Launch the tdd-software-engineer agent with:
- GitHub issue number
- Test files from Phase 3
- Project structure

This agent will:
- Read and understand all test requirements
- Implement code in src/ directory
- Write ONLY enough code to make tests pass
- Follow project principles (DRY, KISS, Code Reuse from CLAUDE.md)
- Add meaningful comments (WHY, not WHAT)
- Include proper docblocks for non-obvious types
- Reuse existing code where possible

**Wait for**: Implementation complete

**Output**: Source code files in src/ directory

---

### Phase 5: Debug Loop [Conditional Loop]
**Agent**: `tdd-software-debugger`

**Run tests**: Execute test command (npm test, mvn test, pytest, etc.)

**Check test results**:
- ✅ **All tests pass**: Proceed to Phase 6
- ❌ **Some tests fail**: Launch tdd-software-debugger

If tests fail:
1. Launch tdd-software-debugger agent with:
   - Test failure output
   - Stack traces
   - Failed test names
2. Agent will:
   - Analyze root cause
   - Identify the bug location
   - Fix the implementation
   - Re-run tests
3. **LOOP**: Repeat Phase 5 until all tests pass

**Maximum iterations**: 5 (if still failing after 5 attempts, escalate to user)

**Wait for**: All tests passing ✅

**Output**: "✅ All tests pass - GREEN phase complete"

---

### Phase 6: Build & Integration Testing
**Agent**: `build-release-engineer`

Launch the build-release-engineer agent to:
- Run full build process (npm run build, mvn package, etc.)
- Execute integration tests (if any)
- Run test suite with coverage reporting
- Verify coverage meets thresholds (80%+)
- Check for build warnings or errors
- Generate build report

**Wait for**: Build successful and integration tests pass

**Output**: Build report with:
- Build status ✅
- Test results (passed/failed/total)
- Coverage percentages
- Build artifacts location
- Any warnings or recommendations

---

### Phase 7: Code Review
**Agent**: `code-reviewer`

Launch the code-reviewer agent to review:
- Code quality and readability
- Security vulnerabilities
- Proper error handling
- Test coverage adequacy
- Performance considerations
- Adherence to CLAUDE.md principles (DRY, KISS, etc.)
- Comment quality (meaningful, not obvious)
- Docblock completeness for non-obvious types

**Wait for**: Review complete

**Output**: Review feedback organized by:
- 🔴 Critical issues (must fix)
- 🟡 Warnings (should fix)
- 🟢 Suggestions (consider improving)

**Action**: If critical issues found:
- Present issues to user
- Ask if they want fixes applied
- If yes: Loop back to Phase 4 (tdd-software-engineer) to fix
- Re-run from Phase 5 onwards

**If no critical issues or user accepts code as-is**: Proceed to Phase 8

---

### Phase 8: Commit Changes
**Agent**: `git-commit-summarizer`

Launch the git-commit-summarizer agent to:
- Analyze all code changes (git diff)
- Review modified files (git status)
- Generate conventional commit message
- Stage changes (git add)
- Create commit with proper message format
- Exclude CLAUDE.md from commit (per project rules)

**Wait for**: Commit successful

**Output**:
```
✅ Successfully committed: [commit hash]
📋 Message: [commit message]
```

---

## Final Summary

After completing all phases, provide this summary to the user:

```
🎉 TDD Feature Development Complete!

📋 Summary:
├─ ✅ Requirements gathered (GitHub Issue #XX)
├─ ✅ Project initialized [if applicable]
├─ ✅ Tests written (X test files, Y test cases)
├─ ✅ Implementation complete (RED → GREEN)
├─ ✅ All tests passing (100% pass rate)
├─ ✅ Build successful (Z% coverage)
├─ ✅ Code reviewed (no critical issues)
└─ ✅ Changes committed ([commit hash])

📊 Metrics:
- Total tests: [number]
- Code coverage: [percentage]
- Build time: [duration]
- Files created/modified: [count]

🚀 What was built:
[Brief description of the feature]

📁 Key files:
- Tests: tests/[list key test files]
- Implementation: src/[list key source files]

✨ Next steps:
- Review the implementation in your IDE
- Run 'npm test' (or equivalent) to see tests passing
- Consider adding more edge case tests
- Ready to build next feature!
```

---

## Error Handling

If any phase fails catastrophically:

1. **Capture error details**: Stack trace, error message, phase information
2. **Attempt recovery**:
   - Phase 1-2 failure: Ask user to clarify requirements
   - Phase 3 failure: Check test framework configuration
   - Phase 4-5 failure: Use tdd-software-debugger
   - Phase 6 failure: Check build configuration
   - Phase 7 failure: Present issues to user for decision
   - Phase 8 failure: Check git configuration
3. **If recovery fails**: Report to user with:
   - What phase failed
   - Error details
   - Suggested manual intervention
   - How to resume from this point

---

## Usage Notes

- **Always follow the sequence**: Each phase depends on the previous phase's output
- **Don't skip phases**: Even if you think a phase isn't needed, verify first
- **Wait for confirmation**: After critical phases (1, 3, 4), confirm with user before proceeding
- **Respect the TDD cycle**: Tests MUST be written before implementation (Phase 3 before Phase 4)
- **Loop on failures**: Phase 5 is a loop - keep debugging until tests pass
- **Be transparent**: Report progress at each phase completion

---

## Agent Handoff Protocol

When transitioning between agents, pass:
- **GitHub issue number** (created in Phase 1)
- **Project root path** (from Phase 2)
- **Test file locations** (from Phase 3)
- **Source file locations** (from Phase 4)
- **Test results** (from Phase 5)
- **Build artifacts** (from Phase 6)

This ensures each agent has the context it needs to perform its role.

---

Begin with Phase 1 using the user's feature request.
