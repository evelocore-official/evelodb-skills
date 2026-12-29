# EveloDB — Agent Reference Guide

> For AI coding agents and automated tools working with **EveloDB** (`evelodb` on npm).
> Verified against package **1.5.5** and its source by running the code. Sections marked **(unverified)** describe code this guide's author could not test (`backup.js`, `imageProcess.js`).
>
> **Precedence:** if this guide disagrees with the installed package (`node_modules/evelodb`) or its `.d.ts` types, the installed code wins. When unsure, write a 5-line script and test the behavior before building on it.

---

## 0. The 12 rules that prevent most bugs

1. **One `eveloDB` instance per process.** Create it once, export it, import it everywhere.
2. **One process only.** There is no cross-process file locking. Never run two processes (cluster, PM2 instances, parallel workers, two dev servers) against the same directory.
3. **Almost everything is synchronous.** Only `readImage()`, `atomic()` and `transaction()` return Promises. Never `await` the rest.
4. **Errors are returned, and some are thrown.** Write operations return `{ err, code }`. `find/get/search` return a `QueryResult` whose **`.err` property** is set. Invalid `$regex` patterns and filesystem failures **throw**. Check both.
5. **Never trust `QueryResult.all()` to reveal errors.** On error, `.all()` returns `[]`, `.getList()` returns `[]`, `.count()` returns `0`, and `findOne()` returns `null`. Check `result.err` on the `QueryResult` itself.
6. **`noRepeat` is ON by default.** Creating two records with identical data (ignoring `_id`/timestamps) fails with `DUPLICATE_DATA`. For logs, events, counters, or anything that may repeat, set `noRepeat: false` on that collection.
7. **`{}` matches every record** in `find`, `edit`, `delete`. So does a condition whose value is `undefined` (it matches records that lack the field). Validate inputs before putting them in conditions.
8. **System fields are silently stripped, not rejected.** `_id`, `_createdAt`, `_modifiedAt` and the `objectIdKey` field are deleted from the object you pass to `create()`/`edit()` (and your object is **mutated**). You cannot choose your own IDs via `create()`.
9. **Only a subset of MongoDB's query/update language exists.** See section 8 and 9. Unsupported operators fail **silently** (empty results, or an "update" that changes nothing yet reports success).
10. **`uniqueKeys` is enforced only by `create()`.** `edit()` and `inject()` can create duplicates.
11. **`atomic()`/`transaction()` are locks, not transactions.** There is no rollback. A thrown error leaves earlier writes in place **and rejects every queued transaction behind it**. Never throw inside the callback.
12. **Ask before destructive calls.** `drop`, `reset`, `inject` (default overwrite), `restoreBackup`, and any `edit`/`delete` with `{}` or computed conditions need explicit user confirmation.

---

## 1. What EveloDB is (and is not)

A local, embedded, file-backed document database for Node.js. BSON documents in append-only `.db` files, B-Tree indexes in `.bidx` files, write-ahead logs in `.wal` files. No server, no network.

**Good fit:** desktop/CLI tools, bots, small–medium apps, prototypes, single-process servers, local state.

**Poor fit — tell the user instead of forcing it:**
- Multiple processes or machines sharing data
- Serverless / ephemeral filesystems
- Joins, aggregation pipelines, full-text search
- Real multi-document transactions with rollback
- Very large datasets that need range scans (only equality lookups use indexes)

**Everything is synchronous and blocks the event loop.** A query without an index reads every document from disk.

### Files on disk (inside `config.directory`, default `./evelodbprime`)

| File | Purpose |
|---|---|
| `<collection>.db` | Document data |
| `<collection>.db.wal` | Data write-ahead log. **Keep with the `.db`** |
| `<collection>.bidx` (+ `.wal`) | Primary index on `_id` |
| `<collection>.<field>.bidx` (+ `.wal`) | Secondary index |
| `<collection>.bidx.corrupt.<ts>` | A corrupt index that was set aside (see section 13) |
| `objects/<name>.objdb` | Object store entries |
| `files/<name>` | File store |

Never edit, delete, or hand-copy these while the process runs. To copy a database: call `db.closeAll()` (or stop the app) first, then copy the whole directory.

---

## 2. Install and import

```bash
npm i evelodb
```

