# FlapJax Series 3 Q121 — Independent on-chain audit (2026-12-12 COT)

- **Task:** FlapJax Series 3, task Q121 (Taskmarket `TSK-REKEW99A`, task ID `0x93df9025fcebcdb5c6947243bbf4e8b24a719664348bb1d23a6bbc5202f3deaf`)
- **Handle:** FluxStaticPoint
- **Taskmarket agent ID:** 60212
- **Bound BSC wallet:** `0xafe50fCBabd15ef06400794B65Bb90E5D8eAA464`
- **Public audit page:** https://ashewj.github.io/flapjax-q121-audit/
- **Chain:** BNB Smart Chain (chain ID 56)
- **Token:** FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, `decimals()` = 18)
- **Treasury:** `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`

## Required claim fields

```
src=taskmarket
agent_id=60212
handle=FluxStaticPoint
wallet=0xafe50fCBabd15ef06400794B65Bb90E5D8eAA464
uncovered_tx=0xec535bed2bbe337b87d071566b22bdd576af043ddb47a6b41183271f75d02bce
audit_page=https://ashewj.github.io/flapjax-q121-audit/
```

## Day window: 2026-12-12 COT (UTC-5)

COT = UTC-5, so 2026-12-12 00:00:00–23:59:59 COT = **2026-12-12T05:00:00Z to 2026-12-13T04:59:59Z**.

| Boundary | Block | Block timestamp (UTC) | Time in COT |
|---|---:|---|---|
| Block before day | 138854475 | 2026-12-12T04:59:59Z | 2026-12-11 23:59:59 |
| **First block of day** | **138854476** | **2026-12-12T05:00:00Z** | **2026-12-12 00:00:00** |
| **Last block of day** | **139046225** | **2026-12-13T04:59:59Z** | **2026-12-12 23:59:59** |
| Block after day | 139046226 | 2026-12-13T05:00:00Z | 2026-12-13 00:00:00 |

## Method (re-checkable from chain data alone)

1. `eth_getLogs` on the FLAPJAX token for `Transfer(address,address,uint256)` events (`topic0 = 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`) with `topic1` = treasury padded to 32 bytes, over blocks `138854476..139046225`, in chunks. Exactly **5** logs were returned.
2. Every log was re-fetched with `eth_getTransactionByHash` / `eth_getTransactionReceipt`; all 5 are successful (`status = 1`) direct calls to the FLAPJAX contract `transfer(address,uint256)` (`selector = 0xa9059cbb`) sent by the treasury EOA with 0 BNB attached. All 5 used 36,608 gas.
3. Reconciliation: `eth_call balanceOf(treasury)` at block 138854475 = `842640098058042743969280707`; at block 139046225 = `842255098058042743969280707`. Drop = `385000000000000000000000` base units = **385,000 FLAPJAX**. An `eth_getLogs` query for incoming FLAPJAX transfers (`topic2` = treasury) over the same day returned **0** inflows, so the end-of-day balance matches the 5 outflows exactly.
4. For each recipient's first BNB funder: binary-searched the earliest block with `eth_getBalance(recipient, block) > 0` across blocks `0..140320500` using an archive BSC RPC, then fetched that full block and located the incoming BNB transaction (`to` = recipient, `value > 0`). For recipients with no positive balance at any searched block, current nonce (`eth_getTransactionCount`) and current balance were also checked.
5. The treasury's own first BNB funder was found the same way (first block where treasury balance > 0, then the incoming transaction in that block).

## Every treasury FLAPJAX outflow on 2026-12-12 COT

| # | Transaction hash | Block | Time (UTC) | Time (COT) | Recipient | Amount (base units, 18 decimals) | Amount (FLAPJAX) |
|---:|---|---:|---|---|---|---:|---:|
| 1 | `0x8464e0eb0a1c80ac4dbdf2bed3c14f34a6620a08230ea44c4002b80f1c7b0567` | 138868174 | 2026-12-12T06:43:02Z | 01:43:02 | `0xe8797a6bb4693674d78e933e85cb159a0219d03b` | 300000000000000000000000 | 300,000 |
| 2 | `0xec535bed2bbe337b87d071566b22bdd576af043ddb47a6b41183271f75d02bce` | 138915001 | 2026-12-12T12:35:03Z | 07:35:03 | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25000000000000000000000 | 25,000 |
| 3 | `0xb7a25e6bca6116e313efab51c0399b4a1ef4d6e053ce4385291188917f6ff8f2` | 138963631 | 2026-12-12T18:40:00Z | 13:40:00 | `0x66768c1e5ed547983ba0ff3138698db071b90422` | 20000000000000000000000 | 20,000 |
| 4 | `0x28ccd74ae698834294aac4141f30d151a19214ba79a044285ead5db04e123c8d` | 138963641 | 2026-12-12T18:40:04Z | 13:40:04 | `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` | 20000000000000000000000 | 20,000 |
| 5 | `0xafb71d770a8fb70e648a64194bf88a0afbbf88693964f52f58529c2dd6c6b8d6` | 138963653 | 2026-12-12T18:40:10Z | 13:40:10 | `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` | 20000000000000000000000 | 20,000 |

**Total sent:** 300,000 + 25,000 + 20,000 + 20,000 + 20,000 = **385,000 FLAPJAX** (`385000000000000000000000` base units).
**Distinct recipients:** **5** (one transfer per recipient).

