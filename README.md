# Confidential EVM field test

**Question:** Which EVM chains offer confidential transactions for institutions, and what does each one actually hide?

**Method:** one confidential transaction per chain, read on the public explorer on 10–11 December 2026. Full steps in [METHOD.md](METHOD.md).

![cover](images/cover.png)

## Result

| Shown on the public explorer | Rayls Enygma (testnet pilot) | Zama cUSDC (Ethereum) | Oasis Sapphire |
|---|---|---|---|
| Real sender | hidden (relayer shown) | public | public |
| Receiver | hidden | public | hidden for this call |
| Amount | hidden (Value 0) | hidden (•••••) | readable in events |
| Asset | hidden | public | readable in events |
| Function / status | contract name only | public, plus 72 FHE operations | encrypted |
| Fee | public | public | public |

Raw data: [data/observations.csv](data/observations.csv) · Transaction links: [data/transactions.md](data/transactions.md)

![matrix](images/image-1-matrix.png)

## Evidence

| Rayls Enygma | Zama cUSDC | Oasis Sapphire |
|---|---|---|
| ![](evidence/rayls-1-send-form.png) Send form: Public / Hidden / Auditor | ![](evidence/zama-1-cusdc-token.png) cUSDC token page (ERC-7984) | ![](evidence/oasis-1-encrypted-in-list.png) "This transaction is encrypted" |
| ![](evidence/rayls-2-sent-privately.png) Sent privately, proof made in the browser | ![](evidence/zama-2-swap-amounts-hidden.png) Wallets public, amounts ••••• | ![](evidence/oasis-2-tx-encrypted.png) Status and type encrypted |
| ![](evidence/rayls-3-explorer-tx.png) Explorer: relayer, Value 0, RLS gas share | ![](evidence/zama-3-fhe-operations.png) 72 FHE operations, public | ![](evidence/oasis-3-encrypted-fields.png) Encrypted data and result |
| | | ![](evidence/oasis-4-events-public.png) Events readable: 12.56 ROSE transfer |

Video walkthrough (44 s): https://youtu.be/ct8v6tKhgM0?si=AhEWGwObV_CUcMNO

## Who can still see it

![who sees what](images/image-3-who-sees-what.png)

- **Rayls Enygma:** an optional auditor sees the transactions whose view key is shared with it, and cannot spend ([Enygma repo](https://github.com/raylsnetwork/Enygma)). Shielded from the public, not from the auditor.
- **Zama:** KMS operators hold the key in shares and decrypt on request ([L2BEAT](https://l2beat.com/privacy/projects/zama-confidential-tokens)).
- **Oasis Sapphire:** contracts run in SGX enclaves; events are public unless the contract encrypts them ([Oasis docs](https://docs.oasis.io/build/sapphire/ethereum)).

## Not tested here
Permissioned EVM chains (ZKsync Prividium, Paladin on Besu, Rayls sovereign chains) keep data with the operator, so there is no public explorer to test. See [SOURCES.md](SOURCES.md).

## Write-up
Medium article: https://medium.com/@vigneshwaradla/which-evm-chains-offer-confidential-transactions-for-institutions-b7726b20276d

Author: [@vigneshwar_009](https://x.com/vigneshwar_009). Recordings are my own. Ads on third-party explorers were cropped out. Nothing was signed on Ethereum or Sapphire.
