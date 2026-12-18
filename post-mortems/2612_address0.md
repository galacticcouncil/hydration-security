# Post mortem: 2612 address(0) incident

**Published:** 18 December 2026

**Incident date:** 3 December 2026

**Factual cutoff:** 14 December 2026

## Executive summary

On 3 December, an attacker borrowed millions from Hydration’s lending market
against roughly $7 of SPY collateral. We estimate the attacker realized
**$2.23 million** from the assets they took off Hydration. **Hydration is
operational again, and the protocol has settled all incident-related bad debt
without passing the shortfall on to depositors.**

A flaw in a dependency used by Hydration’s Ethereum compatibility layer let
the attacker set the price of their own SPY collateral. The lending market
accepted that price without an independent check. On 2 December, Creditcoin
patched a related flaw after two attacks. Within hours, the maintainers of
the Ethereum compatibility layer published a patch that revealed details of
the vulnerability without first coordinating disclosure with Hydration.

Nearly **$9 million** was at risk. Hydration’s withdrawal circuit breaker
blocked large transfers out of the network, keeping funds on Hydration for
recovery. The Technical Committee paused affected services that morning, and
Hydration deployed a fix that evening. Governance used the recovered assets
to repay debt. The protocol absorbed the full remaining loss through its
Treasury.

## What happened

Four conditions made the exploit possible.

### 1. A specially crafted Substrate account

Hydration accepted a known class of specially crafted Ed25519 public keys that
could pass signature verification without a valid private-key signature. The
attacker could therefore submit signed extrinsics as AccountId32:

`0x0000000000000000000000000000000000000000000000000000000000000080`

The account was not the all-zero account, so the runtime's existing non-zero
sender check did not reject it.

### 2. The account mapped to EVM `address(0)`

Hydration's EVM origin mapping accepted a Substrate account when its first 20
bytes matched the requested EVM source. The first 20 bytes of the specially
crafted account were zero, allowing it to call EVM contracts with:

`msg.sender = 0x0000000000000000000000000000000000000000`

### 3. The SPY receiver treated `address(0)` as its owner

Ownership of the SPY `OracleReceiver` had been renounced to `address(0)` on 12
October 2026. On Hydration, however, `address(0)` was reachable through the
truncation described above. A transaction from the specially crafted account
therefore passed the receiver's owner check and authorized the attacker's Base
address as a SPY emitter.

### 4. The manipulated price had no independent reference check

The attacker published a real Wormhole message from the newly authorized
emitter. The SPY oracle accepted a price of $2 billion per SPY because no
independent SPY reference price had been configured. Wormhole itself was not
compromised: its guardians authenticated a genuine message from an emitter
that the attacker had first authorized through Hydration's vulnerable owner
path.

With SPY temporarily overvalued, the primary account supplied approximately
0.01 SPY and borrowed from 19 reserves. About ten minutes later, a community
whitehat also borrowed against SPY at the inflated price. A legitimate
update restored SPY to approximately $739 at 04:14 UTC, after which the
remaining SPY collateral was liquidated and the debt became unbacked.

## Impact and accounting

### Estimated attacker proceeds of $2.23 million

The attacker moved 361 ETH and 1,349,723 apyUSD out of Hydration through
Snowbridge, then sold the apyUSD for ETH. We estimate the proceeds from the
ETH transferred directly and the ETH received in those sales at $2.23 million
in total. The attacker later deposited 1,455.1 ETH into Tornado Cash,
including ETH used to fund the account initially.

### Maximum potential exposure: approximately $9.0 million

The manipulated-price window exposed $8,981,449 of liquidity before the price
was corrected:

| Account | Borrowed during the false-price window |
|---|---:|
| Primary attacker | $7,604,643 |
| Whitehat | $1,376,806 |
| **Total** | **$8,981,449** |

The withdrawal circuit breaker kept most of the whitehat’s borrowing on
Hydration. The whitehat moved about $340,000 to other chains, measured
before deducting the bounty. They also transferred about $1.03 million
to the Treasury on Hydration. Those assets never left the network.

In the first recovery batch, governance used approximately $789,000 of that
on-chain Treasury transfer and $4.91 million from the primary attacker’s
Hydration account to repay approximately $5.70 million of debt.

### How the circuit breaker contained the loss - and why it did not cover apyUSD

Hydration's global withdrawal circuit breaker stopped larger attempts to
withdraw ETH, tBTC, wstETH, and PAXG because those assets counted toward the
configured limit. This materially reduced the amount the attacker could remove
and was a key reason the approximately $9.0 million exposure did not become the
final loss.

