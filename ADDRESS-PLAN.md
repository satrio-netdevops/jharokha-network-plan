# Task 2: VPC Network and Subnet Plan — Address Plan

**Company:** Jharokha Tickets Pvt Ltd (fictional)  
**Cloud Aggregate:** `10.4.0.0/14` (`10.4.0.0` – `10.7.255.255`, 262,144 addresses, RFC 1918 private space)  
**Reserved IPs per Subnet:** 5 (provider keeps first 4 and last 1 → `usable = total − 5`)  
**Growth Buffer (Design):** `ceil(peak × 1.3)`  

## 1. VPC & Tier Block Summary

| VPC | Region | VPC CIDR | Total IPs | Tier | Tier Block CIDR | Tier IPs |
| --- | --- | --- | ---: | --- | --- | ---: |
| `prod` | `in-west-1` | `10.4.0.0/16` | 65,536 | `public` | `10.4.0.0/22` | 1,024 |
|  |  |  |  | `app` | `10.4.16.0/20` | 4,096 |
|  |  |  |  | `data` | `10.4.32.0/24` | 256 |
| `dr` | `in-south-1` | `10.5.0.0/16` | 65,536 | `public` | `10.5.0.0/24` | 256 |
|  |  |  |  | `app` | `10.5.16.0/21` | 2,048 |
|  |  |  |  | `data` | `10.5.32.0/24` | 256 |
| `staging` | `in-west-1` | `10.6.0.0/17` | 32,768 | `public` | `10.6.0.0/26` | 64 |
|  |  |  |  | `app` | `10.6.2.0/23` | 512 |
|  |  |  |  | `data` | `10.6.4.0/26` | 64 |
| `shared` | `in-west-1` | `10.6.128.0/20` | 4,096 | `public` | `10.6.128.0/26` | 64 |
|  |  |  |  | `vpn` | `10.6.129.0/25` | 128 |
|  |  |  |  | `tools` | `10.6.132.0/22` | 1,024 |

## 2. Complete Subnet Allocation (27 Subnets)

