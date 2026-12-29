<div align="center">

# EveloDB Skill

### Give your AI coding agent practical knowledge of EveloDB.

[![Install with Skills CLI](https://img.shields.io/badge/Skills%20CLI-install-111827?style=for-the-badge)](https://skills.sh/)
[![EveloDB on npm](https://img.shields.io/badge/npm-evelodb-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/package/evelodb)
[![Documentation](https://img.shields.io/badge/docs-reference-blue?style=for-the-badge)](references/evelodb-reference.md)

**EveloDB** is a local, embedded, file-backed document database for Node.js. This Agent Skill helps AI coding assistants understand its real API, follow its conventions, avoid unsupported MongoDB patterns, and write safer application code.

</div>

---

## Install

Install the skill from this repository with the [Skills CLI](https://skills.sh/):

```bash
npx skills add evelocore-official/evelodb-skills
```

The CLI will guide you through choosing the coding agents and installation scope. To see the available options:

```bash
npx skills add --help
```

## What it helps with

Use this skill when building, explaining, debugging, or reviewing a Node.js or TypeScript project that uses EveloDB.

| Area | Guidance included |
| --- | --- |
| Setup | Installation, imports, shared database instance, lifecycle and shutdown |
| Schemas | Fields, validation, indexes, `uniqueKeys`, `objectIdKey` and `noRepeat` |
| CRUD | Create, find, search, edit, delete and result handling |
| Queries | Supported operators, query limitations, sorting and pagination patterns |
| Storage | Object store, file store and image-reading APIs |
| Reliability | Error handling, concurrency, recovery, compaction and backups |
| Safety | Input validation, path safety and destructive-operation safeguards |
| Migration | Important differences between EveloDB and common MongoDB habits |

## Why use this skill?

EveloDB is not MongoDB, even though some of its API concepts may look familiar. An AI assistant that assumes MongoDB behavior can produce code that silently does nothing or behaves unexpectedly.

This skill instructs the agent to:

- Inspect the project's installed EveloDB version and existing database setup before making changes.
- Reuse the project's database instance instead of creating another one.
- Check query and write errors using EveloDB's actual return shapes.
- Use only documented query and update operators.
- Treat synchronous methods, asynchronous methods, and locking behavior correctly.
- Protect existing data and ask before destructive operations.
- Verify uncertain behavior against the installed package and its TypeScript declarations.

## Example prompts

After installing the skill, ask your coding agent things like:

```text
Create a TypeScript CRUD service for my EveloDB users collection.
Follow the project's existing database setup and handle all errors correctly.
```

```text
Review my EveloDB queries and find unsupported MongoDB operators
or conditions that could accidentally update or delete multiple records.
```

```text
Help me define an EveloDB schema for products, including validation,
indexes, and unique keys. Explain any important limitations.
```

## Repository contents

```text
evelodb-skills/
├── SKILL.md                         # Instructions for AI coding agents
├── README.md                        # Project overview and installation
└── references/
    └── evelodb-reference.md          # Detailed API and behavior guide
```

- **`SKILL.md`** contains the agent instructions and workflow.
- **`references/evelodb-reference.md`** contains the detailed API reference, examples, known limitations, error codes, security notes, and pre-flight checklist.

## Documentation scope

The bundled reference guide records verification against **`evelodb@1.5.5`**. It marks the `backup.js` and `imageProcess.js` sections as unverified. Always check the version installed in the target project: the installed package source and its `.d.ts` declarations take precedence if they disagree with this guide.

## Links

- [EveloDB on npm](https://www.npmjs.com/package/evelodb)
- [EveloDB Skill on GitHub](https://github.com/evelocore-official/evelodb-skills)
- [Skills directory](https://skills.sh/)

---

<div align="center">

**Built for developers using EveloDB with AI coding assistants.**

</div>