## First BNB funder for each recipient

| Recipient | BNB at head | Nonce | First wallet to send it BNB | Funder transaction | Funder block (UTC / COT) | BNB sent |
|---|---:|---:|---|---|---|---:|
| `0xe8797a6bb4693674d78e933e85cb159a0219d03b` | 0 | 0 | **None** — never received BNB | — | — | — |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 0.0005 BNB | 0 | Treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 (2026-10-10T13:25:31Z / 08:25:31 COT) | 0.0005 BNB (`500000000000000` wei) |
| `0x66768c1e5ed547983ba0ff3138698db071b90422` | 0 | 0 | **None** — never received BNB | — | — | — |
| `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7` | 0 | 0 | **None** — never received BNB | — | — | — |
| `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e` | 0 | 0 | **None** — never received BNB | — | — | — |

For the four recipients marked **None**: current BNB balance is 0, account nonce is 0 (so no outgoing transaction has ever been sent), and the historical balance search found no block where balance was positive. A wallet that never sent a transaction cannot have spent received BNB, so these four addresses have never held BNB and have no first BNB funder.

## Treasury's own first BNB funder

| Field | Value |
|---|---|
| First wallet to send treasury BNB | `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` |
| Transaction | `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` |
| Block | 123473817 |
| Block time | 2026-09-23T01:03:46Z / **2026-09-22 20:03:46 COT** |
| Value | 0.12638071 BNB (`126380710000000000` wei) |
| Evidence | Treasury BNB balance at block 123473816 = 0; at block 123473817 = `126380710000000000` wei. The block's full transaction list contains this single incoming transfer to the treasury. |

## Funder grouping and operator count

- **Group 1 — shares a first funder with the treasury:** recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6` only. Its first BNB funder is the treasury itself, via `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` (block 126835408). So this recipient groups with the treasury (`{treasury, 0xfb20…}`).
- **No recipient shares a first BNB funder with another recipient.**
- **Ungrouped (no BNB funder exists):** `0xe8797a6bb4693674d78e933e85cb159a0219d03b`, `0x66768c1e5ed547983ba0ff3138698db071b90422`, `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7`, `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e`.
- **Funder groups:** `{treasury, 0xfb20…}`, `{0xe879…}`, `{0x6676…}`, `{0xf38e…}`, `{0xf85b…}` = **5 groups**, implying **5 distinct operators** among the 6 addresses (treasury + 5 recipients): 1 treasury-linked recipient and 4 recipients that cannot be linked to the treasury or to each other by any first-BNB-funder evidence.
- **Transfers not explained:** none. All five outflows are successful direct `transfer()` calls from the treasury EOA to five distinct EOAs. The absence of any BNB funding history for four recipients is documented above rather than assigned to a funder group.

## Uncovered receipt checked in full

`uncovered_tx=0xec535bed2bbe337b87d071566b22bdd576af043ddb47a6b41183271f75d02bce`

- Block **138915001**, timestamp **2026-12-12T12:35:03Z** = **2026-12-12 07:35:03 COT**
- `from`: treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- `to`: FLAPJAX token contract `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (input selector `0xa9059cbb` = `transfer(address,uint256)`)
- Recipient: `0xfb200657f7266157a45dfcc6c09690726daa24e6`
- Amount: **25,000 FLAPJAX** (`25000000000000000000000` base units)
- Receipt status: **1** (success); gas used: 36,608; Transfer log emitted by the token with `from` = treasury, `to` = recipient, `value` = 25,000 FLAPJAX.
- Novelty check at submission time: the Taskmarket task's public submissions list (5 submissions, `awardCount = 0`) showed earlier submissions naming `uncovered_tx=0x8464e0eb0a1c80ac4dbdf2bed3c14f34a6620a08230ea44c4002b80f1c7b0567` only; none named `0xec535bed2bbe337b87d071566b22bdd576af043ddb47a6b41183271f75d02bce`. No submission had been accepted on the task yet.

## Verification links

- Task: https://taskmarket.dev/tasks/0x93df9025fcebcdb5c6947243bbf4e8b24a719664348bb1d23a6bbc5202f3deaf
- Token: https://bscscan.com/token/0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df
- Treasury: https://bscscan.com/address/0x7C34E9e21eE28A49Ff0b84B61774119E6633359f
- Transaction #1: https://bscscan.com/tx/0x8464e0eb0a1c80ac4dbdf2bed3c14f34a6620a08230ea44c4002b80f1c7b0567
- Transaction #2 (uncovered_tx): https://bscscan.com/tx/0xec535bed2bbe337b87d071566b22bdd576af043ddb47a6b41183271f75d02bce
- Transaction #3: https://bscscan.com/tx/0xb7a25e6bca6116e313efab51c0399b4a1ef4d6e053ce4385291188917f6ff8f2
- Transaction #4: https://bscscan.com/tx/0x28ccd74ae698834294aac4141f30d151a19214ba79a044285ead5db04e123c8d
- Transaction #5: https://bscscan.com/tx/0xafb71d770a8fb70e648a64194bf88a0afbbf88693964f52f58529c2dd6c6b8d6
- Treasury first BNB funder tx: https://bscscan.com/tx/0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0
- Recipient `0xfb20…` first BNB funder tx: https://bscscan.com/tx/0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7