```typescript
import eveloDB from 'evelodb';          // default export
import { eveloDB } from 'evelodb';      // named export, same class
const eveloDB = require('evelodb');     // CommonJS also works
```

**Exported types:** `EveloDBConfig`, `CollectionSchema`, `WriteResult`, `EditResult`, `DeleteResult`, `CountResult`, `DropResult`, `FileResult`, `ReadImageResult`, `ReadImageConfig`, `BackupResult`, `ObjectResult`, `Condition`, `Conditions`, `QueryResult`.
`ObjectStore` is a class that is **not exported**; reach it through `db.object(name)`. Do not import it.

---

## 3. Setup pattern

```typescript
// db.ts — the only place that calls `new eveloDB`
import eveloDB from 'evelodb';

const g = globalThis as unknown as { __evelo?: eveloDB };

export const db: eveloDB = g.__evelo ?? new eveloDB({
  directory: './data',
  schema: { /* section 6 */ },
});
g.__evelo = db;   // survives hot reload (Next.js, Vite, tsx watch, nodemon in-process)

db.warmUp();      // optional: preloads indexes and the duplicate-check cache so the first create() is fast

const shutdown = () => { db.closeAll(); process.exit(0); };
process.on('SIGINT', shutdown);
process.on('SIGTERM', shutdown);
```

Indexes recover from their WAL after a crash, but `closeAll()` on shutdown is still the clean path. After `closeAll()` the instance remains usable (handles reopen lazily).

---

## 4. Document shape

Every stored/returned document has:

| Field | Type | Notes |
|---|---|---|
| `_id` (or your `objectIdKey` alias) | `string` | 24-char hex ObjectID, auto-generated, immutable |
| `_createdAt` | ISO string | set on create |
| `_modifiedAt` | ISO string | updated on every edit |

- IDs are always generated by EveloDB through `create()`. To use your own identifier (slug, UUID, email), store it in a normal field and add it to `uniqueKeys` + `required: true` + `indexes`.
- Timestamps are **strings**. To sort: `a._createdAt.localeCompare(b._createdAt)`.
- Dates you store: be consistent. A `Date` field accepts either a `Date` object or a parseable string, and **stores whatever you gave it**. Comparing a string to a `Date` with `$gt`/`$lt` is silently `false`. Prefer ISO strings everywhere.
- `create()` returns only `{ success: true, [idKey]: id }`. It does **not** return the document or timestamps. Call `findOne` if you need them.

---

## 5. Configuration

```typescript
new eveloDB({
  directory: './evelodbprime', // default
  maxHandles: 64,              // open collection handles kept (LRU)
  compactThreshold: 0.3,       // auto-compact when tombstones/total >= this
  schema: {},                  // see section 6
});
```

All optional. Auto-compaction runs synchronously inside `edit()`/`delete()` and can pause on large collections.

---

## 6. Schema

### 6.1 Strict-mode semantics

- If `schema` contains **at least one** collection, every collection used with `create/find/findOne/get/search/edit/delete/inject` must be listed. Otherwise: `COLLECTION_NOT_DEFINED`.
- `count()`, `compact()`, `rebuildIndexes()`, `allInternal()` are **not** schema-guarded and will create empty files for a mistyped collection name. Use `listCollections()` to spot strays.
- A listed collection **with no `fields`** (e.g. `free: {}`) accepts any shape.
- A listed collection **with `fields`** rejects unknown fields (root and nested) with `Field 'x' is not defined in schema`.

```typescript
schema: {
  users: {
    fields: {
      username: { type: String, required: true, min: 3, max: 32, pattern: /^[a-z0-9_.]+$/ },
      email:    { type: String, required: true, trim: true },
      age:      { type: Number, min: 0, max: 120 },
      role:     { type: String, enum: ['user', 'editor', 'admin'] },
      admin:    { type: Boolean },
      tags:     { type: [String], max: 10 },
      address:  { city: String, zip: { type: String, pattern: /^\d{5}$/ } },
      phones:   [{ label: String, number: { type: String, required: true } }],
    },
    indexes:    ['email', 'username'],
    uniqueKeys: ['email', 'username'],
    objectIdKey: 'userId',   // optional alias for _id
    noRepeat:   false,       // see 10.2
  },
}
```

