# Coinspect data: rating-impact options

Question: how can Coinspect data change Walletbeat ratings? The three paths are:

1. Map more checks onto existing fields.
2. Let features resolve when only some fields are known (partial resolution).
3. Add new feature fields and attributes for checks that are clean pass/fail facts.

Base: `upstream/master` at `bac98d492`. Coinspect snapshot: `data/coinspect/current-reports`. Check definitions and the draft mapping come from the open upstream import PR (`data/coinspect/config/checks.json` and `deploy/coinspect/check-mapping.ts` on that branch). Ratings come from `allRatedWallets` (`data/wallets.ts`), evaluated per variant with `npx tsx`.

## Short answer

- **Path 1 changes 0 ratings.** All checks that map cleanly fill fields in blobs that stay unresolved. Where Walletbeat already has data, Coinspect disagrees 30 to 40% of the time, so Coinspect cannot replace researched values.
- **Path 2 changes 2 ratings, and Coinspect causes neither of them.** If an attribute gives a rating whenever all possible values of the unknown fields give the same rating, then Coinbase Wallet MOBILE becomes `FAIL` and imToken MOBILE becomes `PARTIAL` on `scamPrevention`. Coinspect has no check that fills the field these wallets are missing.
- **Path 3 is the only path where Coinspect data itself changes ratings.** About 28 wallet variants (out of the 31 Walletbeat variants for the 18 wallets with a `coinspectId`) would get new ratings. The cost is new methodology plus backfill for wallets that Coinspect does not cover.

## Scope: which wallets Coinspect covers

18 software wallets have a string `coinspectId`: ambire, bitget, coinbase-wallet, elytro, family, frame, gem, im-token, metamask, bridge-wallet (mtpelerin), nu-fi, okx, phantom, rabby-wallet, rainbow, trust-wallet, uniswap, zerion. Hardware and embedded wallets have none.

How Coinspect platforms map to Walletbeat variants (BROWSER means the browser report; MOBILE means the Android and iOS reports, set to `null` when they disagree, as the upstream PR does):

- No report exists for elytro MOBILE, frame DESKTOP, or mtpelerin BROWSER. family MOBILE has an iOS report only.
- Coinspect also has reports that Walletbeat has no variant for, for example ambire-android.
- All report dates are 2025-12 (mobile) or 2026-01 (browser). That is 11 to 12 months before today (2026-12-09).

Current ratings for the attributes most affected (only variants that are not `UNRATED` or `EXEMPT` are shown):

| Wallet   | Variant          | scamPrevention    | transactionLegibility | duressResistance |
| -------- | ---------------- | ----------------- | --------------------- | ---------------- |
| ambire   | BROWSER          | PARTIAL           | PARTIAL               | EXEMPT           |
| bitget   | MOBILE           | UNRATED           | UNRATED               | FAIL             |
| coinbase | MOBILE           | UNRATED           | UNRATED               | FAIL             |
| gem      | MOBILE           | PARTIAL           | PARTIAL               | FAIL             |
| metamask | MOBILE / BROWSER | PARTIAL / PARTIAL | PARTIAL / PARTIAL     | PARTIAL / EXEMPT |
| phantom  | MOBILE           | UNRATED           | UNRATED               | FAIL             |
| rabby    | MOBILE / BROWSER | FAIL / FAIL       | PARTIAL / PARTIAL     | PARTIAL / EXEMPT |
| rainbow  | MOBILE / BROWSER | FAIL / FAIL       | FAIL / FAIL           | FAIL / EXEMPT    |
| uniswap  | MOBILE / BROWSER | FAIL / FAIL       | PARTIAL / PARTIAL     | FAIL / EXEMPT    |
| zerion   | MOBILE / BROWSER | FAIL / FAIL       | PARTIAL / PARTIAL     | PARTIAL / EXEMPT |