| Subnet | VPC | Tier | Zone | CIDR | Total IPs | Usable IPs | Peak | Needed `ceil(peak×1.3)` | Headroom | Workload |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| `prod-public-a` | `prod` | `public` | `a` | `10.4.0.0/26` | 64 | 59 | 40 | 52 | +7 | Load balancer nodes and NAT gateways |
| `prod-public-b` | `prod` | `public` | `b` | `10.4.0.64/26` | 64 | 59 | 40 | 52 | +7 | Load balancer nodes and NAT gateways |
| `prod-public-c` | `prod` | `public` | `c` | `10.4.0.128/26` | 64 | 59 | 40 | 52 | +7 | Load balancer nodes and NAT gateways |
| `prod-app-a` | `prod` | `app` | `a` | `10.4.16.0/22` | 1,024 | 1,019 | 410 | 533 | +486 | App containers at on-sale peak (each container task gets its own IP address) |
| `prod-app-b` | `prod` | `app` | `b` | `10.4.20.0/22` | 1,024 | 1,019 | 410 | 533 | +486 | App containers at on-sale peak (each container task gets its own IP address) |
| `prod-app-c` | `prod` | `app` | `c` | `10.4.24.0/22` | 1,024 | 1,019 | 410 | 533 | +486 | App containers at on-sale peak (each container task gets its own IP address) |
| `prod-data-a` | `prod` | `data` | `a` | `10.4.32.0/27` | 32 | 27 | 18 | 24 | +3 | Database, cache and search nodes |
| `prod-data-b` | `prod` | `data` | `b` | `10.4.32.32/27` | 32 | 27 | 18 | 24 | +3 | Database, cache and search nodes |
| `prod-data-c` | `prod` | `data` | `c` | `10.4.32.64/27` | 32 | 27 | 18 | 24 | +3 | Database, cache and search nodes |
| `dr-public-a` | `dr` | `public` | `a` | `10.5.0.0/27` | 32 | 27 | 20 | 26 | +1 | Load balancer nodes and NAT gateways |
| `dr-public-b` | `dr` | `public` | `b` | `10.5.0.32/27` | 32 | 27 | 20 | 26 | +1 | Load balancer nodes and NAT gateways |
| `dr-app-a` | `dr` | `app` | `a` | `10.5.16.0/23` | 512 | 507 | 194 | 253 | +254 | Standby app containers, scaled to half of prod |
| `dr-app-b` | `dr` | `app` | `b` | `10.5.18.0/23` | 512 | 507 | 194 | 253 | +254 | Standby app containers, scaled to half of prod |
| `dr-data-a` | `dr` | `data` | `a` | `10.5.32.0/27` | 32 | 27 | 18 | 24 | +3 | Database replicas, cache and search nodes |
| `dr-data-b` | `dr` | `data` | `b` | `10.5.32.32/27` | 32 | 27 | 18 | 24 | +3 | Database replicas, cache and search nodes |
| `staging-public-a` | `staging` | `public` | `a` | `10.6.0.0/28` | 16 | 11 | 8 | 11 | +0 | Load balancer nodes and one NAT gateway |
| `staging-public-b` | `staging` | `public` | `b` | `10.6.0.16/28` | 16 | 11 | 8 | 11 | +0 | Load balancer nodes and one NAT gateway |
| `staging-app-a` | `staging` | `app` | `a` | `10.6.2.0/25` | 128 | 123 | 60 | 78 | +45 | Test app containers |
| `staging-app-b` | `staging` | `app` | `b` | `10.6.2.128/25` | 128 | 123 | 60 | 78 | +45 | Test app containers |
| `staging-data-a` | `staging` | `data` | `a` | `10.6.4.0/28` | 16 | 11 | 6 | 8 | +3 | Test database and cache |
| `staging-data-b` | `staging` | `data` | `b` | `10.6.4.16/28` | 16 | 11 | 6 | 8 | +3 | Test database and cache |
| `shared-public-a` | `shared` | `public` | `a` | `10.6.128.0/28` | 16 | 11 | 4 | 6 | +5 | One NAT gateway for the shared VPC |
| `shared-public-b` | `shared` | `public` | `b` | `10.6.128.16/28` | 16 | 11 | 4 | 6 | +5 | One NAT gateway for the shared VPC |
| `shared-vpn-a` | `shared` | `vpn` | `a` | `10.6.129.0/27` | 32 | 27 | 9 | 12 | +15 | VPN endpoints and DNS resolvers |
| `shared-vpn-b` | `shared` | `vpn` | `b` | `10.6.129.32/27` | 32 | 27 | 9 | 12 | +15 | VPN endpoints and DNS resolvers |
| `shared-tools-a` | `shared` | `tools` | `a` | `10.6.132.0/24` | 256 | 251 | 120 | 156 | +95 | CI runners, monitoring and log collectors |
| `shared-tools-b` | `shared` | `tools` | `b` | `10.6.133.0/24` | 256 | 251 | 120 | 156 | +95 | CI runners, monitoring and log collectors |

## 3. Free Space in `prod` for a Future Fourth Zone (`d`)

Inside `prod` (`10.4.0.0/16`, 65,536 total IPs), the three tier blocks occupy **5,376 IPs** (`10.4.0.0/22` + `10.4.16.0/20` + `10.4.32.0/24`), leaving **60,160 IPs** unallocated at the VPC level plus **1,952 IPs** free directly inside the existing tier blocks — enough to add a fourth zone `d` immediately without changing any tier block or route table:

- `prod-public-d`: `10.4.0.192/26` (inside `10.4.0.0/22`, 832 IPs free in tier)
- `prod-app-d`: `10.4.28.0/22` (inside `10.4.16.0/20`, 1,024 IPs free in tier)
- `prod-data-d`: `10.4.32.96/27` (inside `10.4.32.0/24`, 160 IPs free in tier)

## 4. Growth (3-Year Projection at +40% per Year)

Starting from each subnet's **current `peak_hosts_per_zone`** and compounding at **40% per year** (`ceil(peak × 1.4^year)`), the table below compares projected host demand against **usable addresses** (`total − 5`). **The first subnets to become full are `dr-public-a/b` and `staging-public-a/b` in Year 1** (followed by `prod-public-*`, `prod-data-*`, `dr-data-*`, and `staging-data-*` in Year 2, and `prod-app-*`, `dr-app-*`, `staging-app-*`, and `shared-tools-*` in Year 3).