### 6.2 Types

| Declaration | Meaning |
|---|---|
| `String`, `Number` (NaN rejected), `Boolean` | primitives |
| `Date` | `Date` instance or `Date.parse`-able string |
| `Object` | any plain object, contents unchecked |
| `Array` | any array, items unchecked, **`min`/`max` ignored** |
| `[]` | any array, `min`/`max` apply to length |
| `[String]`, `[[Number]]`, `[{...}]` | typed / nested / array-of-objects |
| `{ city: String }` | nested object, validated recursively |

Use constructors (`String`), never strings (`'string'`).

### 6.3 Options

| Option | Applies to | Behavior |
|---|---|---|
| `required` | any | `null`/`undefined` count as missing. `''`, `0`, `false` **pass**. Satisfied if `default` is set |
| `min` / `max` | String, Array | length |
| `min` / `max` | Number, Date | value; Date bounds accept `Date`, date string, or `'now'` |
| `pattern` | String | `RegExp` |
| `enum` | scalars | allowed values (ignored on array types) |
| `trim` | String | trims **for validation only**; the stored value is not trimmed |
| `default` | any | **never written to the document.** It only satisfies `required`. Set defaults in your own code |

Not supported: `unique` (use `uniqueKeys`), `integer`, custom `validate` functions, `ref`, `get`/`set`.

### 6.4 Gotchas

- `{ type: [String], max: 10 }` limits the **array length**. To limit each item: `[{ type: String, max: 8 }]`.
- A nested object with a key literally named `type` is read as a field config. Wrap it: `{ type: { type: { type: String } } }`.
- Validation stops at the first error. Paths look like `address.city`, `phones[2].number`.
- On `edit()`, the **resulting** document is validated (including after `$push`, `$unset`, etc.).

Validation failures return `code: 'SCHEMA_VALIDATION_FAILED'` with messages such as `'x' is required`, `'x' must be of type String`, `'x' is below minimum (n)`, `'x' exceeds maximum (n)`, `'x' must be one of: a, b`, `'x' does not match the required pattern`, `Field 'x' is not defined in schema`.

---

## 7. API reference with exact return shapes

| Call | Success | Failure / edge cases |
|---|---|---|
| `create(coll, data)` | `{ success: true, _id }` (key is the alias if `objectIdKey` set) | `{ err, code }`: `SCHEMA_VALIDATION_FAILED`, `DUPLICATE_UNIQUE_KEY`, `DUPLICATE_DATA`, `COLLECTION_NOT_DEFINED`; bare `{ err: 'Invalid request' }` |
| `find(coll, cond)` | `QueryResult` | `.err` set; data empty |
| `findOne(coll, cond)` | doc or `null` | `null` for both "no match" **and** errors. Use `find()` if you must distinguish |
| `get(coll)` | `QueryResult` of all docs | `.err` set |
| `search(coll, cond)` | `QueryResult` | substring match, see 8.3 |
| `check(coll, cond)` | `boolean` | `false` on errors too |
| `count(coll)` | `{ success: true, count }` | counts **all** records; for matches use `find().count()` |
| `edit(coll, cond, data)` / `update(...)` | `{ success: true, modifiedCount, skippedDuplicates }` | no match → `{ err: 'No match', code: 'NO_MATCH' }`. Check `skippedDuplicates` |
| `delete(coll, cond)` | `{ success: true, deletedCount }` | **no match is still success** with `deletedCount: 0` |
| `inject(coll, docs, opts?)` | `{ success: true, count }` | see 12.1 |
| `drop(coll)` / `reset(coll)` | `{ success: true, deletedCount: <files> }` | missing → `{ err: 'Not found', code: 404 }` (number) |
| `compact(coll)` | `{ success: true }` | |
| `rebuildIndexes(coll)` | `void` | |
| `listCollections()` | `string[]` | scans for `.db` files |
| `warmUp(collections?)` | `void` | preload indexes + duplicate cache |
| `reInit()` | `void` | closes everything, clears locks; use only after external file changes |
| `closeAll()` | `void` | flush and close |

TypeScript generics: `db.find<User>('users', {...})`, `db.findOne<User>(...)`, `db.get<User>(...)`. Results are typed `T[]`, not `T[] | {err}`.

### QueryResult

