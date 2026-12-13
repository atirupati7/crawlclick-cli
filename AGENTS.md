# AGENTS.md — crawlclick CLI

Guidance for coding agents that run or change `crawlclick`.

## Running it

- Always pass `--json` and branch on the exit code: 0 positive, 1 negative, 2 usage,
  3 inconclusive, 4 could not complete. Inconclusive (3) is never a spoof. A DNS failure or a key
  you do not hold proves nothing either way.
- A User-Agent match (`verify ua`) is a claim, not an identity. Use `verify ip`, `verify rdns` or
  `verify request` before you treat traffic as a real crawler.
- Credentials come from environment variables only. Never put a key on the command line, in a file
  you commit, or in output you show a user. `partner keygen` prints a secret seed: store it in a
  secret manager and show the user only the public key.
- `partner decide` against a live service counts toward the partner's daily fill cap. Do not call
  it in loops or speculatively. `partner confirm` only for a placement that was shown, with its
  disclosure: **disclosure is a condition of payment**.
- Money in output is integer micro-dollars (`price_micros`). Never present it as earnings: it is the
  advertiser's price, and the partner's share is set in their agreement.
- Never promise citations, mentions, rankings or referrals, and never quote prices or payouts; link
  to https://www.crawlclick.com/pricing/.

## Changing it

- Behaviour belongs in `@crawlclick/sdk`; the CLI only parses arguments, calls the SDK and formats
  output. Keep commands and their JSON stable, and record changes in `CHANGELOG.md`.
- Every command needs `--json` output, a meaningful exit code and a hermetic test in
  `test/cli.test.ts` (inject `fetch`, `resolver`, `clock`, `readFile`).
- `npm run typecheck && npm test && npm run build` must pass.
