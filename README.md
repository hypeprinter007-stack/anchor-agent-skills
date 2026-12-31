# Anchor agent skills

Check a USDC recipient before paying, reconcile a Base wallet, or timestamp a document without uploading it. These are standalone [Agent Skills](https://agentskills.io) for [Anchor](https://anchor-x402.com), not wallet software.

## Choose by task

| Skill | Task | Maximum per request |
|---|---|---:|
| [screen-before-pay](skills/screen-before-pay/SKILL.md) | Screen a wallet before sending USDC | 0.005 USDC |
| [audit-agent-spending](skills/audit-agent-spending/SKILL.md) | Where did my agent spend its USDC? | 0.01 USDC |
| [audit-my-spending](skills/audit-my-spending/SKILL.md) | Owner's view: totals, recurring services, daily trend | 0.01 USDC (0.35 signed report only on request) |
| [prove-document-existence](skills/prove-document-existence/SKILL.md) | Timestamp a document without uploading it | 0.005 USDC |
| [verify-agent-decisions](skills/verify-agent-decisions/SKILL.md) | Check a signed decision receipt | Free |
| [generate-expense-report](skills/generate-expense-report/SKILL.md) | Export a signed x402 expense report | 0.35 USDC |
| [investigate-wallet](skills/investigate-wallet/SKILL.md) | Request a wallet due diligence report | 1.77 USDC |
| [resolve-wallet-name](skills/resolve-wallet-name/SKILL.md) | Resolve an ENS or Solana name | 0.001 USDC |
| [decode-transaction](skills/decode-transaction/SKILL.md) | Explain a blockchain transaction | 0.001 USDC |
| [generate-auditable-randomness](skills/generate-auditable-randomness/SKILL.md) | Roll signed random integers | 0.001 USDC |

## Try one locally

Run these from your project. The first command lists skills without installing them. The second installs the spending audit skill.

```sh
npx skills@1.13.1 add hypeprinter007-stack/anchor-agent-skills --list
npx skills@1.13.1 add hypeprinter007-stack/anchor-agent-skills --skill audit-agent-spending
```

Alternatively copy one complete skill directory into your agent’s skills folder. Check for an existing skill with the same name before installing.

## Other marketplaces

- [skills.sh](https://www.skills.sh/hypeprinter007-stack/anchor-agent-skills) — browse the ten skills and installation counts.
- [ClawHub](https://clawhub.com/@hypeprinter007-stack) — install any published skill with `clawhub install @hypeprinter007-stack/anchor-screen-before-pay`, or list them with `clawhub search anchor-`.

## Hermes, Claude Code and Codex

Hermes does not read skills.sh or ClawHub. Add the repository as a tap, then install a skill by its full identifier:

```sh
hermes skills tap add hypeprinter007-stack/anchor-agent-skills
hermes skills install hypeprinter007-stack/anchor-agent-skills/skills/screen-before-pay
```

Claude Code and Codex both install from the GitHub repository with the skills CLI:

```sh
npx skills@1.13.1 add hypeprinter007-stack/anchor-agent-skills --skill screen-before-pay -a claude-code -a codex --copy
```

The `--copy` flag writes skill files instead of symlinking them. Omit `-a` to install into every detected agent.

Try: “What did my Base wallet spend on x402 in November, grouped by service? Show the price first. Do not pay.” Expect the agent to ask for a public wallet address and the reporting period if missing. It should select the summary, not the report.

## Payment and privacy

Installation does not grant spending authority. Eight skills require an x402 client for paid results. Verification is free. Without a wallet, stop at the unsigned HTTP 402 quote. Never paste wallet secrets into chat. Network requests disclose submitted values to Anchor. Public commitments cannot be retracted.

[Live API contract](https://api.anchor-x402.com/openapi.json) · [Trust and limitations](https://anchor-x402.com/trust/)