```typescript
const r = db.find<User>('users', { role: 'admin' });
if (r.err) { /* handle */ }          // the ONLY reliable error check
r.all();                  // T[]
r.getList(offset = 0, limit = 10);   // NOTE: default limit is 10
r.count();                // number of matches
r.sort((a, b) => ...);    // returns a new QueryResult, chainable
```

There is **no built-in `sort` by field, `limit`, `skip`, or projection** on the database. Everything is in memory after the scan.

```typescript
// newest first, page 2 of 20
const page = db.find<Post>('posts', { published: true })
  .sort((a, b) => b._createdAt.localeCompare(a._createdAt))
  .getList(20, 20);
```

---

## 8. Query language (`find`, `delete`, `edit` conditions, `check`)

### 8.1 Supported

```typescript
{ role: 'admin' }                          // equality (deep equality for objects/arrays)
{ age: { $eq: 25 } }   { age: { $ne: 25 } }
{ age: { $gt: 18 } }   { age: { $gte: 18 } }   { age: { $lt: 65 } }   { age: { $lte: 65 } }
{ status: { $in: ['a', 'b'] } }   { status: { $nin: ['x'] } }
{ name: { $regex: '^al', $options: 'i' } }
{ age: { $gte: 18, $lt: 65 }, role: 'user' }   // multiple conditions are ANDed
```

- `$regex` is **case-insensitive by default**. For case-sensitive matching pass `$options: ''`. An invalid pattern **throws**. Escape user input before embedding it in a pattern.
- `$in`/`$nin` compare against the **whole field value**. They do not test membership inside an array field.

### 8.2 NOT supported (silent failure)

| You might write | What happens | Do this instead |
|---|---|---|
| `{ $or: [...] }`, `$and`, `$nor`, `$not` | matches nothing | run separate `find`s and merge, or filter in JS |
| `{ f: { $exists: true } }` | matches nothing | `.all().filter(d => d.f !== undefined)` |
| `{ 'address.city': 'X' }` (dot paths) | matches nothing | `.all().filter(d => d.address?.city === 'X')` |
| `{ tags: 'x' }` expecting "array contains" | matches nothing | `.all().filter(d => d.tags?.includes('x'))` |
| `$all`, `$size`, `$elemMatch`, `$mod`, `$type` | matches nothing | filter in JS |
| `find(c, cond, { sort, limit, skip })` | options ignored | `.sort().getList()` |
| `$gt` between a string and a `Date` | always `false` | store one representation |

Rule of thumb: when the query is complicated, fetch with the simplest indexed equality condition and filter with plain JavaScript.

### 8.3 `search(collection, { field: 'text' })`

Case-insensitive **substring** match per field, ANDed. Skips records where the field is null/undefined. Non-string values are stringified. Always a full scan. Accepts `{ $regex }` per field.

### 8.4 Indexes and performance

- A query uses an index only when it has an **equality condition on a plain scalar** for `_id` or an indexed field. Range (`$gt…`), `$in`, `$regex`, `search()` and `{}` are **full scans**.
- Declare `indexes` for fields you look up by equality often. Index keys are `String(value)`.
- Remaining conditions are re-checked on the index hits, so combining is safe.

### 8.5 Known comparison quirks

- Two `Date` objects are considered **equal** by `$eq`/plain equality (any Date equals any Date). Never filter Date fields by equality. Use `$gte` + `$lte` on ISO strings.
- `null < 18` is `true` in JavaScript, so `{ age: { $lt: 18 } }` also matches records where `age` is `null`. Add a guard or filter.
- `$ne`/`$nin` match records that **lack** the field.
- Condition value `undefined` matches records missing that field. A variable that is accidentally `undefined` can turn a targeted `delete` into a mass delete. Guard it:

```typescript
if (userId === undefined || userId === '') throw new Error('userId required');
db.delete('sessions', { userId });
```

---

## 9. Updating: `edit(collection, conditions, newData)`

Updates **every** matching record. `newData` is one of two modes. Do not mix.

**Plain mode** (no `$` keys): shallow merge. Nested objects and arrays you pass **replace** the old value entirely.

```typescript
db.edit('users', { userId: 'u1' }, { email: 'new@x.com', address: { city: 'Galle', zip: '80000' } });
```

