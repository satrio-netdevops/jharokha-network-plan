# Task 2: VPC Network and Subnet Plan — Jharokha Tickets Pvt Ltd

Complete cloud network address plan, route tables, verification output, and architecture documentation for **Jharokha Tickets Pvt Ltd** (fictional), moving from its Indore server room and 2025 test account to a multi-region cloud layout (`in-west-1` Mumbai & `in-south-1` Hyderabad).

## Repository Contents

| File / Folder | Purpose |
| --- | --- |
| `existing-networks-normalised.csv` | All 16 existing, retired, reserved, and planned networks normalised into clean CIDR notation |
| `network-plan.json` | Complete network plan (`10.4.0.0/14` aggregate, 4 VPCs, 12 tier blocks, 27 subnets, 15 route tables) |
| `ADDRESS-PLAN.md` | Full address table, free space in `prod` for zone `d`, 3-year growth table, and third-region block |
| `network-diagram.svg` | Architecture diagram showing both regions, 4 VPCs, zones, tiers, and all 5 gateway/link types |
| `capacity.csv`, `existing-networks.csv`, `required-flows.csv`, `tools/`, `NETWORK-REQUIREMENTS.md`, `START-HERE.md`, `existing-networks-normalised.template.csv`, `network-plan.template.json` | Original kit files (unchanged) for reproducible checking |

## Design Highlights

- **Aggregate (`cloud_aggregate`):** `10.4.0.0/14` — clean RFC 1918 block with zero overlap against all 16 existing networks (including `retired` `EX07`, `reserved` `EX06`, and `planned` `EX14`).
- **VPCs:**
  - `prod` (`in-west-1`): `10.4.0.0/16` (zones `a`, `b`, `c`)
  - `dr` (`in-south-1`): `10.5.0.0/16` (zones `a`, `b`)
  - `staging` (`in-west-1`): `10.6.0.0/17` (zones `a`, `b`)
  - `shared` (`in-west-1`): `10.6.128.0/20` (zones `a`, `b`)
  - Future **third region** reserved space inside aggregate: `10.7.0.0/16`
- **Security & Fault Isolation:**
  - `public` subnets route `0.0.0.0/0` to `igw`.
  - `prod-app-*` and `dr-app-*` use **same-zone NAT gateways** (`nat-a`, `nat-b`, `nat-c`) so a single AZ failure cannot break outbound traffic in other zones.
  - `prod-data-*`, `dr-data-*`, and `staging-data-*` have **no default route (`0.0.0.0/0`)** and zero path to the internet.
  - `peer-prod-dr` routes **only** between `prod` data (`10.4.32.0/24`) and `dr` data (`10.5.32.0/24`).
  - `pcx-payments` is reachable **only** from `prod-app-*` to `10.100.0.0/14` (`EX05`).
  - `staging` has **no route** to `prod`, `dr`, or `EX05`.
## Architecture Diagram

![Jharokha VPC Network Diagram](network-diagram.svg)
## Checker Command & Output

```bash
python3 tools/check_plan.py network-plan.json existing-networks-normalised.csv
```

```text
PASS  N1   existing networks normalised: 16/16 rows match
PASS  A1   cloud_aggregate 10.4.0.0/14 is a free private /14
PASS  A2   VPC names, regions and sizes are as required
PASS  A3   VPCs sit inside the aggregate without overlaps
PASS  S1   all 27 required subnets present
PASS  S2   subnets sit inside their VPC and tier block
PASS  S3   no two subnets overlap
PASS  S4   every subnet is big enough and not oversized
PASS  R1   every subnet has exactly one route table
PASS  R2   route targets exist in their VPC
PASS  R3   route destinations are valid
PASS  F01  prod-public-* -> internet : igw
PASS  F02  prod-app-* -> internet : nat-same-zone
PASS  F03  prod-data-* -> internet : no-route
PASS  F04  prod-app-* -> EX01 : tgw
PASS  F05  prod-app-* -> EX04 : tgw
PASS  F06  prod-app-* -> EX05 : pcx-payments
PASS  F07  staging-app-* -> EX05 : no-private-path
PASS  F08  prod-data-* -> tier:dr/data : peer-prod-dr
PASS  F09  dr-data-* -> tier:prod/data : peer-prod-dr
PASS  F10  prod-app-* -> tier:dr/data : no-private-path
PASS  F11  prod-data-* -> tier:dr/app : no-private-path
PASS  F12  staging-app-* -> vpc:prod : no-private-path
PASS  F13  staging-app-* -> vpc:dr : no-private-path
PASS  F14  shared-tools-* -> vpc:prod : tgw
PASS  F15  shared-tools-* -> vpc:dr : tgw
PASS  F16  shared-tools-* -> vpc:staging : tgw
PASS  F17  prod-app-* -> tier:shared/tools : tgw
PASS  F18  staging-app-* -> tier:shared/tools : tgw
PASS  F19  dr-public-* -> internet : igw
PASS  F20  dr-app-* -> internet : nat-same-zone
PASS  F21  dr-app-* -> EX01 : tgw
PASS  F22  staging-app-* -> internet : nat-any
PASS  F23  staging-data-* -> internet : no-route
PASS  F24  prod-data-* -> EX02 : tgw
PASS  F25  shared-vpn-* -> EX03 : tgw
PASS  F26  shared-tools-* -> internet : nat-any
PASS  F27  shared-public-* -> internet : igw
RESULT: 38 checks, 38 PASS, 0 FAIL
```

