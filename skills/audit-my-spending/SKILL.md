---
name: audit-my-spending
description: "Audit an AI agent's Base wallet x402 spending: totals, by merchant, recurring services, daily trends, and a signed anchored report. Use when the owner asks where the money went or why a charge happened."
---

# Where did my agent spend its money?

Confirm the wallet and period before calling. The default window is the last 30
days; use ISO `from`/`to` with an explicit timezone for a requested period. This
is an audit, not a payment: the agent reads public chain data for a public wallet.

The paid endpoints are:

    POST /v1/ledger/summary   $0.01  categorized totals, group_by service|
                                     recipient|day
    POST /v1/ledger/report    $0.35  async signed, anchored Markdown/CSV job

Send only an approved public Base address and the requested period. A 402 is a
quote, not a result; use a configured x402 wallet with explicit approval, check
the resource/amount/asset/network, and never retry an uncertain charge.

## 1. Get the summary

```json
{
  "wallet": "0xBaseWallet",
  "from": "2026-11-01T00:00:00Z",
  "to": "2026-12-01T00:00:00Z",
  "direction": "outbound",
  "group_by": "service"
}
```

Use `group_by: "recipient"` for merchant addresses and `"day"` for trends.
`include_unfiltered: true` adds non-x402 transfers as `other_transfer`; leave it
false for pure x402 spend. `truncated`/`partial` means a lower bound, not a total.

## 2. Interpret

- Return the wallet, period, direction, USDC total, and transaction count.
- Group by service/recipient; separate unattributed/unknown recipients.
- Identify recurring services from transaction rows or a repeated merchant/amount.
  Labels are estimates; a recurring charge is not automatically legitimate.
- Note the window and any cap/range limits. Do not equate x402 totals with all
  wallet transfers unless unfiltered data was explicitly requested.

## 3. Offer the signed report

For accounting or a third party, offer `POST /v1/ledger/report` ($0.35) with the
same scope plus `format` (`markdown`, `csv`, or `both`) and `title`/`prepared_for`.
It returns a job id; poll the status URL. On `DELIVERED`, the deliverable includes
report URLs, `report_sha256`, an EIP-191 signature, and Base/Solana anchor txs.

Explain that the report URLs are unguessable but public to anyone with the link,
and retained ~12 months. Verify the SHA-256 and signer before accounting use. A
failed job may be refunded automatically (Base) or need manual refund (Solana/Arc).

## 4. Present

- Summary first: total, count, top categories, window.
- Merchant/recipient table, recurring services, daily trend.
- Clear limits: reconstructed at request time, labels estimated, non-x402 excluded
  unless included, partial data is not complete.
- Only offer the paid report if the owner wants a signed artifact; do not order it
  automatically.

## Links

- Dashboard/sample and local script: https://anchor-x402.com/spend-dashboard/
- Receipt verification: https://anchor-x402.com/verify-proofs/
- API docs: https://api.anchor-x402.com/docs
