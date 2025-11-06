# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## AI Guidance

* To save main context space, for code searches, inspections, troubleshooting or analysis, use code-searcher subagent where appropriate - giving the subagent full context background for the task(s) you assign it.
* After receiving tool results, carefully reflect on their quality and determine optimal next steps before proceeding. Use your thinking to plan and iterate based on this new information, and then take the best next action.
* For maximum efficiency, whenever you need to perform multiple independent operations, invoke all relevant tools simultaneously rather than sequentially.
* Before you finish, please verify your solution
* Do what has been asked; nothing more, nothing less.
* NEVER create files unless they're absolutely necessary for achieving your goal.
* ALWAYS prefer editing an existing file to creating a new one.
* NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested by the User.
* When you update or modify core context files, also update markdown documentation and memory
* When asked to commit codes, use subagent git-commit-summarizer.
* ALWAYS use defined subagent where appropriate, and let user know what subagent is used.


## Core Development Principles

**ALWAYS follow these principles when writing or modifying code:**

### 1. **DRY (Don't Repeat Yourself)**

- **FIRST**: Check if existing functionality can be reused
- Look for existing utilities, helpers, methods, and established patterns
- Extend or compose existing solutions rather than duplicating logic
- Extract common patterns into reusable components

### 2. **KISS (Keep It Simple, Stupid)**

- Choose the simplest solution that works
- Avoid over-engineering and complex custom solutions
- Prefer clear, straightforward approaches over clever abstractions
- Ask: "Is there a simpler way using existing code?"

### 3. **Code Reuse & Composition**

- Leverage existing tested and proven functionality
- Build complex behavior from simple, existing building blocks
- Use framework conventions and established patterns
- Prefer composition over inheritance or duplication

### 4. **Maintainability First**

- Write code that's easy to understand, modify, and debug
- Make changes in the fewest places possible
- Follow existing code conventions and patterns
- Consider long-term maintainability over short-term convenience

### 5. **Comments: Quality Over Quantity**

- **ONLY add comments when they provide actual value**
- Avoid obvious comments that just repeat what the code does
- Write self-documenting code with clear method/variable names
- Use comments to explain **WHY**, not **WHAT**
- Focus on business logic, complex algorithms, or non-obvious decisions

**Examples of GOOD comments:**

```js
// Handle edge case where role doesn't have FULL permission available
// Workaround for legacy database structure - remove after migration to v2.0
// Algorithm based on RFC 3986 specification
```

**Examples of BAD comments:**

```java
// This method returns the name
public String getName()

```

### 6. **DocBlocks: Always Specify Non-Obvious Types**

- **ALWAYS add docblocks for non-obvious parameters and return types**
- Specify exact array contents, class-string types, iterators, callables, etc.
- Help IDE autocompletion and static analysis tools
- Make code intentions crystal clear for other developers

**ALWAYS specify docblocks for:**

- `array` - specify what it contains
- `class-string` - specify which class
- `callable` - specify signature
- `iterable` - specify element types
- Complex return types
- Generic types

**Examples of GOOD docblocks:**

```php
/**
 * @param class-string<\Shopsys\FrameworkBundle\Component\Context\AbstractContext> $context
 * @param array<string> $excludedRoles
 * @param array<int, \Shopsys\FrameworkBundle\Component\Security\Role\Role> $roles
 * @return array<string, mixed>
 */
public function buildGrid(string $context, array $excludedRoles, array $roles): array

/**
 * @param callable(string): bool $validator
 * @param iterable<\App\Entity\User> $users
 * @return \Generator<int, string>
 */
public function processUsers(callable $validator, iterable $users): \Generator
```

**Examples of BAD docblocks (missing type details):**

```php
/**
 * @param array $excludedRoles      // What's in the array?
 * @param string $context           // Any string or specific format?
 * @return array                    // Array of what?
 */
public function buildGrid(string $context, array $excludedRoles): array
```

### 7. **Before Writing New Code, Always Ask:**

- "Does this functionality already exist in the codebase?"
- "Can I achieve this by combining existing functions/methods?"
- "What's the simplest approach using what's already available?"
- "Will this be easy to maintain and understand?"
- "Does this comment add value or just repeat what the code says?"
- "Do my arrays, callables, and complex types have proper docblock specifications?"

**Example**: Instead of writing custom iteration logic, use existing "Select All" functionality and build upon it.
