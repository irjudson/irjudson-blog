---
title: "Reversible Schema Migrations in Harper: Design and Fault Testing"
date: 2026-12-17
categories: [Software, Technical]
tags: ["harper", "database", "schema", "migrations", "open source", "memento"]
description: "Harper keeps records when the schema changes; the first full write discards them. A migration plugin with verified round trips: design, fault tests, limits."
---

**Summary.** [Harper](https://harper.fast) applies schema changes without altering stored records, but data outside the active schema is silently discarded by the first full write to a record. A plugin, [harper-schema-migrations](https://github.com/irjudson/harper-schema-migrations), versions the schema, transforms records on upgrade and downgrade, and preserves what a transform cannot carry: each record's transform is round-trip checked, and the remainder is set aside in the same transaction. Under fault testing, migrations of 20,000 records interrupted with `kill -9` completed on restart with every record intact, and a two-node upgrade–downgrade cycle left all 20,255 records matching on both nodes. The plugin is version 0.1.0 and migrates records only while the application is stopped.

## Background

memento, a local-first AI supervisor, is being moved onto Harper: a database, cache, API and messaging server in one Node process, with replication between two nodes. The application changes frequently, and its data — tasks, reminders, conversations — must survive a schema upgrade, the reversal of that upgrade days later, and keep the writes made in between.

Harper has no migration mechanism of its own. The plugin described here supplies one.

## Behavior of Harper on a Schema Change

When `schema.graphql` is edited and Harper restarted, the new schema is applied and stored records are not modified. A field removed from the schema remains present in existing records. A table removed from the schema and declared again later returns with its records.

The records are therefore preserved — until the first write. The following was observed with a record stored under a schema having `first` and `last` fields:

```json
{"id":"1","first":"Mary Ann","last":"Lee"}
```

`last` was removed from the schema and Harper restarted. The stored value remained. The application then performed the most ordinary of writes, a full `PUT` of the record as the new version knew it:

```json
{"id":"1","first":"Mary Ann"}
```

When the original schema was restored, `last` was gone. No delete was issued and no error was logged. Preservation by inaction lasts only until the first save.

## The Limit of Down Migrations

A down migration cannot recover information that is no longer in the record. If `first` and `last` are merged into `name`, the reverse transform splits on a space: correct for "Ada Byron", wrong for "Mary Ann Lee", who comes back with first name "Mary" and last name "Ann". No refinement of the function repairs this; the information is absent from the new record. A lossy down migration therefore loses data silently, and the usual alternative — restoring a backup — discards every write made since the upgrade. Neither loss was acceptable.

## Design

The plugin does not require the transform pair to be lossless. It measures, per record, what the pair loses, and stores it.

On upgrade, `up` is applied to each record, `down` is applied to the result, and the outcome is compared with the original. Any difference is written to a side table in the same transaction as the record itself. A record whose round trip matches, such as Ada's, needs nothing; Mary Ann's original `first` and `last` are set aside.

On downgrade, `down` is applied and the side table is consulted. A value unchanged since the upgrade is restored from the original; a value changed under the new schema keeps the change. The mechanism is symmetric: fields that exist only under the new schema are retained through a downgrade and restored on the next upgrade.

## Usage

Each schema version is a folder containing the complete schema:

```bash
npm install github:irjudson/harper-schema-migrations
npx harper-schema new initial
```

The current schema goes in `migrations/0001_initial/schema.graphql` and is made active with `npx harper-schema use 1`. The plugin is declared in `config.yaml`, after `graphqlSchema`:

```yaml
graphqlSchema:
  files: 'schema.graphql'
harper-schema-migrations:
  package: 'harper-schema-migrations'
rest: true
```

For a node with existing data, `baseline: 1` under the plugin entry declares which version those records belong to.

A change begins with `npx harper-schema new one_name`, which copies the schema into the next folder. Here `first` and `last` were replaced with a required `name`, and the result checked:

```
$ npx harper-schema check
0002_one_name: data.Person: name becomes required going up; add an up() for it
```

The transforms go in `migrate.js`, next to the schema:

```js
export default {
	'data.Person': {
		up(r) {
			r.name = `${r.first} ${r.last}`;
			return r;
		},
		down(r) {
			[r.first, r.last] = r.name.split(' ');
			return r;
		},
	},
};
```

The `down` shown is the lossy split described above. It is left that way deliberately; the side table carries what it loses.

After `npx harper-schema use 2` and a restart:

```json
{"id":"1","name":"Mary Ann Lee"}
{"id":"2","name":"Ada Byron"}
```

While version 2 was active, record 2 was renamed from Ada Byron to Ada Lovelace and a record for Grace Hopper was added. After `npx harper-schema use 1` and a restart:

```json
{"id":"1","first":"Mary Ann","last":"Lee"}
{"id":"2","first":"Ada","last":"Lovelace"}
{"id":"3","first":"Grace","last":"Hopper"}
```

Record 1 was restored exactly. Record 2 kept the rename made under version 2. Record 3, which never existed under version 1, is present.

## Fault Testing

A migration tool that has only been seen succeeding has not been tested. The following was run on throwaway Harper nodes with generated data:

- **Interruption.** A migration of 20,000 records was killed with `kill -9` three times. On restart the migration completed; started instead with the old version active, it reversed. Every record came back exactly.
- **Failing transform.** A transform raising an error on 2 records out of more than 20,000. Every record is dry-run before anything is written, so the run named the two records and changed nothing.
- **Two nodes.** Nodes were upgraded one at a time, then downgraded both at once. All 20,255 records matched on both nodes.

Two defects were found by this testing and corrected. A record created under a reused id received, after a downgrade, the side-table data of the deleted record that had held that id. And a failed migration left Harper serving the affected table; a failed migration now answers with a 503 instead.

## Limitations

- Records are migrated while the application is down. This is not a zero-downtime mechanism.
- Writes are blocked only over HTTP while the schema and the records disagree. Harper's Operations API and MQTT can still write.
- Table renames and primary-key changes are not supported.
- Blob fields, expiring tables and sharded tables have not been tested. On data sets that use them, a trial on a copy is advised.

## Availability

The plugin is version 0.1.0, licensed Apache 2.0, and tested with Harper 5.4.5. Source, documentation and the full list of limits are at [irjudson/harper-schema-migrations](https://github.com/irjudson/harper-schema-migrations).
