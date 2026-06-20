# Domain Testing & BVA Agent Skill

An automated Agent Skill that applies **Domain Testing** and **Boundary Value Analysis (BVA)** techniques to features of a web/mobile application.

## Purpose

This skill guides an AI agent through every step of the Domain Testing and BVA methodology as taught in Software Testing courses. It ensures systematic, thorough test case design — not just generic "test this feature" prompts.

## Structure

```
domain_testing_skill/
├── SKILL.md                         ← Main skill instructions (7 steps)
├── README.md                        ← This file
├── templates/
│   └── report_template.md           ← Markdown template for reports
├── examples/
│   └── example_fr01.md              ← Worked example (FR-01 Registration)
└── references/
    └── quick_reference.md           ← Checklists for common input types & known bug patterns
```

## How to Use

### Option 1: With an AI Agent (Recommended)

Tell your AI agent:

```
Read the skill file at domain_testing_skill/SKILL.md and apply it to:
- Feature: FR-07 Shopping Cart
- Spec: eshop-sut/README.md
- Backend: eshop-sut/backend/server.js
- Frontend: eshop-sut/frontend-web/src/pages/Cart.jsx
- Frontend Context: eshop-sut/frontend-web/src/context/CartContext.jsx
```

The agent will execute all 7 steps and produce a complete report.

### Option 2: Manual (Study Guide)

1. Open `SKILL.md` and follow Steps 1-7 manually
2. Use `templates/report_template.md` as your starting point
3. Reference `references/quick_reference.md` for input type checklists
4. Check `examples/example_fr01.md` for expected output format

## Features Covered

This skill has been designed and tested against the following EShop features:

| Feature | Description | Key Test Areas |
|---------|-------------|----------------|
| FR-01 | Account Registration | Password strength, email validation, confirm password |
| FR-07 | Shopping Cart | Quantity bounds, add/remove behavior, total calculation |
| FR-12 | Access Control | Auth tokens, role-based access, API endpoint security |
| FR-06 | Product Detail | Quantity input, price display, image accessibility |

## Output

The skill produces a structured Markdown report containing:
1. Feature specification analysis
2. Source code analysis with bug identification
3. Domain Testing partitions and representative values
4. BVA test points at boundaries
5. Combined test case table
6. Detailed bug reports with code snippets
7. Test summary statistics

## License

For educational use in Software Testing courses.
