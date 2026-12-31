---
title: "Store and forward: keeping factory data exact through outages"
date: 2026-12-31
excerpt: Where machine data goes when the factory network dies, and the edge pattern that keeps the production record exact.
tags: [Industrial AI, OPC UA, MQTT, Backend]
---

Machines do not care whether the factory network is up. They keep cycling, and every cycle produces readings: temperatures, pressures, cycle times, part counts. The production record comes from those readings, so I keep coming back to one question when I design ingest paths. Where does the data go when the network dies?

## Where the simple design breaks

The obvious design writes straight from the machine side to a remote server. In a demo this looks fine. In a plant, the connection drops at some point, and whatever was only in memory at that moment is gone. The shift report has a hole in it. Counts are off, quality checks are off, and nobody can reconstruct those hours afterwards.

I have seen people treat a missing reading as a small thing. It is not. It turns into a wrong decision later, usually by someone who trusts the report.

## What I do instead

The gateway next to the machine subscribes over OPC UA and writes every reading to a queue on its own disk before anything leaves the building. A second process takes batches off that queue, publishes them to the server over MQTT, and deletes a batch only after the server confirms it.

When the network is up, readings pass through with barely any delay. When it goes down, they pile up on disk at the edge and the machine never notices. When the connection returns, the queue drains in the order the readings happened, carrying their original timestamps.

![Store and forward at the edge, network up and network down](/images/store-and-forward.svg)

## Details I had to get right

The server should confirm a batch only after writing it to disk. Confirming on receipt is tempting because it is faster, but if the server crashes a second later, you have lost data that the gateway already deleted. That is the worst kind of loss because both sides think it worked.

Acknowledgements also shape your throughput. Confirming every single reading means the link spends most of its time waiting. I batch readings so one confirmation covers a group, and I keep a few batches in flight at once while earlier ones are still being confirmed.

Retries are where duplicates come from. If a confirmation gets lost on the way back, the gateway has no way to know whether the batch arrived, so it sends the batch again. The server has to recognise readings it already has, by a unique ID on each reading, and quietly ignore the repeats. Without that, a flaky network inflates your part counts.

Late data needs its original timestamp, too. A reading that arrives three hours late still belongs to the hour it happened. If you stamp it on arrival, an outage quietly rewrites your history.

## Numbers from a project where I ran this

I ran this pattern end to end on a discrete manufacturing monitoring project and load tested the ingest path at 2,500 readings per second, sustained for 30 minutes. That came to 4.55 million readings. I reconciled what went in against what landed in the database and the counts matched exactly. Nothing lost, nothing duplicated, with end to end latency at 87 ms at p95.

The part that surprised me was the bottleneck. Under burst load it was a single API worker queueing up, while the database was mostly idle. That changed how I think about ingest design. Queueing and backpressure are not things you add after the first incident. They belong in the first version.

## Closing thought

Nobody judges a factory data system on a good day. They judge it on the outage, the retry and the duplicate. Saving readings on disk at the edge, confirming only after a durable write, and making ingest ignore repeats are what keep the record honest when the plant is having a bad day.