**Operator mode** (any `$` key present): only operators are applied; plain fields in the same call are **ignored**.

| Operator | Effect |
|---|---|
| `$set: { f: v }` | set fields (top-level only, no dot paths) |
| `$inc: { f: n }` | add number; missing field starts at 0 |
| `$unset: { f: true }` | delete field (re-validated against schema) |
| `$push: { f: v }` | append to array; creates array if missing; **no de-dupe** |
| `$pull: { f: v }` | remove equal items, or items matching a condition object |

**Anything else is silently ignored but still reports success.** `$addToSet`, `$rename`, `$mul`, `$min`, `$max`, `$pop`, `$currentDate`, dot-notation keys: all no-ops that return `{ success: true, modifiedCount: 1 }` and only touch `_modifiedAt`. De-duped push:

```typescript
const doc = db.findOne('posts', { postId });
if (doc && !doc.tags?.includes('x')) db.edit('posts', { postId }, { $push: { tags: 'x' } });
```

Other edit facts:
- `edit()` does **not** enforce `uniqueKeys`. Check yourself: `if (db.check('users', { email })) …`.
- With `noRepeat`, an edit that would make a record identical to another is **skipped** (counted in `skippedDuplicates`), not an error.
- Updating a record where nothing changed is still `modifiedCount: 1`.

---

## 10. Constraints

### 10.1 `uniqueKeys`

- Enforced **only in `create()`**. Not in `edit()`, not in `inject()`.
- Always make unique fields `required: true`. A missing value on a non-indexed unique field is compared as "missing equals missing", so the **second record without the field is rejected** as a duplicate.
- Add the field to `indexes` too (faster, and the check is then by `String(value)`, so `1` and `'1'` collide).
- Comparison is case-sensitive. Normalize (e.g. lowercase email) before create/edit.

### 10.2 `noRepeat` (default `true`, even for collections with no schema entry)

Rejects a record whose content (excluding `_id`, `_createdAt`, `_modifiedAt`) matches an existing one. Set `noRepeat: false` for logs, events, messages, analytics, anything that can legitimately repeat.

**Known false positive:** the duplicate fingerprint ignores nested keys that are not also top-level key names. Records that differ **only inside nested objects or arrays of objects** (e.g. `{ name:'x', address:{city:'A'} }` vs `{ …city:'B' }`) are wrongly rejected as `DUPLICATE_DATA` (verified on 1.5.5). Workaround: set `noRepeat: false` on collections with nested data, or include a distinguishing top-level field. Also, a `noRepeat` collection keeps an in-memory fingerprint set (one full scan on first use).

### 10.3 `objectIdKey`

With `objectIdKey: 'userId'`: results expose `userId` instead of `_id`; use `userId` in conditions; `create()` returns `{ success, userId }`. `inject()` accepts either key. Backups store raw `_id`. The alias cannot be supplied to `create()`.

---

## 11. Concurrency

- Within one process, every plain call is synchronous, so a read-modify-write **with no `await` between** is already race-free. Prefer `$inc`/`$push` anyway.
- Use `atomic()`/`transaction()` only when you `await` between a read and a write.

```typescript
const result = await db.atomic('products', async (tx) => {   // tx === db
  const p = tx.findOne('products', { productId });
  if (!p || p.stock <= 0) return { ok: false as const, reason: 'out_of_stock' }; // return, don't throw
  await chargePayment();
  tx.edit('products', { productId }, { $inc: { stock: -1 } });
  return { ok: true as const };
});
```

What these are **not**:
- **No rollback.** `create()` calls made before a failure persist.
- **A thrown error rejects all queued callers on the same lock** without running their callbacks. Catch inside the callback and return a result object.
- **The global lock (`db.atomic(cb)`) does not block collection locks** (`db.atomic('users', cb)`), and vice versa. They are independent queues.
- **Re-entrancy deadlocks.** Never call `atomic`/`transaction` on the same collection from inside its own callback.
- Calls made outside `atomic` are not blocked by it.

---

## 12. Bulk, object store, files, images

### 12.1 `inject(collection, records, { method })`

For migrations and restores. Every record must already contain the ID (`_id` or the alias), `_createdAt`, `_modifiedAt`. Schema and `noRepeat` are validated first; `uniqueKeys` is **not**.

