# Vast.ai vs CoreWeave: which is cheaper per GPU-hour, when does CoreWeave spot beat the marketplace, and which one fits your workload? (H100, A100, B200 and GB200 prices compared)

On every card both companies rent, Vast.ai's listed price is the lower one. H100 SXM runs $8.07/hr on CoreWeave on-demand against $1.73 to $4.40/hr on Vast.ai, A100 80GB $4.24 against $0.87, L40S $3.30 against $0.57 to $0.79. All rates in this article were read on 4 December 2026.

The two numbers don't measure the same thing, though. CoreWeave's figure is an on-demand rate on its own 8-GPU nodes, divided per GPU. Vast.ai's figure is whatever the cheapest independent host had listed that morning. And CoreWeave's spot rate for that same H100 is $2.78/hr, which sits below one of the two Vast.ai figures quoted above.

Vast.ai takes list price on nearly every shared card. CoreWeave takes interruptible H100, H200 and B200 hours. Everything else comes down to egress, storage and what your buyer's security questionnaire asks for.

> **Quick pick.** Batch jobs you can restart, fine-tuning runs of a few hours, consumer cards, or a GPU you need for one afternoon: Vast.ai, interruptible where the job tolerates it. Multi-node training that needs InfiniBand between nodes, or a procurement review that asks for ISO 27001: CoreWeave.
>
> 👉 [Browse current Vast.ai GPU offers](https://cloud.vast.ai/?ref_id=893641)

## Every GPU both companies rent, at 4 December 2026

| GPU | CoreWeave on-demand | CoreWeave spot | Vast.ai floor (two trackers) | Note |
| --- | --- | --- | --- | --- |
| H100 SXM 80GB | $8.07 | $2.78 | [ $1.73–$4.40](https://cloud.vast.ai/?ref_id=893641) | spot undercuts the top of the Vast range |
| H200 141GB | $8.14 | $2.96 | [ $3.89–$5.73](https://cloud.vast.ai/?ref_id=893641) | spot below the Vast floor |
| B200 180GB | $14.38 | $5.01 | [ $7.50–$8.13](https://cloud.vast.ai/?ref_id=893641) | spot below the Vast floor |
| GB200 NVL72 186GB | $13.77 | not listed | [ $9.38](https://cloud.vast.ai/?ref_id=893641) | quote-based at CoreWeave; Vast figure is one listing |
| B300 SXM 262GB | $18.80 | not listed | [ $10.33](https://cloud.vast.ai/?ref_id=893641) | same caveat |
| A100 80GB | $4.24 | $1.38 | [ $0.87–$0.94](https://cloud.vast.ai/?ref_id=893641) | Vast lower on both measures |
| L40S 48GB | $3.30 | $1.13 | [ $0.57–$0.79](https://cloud.vast.ai/?ref_id=893641) | Vast lower |
| L40 48GB | $2.65 | $0.94 | [ $0.51–$0.83](https://cloud.vast.ai/?ref_id=893641) | Vast lower |
| RTX PRO 6000 Blackwell SE | $4.90 | $1.55 | [ $1.23–$1.34](https://cloud.vast.ai/?ref_id=893641) | Vast lower |

Two caveats on the table. The GB200 and B300 rows are the least firm: at least one tracker records CoreWeave's on-demand price for those parts as quote-only, so treat the $13.77 and $18.80 as indicative of node-level pricing rather than a posted rate. And the Vast.ai column is a range because two aggregators sampled the marketplace differently on the same day, which is the subject of the next section.

## Why the two price columns can't be subtracted from each other

CoreWeave sells capacity out of its own fleet: bare-metal 8-GPU nodes under a managed Kubernetes control plane, InfiniBand between nodes, one contract and one region. The per-GPU rate you see is the node price divided by eight, which is why H100 SXM lands at exactly $8.07 and the 8-GPU H100 node at $64.56.

Vast.ai is a marketplace. Independent hosts and data centers list their own machines at their own prices, and the number a comparison site shows you is the cheapest offer that existed at crawl time, on somebody's box, with that host's CPU, RAM, disk and network attached. Vast.ai does sell on-demand, interruptible and reserved rentals, but the headline rate is still a listing, not a rate card.

That produces two problems for anyone trying to subtract one column from the other.

The first is that no GPU is priced on the same terms by both companies. One tracker counts 7 GPUs that both providers list, another counts 9, and on none of them does each side post an on-demand rate. At least one side of every pair is community capacity or a marketplace floor. So a line like "Vast.ai is 365% cheaper on H100" is a comparison between an on-demand rack price and a marketplace floor, and it is not a comparison of like for like.

The second is that Vast.ai's own number moves depending on how you sample it. On 4 December, one tracker recorded the cheapest live H100 SXM offer at $1.73/hr; another recorded the multi-GPU machine floor at $4.40/hr. The same day produced H200 at $3.89 versus $5.73, L40S at $0.57 versus $0.79 and L40 at $0.83 versus $0.51, in the last case in the opposite direction. Neither is wrong. One is looking at single-GPU listings, the other at multi-GPU machines, and the marketplace reprices continuously.

Budget with a range, then check the actual machine. A cheap listing with a slow disk or a shared pipe is not the same product as a $4.40 multi-GPU box.

👉 [See the live Vast.ai listings for H100 and A100 machines](https://cloud.vast.ai/?ref_id=893641)

## CoreWeave's spot price beats the Vast.ai floor on the expensive cards

Interruptible capacity is where the simple "Vast.ai is cheaper" story breaks. CoreWeave publishes spot rates that can be reclaimed at any time, and on the high-end parts they land under the Vast.ai floor recorded the same day.

| GPU | CoreWeave spot | Vast.ai floor | Market median |
| --- | --- | --- | --- |
| H100 SXM 80GB | $2.78 | $4.40 | $3.57 (40 providers) |
| H200 141GB | $2.96 | $5.73 | $4.99 (47 providers) |
| B200 180GB | $5.01 | $8.13 | $7.50 (30 providers) |
| RTX PRO 6000 Blackwell | $1.55 | $1.23 | $2.20 (38 providers) |
| A100 80GB | $1.38 | $0.87 | $2.04 (52 providers) |
| L40S 48GB | $1.13 | $0.79 | $1.42 (32 providers) |
| L40 48GB | $0.94 | $0.51 | $0.98 (11 providers) |

Read it by card class. On the Hopper and Blackwell datacenter parts, spot wins: an H100 hour at $2.78 undercuts both the $4.40 Vast.ai multi-GPU floor and the $3.57 median across 40 providers tracked. On the cheaper inference cards, the marketplace still wins, and by a wide margin on L40 and L40S.

Vast.ai also rents interruptible capacity, but the trackers that publish its prices don't carry a spot column for it, so there is no like-for-like number to set beside CoreWeave's. If your job can be checkpointed and restarted, price both: the spot discount on an H100 is the single biggest line item in this comparison.

The trade is availability. Spot capacity can be taken back mid-run, and a training job that loses four hours of progress to a reclaim can cost more than the difference in hourly rate.

## What the GPU-hour price leaves out

CoreWeave bundles the things that quietly inflate a GPU bill elsewhere. There is no charge for the Kubernetes control plane or for Slurm, egress is free and unlimited, and object storage carries no request fees. Storage is billed separately: block storage at $7.00/month and object storage at $61.44/month on the closest comparable configuration, both monthly list prices.

Vast.ai doesn't publish a single storage or bandwidth rate, because each host sets its own. That is not a hidden fee so much as a missing number: the same $0.87 A100 hour can come attached to fast local NVMe or to a metered connection and a spinning disk, and you only find out from the individual listing. For a job that writes checkpoints every few minutes or streams a large dataset at start-up, that difference can exceed the GPU cost.

If your workload moves data in and out constantly, CoreWeave's free egress is worth real money and is the easiest part of this comparison to quantify. If your workload is a self-contained batch job that reads a dataset once, it barely matters.

👉 [Compare Vast.ai hosts before you commit a long run to one](https://cloud.vast.ai/?ref_id=893641)

## Compliance covers different layers on each side

| Framework | CoreWeave | Vast.ai |
| --- | --- | --- |
| SOC 2 Type II | Yes | Yes, platform only |
| ISO 27001 / 27017 / 27018 | Yes | Not published |
| HIPAA | Not published | Secure Cloud tier only |
| GDPR | Yes, with a published DPA | Yes, with a published DPA |

The scope column is the one that matters. Vast.ai's SOC 2 attestation covers the platform, not the individual host machines that actually run your job, and its HIPAA position applies to the Secure Cloud tier, where hosts sit in vetted data centers, rather than to the open marketplace. CoreWeave holds the ISO trio and a data processing agreement, but publishes nothing on HIPAA.

For a regulated workload, that decides the question before price enters it. A HIPAA-adjacent inference service on Vast.ai belongs in Secure Cloud, not in the cheapest community listing, and a procurement team that filters vendors on ISO 27001 will stop at CoreWeave. Ask both for the attestation scope in writing rather than relying on a badge.

## 81 GPU models against 10

The breadth gap is larger than the price gap. Vast.ai lists prices for 81 GPU models; CoreWeave lists 10.

The long tail is where that shows up. On Vast.ai you can rent an RTX 5070 Ti 16GB at $0.15/hr, an RTX 5080 16GB at $0.17, an RTX 5090 32GB at $0.40, an A100 PCIe 40GB at $0.35, an RTX 6000 Ada 48GB at $0.60, an H100 PCIe 80GB at $2.53, an H100 NVL 94GB at $3.33 or an H200 NVL 141GB at $3.47. None of these exist on CoreWeave's list.

The reverse case is smaller but real: GH200 96GB HBM3 at $6.50/hr is a CoreWeave-only part in this comparison.

For inference on a small model, a CI runner, a rendering farm or a quick check that your code fits on a 16GB card, the consumer listings are the reason to look at Vast.ai at all. For a 64-GPU synchronous training run, 81 models is not an advantage; what you need is 64 identical nodes with InfiniBand between them, and that is CoreWeave's product.

👉 [Rent a consumer card on Vast.ai for a few hours](https://cloud.vast.ai/?ref_id=893641)

## Which one to pick, by job

- **Fine-tuning a 7B–13B model in sessions of a few hours.** Vast.ai, interruptible, on an A100 80GB or RTX PRO 6000. Restart-tolerant, and the floor price is a third to a half of CoreWeave's on-demand rate.
- **Multi-node training that needs fast inter-node fabric.** CoreWeave. The marketplace gives you individual machines from different hosts; it does not give you a fabric.
- **24/7 inference on a small model.** Compare carefully. Vast.ai on-demand is cheaper per hour, CoreWeave spot on L40S at $1.13 and L40 at $0.94 is competitive, and CoreWeave's free egress matters if you serve responses rather than batch them.
- **Rendering, video or image batch jobs.** Vast.ai, on consumer cards. Nothing on CoreWeave's list competes with $0.15/hr.
- **Anything under a security review.** CoreWeave for ISO 27001, Vast.ai Secure Cloud for HIPAA, and get the scope confirmed either way.
- **Trying a card you haven't used before.** Vast.ai. Renting one RTX 5090 for an afternoon costs less than a sandwich.

## FAQ

**Is Vast.ai cheaper than CoreWeave?**
On posted rates, yes, on all 9 shared GPUs. But the Vast.ai number is a marketplace floor and the CoreWeave number is on-demand. On H100, H200 and B200, CoreWeave's spot rate came in below the Vast.ai floor recorded the same day.

**How much does an H100 cost per hour?**
CoreWeave: $8.07 on-demand, $2.78 spot. Vast.ai: $1.73 for the cheapest live listing, $4.40 for the multi-GPU machine floor. The median across 40 tracked providers is $3.57.

**Why do two comparison sites quote different Vast.ai prices for the same GPU?**
Different sampling. One takes the cheapest live offer of any size, the other takes the floor among multi-GPU machines. Marketplace prices also move through the day, so a figure is only good for the hour it was captured.

**Do they share 7 GPUs or 9?**
Both counts come from aggregators with different matching rules. One includes the B300 and GB200 as matched models, the other doesn't. The practical point is the same either way: on none of the shared cards do both providers post an on-demand rate.

**What is the cheapest way to start?**
An RTX 5070 Ti at $0.15/hr or an RTX 5080 at $0.17 on Vast.ai. A 12-hour run is under two dollars.

## Before you click buy

Two things to confirm, in this order. On Vast.ai, open the individual listing and read the host's disk, bandwidth and reliability before you commit a multi-hour job, because the floor price belongs to one machine and that machine can go offline. On CoreWeave, confirm the region and the node size, since the published rate is an 8-GPU node divided by eight, and the number you plan around should be the node you actually reserve.

Then the rule is simple: if the job can be interrupted, price CoreWeave spot against the Vast.ai listing for the same card and take the lower one. If it can't, or it needs more than one node talking to itself at speed, CoreWeave on-demand is the safer default. Everything else in between is a marketplace purchase, and Vast.ai is where the cheap hours are.

👉 [Start with the current Vast.ai marketplace listings](https://cloud.vast.ai/?ref_id=893641)