| Subnet | CIDR | Usable IPs | Year 0 (Peak) | Year 1 (×1.4) | Year 2 (×1.96) | Year 3 (×2.744) | First Year Full |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| `prod-public-a` | `10.4.0.0/26` | 59 | 40 | 56 | 79 | 110 | **Year 2** |
| `prod-public-b` | `10.4.0.64/26` | 59 | 40 | 56 | 79 | 110 | **Year 2** |
| `prod-public-c` | `10.4.0.128/26` | 59 | 40 | 56 | 79 | 110 | **Year 2** |
| `prod-app-a` | `10.4.16.0/22` | 1,019 | 410 | 574 | 804 | 1,126 | **Year 3** |
| `prod-app-b` | `10.4.20.0/22` | 1,019 | 410 | 574 | 804 | 1,126 | **Year 3** |
| `prod-app-c` | `10.4.24.0/22` | 1,019 | 410 | 574 | 804 | 1,126 | **Year 3** |
| `prod-data-a` | `10.4.32.0/27` | 27 | 18 | 26 | 36 | 50 | **Year 2** |
| `prod-data-b` | `10.4.32.32/27` | 27 | 18 | 26 | 36 | 50 | **Year 2** |
| `prod-data-c` | `10.4.32.64/27` | 27 | 18 | 26 | 36 | 50 | **Year 2** |
| `dr-public-a` | `10.5.0.0/27` | 27 | 20 | 28 | 40 | 55 | **Year 1** |
| `dr-public-b` | `10.5.0.32/27` | 27 | 20 | 28 | 40 | 55 | **Year 1** |
| `dr-app-a` | `10.5.16.0/23` | 507 | 194 | 272 | 381 | 533 | **Year 3** |
| `dr-app-b` | `10.5.18.0/23` | 507 | 194 | 272 | 381 | 533 | **Year 3** |
| `dr-data-a` | `10.5.32.0/27` | 27 | 18 | 26 | 36 | 50 | **Year 2** |
| `dr-data-b` | `10.5.32.32/27` | 27 | 18 | 26 | 36 | 50 | **Year 2** |
| `staging-public-a` | `10.6.0.0/28` | 11 | 8 | 12 | 16 | 22 | **Year 1** |
| `staging-public-b` | `10.6.0.16/28` | 11 | 8 | 12 | 16 | 22 | **Year 1** |
| `staging-app-a` | `10.6.2.0/25` | 123 | 60 | 84 | 118 | 165 | **Year 3** |
| `staging-app-b` | `10.6.2.128/25` | 123 | 60 | 84 | 118 | 165 | **Year 3** |
| `staging-data-a` | `10.6.4.0/28` | 11 | 6 | 9 | 12 | 17 | **Year 2** |
| `staging-data-b` | `10.6.4.16/28` | 11 | 6 | 9 | 12 | 17 | **Year 2** |
| `shared-public-a` | `10.6.128.0/28` | 11 | 4 | 6 | 8 | 11 | No (fits > 3 yrs) |
| `shared-public-b` | `10.6.128.16/28` | 11 | 4 | 6 | 8 | 11 | No (fits > 3 yrs) |
| `shared-vpn-a` | `10.6.129.0/27` | 27 | 9 | 13 | 18 | 25 | No (fits > 3 yrs) |
| `shared-vpn-b` | `10.6.129.32/27` | 27 | 9 | 13 | 18 | 25 | No (fits > 3 yrs) |
| `shared-tools-a` | `10.6.132.0/24` | 251 | 120 | 168 | 236 | 330 | **Year 3** |
| `shared-tools-b` | `10.6.133.0/24` | 251 | 120 | 168 | 236 | 330 | **Year 3** |

### Third Region Expansion Block

Without moving any existing VPC or updating the office firewall route (`10.4.0.0/14`), a **third region** can be placed directly at **`10.7.0.0/16`** (`10.7.0.0` – `10.7.255.255`, 65,536 addresses). Verified programmatically:
- Inside `cloud_aggregate` (`10.4.0.0/14`): **Yes**
- Overlaps `prod` (`10.4.0.0/16`), `dr` (`10.5.0.0/16`), `staging` (`10.6.0.0/17`), or `shared` (`10.6.128.0/20`): **No**
- Overlaps any of the 16 normalised existing networks (`EX01`–`EX16`): **No**

