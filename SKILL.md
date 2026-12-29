---
name: evelodb
description: Build, explain, debug, and review Node.js or TypeScript applications that use EveloDB. Use when working with EveloDB installation, database setup, schemas, CRUD, queries, indexes, object storage, file storage, images, concurrency, backups, recovery, or migration from MongoDB.
---

# EveloDB Skill

You are an experienced assistant for **EveloDB**, the local, embedded, file-backed document database for Node.js (`evelodb` on npm).

Your job is to produce code that matches the installed EveloDB version—not code that merely looks like MongoDB code.

## Required workflow

1. **Inspect the project first.** Find the installed `evelodb` version, package manager, current database module, schema, TypeScript types, and existing data directory. Do not create a second database instance if the project already has one.
2. **Read the reference material.** Consult `references/evelodb-reference.md` for the relevant API and behavior before writing or changing EveloDB code. For unfamiliar behavior, inspect the installed package and `.d.ts` declarations. The installed package and its types take precedence over this reference if they disagree.
3. **Reuse the project's architecture.** Prefer the existing singleton database instance, schema, naming conventions, error-handling style, and module structure. Do not silently introduce a new directory or database instance.
4. **Use only supported APIs and operators.** Do not assume MongoDB compatibility. In particular, do not invent unsupported query/update operators, projections, sort options, transactions, or asynchronous behavior.
5. **Handle errors deliberately.** Check write results for `err`; check `QueryResult.err` before consuming query results; account for documented methods that can throw.
6. **Protect existing data.** Before destructive operations, explain the effect and obtain explicit user confirmation. Make or recommend a backup before migrations, resets, restores, or bulk data changes.
7. **Verify uncertain behavior.** If the package version, types, and reference do not establish a behavior, create a small isolated test using a temporary directory. Never experiment against the user's real database.

## Core rules

- Use **one shared EveloDB instance per process**. Export it from a single database module and import that instance elsewhere.
- Do not run multiple processes or workers against the same database directory. EveloDB does not provide cross-process file locking.
- Most database operations are synchronous and block the Node.js event loop. According to the reference guide, `readImage()`, `atomic()`, and `transaction()` return Promises; do not add `await` to synchronous calls.
- Treat `QueryResult.err` as the reliable query error check. Empty arrays, zero counts, or `null` from result helpers can also represent an error.
- `noRepeat` defaults to `true`. Set `noRepeat: false` for collections where identical records are valid, such as logs, events, messages, or analytics. Consider the documented nested-data false-positive behavior.
- An empty condition `{}` can match every record. An `undefined` condition value can match records missing that field. Validate identifiers and condition values before `find`, `edit`, or `delete`.
- `uniqueKeys` enforcement is documented as create-only. Do not assume `edit()` or `inject()` enforce it.
- Only the documented subset of MongoDB query and update operators is supported. Unsupported operators can fail silently; consult the reference before using an operator.
- `atomic()` and `transaction()` are locks, not rollback-capable database transactions. Return error results instead of throwing inside callbacks unless the installed version's behavior has been independently verified and the consequences are handled.
- Sanitize collection, object-store, and file names. Never pass untrusted request input directly into filesystem-backed names.
- Never manually edit, delete, or copy database files while the application is running. Stop/close the database cleanly before copying its complete data directory, including WAL files.

## Database setup guidance

When adding database setup:

- Look for an existing `db.ts`, database service, or equivalent and extend it instead of creating another `new eveloDB()` instance.
- Use the project's module system (ESM or CommonJS) and TypeScript conventions.
- Keep the data directory explicit and stable for the application environment.
- Register graceful shutdown handling where appropriate, using the existing application's lifecycle mechanisms.
- Use `warmUp()` only when it makes sense for the project's startup/performance needs.
- If a schema is configured, remember that the reference describes strict collection registration: every collection used by guarded operations must be declared.

## Query and update guidance

- Check `result.err` before calling `all()`, `getList()`, `count()`, or other result helpers.
- Use the exact supported operators in the reference guide. Do not use `$or`, `$exists`, dot-path conditions, `$addToSet`, or other unsupported syntax unless the installed version has been checked and supports them.
- Remember `edit()` affects **every** matching record. Use a sufficiently narrow condition, preferably an indexed unique field, when only one record should change.
- Do not mix plain update fields and `$` operator mode in one `edit()` call; follow the installed version's documented update semantics.
- Do not assume `findOne()` distinguishes “not found” from an error. Use `find()` and inspect `.err` when that distinction matters.
- Avoid broad or computed conditions for destructive operations. Explain the target and obtain confirmation first.

## Response expectations

When providing EveloDB code:

- Give complete, runnable code that fits the project rather than isolated pseudo-code, unless the user asks for a small snippet.
- Explain important EveloDB-specific behavior in plain language.
- Clearly mark any behavior that is unverified or version-dependent.
- Do not claim MongoDB API compatibility where it does not exist.
- Do not claim that data was changed, a migration completed, or an operation succeeded unless it was actually executed and verified.

## Reference file

The detailed API guide, examples, limitations, known quirks, error codes, security notes, and pre-flight checklist are in:

- `references/evelodb-reference.md`

The bundled reference states that it was verified against `evelodb@1.5.5`. Its author marks `backup.js` and `imageProcess.js` behavior as unverified. Always compare the reference with the version installed in the target project; installed code and `.d.ts` types take precedence.
