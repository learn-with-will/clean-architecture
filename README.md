# Clean Architecture

A self-paced, content-only course on Clean Architecture, built on the shared
[course-shell](https://github.com/learn-with-will/course-shell) in its **guided** format: three
tracks, 16 chapters and 41 lessons in a fixed order, from "what is a dependency?" to boundaries,
services and trade-offs. One running example, Corner Café's order system, grows through the course.
All code is TypeScript that runs on Node 24 with no packages to install.

**Live:** <https://learn-with-will.github.io/clean-architecture/>

## Course layout

```text
course.json                    course metadata, tracks, lesson kinds, brand, home page copy
content/topics.json            the 16 chapters, in order, with their lessons (generated)
content/lessons/*.md           one lesson per file
content/legacy.json            old lesson URLs (the 24-lesson React app) → the new lessons (generated)
content/glossary.json          terms and where each is defined (generated)
quiz/questions.json            practice questions (generated)
assets/favicon.svg             the course icon
revamp/                        outline, plan and the sources the generated files come from
.github/workflows/deploy.yml   thin workflow that calls the course-shell deploy
```

After changing `revamp/outline.json`, `revamp/quiz/*.json` or `revamp/glossary/*.json`, run
`python revamp/build.py` to regenerate the files marked "generated".

## Develop and validate

This repository holds content only. Validation, preview and builds run through `course-shell`
checked out next to it:

```bash
npm --prefix ../course-shell run validate -- ../clean-architecture --strict
npm --prefix ../course-shell run dev -- ../clean-architecture
npm --prefix ../course-shell run build -- ../clean-architecture
```

## Deploy

Pushing to `main` runs [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which uses the
shell's reusable `deploy-course.yml` to validate, build and publish to GitHub Pages.