apyUSD was misconfigured as a `Token` asset without a withdrawal-limiter
override. At the time, the runtime automatically counted `External` and
`Erc20` assets but ignored an unclassified `Token`. The seven apyUSD transfers
therefore did not increase the global withdrawal accumulator. apyUSD has since
been explicitly classified as `External`.

## Response timeline

All times are UTC.

| Time | Event |
|---|---|
| 03:08 | The specially crafted account authorized the attacker-controlled Base emitter on the SPY receiver. |
| 03:17 | The attacker-supplied oracle message was delivered and SPY moved to $2 billion. |
| 03:17–03:19 | The primary account supplied SPY and borrowed approximately $7.60 million. |
| 03:27–03:53 | The whitehat borrowed approximately $1.38 million against SPY on Hydration. |
| 03:48–05:14 | The primary account transferred 361 ETH and 1,349,723 apyUSD out through Snowbridge. |
| 04:14 | A legitimate update restored SPY to approximately $739 and the remaining SPY collateral was liquidated. |
| 05:14 | The attacker's final successful outflow completed. |
| 05:25 | Hydration suspended XCM sending and execution. |
| 06:09 | Technical Committee motion 436 paused EVM, permit, dispatcher, and cross-chain entry points. |
| 06:12 | Technical Committee motion 437 paused new intents. |
| 3 Dec, 16:50:48 | The Technical Committee reopened intent submission in [motion 442](https://hydration.subsquare.io/techcomm/proposals/442) at block 17,731,815. |
| 19:49 | [Referendum 470](https://hydration.subsquare.io/referenda/470) authorized runtime spec 463. |
| 22:11 | Runtime spec 463 was activated, closing the specially crafted account and EVM-origin exploit path. |
| 22:29 | [Referendum 471](https://hydration.subsquare.io/referenda/471) removed the rogue emitter and repaid approximately $5.70 million using retained or returned assets. |
| 3 Dec, 23:05:54 | The Technical Committee resumed cross-chain messaging and reopened EVM transactions, cross-chain transfers, liquidations, permit calls and the affected proxy functions in [motion 445](https://hydration.subsquare.io/techcomm/proposals/445) at block 17,741,365. Withdrawal limits remained in force. |
| 4 Dec, 08:43:12 | In [motion 448](https://hydration.subsquare.io/techcomm/proposals/448), the Technical Committee reset the withdrawal lockdown and lifted the individual lockdowns on three stablecoin assets at block 17,756,661. |
| 4 Dec, 09:28 | [Referendum 472](https://hydration.subsquare.io/referenda/472) isolated the apyUSD reserve and restored a direct Aave emergency-control path. |
| 8 Dec, 22:26 | [Referendum 475](https://hydration.subsquare.io/referenda/475) settled the incident-related apyUSD bad debt, resolved affected apyUSD/HOLLAR loops, and closed the reserve to new supply and borrowing while preserving repayment and withdrawal. |
| 11 Dec, 15:57 | Runtime spec 465 was activated after [referendum 476](https://hydration.subsquare.io/referenda/476), adding XCM and withdrawal-limiter defense in depth. |
| 13 Dec, 15:00 | [Referendum 477](https://hydration.subsquare.io/referenda/477) cleared the remaining incident debt positions. The Treasury assumed the remaining debt. |

## Containment and recovery

The response proceeded in four stages.

### 1. Limit withdrawals and pause affected services

The withdrawal circuit breaker blocked transfers that exceeded its limit.
Hydration then suspended XCM and paused the EVM and other public
execution paths that could repeat the
exploit or move assets. Follow-up attempts to re-authorize the attacker's
emitter were blocked by these pauses.

### 2. Deploy the runtime fix

Runtime spec 463 added two independent protections:

- reject EVM `address(0)` in the truncated-address origin mapping;
- reject transactions from the known specially crafted Ed25519 AccountId32
  values.

The runtime fix was active before EVM execution was temporarily opened inside
the recovery batch.

### 3. Recover retained assets and remove the oracle backdoor

Referendum 471 deleted the rogue SPY emitter directly from storage, preserved
the legitimate emitter, and used assets still on the primary account to repay
approximately $4.91 million of debt. It also repaid approximately $789,000
of the whitehat’s debt using assets the whitehat had transferred to the
Treasury on Hydration. The batch temporarily opened `EVM.call` for the
recovery and paused it again before completion.

### 4. Settle the remaining bad debt

Referendum 475 resolved approximately 1.379 million apyUSD of incident debt,
closed the affected apyUSD/HOLLAR loops, returned residual apyUSD to their
owners, and closed the apyUSD reserve to new supply and borrowing while
preserving repayment and withdrawal. This was a protocol-funded resolution,
not recovery from the attacker.

Referendum 477 then cleared every remaining debt position on the attacker and
whitehat accounts. The Treasury used available holdings and, where necessary,
assumed collateralized HOLLAR and ETH debt. This removed the uncollateralized
debt from those accounts and put the residual economic liability on the
protocol balance sheet.

Final state verification at mainnet block 18,131,623 confirmed:

- zero apyUSD variable debt on the attacker and whitehat accounts;
- zero HOLLAR variable debt on all eight apyUSD loop accounts included in the
  resolution;
- zero debt across all 33 positions targeted by referendum 477, including all
  23 positions belonging to the attacker and whitehat accounts.

## Remediation completed

Hydration completed the following incident-driven changes:

- rejected EVM `address(0)` origins in the truncated-address mapping;
- rejected transactions from all known specially crafted Ed25519 account
  encodings;
- removed the unauthorized SPY emitter while preserving the legitimate one;
- classified apyUSD as `External` for global withdrawal-limit accounting;
- isolated the apyUSD reserve and blocked new supply and borrowing after
  settling its incident debt, while preserving repayment and withdrawal;
- restored a Technical Committee-controlled Aave emergency-admin path;
- blocked withdrawals performed inside inbound XCM messages when they exceed
  the global withdrawal window;
- replaced XCM's unrestricted call filter with a narrow allowlist for the
  required external oracle updates;
- verified recovery batches through both emitted events and resulting state,
  including checks for failures hidden inside wrapper calls.

## Lessons and next steps

### Double down on circuit breakers

The incident demonstrated that Hydration's global withdrawal circuit breaker
works. For assets covered by its accounting, it blocked larger outflows and
materially reduced the final loss even after upstream controls had failed. The
apyUSD gap was a configuration failure, not a failure of the circuit-breaker
mechanism, and the immediate misconfiguration has been corrected.

The next step is to make that protection harder to misconfigure. Externally
transferable assets should be covered by safe defaults, with deliberate review
for any exception. Asset onboarding and runtime-release checks should verify
circuit-breaker coverage, while continuous monitoring should flag missing or
inconsistent classifications before they can become an incident path.

### Gate oracle updates, not only their source

Authenticating an oracle update proves where it came from; it does not prove
that the price is reasonable. Price feeds used as collateral should therefore
use gated oracles that accept updates only within predefined boundaries around
an independent reference price. Updates outside those boundaries should be
rejected and handled through a controlled emergency process.

This limits the impact of a compromised or incorrectly authorized price source:
even an authorized emitter cannot move a collateral price arbitrarily in a
single update. The gate should fail closed when its independent reference is
missing or unavailable.

## Prior public vulnerability context

The vulnerability class was public before the Hydration incident. The following
chronology provides the relevant ecosystem context.

- On 17 September 2026, [Bittensor PR
  #3177](https://github.com/opentensor/subtensor/pull/3177) implemented
  protections against specially crafted Ed25519 accounts and EVM `address(0)`
  origins. The project-specific change attracted limited attention, and its
  relevance did not reach Hydration as actionable security information before
  the incident.
- On 2 December, CTC Chain/Creditcoin suffered two in-the-wild attacks using the
  same general runtime/EVM owner-validation class. Its runtime fix was active
  at 06:39 UTC.
- At 15:04 UTC the same day, [Frontier PR
  #1931](https://github.com/polkadot-evm/frontier/pull/1931) publicly proposed
  rejecting zero-address EVM origins and was merged at 16:00 UTC. Hydration was
  not notified directly before the PR was published. While the PR provided a
  mitigation, publishing it also made the vulnerability and its technical
  details visible to a broader audience, against the backdrop of the Creditcoin
  attacks earlier that day.

Nothing in the available evidence establishes which, if any, public source
informed the Hydration attacker.

## Investigation status

The investigation into the primary attacker remains active and continues to
advance. Investigators are correlating useful signals from the attacker's
interactions with Hydration's explorer, Tornado Cash, and other services used
during the attack and subsequent movement of funds with on-chain timing and
fund flows. This work has already produced valuable investigative leads.

We will not disclose the underlying evidence while tracing and attribution
work continues. Privacy tools can obscure individual hops, but they do not
erase the wider operational trail.

## Current status

- Hydration's general functionality is fully operational.
- The apyUSD reserve is closed to new supply and borrowing, while repayment and
  withdrawal remain available; its incident-related bad debt has been settled.
- All debt positions on the attacker and whitehat accounts have been repaid and
  closed.
- The protocol absorbed the full unrecovered loss through its Treasury.
- The original exploit path and the secondary XCM paths identified during the
  review have been closed.

The on-chain financial recovery is complete. Fund tracing and attribution
continue.
