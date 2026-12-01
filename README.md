# High Bandwidth VPS Cheap: How Much Port Speed Does $3 a Month Buy, Which "Unmetered" Plans Still Throttle You, and Which Slice Fits a VPN, Seedbox or Mirror? (Full Plan Table)

FranTech sells a 1 Gbps unmetered KVM slice for **$3.00 USD/month**. The same "cheap high bandwidth" label also covers a $6.99 plan with a 10 Mbps port, a $24.99 plan with a full gigabit, and a $4 plan advertising "unlimited traffic" that caps your connection speed. The port speed decides whether a plan is usable; the fine print behind the word *unmetered* decides whether it stays usable at the end of the month.

Below are FranTech's current Ryzen KVM prices for Las Vegas and Miami, followed by how OVHcloud, FDC, KernelHost and IONOS compare on port, quota and post-quota throttling, so you can see what the low monthly fee is really buying.

> **Quick pick:** most readers should start with the **1 GB Ryzen KVM at $5.00 USD/mo**: 1 Gbps unmetered, 1 IPv4 + /48 IPv6, 20 GB NVMe. A single WireGuard tunnel or a one-person proxy runs fine on the **$3.00 512 MB** slice. Move to 2 GB ($10) or 4 GB if you are mirroring files or serving Plex, where RAM and storage run out long before bandwidth does.
>
> 👉 [See the current Las Vegas and Miami Ryzen KVM plan prices](https://my.frantech.ca/aff.php?aff=7343)

## FranTech's high bandwidth VPS line-up, plan by plan

Every slice in the Las Vegas and Miami Ryzen KVM carts carries a **1000 Mbit unmetered** port. Paying more adds CPU cores, RAM and NVMe storage; the port stays at 1 Gbps from the $3 plan to the $145 plan. Each plan also includes 1 IPv4 address, a /48 IPv6 block, and BGP sessions, which matters if you want to announce your own address space rather than route through a tunnel.

Prices below are USD, monthly, as listed on the cart ("starting from"), and identical across both locations.

| Plan | vCPU · RAM · NVMe | Port / traffic | Price (USD/mo) | Order |
| --- | --- | --- | --- | --- |
| RYZEN KVM 512MB | 1 core @3.9GHz+ · 512 MB · 10 GB | 1000 Mbit unmetered | $3.00 | [Order the $3 slice](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 1GB | 1 core · 1 GB · 20 GB | 1000 Mbit unmetered | $5.00 | [Order the 1 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 2GB | 1 core · 2 GB · 40 GB | 1000 Mbit unmetered | $10.00 | [Order the 2 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 4GB | 1 core · 4 GB · 80 GB | 1000 Mbit unmetered | see cart | [Check the 4 GB price](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 8GB | 2 cores · 8 GB · 160 GB | 1000 Mbit unmetered | see cart | [Check the 8 GB price](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 12GB | 3 cores · 12 GB · 240 GB | 1000 Mbit unmetered | $56.00 | [Order the 12 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 16GB | 4 cores · 16 GB · 320 GB | 1000 Mbit unmetered | $75.00 | [Order the 16 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 20GB | 5 cores · 20 GB · 400 GB | 1000 Mbit unmetered | see cart | [Check the 20 GB price](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 24GB | 6 cores · 24 GB · 480 GB | 1000 Mbit unmetered | $115.00 | [Order the 24 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 28GB | 7 cores · 28 GB · 560 GB | 1000 Mbit unmetered | $130.00 | [Order the 28 GB plan](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 32GB | 8 cores · 32 GB · 640 GB | 1000 Mbit unmetered | $145.00 | [Order the 32 GB plan](https://my.frantech.ca/aff.php?aff=7343) |

The 4 GB, 8 GB and 20 GB slices sit between listed tiers, and their prices are not displayed on the cart page used for this table; the cart shows the exact figure before you pay. DDoS protection is listed as an available add-on from the 1 GB slice upward. On storage-heavy builds, extra block storage is sold as a separate add-on at $1.25/month per 256 GB.

## What "unmetered" actually limits

Traffic and speed are two different numbers, and providers mix them freely. A plan can be genuinely uncapped on volume and still give you a slow port, or give you a fast port and quietly restrict it after a set number of terabytes.

OVHcloud is the clearest example. Its unmetered VPS page promises "truly unmetered bandwidth" and "no data limits", while the same product's FAQ says the transfer speed is set by the plan, from 250 Mbps to 2 Gbps. The page's small print goes further: VPS plans in the Mumbai, Singapore and Sydney regions carry monthly quotas of **1 TB (VPS-1 and VPS-2), 3 TB (VPS-3 and VPS-4) and 4 TB (VPS-5 and VPS-6)**, and once you exceed yours the connection is shaped to **10 Mbps**. A European OVHcloud VPS and an Asia-Pacific OVHcloud VPS with the same name behave differently under load.

FDC takes the opposite approach and publishes a port speed on every tier, from 10 Mbps to 50 Gbps, with no bandwidth overage charges. KernelHost states that on its unmetered line the only limit is the plan's port speed, 500 Mbit/s to 3 Gbit/s, with no throttling after a volume threshold. HostAdvice's roundup of unlimited-bandwidth hosts spells out the general pattern: many providers define "unlimited" through fair-use policies or network speed limits, so real usage can still be monitored, and the advice is to check whether the cap is 100 Mbps or 1 Gbps before ordering.

Three numbers settle the question for any plan you are considering:

1. **Port speed**: the ceiling on simultaneous throughput.
2. **Monthly quota**: the volume after which the port gets shaped, if one exists.
3. **Post-quota speed**: what you are left with when you hit that quota. On OVHcloud's APAC plans it is 10 Mbps.

FranTech's cart lists a 1000 Mbit port with unmetered bandwidth and no quota figure on the plan. That is the configuration you want, and it is also why the $3 tier is worth a second look.

## Cost per Mbps: where the cheap tiers really land

Monthly fee alone tells you nothing about bandwidth. Divide by the port speed and the spread is two orders of magnitude.

| Provider and plan | Port | Volume policy | Price | Cost per Mbps |
| --- | --- | --- | --- | --- |
| FranTech RYZEN KVM 512MB | 1000 Mbit | unmetered, no quota listed | $3.00 USD/mo | ~$0.003 |
| FDC R1 | 10 Mbps | unmetered | $6.99 USD/mo | $0.70 |
| FDC R2 | 100 Mbps | unmetered | $9.99 USD/mo | $0.10 |
| FDC R3 | 1 Gbps | unmetered | $24.99 USD/mo | $0.025 |
| KernelHost entry plan | 500 Mbit floor, up to 3 Gbit | unmetered, no throttle | €14.99/mo | ~€0.03 at the 500 Mbit floor |
| IONOS VPS | up to 1 Gbps external | unlimited traffic | from $4.00 USD/mo | ~$0.004 at the stated cap |

The FDC R1 at $6.99 buys a tenth of the port you get from a $3 FranTech slice. That is an easy plan to mis-buy: it is cheap for a reason, and the reason is 10 Mbps. FDC's pricing gets rational further up, where $24.99 buys a full gigabit on EPYC hardware with NVMe, roughly eight times the cost per Mbps of the entry FranTech plan but with more CPU and storage behind it. IONOS's per-Mbps figure looks excellent, though "up to 1 Gbps" is a connection ceiling rather than a guaranteed port, and its entry VPS tiers are built around light workloads.

KernelHost's €14.99 entry price is the highest starting point in this group, and it buys something the others do not advertise as clearly: a documented no-throttle policy plus 13 locations, including Singapore, Tokyo, Mumbai and Sydney.

For a VPN endpoint, a proxy pool, a file mirror or a backup target, the port is the whole product. A $3 slice with 1 Gbps moves more data in an hour than a $7 slice with 10 Mbps moves in a day.

👉 [Compare the 1 Gbps FranTech plans side by side](https://my.frantech.ca/aff.php?aff=7343)

## What the monthly fee does not include

The advertised price is rarely the invoice total. A few verified examples show where the extras hide.

IONOS starts at $4/month, and an additional IPv4 address costs **$5.00/month each**, more than the server itself. Cloud Backup runs from **$0.065/GB/month**, and a Plesk Web Host Edition licence is **$6/month**. The base plan includes one IPv4 and one IPv6 /80 network, so a single-IP setup stays at the advertised price, while anything needing extra addresses climbs quickly.

KernelHost provisions regular unmetered VPS in parts of Europe, Canada East, the UK and Poland within **up to 7 days**, usually inside 48 hours, and billing only starts when the server is delivered, so the wait costs you nothing. The other catch is IP mobility: after enabling Remote DDoS Protection you are expected to change IP, but on an unmetered VPS the IP cannot be swapped, so you have to open a new server on the same plan to get a fresh address.

FranTech's plans include 1 IPv4 address and a /48 IPv6 block at the listed price, so the first address is not an upsell, and BGP sessions are available on every tier. DDoS filtering is an optional add-on from the 1 GB slice up, and block storage for large media libraries is billed separately at $1.25/month per 256 GB. Adding all of that to a $5 slice still leaves you under what a single extra IPv4 costs at IONOS.

## Which slice fits which workload

The plan tiers differ in RAM and disk, not in bandwidth, so the decision is about what runs on the box.

- **One WireGuard or OpenVPN tunnel, a couple of users:** the $3.00 512 MB slice. WireGuard needs almost nothing, and 10 GB of NVMe holds the OS plus config.
- **A proxy pool, a DNS resolver, a small API scraper:** 1 GB at $5.00. 1 GB of RAM is the point where a handful of concurrent connections stop causing swap.
- **A file mirror, rsync target or small Plex library:** 2 GB at $10.00. Transcoding needs CPU, direct play needs disk, and 40 GB of NVMe covers a modest library.
- **Seedbox, media archive, continuous backup destination:** 8 GB and up, with block storage attached. This is the case where the 1 Gbps port earns its keep and where 160 GB of local disk stops being enough.
- **Multiple services, containers, a public-facing stack:** 12 GB at $56.00 and above. Eight cores at $145 is a different category of machine with the same port speed as the $3 one.

If your workload is 200 GB of transfer a month, none of this matters and the cheapest slice wins. If it is 20 TB a month, a 10 Mbps port physically cannot do it in a month.

## Before you order

Two things to confirm on the cart page, because they are the only figures that were not published in the listing used for the table above: the exact price of the 4 GB, 8 GB and 20 GB slices, and whether your preferred location has stock at the size you want. Both are visible before payment.

Also check that the plan includes what you assume. All tiers list KVM virtualisation on Ryzen cores, NVMe storage, one IPv4, a /48 IPv6 and BGP sessions. DDoS protection is an add-on rather than standard on the smallest slice. Prices are quoted in USD per month.

My rule of thumb after comparing the options: stay under $10/month and take the smallest FranTech slice that holds your software, because the port is identical at every tier. Go higher only when RAM, cores or disk become the limit, or when you need a location FranTech does not cover and a provider like KernelHost or OVHcloud serves it better.

👉 [Start with the $3 or $5 Ryzen KVM slice and check today's cart pricing](https://my.frantech.ca/aff.php?aff=7343)
