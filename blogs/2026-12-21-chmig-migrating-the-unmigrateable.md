---
title: "chmig: Migrating the unmigrateable"
date: "2026-12-21T16:10:56.673Z"
author: "Colton Shepard"
category: "Product"
excerpt: "Heroku no longer gives access to its WAL bucket, the easy way to migrate off it. chmig is a new open-source tool that migrates Postgres off locked-down platforms with low downtime, using triggers instead of logical replication, in four commands."
---

# chmig: Migrating the unmigrateable

One of the easiest to overlook considerations in choosing a database has always been vendor lock-in. If your database provider doesn’t give you full access to do whatever you need, then moving can be hard. We’ve got far too many calls that open with “So our database provider turned evil…”, and while it’s nice to be able to help, it’s not really a situation we want to see people in.

Heroku has been a particularly interesting example here. Despite offering a managed Postgres solution for a long time, they have never seen fit to expose many key features, leading to their product becoming something of a walled garden. Fundamental features like logical replication, full access to contrib modules, and comprehensive access to server settings were kept under lock and key. The lack of logical replication was the big blocker for migrations, as most such tools are built around various replication features. There was a trick to it, though. You needed to use a secret undocumented option: put in a support case asking for access to the S3 bucket where they keep the Postgres WAL logs, and from there it was easy.

Once you had access, you just needed to run `amcheck` and hope it didn’t find anything, stand up a replica, copy the schema over, open a replication slot and take a checkpoint in the same transaction, copy over a base snapshot of your data, recreate roles and ownership to move away from Heroku’s abstractions, start replaying WAL from the checkpoint you established, wait for catch-up, set the source database to readonly, cut over, hope you didn’t miss anything, and frantically fix what you did. I ran a dozen or two of these over the years, and aside from the times amcheck did find something, this was all it took.

As it turns out, my definition of “easy” is perhaps somewhat skewed, but in all honesty, this was about as simple as a database migration got for most of my career. Sure, there were tools for automating this process, but I never actually got any of them to work beyond maybe a terabyte of data, which just isn’t that big as Postgres instances go.

Unfortunately, our customers have kindly informed us that Heroku has thrown away the key; they no longer offer access to the S3 bucket on demand. Whatever their reasons, the easy way is gone.

