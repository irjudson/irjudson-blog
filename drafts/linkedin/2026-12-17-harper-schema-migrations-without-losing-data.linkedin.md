When the schema of a Harper database is changed, stored records are not modified — but data outside the active schema is silently discarded by the first full write to a record. No delete is issued and no error is logged.

A plugin, harper-schema-migrations, was written to make schema changes reversible. Each record's transform is round-trip checked: up is applied, then down, and whatever does not survive the round trip is set aside in a side table, in the same transaction as the record. On downgrade, unchanged values are restored from the originals, and values edited under the new schema keep the edits.

The plugin was fault-tested on throwaway nodes with generated data:

→ A migration of 20,000 records was killed with kill -9 three times; on restart it completed, and every record came back exactly.
→ A transform failing on 2 records out of more than 20,000 was dry-run first; the two records were named and nothing was changed.
→ Two nodes were upgraded one at a time and downgraded at once; all 20,255 records matched on both.

Several limitations apply. The application is down while records migrate. Writes are blocked only over HTTP; Harper's Operations API and MQTT can still write. Table renames, primary-key changes, blob fields, expiring tables and sharded tables are not supported or not tested. The plugin is version 0.1.0, tested with Harper 5.4.5.

The behavior, design, and tests are described in the article:
https://irjudson.org/software/technical/2026/12/17/harper-schema-migrations-without-losing-data.html

The plugin is available at:
https://github.com/irjudson/harper-schema-migrations

#Harper #Database #SchemaMigrations #NodeJS #OpenSource
