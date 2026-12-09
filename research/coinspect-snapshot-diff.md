# Coinspect snapshot diff: pinned commit vs upstream main

Question: between the pinned Coinspect commit and current `coinspect/wallet-security-ranking` `main`, which check IDs and wallets changed, which `WSR-THRE-003.v1` scores changed, and what must change in `coinspectId` mappings and in the check classification table of the Coinspect import PR (`deploy/coinspect/check-mapping.ts`)?

## Sources

- Pinned: `8c05ef0116fb44d3fad0d8c3147c85a9b5b81337` (`data/coinspect/upstream-commit.ts`). The vendored `data/coinspect/current-reports/` matches upstream `current-reports/` at this commit byte for byte (images excluded).
- Upstream `main`: `5363a093bb27b9c91f35e9daaf73e1639fd149e9` (2026-12-08), 24 commits ahead, 0 behind (GitHub compare API).
- Upstream files compared: `config/checks.json`, `config/wallets.json`, `current-reports/*/*.json`, `ranking-changelog.md`.
- Coinspect import PR head `709ca447c0d20caf046f107bee634b30f606762b` (branch `738-coinspect-import`): `deploy/coinspect/check-mapping.ts`, `deploy/coinspect/check-classification.ts`, `src/schema/coinspect.ts`, `data/coinspect/config/checks.json`.
- Walletbeat data at upstream `master` `bac98d492`.

Upstream commits that matter:

| Commit                             | Date                     | Change                                                                                               |
| ---------------------------------- | ------------------------ | ---------------------------------------------------------------------------------------------------- |
| `29416dbb`..`a61b5798`, `c96a86e8` | 2026-08-11 to 2026-09-29 | Rewording of 6 checks in `config/checks.json`                                                        |
| `54b46605`                         | 2026-09-02               | Publishes 2026-09-01 browser round (round 4)                                                         |
| `1935123e`, `2ddf45ff`             | 2026-09-04               | Remove Ctrl Wallet and Elytro "from the evaluation pool". **Both edit only `ranking-changelog.md`.** |
| `ce7c31c9`                         | 2026-12-02               | Adds `cake` and `kraken-wallet` to `config/wallets.json`                                             |
| `745a6b70`                         | 2026-12-08               | Publishes 2026-12-07 mobile round (round 4.1)                                                        |

## Check IDs

- `config/checks.json`: **no IDs added, removed or renamed.** Both commits define the same 34 IDs. The split `WSR-PHYS-002~Browser.v1` / `~Mobile.v1` and `WSR-THRE-002.v2` already existed at the pinned commit; only the reports lagged.
- Reports: at the pin, all 77 reports used the legacy `WSR-PHYS-002.v1` and `WSR-THRE-002.v1`. On `main`, 70 re-run reports use `WSR-PHYS-002~Browser.v1` (19) / `~Mobile.v1` (51) and `WSR-THRE-002.v2` (70). The 13 reports that were not re-run still use the legacy IDs (list below). So both legacy IDs remain live in `current-reports/`.
- Reworded checks (same ID and version, new `criteria`/`instructions`/`description`):
  - `WSR-PERM-004.v1`: a list of connected dApps is now required only if the wallet allows multiple simultaneous connections.
  - `WSR-THRE-004.v1`: now "read access to the account (addresses, balance, or history) and ability to request approvals"; was "balance and activity, and approvals".
  - `WSR-THRE-007.v1`: spam tokens must be hidden; spam NFTs hidden or no NFT view.
  - `WSR-VERI-002.v1`: "addresses, contract addresses, **or** transaction hashes" (was "and"); description now "at least one key identifier".
  - `WSR-VERI-004.v1`: pass needs interpreted fields (for example Permit spender/amount/deadline); indented or highlighted raw JSON fails.
  - `WSR-VERI-005.v1`: instructions only (well-known token plus custom ERC-20).
- Score domains on `main`: all checks are `{0, 100}` except `WSR-THRE-002.v2` and `WSR-VERI-002.v1` (`{0, 50, 100}`). `WSR-THRE-003.v1` is still only `{0, 100}`.

## Wallets and reports

- Report directories removed: **none** (77 to 83).
- Report directories added: `cake-android`, `cake-ios`, `kraken-wallet-android`, `kraken-wallet-ios` (new makers `cake`, `kraken-wallet`), and `coin-98-android`, `coin-98-ios` (existing maker `coin-98`).
- `config/wallets.json`: adds `cake`, `kraken-wallet`; removes nothing (`elytro`, `ctrl-wallet`, `tomo`, `exodus`, `frame` remain).
- Changelog pool removals (reports kept on disk, frozen at old dates):
  - Round 4 (2026-09-01, browser): Tomo, Frame (version unchanged), Ctrl Wallet (shut down), Elytro (moved to an agent-oriented interface).
  - Round 4.1 (2026-12-07, mobile): Tomo, Ctrl Wallet, Exodus, Ambire Android (re-test planned), AlphaWallet Android, MEW Wallet Android.
- The 13 frozen reports (legacy check IDs): `alpha-wallet-android`, `ambire-android`, `ctrl-wallet-{android,browser,ios}`, `elytro-browser`, `exodus-{android,ios}`, `frame-browser`, `mew-wallet-android`, `tomo-{android,browser,ios}`.
- All other 64 existing reports were re-run (browser to 2026-09-01, mobile to 2026-12-07).

## `WSR-THRE-003.v1` score changes

Per report (old to new). Unlisted reports did not change.