Two variants outside the Coinspect set are rated on these attributes: walletchan BROWSER (`transactionLegibility` PARTIAL) and keycardShell (`duressResistance` PASS, hardware). Across all software wallets, 32 of 44 variants are `UNRATED` on `scamPrevention` and 31 of 44 on `transactionLegibility`.

`duressResistance` is `EXEMPT` for BROWSER, DESKTOP, and EMBEDDED (`src/schema/attributes/security/duress-resistance.ts:290`). Browser lock checks (`PHYS-004`, `PHYS-006~Browser`) therefore cannot change ratings unless that exemption changes.

## Path 1: map more checks onto existing fields

### Which ratings would change

None.

- `scamAlerts` is `VariantFeature<Nullable<ScamAlerts>>` and is resolved with `nullable()` (`src/schema/features.ts:220`, `:525`). The whole blob is `null` while any of its 4 top-level fields is `null`.
- The only check the PR maps is `THRE-003` (scam URL), with fail → `scamUrlWarning: notSupported`. The wallets it would fill (elytro BROWSER, frame BROWSER, mtpelerin MOBILE, okx MOBILE, trust BROWSER) have the whole `scamAlerts` set to `null`. Their other 3 fields stay `null`, so nothing resolves.
- The upstream PR comes to the same result ("no ratings change yet").

### Agreement with researched data

Where Walletbeat already has a value, the overlap shows the meaning problems:

| Check → field                                             | Agree | Disagree (WB vs Coinspect)                                            |
| --------------------------------------------------------- | ----- | --------------------------------------------------------------------- |
| `THRE-003` → `scamUrlWarning`                             | 7     | 5: rabby M+B, uniswap M+B, coinbase M (WB supported, CS 0)            |
| `THRE-005` → `sendTransactionWarning.newRecipientWarning` | 8     | 3: gem M (WB true, CS 0); rabby M+B (WB false, CS 100)                |
| `THRE-002` → `addressPoisoningDetection` (fail only)      | 7     | 4: ambire B (WB true, CS 0); uniswap M, zerion M+B (WB false, CS 100) |

The 738 comment gives other examples: transaction simulation (Uniswap 0 means incomplete simulation, not no simulation), MetaMask approvals (Coinspect counts the Portfolio dApp), and Gem being tested before it added simulation.

### Cost and risks

- Cost: low. The schema does not change. The mapping table and audit already exist in the PR.
- Risks:
  - Coinspect 0 or 100 rarely means the same thing as a Walletbeat `Support`.
  - A pass alone cannot set a supported value, because the blob also needs leak fields.
  - There is no rating benefit.

### First checks

1. For `THRE-003` on rabby and uniswap: read the Coinspect evidence text, and decide whether "0" means "no warning" or "the warning did not fire on Coinspect's test URL". This decides whether even the fail-only mapping is safe.
2. For `THRE-005` on rabby: Walletbeat says `newRecipientWarning: false` and Coinspect gives 100 on all 3 platforms. Find out who is right. This is a data bug either way.

## Path 2: partial resolution

There are two forms.

- **2a: nested `Nullable`.** Make `Nullable` go one level deeper, for example inside `Support<SendTransactionWarning>`, so that `THRE-005` and `THRE-002` can fill single booleans. Ratings that change: **0**. `nullable()` still sets the blob to `null` while the leak fields are unknown, and Coinspect never observes leak fields.
- **2b: rate when the result is the same for all values of the unknowns.** Let an attribute run on a blob that has `null` fields, and return a rating only when every possible completion of the unknown fields gives the same rating. Ratings that change on `scamPrevention`:
  - coinbase MOBILE: `UNRATED` → **FAIL**. `unlimitedApprovalWarning` is `null`, but `scamUrlWarning` leaks `FULL_URL`, which forces `leak_full_url` before any other branch.
  - imtoken MOBILE: `UNRATED` → **PARTIAL**. `sendTransactionWarning` is not supported, and `scamUrlWarning` is privacy-preserving, so the result is `partially_supported` whatever `unlimitedApprovalWarning` is.
  - bitget MOBILE and BROWSER stay `UNRATED`. The 3 known fields are not supported, so the result is FAIL or PARTIAL depending on the unknown field.
  - For wallets where all of `scamAlerts` is `null`, Coinspect can fill at most `scamUrlWarning` and the send booleans. `contractTransactionWarning` and `unlimitedApprovalWarning` have no Coinspect check. Under the GENERIC profile, both FAIL and PARTIAL stay possible. **Coinspect therefore causes 0 changes under 2b either.**