- `'overwrite'` (default): **drops the collection first.** Destructive.
- `'merge'`: appends; an ID collision returns `ID_CONFLICT` **after earlier records were already written** (no rollback).

### 12.2 Object store (small key-value state)

```typescript
db.object('appConfig').write({ theme: 'dark', nested: { a: 1 } });  // replaces
db.object('appConfig').update({ theme: 'light' });   // SHALLOW merge (nested objects are replaced, not merged)
db.object('appConfig').read();                       // object | null
db.object('appConfig').rename('settings');
db.object('settings').delete();
db.object().list();                                  // string[]
```
Returns `{ success, err? }`. Not indexed, not schema-validated.

### 12.3 File store

```typescript
db.writeFile('a.png', buffer);   // buffer must be a Buffer; { success: true }
db.readFile('a.png');            // { success: true, data: Buffer } | { err: 'Not found', code: 404 }  (404 is a number)
db.deleteFile('a.png');
db.allFiles();                   // string[]
```
Flat namespace only (no subfolders).

### 12.4 Images `await db.readImage(name, config)` **(unverified: imageProcess.js)**

Config: `returnBase64` (default true → data URL), `quality` 0.1–1, `pixels`, `maxWidth`, `maxHeight`, `blackAndWhite`, `mirror`, `upToDown`, `invert`, `brightness` 0.1–5, `contrast` 0.1–5. Returns `{ success, data, metadata }`; `metadata.processingApplied` is currently always `{}`. Don't rely on its flags.

---

## 13. Maintenance and recovery

| Situation | Action |
|---|---|
| Data seems "missing" after a crash, or a `.bidx.corrupt.<ts>` file appeared | The index was set aside and an empty one created. Run `db.rebuildIndexes('coll')`. Data in `.db` is intact |
| A `.bidx` file was deleted | `db.rebuildIndexes('coll')` |
| Files were changed outside the process | `db.reInit()` (then `rebuildIndexes` if needed) |
| Disk usage grows after many edits/deletes | `db.compact('coll')` (also automatic) |
| Need a full copy | `db.closeAll()` or stop the app, then copy the **entire directory** including `.wal` files |

**Backups (unverified: backup.js):**
```typescript
db.createBackup('users', { type: 'binary' /* or 'json' */, path: './backups', password: 'x', title: 'Dec' });
db.readBackupFile('./backups/users.backup', 'x');            // inspect
db.restoreBackup('users', { type: 'binary', file: './backups/users.backup', password: 'x' }); // OVERWRITES
```
Do not describe the binary password as strong encryption. Treat it as obfuscation.

---

## 14. Error codes

| Code | Meaning |
|---|---|
| `COLLECTION_NOT_DEFINED` | collection missing from a non-empty schema |
| `SCHEMA_VALIDATION_FAILED` | any schema rule failed |
| `DUPLICATE_UNIQUE_KEY` | a `uniqueKeys` value exists (create only) |
| `DUPLICATE_DATA` | `noRepeat` rejected an identical record |
| `DUPLICATE_KEY` | `_id` collision (practically never) |
| `NO_MATCH` | `edit()` matched nothing |
| `MISSING_ID`, `MISSING_CREATED_AT`, `MISSING_MODIFIED_AT`, `ID_CONFLICT` | `inject()` problems |
| `404` (number) | file or collection not found |

Some failures have **no `code`** (e.g. `{ err: 'Invalid request' }`). Branch on `err` first.

---

## 15. Security

- **Path traversal:** collection names, `object(name)`, `writeFile/readFile/deleteFile(name)` are used to build file paths without sanitizing. Never pass user input directly. Validate against `^[a-z0-9_-]+$` (collection names) and a safe filename pattern. Avoid dots in collection names (`drop('a')` also deletes files starting with `a.`).
- **Injection through conditions:** never spread a request body into conditions or `newData` (`db.edit('users', { userId }, req.body)` lets callers set `$`-operators and any field). Pick fields explicitly.
- **ReDoS:** escape user-supplied text used in `$regex`; prefer `search()` for plain substrings.
- **Passwords/secrets:** hash passwords (bcrypt/argon2) before storing. The database does not encrypt data at rest.

---

## 16. Recipes

