---
title: Why Electric for Lakebase, checked hop by hop
description: "Electric's Lakebase architecture, checked arrow by arrow: reads sync down, writes remain application work, and the integration is still a direction."
pubDate: 2026-11-30
tags: [lakebase, lakebase-series, postgres, databricks, electric, pglite, agents, sync]
draft: false
blygId: 5066e77wdzkd6bqvq53cznnssa
---

*Lakebase, part 4 of 5.* The interesting arrow points uphill.

The architecture in the [Electric announcement](https://www.databricks.com/blog/electric-joins-databricks-bring-wasm-postgres-ai-agent-sandboxes) has three boxes: Lakebase runs Postgres at production scale, PGlite puts WASM Postgres in an agent's sandbox, and Electric keeps them in sync. I wanted one boring answer from that exciting picture: when the agent changes its local database, what carries the row back up?

As of 2026-11-30, your application does.

I still think the architecture is a good bet. It gives the agent a real database where it runs and keeps durable state in central Postgres. But the write path is the part you own, and the word *sync* hides it well.

[Part 1](/articles/lakebase-hop-by-hop/) has the whole Lakebase map. This part checks the Electric corner one arrow at a time.

## Three boxes, two meanings of sync

PGlite is Postgres compiled to WebAssembly. It can run inside a browser, a Node process, or the sort of isolated environment we now call a sandbox because apparently *process* was too calming a word.

Electric streams selected rows out of Postgres to clients. Its unit of sync is a Shape: a query against Postgres whose rows a client consumes live over HTTP. PGlite's alpha sync plugin can apply those upstream transactions to local tables.

A Lakebase synced table is a different animal. It copies Unity Catalog data into Postgres. In Electric, sync moves rows from Postgres toward a client. Same word, opposite layer, excellent opportunity for a diagram to betray you.

The sandbox box is written in the present tense. I read it as a direction: I can't find a doc, a date, or a SKU for it, and I couldn't find PGlite, Electric, or Lakebase anywhere on Databricks' serverless sandbox page. The closest thing on record is a worked example of one database per coding agent, and those are copy-on-write Lakebase branches, not a Postgres process beside the agent. [Part 2](/articles/fork-or-follow/) covers that branch model.

## Reads go down

The downward path is the clean one.

Electric uses Postgres logical replication and serves Shapes to clients. PGlite's [`syncShapesToTables`](https://pglite.dev/docs/sync) applies each upstream transaction as one local transaction and, when you pass a `key`, persists its sync state so it can resume.

> We don't yet support local writes being synced out, or conflict resolution.

So an agent can query a local Postgres-shaped copy and react to changes from upstream. That's useful on its own, and it's strictly one-way.

## Writes go through your app

Electric doesn't provide the write path. Reads stream down; writes go through an API that writes to Postgres.

Electric's [local-first pattern](https://electric.ax/blog/2024/11/21/local-first-with-your-existing-api) goes further. PGlite records local changes, a client synchronizer groups them into transactions, and the client posts them to a `/changes` endpoint. Once the server accepts a transaction, the synchronizer clears those change rows locally. The sample wipes its local tables when the server rejects a write, so rejection, retry, authorization, idempotency, and conflict policy are yours to write.

That carries a local write uphill, but it's code you build around Electric. PGlite's sync plugin hasn't quietly become two-way.

For API writes, TanStack DB has a neat confirmation loop. The API handler writes to Postgres and returns the transaction ID. The client calls [`awaitTxId`](https://tanstack.com/db/latest/docs/collections/electric-collection), which resolves when that ID appears on the Electric stream. The default timeout is 15 seconds.

Two caveats keep that acknowledgement honest:

- It proves the transaction reached the stream, not that a SQLite-backed client has finished its local write.
- It only proves what the handler actually waited for. Returning early still means returning early, even when the function has a reassuring name.

## The Lakebase seam is plausible, not packaged

Electric [wants a direct Postgres connection](https://electric.ax/docs/guides/deployment) with replication privileges, because most connection poolers don't support logical replication. Lakebase now handles both sides of native logical replication, as publisher and as subscriber, and supports `wal2json` for systems that consume WAL changes as JSON.

That makes the seam concrete. It doesn't make Electric a Lakebase integration. Lakebase can [publish changes to an external Postgres subscriber](https://docs.databricks.com/aws/en/oltp/projects/logical-replication-publication), but I couldn't find Electric anywhere in its logical-replication docs, or PGlite or Electric in the release notes through 2026-11-24.

I read that as *technically plausible, integration unverified*. I'd test the connection, slot behaviour, output plugin, networking, and failure recovery before drawing a solid line between the boxes. [Part 3](/articles/one-lakebase-row-commit-to-app/) is the longer version of that habit: believe the status list.

## The store matters more than the sandbox

Lakebase already has a [job in agent systems](https://docs.databricks.com/aws/en/oltp/projects/state-management): durable state and memory. Lakebase-backed memory works with LangGraph checkpointers and the OpenAI Agents SDK on Databricks Apps, and Model Serving endpoints use Lakebase-backed checkpoints. I couldn't find a sandbox database in any of them.

That doesn't contradict the three-box design. A local PGlite can be the agent's working set while Lakebase remains authoritative. The hard question is what happens when those copies disagree.

This is why I care more about the authoritative store than the location of the agent process. Sandboxes are replaceable. Durable state is the thing you have to explain during recovery, usually while somebody asks whether "eventually" has a number attached.

## A good bet, not yet a product

I like the bet. I haven't built or timed the combined system, so that's an architecture take, not a benchmark wearing a small hat.

I'd build a prototype on this architecture. I'd also draw a large box around the write path and label it **ours**.

The database may fit in the sandbox. The responsibility doesn't.

Next: [Reading the Durable Streams and SlateDB specs](/articles/reading-durable-streams-and-slatedb-specs/).

## Sources

1. Databricks, "Electric joins Databricks to bring WASM Postgres to AI agent sandboxes", 2026-08-11. https://www.databricks.com/blog/electric-joins-databricks-bring-wasm-postgres-ai-agent-sandboxes
2. PGlite. https://pglite.dev/
3. PGlite docs, About PGlite. https://pglite.dev/docs/
4. PGlite docs, Sync. https://pglite.dev/docs/sync
5. Electric, Postgres Sync. https://electric.ax/sync/postgres-sync
6. Electric, "Local-first with your existing API", 2024-11-21. https://electric.ax/blog/2024/11/21/local-first-with-your-existing-api
7. Electric docs, Deployment. https://electric.ax/docs/guides/deployment
8. TanStack DB docs, Electric Collection. https://tanstack.com/db/latest/docs/collections/electric-collection
9. Databricks docs, Synced tables. https://docs.databricks.com/aws/en/oltp/projects/sync-tables
10. Databricks docs, Databricks Sandbox (Beta). https://docs.databricks.com/aws/en/compute/serverless/sandbox
11. Databricks, "Lakebase and Agentic SDLC: Branching Databases for Coding Agents", 2026-10-08. https://www.databricks.com/blog/lakebase-and-agentic-sdlc-branching-databases-coding-agents
12. Databricks docs, Replicate data from Lakebase. https://docs.databricks.com/aws/en/oltp/projects/logical-replication-publication
13. Databricks docs, Manage and monitor logical replication. https://docs.databricks.com/aws/en/oltp/projects/logical-replication-manage
14. Databricks docs, Agent state and memory. https://docs.databricks.com/aws/en/oltp/projects/state-management
15. Databricks, Lakebase release notes. https://docs.databricks.com/aws/en/release-notes/lakebase