### Cost

- 2a: one more `Nullable` level, plus changes to `nullable()` and the resolved types. Low to medium.
- 2b: a large methodology change. Every attribute has to say which unknowns can change its result. This conflicts with the AGENTS.md rule that the resolved feature is "either a full `F` or `null`". Medium to high.
- The 2 gains come from Walletbeat data that already exists, so they could be taken without Coinspect.

### Risks

- A rating that depends on "any value of the unknown field gives the same result" breaks silently when attribute logic changes. It needs a test that tries every completion.
- Users cannot see that part of the data is unknown.

### First checks

1. Brute-force `scamPrevention` for coinbase MOBILE and imtoken MOBILE with `unlimitedApprovalWarning` set to each possible value (not supported, and supported with all benchmark values). Confirm that the rating does not change.
2. Run the same brute force on `transactionLegibility` for bitget, okx, and phantom (only `erc4361` and `transactionSimulations` are `null`, plus `transactionDetailsDisplay` for bitget). Find out whether 2b would also rate them.
3. `WalletProfile.PAYMENTS` needs only `scamUrlWarning` and `sendTransactionWarning`, so Coinspect could decide its rating. Today only daimo uses it, and daimo has no `coinspectId`. Check this again whenever a wallet with a `coinspectId` moves to the PAYMENTS profile.

## Path 3: new fields and attributes for clean checks

These are the candidate checks from the upstream PR. The counts are for the Walletbeat variants of the 18 Coinspect wallets (P = 100, F = 0, X = Android and iOS disagree):

| Check                          | Fact                                | P / F / X         | Suggested home               |
| ------------------------------ | ----------------------------------- | ----------------- | ---------------------------- |
| `PERM-001`                     | SIWE domain-mismatch warning        | 3 / 25 / 0        | transactionLegibility        |
| `PERM-003`                     | EIP-712 chainId-mismatch warning    | 13 / 14 / 1       | transactionLegibility        |
| `VERI-006`                     | Full signing payload, no truncation | 18 / 8 / 2        | transactionLegibility        |
| `VERI-007`                     | Scroll-to-sign                      | 2 / 26 / 0        | transactionLegibility        |
| `THRE-001`                     | Trusted-app badge                   | 6 / 22 / 0        | scamAlerts                   |
| `THRE-006`                     | Full app URL in connect prompt      | 17 / 8 / 3        | scamAlerts                   |
| `THRE-007`                     | Spam token and NFT filtering        | 18 / 8 / 2        | scamAlerts                   |
| `VERI-001`                     | EIP-55 checksum warning             | 15 / 13 / 0       | scamAlerts                   |
| `PHYS-004`                     | Manual lock                         | 15 / 13 / 0       | duressResistance.basicUnlock |
| `PHYS-006~Browser` / `~Mobile` | Auto-lock                           | 1 / 13 and 4 / 10 | duressResistance.basicUnlock |
| `PERM-006`                     | `eth_sign` rejected                 | 26 / 2 / 0        | new signingMethods           |
| `PERM-009`                     | Chain-switch confirmation           | 12 / 16 / 0       | no current home              |

### Which ratings would change