**Typed access layer**
```typescript
interface User { userId: string; username: string; email: string; role: 'user' | 'admin'; _createdAt: string }

export function getUserByEmail(email: string): User | null {
  return db.findOne<User>('users', { email: email.toLowerCase() });
}

export function createUser(input: Pick<User, 'username' | 'email'>) {
  const res = db.create('users', { ...input, email: input.email.toLowerCase(), role: 'user' });
  if (res.err) throw new Error(`${res.code ?? 'ERR'}: ${res.err}`);
  return res.userId as string;
}
```

**Safe upsert (unique field)**
```typescript
function upsertUser(email: string, data: Record<string, unknown>) {
  email = email.toLowerCase();
  if (db.check('users', { email })) return db.edit('users', { email }, data);
  return db.create('users', { email, ...data });
}
```

**Pagination**
```typescript
const r = db.find<Item>('items', { category });
if (r.err) throw new Error(r.err);
const rows = r.sort((a, b) => b._createdAt.localeCompare(a._createdAt)).getList(page * 20, 20);
const total = r.count();
```

**Logs collection**
```typescript
schema: { logs: { fields: { level: String, message: String, at: String }, noRepeat: false } }
```

**Tests:** use a temp directory per test file, `closeAll()` in teardown, then delete the directory.

---

## 17. MongoDB habits that do NOT carry over

| Mongo habit | EveloDB |
|---|---|
| `insertOne`, `insertMany` | `create()` one at a time, or `inject()` for bulk with explicit IDs/timestamps |
| `updateOne`, `updateMany`, `findOneAndUpdate` | `edit()` (always updates **all** matches; narrow by an indexed unique field) |
| `deleteOne`, `deleteMany` | `delete()` (deletes **all** matches) |
| `countDocuments(filter)` | `find(...).count()` (`db.count()` takes no filter) |
| `.find().sort().limit()` | `.find().sort(fn).getList(offset, limit)` |
| `$or`, `$exists`, `$addToSet`, dot paths, `$elemMatch` | not supported (section 8.2, 9) |
| `await collection.find()` | synchronous; no `await` |
| Custom `_id` | not allowed in `create()` |
| Sessions/transactions with rollback | not available |
| Multiple app instances on one DB | not allowed |

---

## 18. Agent workflow

1. Read the project's existing `db` module and schema before writing any query. Reuse the singleton.
2. If you need a behavior not listed here, test it with a throwaway script on a temp directory. Do not assume Mongo semantics.
3. After every `create/edit/delete/inject`, handle `err`. After every `find/get/search`, check `.err` on the `QueryResult`.
4. Add `required: true` to every `uniqueKeys` field. Choose `noRepeat` deliberately for each collection.
5. Never run destructive operations (`drop`, `reset`, `inject` overwrite, `restoreBackup`, bulk `edit/delete`) against real data without user confirmation. Make a backup first.
6. Never modify files in the data directory by hand.
7. Report any behavior in this guide that the installed version contradicts.

### Pre-flight checklist

- [ ] One shared instance, single process
- [ ] Collection exists in schema (if a schema is used)
- [ ] No `_id`/`_createdAt`/`_modifiedAt` passed to `create`/`edit`
- [ ] `noRepeat: false` where records can repeat or contain nested differences
- [ ] Unique fields are `required` (and indexed), and `edit()` paths check uniqueness manually
- [ ] No `$or`/`$exists`/dot-paths/`$addToSet` in conditions or updates
- [ ] No `undefined` or unvalidated user input inside conditions
- [ ] No `await` on sync calls; `await` on `atomic`/`transaction`/`readImage`
- [ ] No `throw` inside `atomic`/`transaction` callbacks
- [ ] User-supplied names sanitized before reaching collection/file/object names
- [ ] `closeAll()` wired to SIGINT/SIGTERM

---

## 19. Doc version

Guide revision verified against `evelodb@1.5.5`. Corrections vs. earlier revisions: system fields are stripped (not errors); `QueryResult` exposes `.err` while `all()/getList()/count()` return empty values; `atomic` has no rollback and has two independent lock queues; object-store `update` is shallow; `uniqueKeys` is create-only; `noRepeat` nested false positive; `ObjectStore` is not exported; `$regex` defaults to case-insensitive.