| Report                                        | Old | New   |
| --------------------------------------------- | --- | ----- |
| binance-android, binance-browser, binance-ios | 0   | 100   |
| bitget-android, bitget-ios                    | 0   | 100   |
| bridge-wallet-android, bridge-wallet-ios      | 0   | 100   |
| coin-wallet-android                           | 0   | 100   |
| coinbase-wallet-android, coinbase-wallet-ios  | 0   | 100   |
| okx-android, okx-ios                          | 0   | 100   |
| phantom-ios                                   | 0   | 100   |
| trust-wallet-browser                          | 0   | 100   |
| uniswap-android, uniswap-browser, uniswap-ios | 0   | 100   |
| unstoppable-wallet-android                    | 0   | 100   |
| **family-ios**                                | 100 | **0** |
| **phantom-browser**                           | 100 | **0** |

New reports: cake-{android,ios} 100, kraken-wallet-{android,ios} 100, coin-98-android 100, coin-98-ios 0.

Effect through the PR's `coinspectScamUrlWarning` (100 gives no value, 0 gives `notSupported`, Android/iOS disagreement gives `null`), for wallets with a `coinspectId`:

| Wallet (variant)                   | At pin          | On `main`                    | Walletbeat today                                |
| ---------------------------------- | --------------- | ---------------------------- | ----------------------------------------------- |
| family (mobile)                    | null            | **notSupported**             | `scamAlerts: null`                              |
| phantom (browser)                  | null            | **notSupported**             | `scamAlerts: null`                              |
| phantom (mobile)                   | null (conflict) | null                         | `scamAlerts: null`                              |
| okx (mobile)                       | notSupported    | null                         | `scamAlerts: null`                              |
| mtpelerin / bridge-wallet (mobile) | notSupported    | null                         | `scamAlerts: null`                              |
| trust-wallet (browser)             | notSupported    | null                         | `scamAlerts: null`                              |
| bitget (mobile)                    | notSupported    | null                         | researched `notSupported`                       |
| coinbase-wallet (mobile)           | notSupported    | null                         | researched `supported` (old contradiction gone) |
| uniswap (browser, mobile)          | notSupported    | null                         | researched `supported` (old contradiction gone) |
| elytro, frame (browser)            | notSupported    | notSupported (frozen report) | `scamAlerts: null`                              |
| nufi (browser)                     | null            | null                         | `scamAlerts: null`                              |

Unchanged and still contradicting researched data: rabby (browser and mobile, Coinspect 0, Walletbeat `supported`). Gem and bitget browser agree with `notSupported`.

## Required changes

### `deploy/coinspect/check-mapping.ts` (classification table)

- **No rows to add or remove.** The 34 `checks.json` IDs plus the 2 legacy IDs are all still present (legacy IDs in the 13 frozen reports), so `check-classification.ts` reports nothing as unclassified or stale.
- Keep `WSR-PHYS-002.v1` and `WSR-THRE-002.v1` skip rows; their "still used by reports" reasons stay true. They become stale only when Coinspect re-runs or deletes the 13 frozen reports.
- `WSR-THRE-003.v1` mapping (`100: coinspectNoValue`, `0: notSupported`) still covers every score. No change.
- Update skip reasons that restate reworded criteria:
  - `WSR-PERM-004.v1`: "Lists and revokes connected dApps" becomes "revokes dApp access; lists connections only if multiple are allowed". Still a skip.
  - `WSR-THRE-004.v1`: "balance, history, and signing access. That is three facts" becomes two facts (read access plus signing request ability). Still a skip.
  - `WSR-VERI-002.v1`: "Links addresses and transaction hashes" becomes "addresses, contract addresses, or transaction hashes". Still a skip.
  - `WSR-VERI-004.v1`: "readable struct rather than raw JSON" becomes "interpreted fields; indented raw JSON fails". Still a skip.
  - `WSR-THRE-007.v1`: reason still accurate. `WSR-VERI-005.v1`: instruction change only; reason still accurate.
- Re-vendor `data/coinspect/config/checks.json` at the new commit (the PR's update script already copies it).

### Wallet data in the PR (`scamUrlWarning` wiring)

- `family.ts`: Coinspect now gives `notSupported`; the wiring now produces a value (it gave `null` at the pin).
- `phantom.ts`: browser now gives `notSupported`; mobile gives `null` (both reports 100, no longer a conflict).
- `okx.ts` mobile and `mtpelerin.ts` mobile: now `null`. The audit no longer requires this wiring; it stays harmless.
- `elytro.ts`, `frame.ts`: still `notSupported`, but from reports frozen at 2026-01-12 that Coinspect no longer re-tests.
- `nufi.ts`: unchanged (`null`).
- No new `unusedValues` appear for wallets outside the PR: every other mapped wallet whose `scamAlerts` is `null` now scores 100 (trust-wallet browser moved 0 to 100).

### `coinspectId` mappings and `tests/coinspect-integrity.test.ts`

- **Elytro: no change needed for the test.** `elytro-browser` is still in `current-reports/` with `walletMakerUID: "elytro"`, so the "maps only to Coinspect IDs present in current-reports" test still passes. The upstream walletbeat Coinspect-staleness issue assumes the report is deleted; it is not. Whether to keep using a frozen report that Coinspect has dropped from its pool is a policy choice; if Walletbeat wants to stop, set `coinspectId: { type: 'NO_COINSPECT_ID' }` and remove the Elytro wiring from the PR. The same choice applies to Frame (browser frozen) and Ambire Android (frozen, re-test planned).
- **Add `cake` and `kraken-wallet` to `knownUnmappedCoinspect`.** Walletbeat has no Cake or Kraken wallet, and the test fails on unmapped makers otherwise.
- No other `coinspectId` value changes: no maker was renamed or removed.
- `ctrl-wallet`, `tomo`, `exodus`, `alpha-wallet`, `mew-wallet` stay in `knownUnmappedCoinspect` (reports still on disk).
