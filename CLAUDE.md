# CLAUDE.md

## Project Overview

This repository is a community-curated list of design resources for developers. The primary content is a single `readme.md` file (~1400 lines) containing categorized tables of free design tools, assets, libraries, and services.

There is no build system, test suite, or package manager. All contributions are purely Markdown edits.

## Repository Structure

```
design-resources-for-developers/
├── readme.md              # Main resource list (the entire project content)
├── contributing.md        # Contribution guidelines
├── headerimage.png        # Banner image displayed at top of readme
├── LICENSE                # MIT License
└── .github/
    └── pull_request_template.md  # PR template for contributors
```

## Content Organization

`readme.md` is divided into 33 sections, each with:
1. A `## Section Name` heading
2. A brief `>description` blockquote
3. A two-column Markdown table: `| Website | Description |`
4. A "Back To Top" navigation link

### Current Sections (in order)

1. UI Graphics
2. Fonts
3. Colors
4. Icons
5. Logos
6. Favicons
7. Icon Fonts
8. Stock Photos
9. Stock Videos
10. Stock Music & Sound Effects
11. Vectors & Clip Art
12. Product & Image Mockups
13. HTML & CSS Templates
14. CSS Frameworks
15. CSS Methodologies
16. CSS Animations
17. Javascript Animation Libraries
18. Javascript Chart Libraries
19. UI Components & Kits
20. React UI Libraries
21. Vue UI Libraries
22. Angular UI Libraries
23. Svelte UI Libraries
24. React Native UI Libraries
25. Design Systems & Style Guides
26. Online Design Tools
27. Downloadable Design Software
28. Design Inspiration
29. Image Compression
30. Chrome Extensions
31. Firefox Extensions
32. Others

## Contribution Conventions

### Adding a Resource

Each resource entry follows this exact table row format:

```markdown
| [Resource Name](https://url.com/) | Short description of what the resource offers |
```

- Place the new entry at the **end** of the relevant section's table (before the `<div align="right">` block)
- One resource per pull request
- Resources must be **free** (no hidden paywalls or required paid plans)

### Section Table Format

```markdown
## Section Name

>Brief description of what this section covers

| Website&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Description |
| ----------------------- | ------------------ |
| [Resource](https://url) | Description |

<div align="right">
    <b><a href="#table-of-contents">↥ Back To Top</a></b>
</div>
```

### Table of Contents

The Table of Contents at the top of `readme.md` uses anchor links. When adding a **new section**, also add a corresponding entry to the ToC:

```markdown
- [New Section Name](#new-section-name)
```

GitHub auto-generates anchors by lowercasing and replacing spaces with hyphens.

### PR Guidelines

- **Title format**: `[Resource Name] -> [Section Name]`
  - Example: `[Tailwind CSS] -> [CSS Frameworks]`
- Include the resource URL in the PR description body
  - Example: `Link: https://tailwindcss.com/`
- Self-review using the PR checklist before submitting

## Key Rules for AI Assistants

1. **Never remove existing resources** unless explicitly instructed — this is a community contribution.
2. **Preserve table formatting exactly** — the wide `&nbsp;` spacers in the header row are intentional for visual alignment.
3. **Descriptions should be concise** — one sentence, no trailing period required (match existing style).
4. **Verify free status** before adding any resource.
5. **No code changes** — this repo has no source code; all changes are Markdown only.
6. **Match capitalization conventions**: section names use Title Case; resource descriptions use sentence case.
7. **Back To Top links** must be preserved at the end of every section.

## Git Workflow

- Default branch: `master`
- No CI/CD pipelines; no linting or automated checks
- Standard GitHub PR-based contribution flow