- **Fold the checks into existing attributes.** All rated Coinspect variants are already PARTIAL or FAIL on `scamPrevention` and `transactionLegibility`. Under "some but not all" logic, an extra failing requirement does not move PARTIAL to FAIL. Ratings that change now: roughly 0, plus some PARTIAL → FAIL moves if a check is made a hard requirement. The bar for PASS goes up for everyone.
  - Adding a required property to an existing blob makes it `null` for wallets that Coinspect does not cover. That turns walletchan BROWSER `transactionLegibility` (PARTIAL) and any future researched wallet `UNRATED` until someone backfills the value.
  - `duressResistance` is rated only for MOBILE. The 9 rated mobile variants (bitget, coinbase, gem, metamask, phantom, rabby, rainbow, uniswap, zerion) would need `PHYS-004` and `PHYS-006~Mobile` values. bitget, coinbase, rabby, rainbow, uniswap, and zerion fail both.
- **New attributes**, for example "signing request safety" (`PERM-001`, `PERM-003`, `PERM-006`, `VERI-006`, `VERI-007`) and "lock hygiene" (`PHYS-004`, `PHYS-006`). About 28 of 31 Coinspect variants would get a new rating, because a report exists for them. Under worst-of logic, almost all would FAIL: only 3 variants pass `PERM-001` and only 2 pass `VERI-007`. The 10 software wallets without a `coinspectId` would be `UNRATED` until researched.

### Cost

- Schema: new properties with `Nullable` at the field level so that wallets without data do not regress, a new `security.signingMethods` feature, new attribute files, and attribute-group weights. Each wallet file also needs `null` entries, following the `/data` explicit-field rule.
- Methodology: you must decide which checks are required. A FAIL on scroll-to-sign (26 of 28 fail) or SIWE mismatch (25 of 28 fail) means almost every wallet fails.
- UI credit: Coinspect attribution on attribute boxes must exist first (upstream step 3 of 4). `coinspectRef()` cannot be used in wallet data yet, because its Vite `?raw` import breaks tsx tools.

### Risks

- **Score meaning.** A new attribute that is based fully on one third-party test means Walletbeat repeats Coinspect's judgement. Small methodology differences become rating differences that Walletbeat cannot explain without Coinspect's evidence.
- **Staleness.** The data is 11 to 12 months old. Walletbeat refs are usually more recent (Gem simulation is an example). There is no rule yet for when a report is too old to use.
- **Platform disagreement.** For the Coinspect wallets, Android and iOS disagree on 15 of 377 check pairs (4%). The most frequent are `PHYS-001`, `THRE-006`, `VERI-006`, and `THRE-007`. MOBILE then becomes `null` for those, and per-variant coverage drops.
- **Coverage asymmetry.** Wallets that Coinspect does not test cannot be rated on the new attribute, and this can look like a penalty.

### First checks

1. **`PERM-006` (`eth_sign` rejected) as a new `signingMethods` field.** It is the cleanest binary result (26 pass, 2 fail: bitget BROWSER and mtpelerin MOBILE). It has no conflicting Walletbeat field and is easy for Walletbeat to verify independently. It is a good pilot for the import and attribution pipeline, with almost no rating churn.
2. **`VERI-006` (full payload display) and `PERM-003` (EIP-712 chainId).** These split the wallets usefully (18/8 and 13/14), and they fit `transactionLegibility`. First check how many of them could be required without making all wallets fail.
3. **`PHYS-004` and `PHYS-006~Mobile` in `duressResistance` (MOBILE only).** These are the only candidates that change existing ratings on 9 rated variants. First decide whether a lock control belongs under "duress", or in a new attribute.

## Recommendation

- Path 1 gives no rating value. Keep it as an audit that finds disagreements with researched data (for example rabby `newRecipientWarning`).
- Path 2b gives 2 ratings without Coinspect. Evaluate it separately from the Coinspect work.
- Only path 3 lets Coinspect data change ratings. Start it with the `PERM-006` pilot after the attribution UI exists.
