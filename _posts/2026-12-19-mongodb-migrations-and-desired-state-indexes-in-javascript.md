---
layout: post
title: MongoDB Migrations and Desired-State Indexes in JavaScript
categories:
tags: [MongoDB, JavaScript, TypeScript, Migrations]
description: A step-by-step tutorial for writing MongoDB migrations in JavaScript and declaring the indexes each collection should have, with no .NET in sight
comments: true
---

Over the last few posts I've been banging on about MongoDB migrations in C#. We [wrote some migrations](https://kevsoft.net/2026/10/26/mongodb-migrations-in-csharp.html), [ran them from GitHub Actions](https://kevsoft.net/2026/11/02/mongodb-migrations-in-csharp-from-github-actions.html), and then [stopped writing migrations for indexes altogether](https://kevsoft.net/2026/11/21/desired-state-mongodb-indexes-in-csharp.html) by declaring the indexes we want and letting a tool work out the changes.

Every time I've shown that to someone, I've got the same question back: "That's lovely, but our app is Node. Do I really need a .NET project just to add an index?"

Fair point. So now you don't. [Kevsoft.MigrateMongo](https://github.com/kevbite/Kevsoft.MigrateMongo.Tool) (full disclosure again: I wrote it) can run migrations and collection definitions written in JavaScript or TypeScript. You install it from npm, there's no build step, and there's no .NET SDK or runtime anywhere.

In this post we'll go from an empty folder to a set of migrations and declared indexes, and then change things the way you would on a real project. We'll shorten a TTL, make an index unique when the data says no, tidy up an index someone made by hand, and stop production from rebuilding an index behind our backs. Then, to finish, we'll bake the whole lot into a container image.

## What you'll need

