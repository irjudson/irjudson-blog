---
title: "Changing a Harper Schema Without Losing Data"
date: 2026-12-17
categories: [Software, Technical]
tags: ["harper", "database", "schema", "migrations", "open source", "memento"]
description: "Harper keeps your records when the schema changes. Your next write might not. Why schema migrations need a way back, and a plugin that gives Harper one."
---

Upgrading a schema is easy. Going back is where you find out what you threw away.

I'm moving memento, my local-first AI supervisor, onto [Harper](https://harper.fast). It's a nice fit: database, cache, API and messaging in one Node process, and two nodes can replicate to each other. But memento changes a lot, and its data is my tasks, my reminders and my conversations. I want to change the schema on a Tuesday, decide it was a bad idea on Thursday, and still have everything I wrote on Wednesday.

Harper doesn't do that for you. So now there's a plugin: [harper-schema-migrations](https://github.com/irjudson/harper-schema-migrations).

---

## What Harper does when the schema changes

Less than you'd think. And that's mostly good.

You edit `schema.graphql`, restart, and Harper applies the new schema. It does not touch your records. Remove a field and the old value is still sitting in the record. Remove a whole table, declare it again later, and the records come back.

So nothing is lost.

Until you write.

Here's a person, stored under a schema with `first` and `last`:

```json
{"id":"1","first":"Mary Ann","last":"Lee"}
```

I dropped `last` from the schema and restarted. Still there. Then the new version of the app did the most ordinary thing an app does, a full `PUT` of the record it knows about:

```json
{"id":"1","first":"Mary Ann"}
```

I put the old schema back. `last` is gone. Nobody ran a delete. Nothing logged an error.

That's the problem with "the database kept it." It kept it until the first save.

---

## Why you need a way back

Plenty of migration tools let you write a down migration. The trouble is what it can't know.

Say you merge `first` and `last` into `name`. The way back is to split on the space. Works great for Ada Byron. Mary Ann Lee comes back as first name Mary, last name Ann.

No amount of cleverness in that function fixes it. The information isn't in the new record anymore. So "just write a down migration" really means "lose a little data, quietly," and the fallback is to restore a backup. Which throws away everything written since the upgrade.

Pick one: your old data or your new data.

I didn't want to pick.

---

## Keep what doesn't fit

The trick is to stop asking the transform to be perfect.

For every record, the plugin runs your `up`, then immediately runs your `down` on the result and compares it to the original. Whatever doesn't match goes in a side table, in the same transaction as the record. Ada matches, so she needs nothing. Mary Ann doesn't, so her real first and last names get set aside.

On the way back, the plugin runs `down` and then checks the side table. If the value is one you haven't touched since, you get the original. If you changed it in the new version, your change wins.

It works the other way too. Fields that only exist in the new version get kept when you downgrade, and come back when you upgrade again.

---

## What it looks like

Each version is a folder with the whole schema in it. Install it and make the first one:

```bash
npm install github:irjudson/harper-schema-migrations
npx harper-schema new initial
```

Put your current schema in `migrations/0001_initial/schema.graphql`, then make it the active one with `npx harper-schema use 1`. Add the plugin to `config.yaml`, after `graphqlSchema`:

```yaml
graphqlSchema:
  files: 'schema.graphql'
harper-schema-migrations:
  package: 'harper-schema-migrations'
rest: true
```

If you already have data, add `baseline: 1` under the plugin so it knows which version those records are.

Now change something. `npx harper-schema new one_name` copies the schema into the next folder. I replaced `first` and `last` with a required `name`, and asked it to check my work:

```
$ npx harper-schema check
0002_one_name: data.Person: name becomes required going up; add an up() for it
```

Fair. So, `migrate.js`, next to the schema:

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

Yes, that's the bad `down` from before. Leave it bad.

Run `npx harper-schema use 2` and restart Harper:

```json
{"id":"1","name":"Mary Ann Lee"}
{"id":"2","name":"Ada Byron"}
```

While on version 2, I renamed Ada Byron to Ada Lovelace and added Grace Hopper. Then `npx harper-schema use 1`, restart:

```json
{"id":"1","first":"Mary Ann","last":"Lee"}
{"id":"2","first":"Ada","last":"Lovelace"}
{"id":"3","first":"Grace","last":"Hopper"}
```

Mary Ann is whole. Ada kept her new name. Grace, who never existed in version 1, is there anyway.

---

## Trying to break it

A migration tool you've only seen succeed isn't one you should trust. So it got some abuse, on throwaway Harper nodes with made-up data:

- **Pull the plug.** `kill -9` in the middle of migrating 20,000 records, three times. Start it again and it finishes. Or start it with the old version and it turns around. Every record came back exactly.
- **Bad data.** A transform that blows up on 2 records out of more than 20,000. Every record gets a dry run first, so it names the two and changes nothing.
- **Two nodes.** Upgrade one at a time, then downgrade both at once. All 20,255 records matched on both.

It found real bugs, too. Delete a record, reuse its id, downgrade, and the new record picked up the dead one's data. And when a migration failed, Harper kept right on serving the table. Both fixed. A failed migration now gets you a 503 instead of a surprise.

---

## What it won't do

- Your app is down while records migrate. This isn't a zero-downtime tool.
- It only blocks HTTP when the schema and the records disagree. Harper's Operations API and MQTT can still write.
- It won't rename a table or change a primary key.
- I haven't tested blob fields, expiring tables or sharded tables. If you have them, try it on a copy first.

It's version 0.1.0, Apache 2.0, and tested with Harper 5.4.5. The [README](https://github.com/irjudson/harper-schema-migrations) has the rest of the limits.

Change your schema. Change your mind. Keep your data.
