# Landing page projects

Use the `$landing-page` skill when creating or substantially redesigning a landing page. Follow the user's task-specific prompts and content requirements for the current page.

## Project rules

- For a new project, use Astro, TypeScript, Tailwind CSS 4, Lucide icons, and Prettier. In an existing project, inspect and preserve its installed stack and configuration unless the user asks to change them.
- Follow the project's existing Astro, Tailwind CSS, Lucide, and Prettier setup. Do not add duplicate integrations or configuration; use client-side JavaScript only when an interaction requires it.
- Inspect the existing app, package scripts, and design conventions before choosing a stack or changing files. Preserve the project's current framework and tooling unless the user asks to replace them.
- Start from the visitor, offer, and desired action. If key information is missing, ask a small set of focused questions; otherwise record sensible assumptions and keep moving.
- Make the page specific to its product and audience. Avoid generic template copy, invented metrics, fake testimonials, unsupported product claims, and decorative sections without a clear job.
- Build a complete, responsive page with a clear hierarchy, readable type, deliberate spacing, and one primary conversion action. Treat mobile, keyboard use, semantic HTML, and reduced motion as part of the design.
- Reuse project components and assets where they fit. Do not add dependencies, external services, analytics, or tracking without a clear need and user authorization.
- After implementation, summarize what changed, any assumptions or content placeholders, and the checks performed. Do not claim visual or functional checks that were not performed.