- [Node.js](https://nodejs.org/) 18 or later. It's only there for npm and type checking, as your scripts don't actually run on Node (more on that later).
- MongoDB 5.0 or later. Transactions need a replica set, and [MongoDB Atlas Local](https://hub.docker.com/r/mongodb/mongodb-atlas-local) gives you a single-node one in Docker:

```bash
docker run -d --name mongo -p 27017:27017 mongodb/mongodb-atlas-local:8.0
```

## Setting up the project

Make a new folder (or use an existing Node project) and let the tool set itself up:

```text
$ npx @kevsoft/migrate-mongo init --js
Created migrate-mongo.yaml
Created jsconfig.json
Created package.json
$ npm install
```

That gives you a `migrations/` folder, a `collections/` folder and a `package.json` with a few handy scripts (`migrate:up`, `migrate:status` and friends). The `@kevsoft/migrate-mongo` package brings two things: the `migrate-mongo` command, which is a native binary for your platform, and the types for its API. Prefer TypeScript? Use `init --ts` instead, and everything below works the same with `.ts` files.

The config file says where the scripts live and which database to use:

```yaml
scripts: .   # holds migrations/ and collections/
mongodb:
  url: ${MONGODB_URL}
  databaseName: shop
```

The connection string comes from an environment variable, so there are no secrets in the file. For the local container:

```bash
export MONGODB_URL="mongodb://localhost:27017/?directConnection=true"
```

## Our first migration

Our pretend shop stores each customer's name as one `fullName` field, and we'd like `firstName` and `lastName` instead. That's a change to the *data*, which is exactly what migrations are for:

```text
$ npx migrate-mongo create SplitCustomerNames
Created migrations/20261219081507-split-customer-names.js
```

The number at the front is the current UTC time, and migrations run in that order. Here's the migration:

```js
// @ts-check
import { defineMigration } from '@kevsoft/migrate-mongo';

export default defineMigration({
  async up(db, context) {
    const customers = db.collection('customers', { label: 'split' });

    const result = await customers.updateMany(
      { fullName: { $exists: true } },
      [{ $set: {
        firstName: { $arrayElemAt: [{ $split: ['$fullName', ' '] }, 0] },
        lastName: { $arrayElemAt: [{ $split: ['$fullName', ' '] }, 1] },
      } }],
    );

    context.logger.info(`Split ${result.modifiedCount} names`);
  },

  async down(db) {
    await db.collection('customers').updateMany(
      { firstName: { $exists: true } },
      { $unset: { firstName: '', lastName: '' } },
    );
  },
});
```

If you've used the Node.js MongoDB driver, that `db` will look very familiar. It follows the driver's API (`collection`, `updateMany`, `aggregate`, `createIndex` and so on), so there's not much new to learn. A few things are worth pointing out, though:

- **There's no session to manage.** Every call runs in the migration's transaction for you, when your cluster supports one. You don't need `client.startSession()`, which is why the second argument is `context` rather than the driver's `client`.
- **`defineMigration` doesn't do anything** at runtime. It just hands back what you give it, so your editor knows what `db` and `context` are. Along with `// @ts-check`, you get completion and red squiggles as you type.
- **The `label`** gives the operation a name, and adds its counts to the migration's results. You'll see why that's nice in a second.

Let's see what's pending, then apply it:

```text
$ npx migrate-mongo status
 ID              Name                  State    Batch  Applied
 20261219081507  split-customer-names  pending
1 pending migration(s).

$ npx migrate-mongo up
Acquired lock (run 021e3d6da5404750a2f58a24d4a4faab).
▶ 20261219081507 split-customer-names
  info: Split 500 names
✔ 20261219081507 split-customer-names   (0.09s, transaction)
    split  matched 500 · modified 500 · upserted 0
    1 operation(s) recorded – migrate-mongo show 20261219081507
Applied 1 migration(s) in batch 1.
```

Those counts didn't come from my log line. They're what MongoDB reported back, and they've been saved with the migration. If you've read my [C# migrations post](https://kevsoft.net/2026/10/26/mongodb-migrations-in-csharp.html), you'll know this is my favourite bit. Every write through `db` is recorded, so months from now `show` can still tell you exactly what ran:

```text
$ npx migrate-mongo show 20261219081507
20261219081507 split-customer-names
  State     applied (batch 1, up, transaction)
  Applied   2026-12-19 08:15:14 by kev@laptop (0.06s)
  Source    js migrations/20261219081507-split-customer-names.js

Results
  split  { matched: 500, modified: 500, upserted: 0 }

Operations
  1. updateMany customers [split]  matched 500 · modified 500 · upserted 0  (0.01s)
       filter: { fullName: { $exists: true } }
       update: [{ $set: { firstName: { $arrayElemAt: [{ $split: ["$fullName", " "] }, 0] }, lastName: { $arrayElemAt: [{ $split: ["$fullName", " "] }, 1] } } }]
```

Run `up` again and nothing happens, as the migration is recorded as applied. It's also checksummed, so if someone edits it after it's been applied, `up` will stop and tell them off. Write a new one instead.

## Wait, this isn't running on Node?

Nope. The tool has a JavaScript engine built in, and it runs your scripts itself. That sounds like an odd choice at first, but it buys you a few things:

- **It behaves the same everywhere.** Your laptop, the CI runner and a Docker image with no Node.js in it all run the same engine with the same MongoDB driver.
- **It's sandboxed.** A script can import its own helper files, but it can't read files outside the scripts folder, make network calls or start processes. Its only connection to anything is `db`.
- **It's the same engine as the C# migrations.** Same lock, same history, same checksums, same transactions.

The catch is that there's no `node_modules`. You can import your own helpers by relative path (`import { normalise } from '../lib/emails.js'`), but not npm packages, and there's no `fs`, `fetch` or `setTimeout`. For migrations, I've honestly not missed them. The [JavaScript Runtime](https://github.com/kevbite/Kevsoft.MigrateMongo.Tool/wiki/JavaScript-Runtime) page has the full details.

## Indexes as state, not steps

Now for indexes. I could write a migration that calls `createIndex`, and if you only ever add indexes, that's fine. The trouble starts when you want to *change* one. A TTL gets shorter, an index becomes unique, an index gets replaced by a better one. Each change becomes another migration, and a couple of years later nobody can tell you which indexes `orders` actually has without reading all of them. I went into this in much more detail in the [desired-state indexes post](https://kevsoft.net/2026/11/21/desired-state-mongodb-indexes-in-csharp.html).

So instead of steps, we describe the *state*. Files in `collections/` say which indexes a collection should have, and every `up` compares that with the server and makes only the changes needed to get there. Here's one file per collection:

```js
// collections/customers.js
// @ts-check
import { collection } from '@kevsoft/migrate-mongo';

export const customers = collection('customers', c => {
  c.indexes
    .add({ email: 1 }, { name: 'email_unique', unique: true, collation: { locale: 'en', strength: 2 } });
});
```

```js
// collections/orders.js
// @ts-check
import { collection } from '@kevsoft/migrate-mongo';

export const orders = collection('orders', c => {
  c.indexes
    .add({ customerId: 1, createdAt: -1 })
    .add({ reference: 1 });
});
```

```js
// collections/sessions.js
// @ts-check
import { collection } from '@kevsoft/migrate-mongo';

export const sessions = collection('sessions', c => {
  c.indexes
    .add({ lastSeenAt: 1 }, { expireAfter: '30d' })
    .add({ customerId: 1 });
});
```

The keys are written just like you'd write them in `mongosh`, and the options are the ones `createIndex` takes. The only extra is `expireAfter`, which takes a friendly duration like `'30d'` instead of making you work out that's 2,592,000 seconds. The collation with `strength: 2` makes the email index case-insensitive, so `sam@example.com` and `Sam@Example.com` count as the same customer.

Before we run anything, `plan` shows what `up` would do:

```text
$ npx migrate-mongo plan
  ⟳ customers
      + create   email_unique   { email: 1 }  unique, collation { locale: "en", strength: 2 }
  ⟳ orders
      + create   customerId_1_createdAt_-1   { customerId: 1, createdAt: -1 }
      ! keep     status_1                    not declared (prune: report)
  ⟳ sessions
      + create   lastSeenAt_1   { lastSeenAt: 1 }  expireAfterSeconds 2592000
      + create   customerId_1   { customerId: 1 }
Would change 3 collection(s).
```

There are two things I really like about that output.

First, look at what's *not* there. My `orders` collection already had a `reference_1` index that someone created ages ago. The tool matched it to the declared `{ reference: 1 }` and left it alone. It matches indexes on their keys, collation and partial filter, not their names, so an existing database gets adopted as it is.

Second, there's a `status_1` index nobody declared. By default the tool won't touch it, it just tells you it's there. That's the safe default when you're adopting a database for the first time.

`plan` exits with code `2` when there's work to do, which is handy for gating a deploy. Now let's apply it:

```text
$ npx migrate-mongo up
Acquired lock (run 3b3f32fa6ac8464a9ea0dfdd7881323b).
⟳ customers
  + create   email_unique   { email: 1 }  unique, collation { locale: "en", strength: 2 }
✔ customers   (0.13s)
⟳ orders
  + create   customerId_1_createdAt_-1   { customerId: 1, createdAt: -1 }
✔ orders   (0.12s)
⟳ sessions
  + create   lastSeenAt_1   { lastSeenAt: 1 }  expireAfterSeconds 2592000
  + create   customerId_1   { customerId: 1 }
✔ sessions   (0.23s)
Changed 3 collection(s).
```

Notice that it's the same `up` command. It runs any pending migrations first, then brings every collection in line with its definition, all under the same lock. Your pipeline doesn't need a separate step.

## Changing our minds

This is where desired state really earns its keep. Let's make two changes at once. Thirty days of sessions is too many, and order references should be unique:

```js
// collections/sessions.js
.add({ lastSeenAt: 1 }, { expireAfter: '7d' })
```

```js
// collections/orders.js
.add({ reference: 1 }, { unique: true })
```

```text
$ npx migrate-mongo plan
  ⟳ customers   in sync
  ⟳ orders
      ~ modify   reference_1   unique: false → true
      ! keep     status_1      not declared (prune: report)
  ⟳ sessions
      ~ modify   lastSeenAt_1   expireAfterSeconds 2592000 → 604800
Would change 2 collection(s).
```

Both of those say `modify`, not drop and create. If you've ever tried to change a TTL with `createIndex`, you'll have met `IndexOptionsConflict`. The usual fix is to drop the index and create it again, leaving the collection without it while it builds. The tool knows that [`collMod`](https://www.mongodb.com/docs/manual/reference/command/collMod/) can change a TTL in place, and that it can make an index unique in place too (on MongoDB 6.0 or later), so that's what it does.

Let's run it:

```text
$ npx migrate-mongo up
Acquired lock (run e38821317158481db32411e317c7254a).
✔ customers   (in sync)
⟳ orders
✖ orders: MongoCommandException: Command collMod failed: Cannot convert the index to unique. Please resolve conflicting documents before running collMod again.
    3 operation(s) recorded, 1 failed – migrate-mongo show orders
✖ Collection orders failed.
```

Ah. Our data had other ideas. A couple of order references turned up more than once, so MongoDB refused to make the index unique. That's exactly what we want, though. The index is left exactly as it was and nothing was dropped.

## Fixing the data with a migration

Fixing data is a migration's job. This one keeps the oldest order's reference as it is and gives each duplicate a suffix:

```text
$ npx migrate-mongo create RenumberDuplicateOrderReferences --minimal
Created migrations/20261219081538-renumber-duplicate-order-references.js
```

```js
// @ts-check
import { defineMigration } from '@kevsoft/migrate-mongo';

export default defineMigration({
  async up(db, context) {
    const orders = db.collection('orders', { label: 'renumbered' });

    // The oldest order keeps its reference; the rest get -2, -3, ...
    const duplicates = await orders.aggregate([
      { $sort: { createdAt: 1 } },
      { $group: { _id: '$reference', ids: { $push: '$_id' } } },
      { $match: { 'ids.1': { $exists: true } } },
    ]).toArray();

    const renames = duplicates.flatMap(d => d.ids.slice(1).map((id, i) => ({
      updateOne: { filter: { _id: id }, update: { $set: { reference: `${d._id}-${i + 2}` } } },
    })));

    if (renames.length > 0) {
      await orders.bulkWrite(renames);
      context.results.note(`Renumbered duplicates of ${duplicates.map(d => d._id).join(', ')}`);
    }
  },
});
```

There's no `down` here on purpose. Once we've renumbered references, we can't really un-renumber them, so leaving `down` out means the tool will refuse to roll this one back rather than pretend it can.

Because migrations run before collection definitions, a single `up` fixes the data and *then* makes the index unique:

```text
$ npx migrate-mongo up
Acquired lock (run 346d0f2f558c4b75be721b75eaa48372).
▶ 20261219081538 renumber-duplicate-order-references
  info: Renumbered duplicates of ORD-101002, ORD-100417
✔ 20261219081538 renumber-duplicate-order-references   (0.13s, transaction)
    renumbered  inserted 0 · matched 3 · modified 3 · deleted 0 · upserted 0
    1 operation(s) recorded – migrate-mongo show 20261219081538
✔ customers   (in sync)
⟳ orders
  ~ modify   reference_1   unique: false → true
✔ orders   (0.04s)
⟳ sessions
  ~ modify   lastSeenAt_1   expireAfterSeconds 2592000 → 604800
✔ sessions   (0.02s)
Applied 1 migration(s) in batch 2 and changed 2 collection(s).
```

That's the split I keep coming back to: **migrations change data, definitions describe structure**.

One word of warning about that TTL change. Shortening a TTL can make an awful lot of documents expire in one go, so maybe don't do it at peak time.

## Catching hand-made changes

Picture the scene. There's an incident, someone opens Compass, bumps the sessions TTL down to a day to clear things out, and adds a reporting index while they're in there. Nobody tells anyone, because it's 2am.

`status --check` spots it:

```text
$ npx migrate-mongo status --check
 ID              Name                                 State    Batch  Applied              Results
 20261219081507  split-customer-names                 applied  1      2026-12-19 08:15:14  split: matched 500 · modified 500 · upserted 0
 20261219081538  renumber-duplicate-order-references  applied  2      2026-12-19 08:15:39  renumbered: inserted 0 · matched 3 · modified 3 · deleted 0…

 Collection  State    Reconciled           Changes
 customers   in sync  2026-12-19 08:15:25
 orders      in sync  2026-12-19 08:15:39  2 kept
 sessions    changes  2026-12-19 08:15:40  1 modify
1 collection(s) out of line with their definitions.
```

It exits with `2`, so running it on a schedule turns hand-made drift into a failed job instead of a surprise. `sessions` is out of line because its TTL no longer matches what we declared. `orders` still counts as in sync, because undeclared indexes are only *reported* for now: the old `status_1`, and the new reporting index.

Once you trust your definitions, you can be stricter about undeclared indexes. Let's do two things. The reporting team looks after their own indexes, so we'll tell the tool to leave anything starting with `adhoc_` alone. And everything else that isn't declared should be hidden:

```js
// collections/orders.js
c.indexes
  .add({ customerId: 1, createdAt: -1 })
  .add({ reference: 1 }, { unique: true })
  .ignore('adhoc_*');
```

```yaml
# migrate-mongo.yaml
indexes:
  prune: hide
```

```text
$ npx migrate-mongo up
Acquired lock (run f609ee2043ac43c789f3be67760ab7ad).
✔ customers   (in sync)
⟳ orders
  - hide     status_1   not declared
✔ orders   (0.03s)
⟳ sessions
  ~ modify   lastSeenAt_1   expireAfterSeconds 86400 → 604800
✔ sessions   (0.02s)
Changed 2 collection(s).
```

The TTL is back to what we declared, and `status_1` is now [hidden](https://www.mongodb.com/docs/manual/core/index-hidden/). A hidden index isn't used by the query planner, but MongoDB keeps it up to date on every write. If a query suddenly falls off a cliff because it was secretly relying on it, you just declare it again and it's unhidden instantly, with no rebuild. If nobody misses it, it's dropped for real after a week (`dropHiddenAfter`). It's a much calmer way to delete an index than `dropIndex` and crossed fingers.

You can also go all the way with `prune: drop`, which records each index's full definition before dropping it. I'd still start with `hide`, though.

## Keeping production safe from rebuilds

Not every change can happen in place. Say draft orders don't get a reference until checkout, so we want the unique index to skip documents without one. The obvious answer is `sparse`:

```js
.add({ reference: 1 }, { unique: true, sparse: true })
```

`collMod` can't change `sparse`, so the only way to get there is to drop the index and create it again. While it rebuilds, there's no index, and for a unique index, no constraint either. That might be fine on your laptop, but I'd like production to say no. Environments in the config can do exactly that:

```yaml
environments:
  prod:
    mongodb:
      url: ${PROD_MONGODB_URL}
    indexes:
      onRebuild: fail
```

```text
$ npx migrate-mongo plan --env prod
  ⟳ customers   in sync
  ⟳ orders
      ↻ rebuild  reference_1   sparse: false → true (drop, then create)   ✖ blocked: indexes.onRebuild is fail
      ! keep     status_1      hidden; dropped after 2026-12-26 08:15
  ⟳ sessions   in sync
error: orders: rebuilding reference_1 drops it before the new one builds, and indexes.onRebuild is fail. A new name alone won't build it alongside the old one: MongoDB doesn't allow two indexes with the same keys, collation and partial filter. Give the declared index a new name and a partial filter or collation, or run with --allow-rebuild orders.reference_1.
✖ Would change 1 collection(s).
```

That exits with `4` before touching anything. As the error says, we can either approve this one rebuild with `--allow-rebuild orders.reference_1` at a quiet time, or build a new index alongside the old one. To do that, the new index needs a different identity, and a [partial filter](https://www.mongodb.com/docs/manual/core/index-partial/) gives it one. It's a better fit here anyway, as `sparse` still indexes a field that's set to `null`:

```js
.add({ reference: 1 }, {
  name: 'reference_unique',
  unique: true,
  partialFilterExpression: { reference: { $type: 'string' } },
})
```

```text
$ npx migrate-mongo up --env prod
Acquired lock (run bf1827efbf2a4a9693b4d88548aaeae4).
✔ customers   (in sync)
⟳ orders
  + create   reference_unique   { reference: 1 }  unique, partialFilterExpression { reference: { $type: "string" } }
  - hide     reference_1        not declared
✔ orders   (0.14s)
✔ sessions   (in sync)
Changed 1 collection(s).
```

The new index is built first, and only then is the old one hidden. The tool always does it in that order: new indexes first, removals last.

One gotcha worth knowing: a hidden *unique* index still enforces its unique constraint. Hiding is about queries, not writes, so the old `reference_1` carries on enforcing its rules until it's finally dropped.

And `show orders` puts the whole story on one screen:

```text
$ npx migrate-mongo show orders
orders (collection)
  State      in sync
  Reconciled 2026-12-19 08:15:58 by kev@laptop (0.11s)
  Source     js collections/orders.js

Indexes
  _id_                       { _id: 1 }
  status_1                   { status: 1 }  hidden  undeclared, hidden 2026-12-19 08:15
  reference_1                { reference: 1 }  unique, hidden  undeclared, hidden 2026-12-19 08:15
  customerId_1_createdAt_-1  { customerId: 1, createdAt: -1 }
  adhoc_status_report        { status: 1, createdAt: -1 }  ignored
  reference_unique           { reference: 1 }  unique, partialFilterExpression { reference: { $type: "string" } }

Pending
  ! keep     status_1      hidden; dropped after 2026-12-26 08:15
  ! keep     reference_1   hidden; dropped after 2026-12-26 08:15

History
 At                   ID      Name                   Event       Batch  Run       Host    Error
 2026-12-19 08:15:25  orders  collections/orders.js  reconciled         3b3f32fa  laptop
 2026-12-19 08:15:33  orders  collections/orders.js  failed             e3882131  laptop  MongoCommandException: Command collMod failed: Cannot convert the index to unique. Please resolve conflicting documents before running collMod again.
 2026-12-19 08:15:40  orders  collections/orders.js  reconciled         346d0f2f  laptop
 2026-12-19 08:15:50  orders  collections/orders.js  reconciled         f609ee20  laptop
 2026-12-19 08:15:58  orders  collections/orders.js  reconciled         bf1827ef  laptop
```

You can see every index, including the hidden ones and when they'll go, and the one we told it to ignore. The history at the bottom is every run that touched `orders`, along with the file that declared it, and yes, that includes the one where our duplicates got in the way.

## Running it from CI

Because the tool comes from npm, a pipeline only needs Node. Here's a GitHub Actions sketch that type checks the scripts, then applies them to production:

{% raw %}
```yaml
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run typecheck

  migrate:
    needs: check
    runs-on: ubuntu-latest
    environment: production
    env:
      PROD_MONGODB_URL: ${{ secrets.PROD_MONGODB_URL }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npx migrate-mongo validate --env prod
      - run: npx migrate-mongo up --env prod
```
{% endraw %}

`npm run typecheck` runs TypeScript over every script without emitting anything, so a typo in a method name fails the build instead of the deploy. `validate` fails if anyone has edited a migration that's already been applied.

## Or wrap it all up in a container image

The npm route is handy when Node's already on the machine. But if I'm honest, my favourite way to ship these migrations is in a container image.

The tool publishes a `-bundle` image that has the tool and nothing else. There's no .NET, no Node.js, and not even a shell. Because the scripts run inside the tool, that's all they need. You can try it straight away by mounting your folder into it:

```bash
docker run --rm -v "$PWD:/src" -e MONGODB_URL ghcr.io/kevbite/migrate-mongo:latest-bundle status
```

One thing to watch: inside a container, `localhost` is the container itself, so if MongoDB is running on your machine, use `host.docker.internal` in the connection string instead.

Mounting a folder is fine on your laptop, but the real fun starts when you bake the migrations *into* an image. It's a four-line Dockerfile:

```dockerfile
# Pin a version tag for real, rather than latest-bundle.
FROM ghcr.io/kevbite/migrate-mongo:latest-bundle
COPY migrate-mongo.yaml ./
COPY migrations/ migrations/
COPY collections/ collections/
# and any folders of shared helpers, e.g. COPY lib/ lib/
```

Notice there's no `npm install` and no build step. The scripts are copied in as they are. Build it, tag it with the commit it came from, and run it:

```bash
docker build -t shop-migrations:4f2c9e1 .
docker run --rm -e PROD_MONGODB_URL shop-migrations:4f2c9e1 up --env prod
```

Here's that image pointed at a brand-new, empty database:

```text
Acquired lock (run 35ef31767c684249a883e7913db8ee7b).
▶ 20261219081507 split-customer-names
  info: Split 0 names
✔ 20261219081507 split-customer-names   (0.01s, transaction)
    split  matched 0 · modified 0 · upserted 0
    1 operation(s) recorded – migrate-mongo show 20261219081507
▶ 20261219081538 renumber-duplicate-order-references
✔ 20261219081538 renumber-duplicate-order-references   (0.01s, transaction)
⟳ customers
  + create-collection collection
  + create            email_unique   { email: 1 }  unique, collation { locale: "en", strength: 2 }
✔ customers   (0.09s)
⟳ orders
  + create-collection collection
  + create            customerId_1_createdAt_-1   { customerId: 1, createdAt: -1 }
  + create            reference_unique            { reference: 1 }  unique, partialFilterExpression { reference: { $type: "string" } }
✔ orders   (0.08s)
⟳ sessions
  + create-collection collection
  + create            lastSeenAt_1   { lastSeenAt: 1 }  expireAfterSeconds 604800
  + create            customerId_1   { customerId: 1 }
✔ sessions   (0.07s)
Applied 2 migration(s) in batch 1 and changed 3 collection(s).
```

Every migration in order, then every collection with exactly the indexes we ended up with. No replaying the TTL change or the sparse rebuild, just the state we asked for.

So why do I like this so much? Let me count the ways:

- **It runs the same everywhere.** Your laptop, the CI runner, staging and production all run the same tool, the same MongoDB driver and the same scripts, byte for byte. "Well, it worked on my machine" stops being a thing.
- **It's an artefact you can version.** Tag it with the commit SHA, and the image you ran against staging is *exactly* the one you run against production. You promote it rather than rebuild it, and "which migrations went out in that release?" is answered by the tag.
- **It's repeatable.** As you can see above, an empty database gets the whole lot in one go. That makes it great for standing up a new environment, a preview environment per pull request, or a fresh database for your integration tests, and they'll all look like production.
- **Deploy agents don't need anything installed.** No Node, no npm, no .NET. Anything that can run a container can run your migrations: a Kubernetes Job, an ECS task, or `docker compose` on your laptop. The one-off Fargate task from my [GitHub Actions post](https://kevsoft.net/2026/11/02/mongodb-migrations-in-csharp-from-github-actions.html) works just the same with this image.
- **It's small and locked down.** Mine came out at under 100MB. It's built on Ubuntu chiseled, with no shell or package manager, and runs as a non-root user. If someone does get into it, there's not a lot for them to play with. That sits nicely alongside the sandbox the scripts already run in.
- **The secrets stay out.** The image only has `${PROD_MONGODB_URL}` in its config. The real connection string turns up as an environment variable when it runs, so one image works for every environment and there's nothing sensitive baked into it.

There's one thing the image won't do for you, and that's type checking. The tool strips the types and runs the code, so keep `npm run typecheck` in CI and build the image after it passes. Pin the base image to a version too, ideally the same one as in your `package.json`, so what you type checked is what runs.

## Wrapping up

So there you have it: migrations and desired-state indexes, all in JavaScript, with no .NET project in sight. To recap:

- **Migrations change data.** They use an API you already know from the Node.js driver, run in a transaction where they can, and record every write so you can see what they did later.
- **Collection definitions describe structure.** You say which indexes a collection should have, and `up` works out the difference every time.
- **Changes happen in place where they can.** TTLs, hiding and making an index unique all use `collMod`, with no rebuild.
- **Rebuilds are spelled out**, and production can refuse them.
- **Undeclared indexes are reported, hidden or dropped**, and hiding gives you a week to change your mind.
- **Hand-made drift shows up** in `status --check`.
- **Bake it into a container image** and the same migrations run the same way everywhere, from a tag you can promote.

The [Getting Started with JavaScript](https://github.com/kevbite/Kevsoft.MigrateMongo.Tool/wiki/Getting-Started-JavaScript) guide is a five-minute version of this post, and the [JavaScript API](https://github.com/kevbite/Kevsoft.MigrateMongo.Tool/wiki/JavaScript-API) and [Indexes](https://github.com/kevbite/Kevsoft.MigrateMongo.Tool/wiki/Indexes) pages in the wiki have all the details.

Are you managing MongoDB indexes from a Node project at the moment? Migrations, a script in the app's startup, or something else entirely? I'd love to hear how you're doing it in the comments.
