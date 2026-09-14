# Vibe Coding & Technical Debt

## What “Vibe Coding” Means

“Vibe coding” is a shorthand for using AI to generate code quickly, often by prompting models to produce applications, features, or prototypes.

The term can be dismissive, but the underlying capability is real: AI can help you build much faster.

The risk is not speed. The risk is **unmanaged technical debt.**

## What Is Technical Debt?

Technical debt is the future cost you create when you build something.

Every software project takes on debt:

| Debt Type | Example |
|---|---|
| Bugs | Defects that need fixing. |
| Documentation | Code that needs explanation. |
| Maintenance | Updates, dependencies, compatibility. |
| New requirements | Users will ask for changes. |
| Testing | Edge cases and regression checks. |
| Onboarding | New developers must understand the code. |
| Operations | Monitoring, scaling, failure handling. |

The only way to avoid all debt is to build nothing.

## Good Debt vs Bad Debt

| Good Debt | Bad Debt |
|---|---|
| You know why you took it. | You do not know why the code exists. |
| It creates clear value. | It is a solution looking for a problem. |
| It is understandable. | Only one person understands it. |
| It is tested and documented. | It is fragile and undocumented. |
| It can be paid down. | It keeps compounding. |

## Diagram: Responsible Vibe Coding

```text
Clear objective?
      ↓
Build small with AI
      ↓
Test it
      ↓
Does it deliver business value?
      ↓
Can humans understand and maintain it?
      ↓
Ship, document, or throw away
```

## The Responsible Vibe Coding Checklist

Before generating code, ask:

```text
1. What is the objective?
2. Is the objective clear?
3. What does success look like?
4. Does this create business value?
5. Who will maintain this?
6. Can another engineer understand it?
7. Are the variable names meaningful?
8. Are there tests?
9. Are there docs?
10. What happens if I throw it away and start again?
```

## Common Bad Debt

### 1. Code Nobody Understands

If only you understand the code, that is dangerous. If you leave, the team inherits a mystery.

### 2. Solution Looking for a Problem

Some teams build AI tools because they have AI tools, not because they have a business problem.

### 3. Spaghetti Code From Prompting

Repeated prompting can create messy, inconsistent code. If you keep patching generated code without structure, complexity grows.

### 4. Wrong Platform Assumptions

Example from the talk: building a macOS app with SwiftUI, but the AI keeps generating iOS-style code because most training data is iOS. If you accept that blindly, you create messy platform-specific debt.

### 5. Authority Over Merit

A senior leader may build something quickly with an AI tool, and junior engineers may be left to clean it up. Technical leadership should care about code quality, not just who asked for it.

## Good Technical Debt Is Strategic

Taking on debt is not bad if:

- The value is real.
- The objective is clear.
- The debt is understood.
- The debt can be repaid.
- The system remains maintainable.

A good financier manages debt. A good engineer manages technical debt.

## Key Takeaway

AI-generated code can accelerate you, but only if you manage the debt it creates.

[← Home](https://github.com/alishahbaz/AI-Career-Advice/wiki) | [Next: Hype & Signal-Noise](Hype-Signal-Noise)