## Answers to the Five Questions

### 1. Why can `10.0.0.0/14` not be the cloud aggregate? Name every existing network it would clash with.
`10.0.0.0/14` spans `10.0.0.0` – `10.3.255.255`, which overlaps three rows in `existing-networks.csv`:
- **`EX01`** — Indore head office LAN (`10.0.0.0/16`, active)
- **`EX10`** — Indore office guest Wi-Fi (`10.0.128.0/17`, active)
- **`EX12`** — Indore office LAN, old spreadsheet copy (`10.0.0.0/16`, duplicate active record)

Using `10.0.0.0/14` would cause overlapping routes between the office network and the cloud, breaking site-to-site routing.

### 2. How were the `address_block` values of `EX07`, `EX11`, and `EX15` converted into CIDR form?
- **`EX07` (`10.64.17.9/12` → `10.64.0.0/12`):** A `/12` mask (`255.240.0.0`) aligns on multiples of 16 in the second octet (`64` is divisible by 16), so zeroing the host bits `.17.9` yields the proper network address `10.64.0.0/12`.
- **`EX11` (`10.50.0.0 - 10.50.5.255` → `10.50.0.0/22 ` and `10.50.4.0/23`):** Six `/24` blocks cannot fit in a single power-of-two CIDR block, so the range splits into two maximal aligned blocks: `10.50.0.0/22` (`10.50.0.0`–`10.50.3.255`) and `10.50.4.0/23` (`10.50.4.0`–`10.50.5.255`).
- **`EX15` (`10.20.0.0 0.0.3.255` → `10.20.0.0/22`):** The ACL wildcard mask `0.0.3.255` inverts to subnet mask `255.255.252.0` (22 leading `1` bits), which is `/22`.

### 3. `dr-app` needs 194 addresses at peak. Why is a `/24` not enough?
With the 30% growth buffer, each `dr-app` subnet needs `ceil(194 × 1.3) = ceil(252.2) = 253` usable addresses. A `/24` contains `256` total addresses, minus `5` reserved by the cloud provider = **251 usable addresses**, which is **2 addresses short**. Therefore, `dr-app` requires a `/23` (`512 − 5 = 507` usable addresses).

### 4. What would go wrong during a zone failure if `prod-app-b` used `nat-a` instead of `nat-b`?
If Availability Zone `a` suffers an outage, `nat-a` goes down with it. Because `prod-app-b` depends on `nat-a` for outbound internet access (such as calling SMS and email APIs), a healthy Zone `b` would lose outbound connectivity too — turning a single-zone failure into a multi-zone outage and defeating cross-AZ fault isolation.

### 5. Why does the `prod` data route table send only the DR **data tier block** to `peer-prod-dr`, and not the whole DR VPC?
The peering exists exclusively for database replication between `prod` data (`10.4.32.0/24`) and `dr` data (`10.5.32.0/24`). Routing the entire DR VPC (`10.5.0.0/16`) across `peer-prod-dr` violates flow `F11` (`prod-data-* -> tier:dr/app : no-private-path`) and needlessly exposes DR application and public tiers to compromised production database hosts. Restricting the route to `10.5.32.0/24` enforces least-privilege network segmentation.

## Self-Check Notes

- **Why keep `EX07` (retired) and `EX06` (reserved) treated as in use?** `EX07` is still routed on the office firewall until 31 March 2027, and `EX06` will be used by the payments partner in 2027 — using either would cause live routing collisions.
- **Usable addresses in `/28` and `/27`:** `/28` = `16 − 5 = 11` usable; `/27` = `32 − 5 = 27` usable.
- **If `prod` sent the whole aggregate (`10.4.0.0/14`) to `tgw`, which test fails?** `F10` (`prod-app-* -> tier:dr/data : no-private-path`) and `F11` (`prod-data-* -> tier:dr/app : no-private-path`) would fail (and `F08` would still hit the more specific `/24` peering route while leaking unintended traffic toward DR/staging/shared), breaking tier isolation because `tgw` forwards whatever it receives.
