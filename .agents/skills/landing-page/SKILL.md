---
name: landing-page
description: Plan, build, or improve a focused, responsive landing page in an existing or new web project. Use when the main deliverable is a conversion-oriented single-page site; not for general multi-page apps or brand identity work.
---

# Landing page workflow

Create a landing page that makes the offer easy to understand and the next step easy to take. Match the project's stack and the product's actual voice. Prefer a distinctive, coherent page over a pile of common marketing sections.

## 1. Understand the job

- Inspect the repository, current page, components, assets, and available scripts before editing.
- Establish the audience, problem, offer, differentiator, proof available, primary action, and any constraints (brand, language, platform, deadline).
- Ask only for facts that materially change the page. If a useful answer is not available, state an assumption or mark the content as a placeholder instead of fabricating evidence.
- For a new project, choose the simplest stack that suits the request and the available environment. Explain the choice briefly before a large setup if it affects how the user will run or maintain the page.

## 2. Shape the message and page

- Write a one-sentence value proposition and a clear CTA before implementation.
- Map sections to visitor questions: what it is, who it helps, why it is credible, how it works, and what to do next. Use only sections the offer needs.
- Choose a visual direction that supports the product and audience. Define a small set of colors, type styles, spacing, layout, and image treatment, then apply it consistently.
- If visual references or assets are provided, inspect and use them. Do not copy a reference blindly; carry over the requested qualities while fitting the content.

## 3. Implement

- Preserve the existing framework, package manager, conventions, and reusable components when working in an existing project.
- Build semantic, accessible markup; responsive layouts; clear focus states; useful form labels and feedback; and sensible reduced-motion behavior.
- Keep the primary CTA visible and consistent. Make links and forms functional where the project provides a real destination or handler; otherwise label the destination as a placeholder for the user.
- Use real project assets where available. Do not invent customer logos, ratings, statistics, quotes, certifications, integrations, or product capabilities.
- Keep the implementation maintainable and avoid unnecessary packages or infrastructure.

## 4. Review and refine

- Check the page at narrow and wide viewport sizes when a browser or preview is available. Look for overflow, cramped or empty sections, poor text wrapping, unclear CTA hierarchy, and inconsistent spacing.
- Review keyboard navigation, semantic structure, image alternative text, contrast, and form labels. Correct issues found.
- Use existing project lint, typecheck, or build commands when appropriate and available. Do not install tooling just to satisfy a checklist. Report checks and limitations accurately.
- Before adding a new section or visual effect, verify that it improves understanding, trust, or conversion.

## Working in passes

For a larger build, organize the work into brief and structure, visual direction, implementation, and polish. Keep a short decision note in the conversation so later work preserves the agreed audience, message, CTA, and visual direction. The user may guide each pass with their own prompts; this skill does not depend on a prompt-library file. Continue without waiting for approval between reversible implementation passes unless the user asks for a checkpoint.
