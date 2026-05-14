# Documentation Structure

## Chosen Structure

The repository is organized into three main sections:

- **Product**: stable information about what SkillsNavigator.ai is, who it is for, and what the MVP includes.
- **Research**: reasoning behind product and documentation decisions, including the Customer Journey Map.
- **Articles**: standalone materials for the target audience.

## Why This Structure

This structure was chosen because the first homework assignment already contains three types of information:

- product definition and problem validation;
- user groups, needs, user stories, and MVP scope;
- reasoning about how the team should build and explain the product.

Instead of copying the homework as one long report, the documentation separates these ideas into pages that can grow independently. A reviewer can quickly inspect the assignment requirements, while a future contributor can use the same pages as onboarding material.

## CJM-Based Logic

The structure follows the reader's likely journey:

1. Understand what the product is.
2. Check who the product serves.
3. Review the MVP and acceptance criteria.
4. See how the journey was analyzed.
5. Read practical content written for the target audience.

This mirrors the product's own journey: a learner starts with a vague goal, clarifies constraints, receives a roadmap, and then uses guidance to act on it.

## Repository Layout

```text
docs/
  index.md
  product/
    overview.md
    audience.md
    mvp-scope.md
  research/
    customer-journey-map.md
    documentation-structure.md
  articles/
    build-learning-roadmap.md
mkdocs.yml
```

## Future Growth

The structure can be extended with API documentation, developer setup, design decisions, and release notes without mixing them with user-facing articles or research notes.