Luckily, we’ve built an open source migration tool, [chmig](https://github.com/ClickHouse/chmig), to help customers stuck in this situation to escape to a more open platform such as ClickHouse Managed Postgres. The [GitHub repo](https://github.com/ClickHouse/chmig) includes instructions and everything you need to run it. We considered building something on top of [Bucardo](https://bucardo.org/Bucardo/), the powerful async Postgres replication tool, but it’s a mountain of Perl spaghetti, and we wanted more flexibility to add features. The trigger-based approach was definitely the least bad way through, so we decided to build something new along those lines.

Here’s how it works, and what you’ll need to do at each step of the way:

## Phase 1: Preflight Checks

This is the part where you have to do the most work, but it’s not too bad.

First, you’ll need to set up `chmig` in a VM or dyno of your choice. We’ve got [instructions](https://github.com/ClickHouse/chmig#deploy-as-a-heroku-app) for that, and it should be pretty simple.

Next, you’ll need a destination database. I’m using [ClickHouse Managed Postgres](https://clickhouse.com/cloud/postgres) for this example, largely because I like being on NVMe local storage (and because it’s convenient), but any database where you have sufficiently privileged access is a valid destination. Make sure it has plenty of disk space, and preload it with the Postgres roles and extensions you want to use, as we don’t fetch those automatically. This is largely deliberate on our part due to the next step.

I’d recommend auditing your database users and permissions at this point. Heroku has a lot of helpful abstractions around Postgres roles, and it’s fairly common to discover that they aren’t set up quite the way you expect.

You also need to ensure that there are no DDL changes on the source database while migrating, including the creation of new partitions (such as with `pg_partman`), so if you have daily or hourly partitions, precreate a few extra to be safe.

If you have >500 tables or use row-level security, I’d suggest being particularly thorough in testing before trying for a production migration. These are scenarios where this tooling may experience difficulties or unexpected behavior, but this is highly situational.

## Phase 2: Initial Setup

It’s time to do a readiness check and initial setup on the database.

<pre><code type='click-ui' language='bash'>
chmig setup
</code></pre>

This command will emit current readiness. You will likely get some FAIL or WARN items to address on the first run. Expected failures will include missing primary keys on legacy tables, extensions to create that got overlooked, and the like. Once those pass or are overridden, it will proceed with setting up your destination schema. This replaces the following manual steps that were previously necessary:

1. Confirm `pg_dump` version compatibility
1. Check table eligibility (primary key or unique indexes, no inheritance-based partitioning)
1. Verify migrator role permissions
1. Validate extension existence and version
1. Confirm destination database is empty
1. Create destination schema
1. Disable non-primary-key indexes on destination
1. Disable destination triggers
1. Run `amcheck` and other primary key validation tooling
1. Create capture triggers and delta tables for CDC
1. Perform state bookkeeping

Don’t overlook `amcheck` if you’re migrating manually. Over the years, collation changes and `glibc` version changes, combined with certain upgrade paths, have introduced the chance for primary key corruption. I’ve seen such issues once or twice when moving from Heroku databases, and while it’s extremely rare, it’s always a serious consideration.

## Phase 3: Initial Copy

Now that we’re ready, we need to copy over the base data. This one’s really simple:

<pre><code type='click-ui' language='bash'>
chmig run --workers 4
</code></pre>

Here’s the manual steps it replaces:

1. Create a replication slot and matching checkpoint
1. Use `pg_dump` and restore to copy over base data
1. Wait for dump to complete
1. Re-enable indexes on the destination

`chmig` replaces logical replication with triggers that mirror write activity to tables we’ll replay from later, so we don’t need to worry about changes happening while the dump runs. Throughout this stage of the process, the only impact to your app should be increased database load from the migration.

## Phase 4: Continuous Replication

Normally, this would be where a lot of the difficulty lies. Fortunately, the command we ran in phase 3 took care of all of this for us. It replaces these steps:

1. Start ongoing replication of changes
1. Wait for catchup

This is historically the really hard part. Almost every time I’ve had a migration fail or stall, it’s happened here. There are a few things that make it particularly difficult:

- Keeping up with changes. Many tools fall behind here
- Disk growth can run away on the source if replication can’t keep up
- TRUNCATE operations can magnify deletes when using logical replication. `chmig` has special TRUNCATE handling to avoid the issue, but it matters if you’re using this checklist for a manual migration

## Phase 5: Cutover

Alas, this is not a reasonable step to fully automate, so we have to put in a bit of work here too. This phase is probably best carried out in a maintenance window, or at least when your users aren’t looking. I usually budget 30 minutes for these as a strict minimum, although it’s almost always overkill.

First, we need to stop writes to the source database. Scale to zero any dynos that write, turn maintenance mode on in your app, pause your schedulers, and do whatever else is needed to stop your typical write sources. `chmig` will attempt to pause writes later, but there’s only so much it can do to enforce that pause at the Postgres level with the tools available on Heroku.

If you’re using `pgbouncer`, restarting it or issuing a `PAUSE` and `KILL` to kill existing connections would be sensible here.

Now, we can cut over.

<pre><code type='click-ui' language='bash'>
chmig cutover
</code></pre>

Note that, on larger databases, the verification step can take an excessive amount of time. You may wish to consider this alternative, and add manual verification to your satisfaction:

<pre><code type='click-ui' language='bash'>
chmig cutover --no-verify
chmig verify --static --checksum --timeout 7200
</code></pre>

This command replaces the following traditional steps:

1. Check that all indexes are created and ready on destination
1. Remove write capabilities from all roles on source
1. Wait for long-running transactions to end
1. Drain the internal queue of replicated activity
1. Run checksums to confirm that all data is migrated correctly
1. Sync sequences
1. Re-enable triggers on destination

Once it’s done, you’re ready to go. Test the new database further if desired, point your app at it, and turn the app back on!

Once you’re satisfied that the new database is running well, you can clean up `chmig` triggers and bookkeeping tables with this command:

<pre><code type='click-ui' language='bash'>
chmig cleanup --target-too
</code></pre>

Note that it will eliminate the ability to use `chmig revert` to back out, so only `cleanup` when you’re sure it’s time.

## Phase 6: Enjoying Your New ClickHouse Managed Postgres Database

This phase is left as an exercise for the reader.

## What did this get us?

Here’s where a blog traditionally has a summary, so I might as well throw one in too.

We cut down a huge pile of fiddly operations to infrastructure setup, database review, and running 4 commands with the hard parts automated and checked. Not bad…

It’s also pretty neat to be able to migrate off a locked-down platform with low downtime. If your database provider suddenly chooses to lock you in, you now have an option to escape and restore full control of your data.

The `chmig` repo’s [here](https://github.com/ClickHouse/chmig). If you end up using it or have any ideas to improve it, let us know! We’re always excited to know how our tools benefit the community!


---

## Get started with ClickHouse Managed Postgres today

Interested in seeing how ClickHouse Managed Postgres works on your data? Get started with ClickHouse Cloud in minutes and receive $300 in free credits.

[Sign up](https://console.clickhouse.cloud/signUp?intent=pg&loc=blog-cta-3480-get-started-with-clickhouse-managed-postgres-today-sign-up&utm_blogctaid=3480)

---