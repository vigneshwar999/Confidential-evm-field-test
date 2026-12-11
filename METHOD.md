# Method

## Question
For one confidential transaction on each chain, what can anyone with a browser read on the public block explorer?

## Rules I followed
1. Use the official or default explorer for each chain.
2. Record the screen at 2880×1620, 60 fps, and keep the raw recordings.
3. For each transaction, note six fields: real sender, receiver, amount, asset, function or status, fee.
4. Mark each field **public**, **hidden**, or **in events** (hidden in the call, but readable in emitted events).
5. Separate what I **observed** on the explorer from what is **documented** by the project. Documented claims link to the source.
6. Sign nothing on Ethereum or Sapphire. Only the Rayls test used my own wallet, on testnet.

## Steps per chain

**Rayls Enygma (testnet pilot)**
1. Open enygma-testnet.rayls.com, connect, shield a small amount of USDr and RLS.
2. Send 3 USDr privately to a second account. Read the Public / Hidden / Auditor lines before signing.
3. Click the transaction link and read From, Interacted with contract, Tokens transferred and Value.

**Zama cUSDC (Ethereum)**
1. Open the cUSDC token page on eth.blockscout.com (ERC-7984, tagged "Zama: cUSDC Token").
2. In Token transfers, open a transaction between ordinary wallets (not a mint from 0x000…000).
3. Read Details and Token transfers, then open the FHE operations tab.

**Oasis Sapphire**
1. Open explorer.oasis.io/mainnet/sapphire. In Latest Transactions, filter by type or look for the lock icon ("This transaction is encrypted").
2. Open the transaction. Read Status, Type, Format, From, Amount, Fee.
3. Click "Show advanced fields" (public key, data nonce, encrypted data, encrypted result), then scroll to Events.

## Limits
- One transaction per chain. A different contract can show different fields (on Sapphire, a contract can encrypt its events).
- Enygma Public is a testnet pilot. Mainnet behaviour may differ; check docs.rayls.com for view-key scope and fees.
- The Zama transaction is a swap, not a plain transfer. A wrap from USDC to cUSDC shows the address and amount in public (see L2BEAT).
- I did not test permissioned chains (ZKsync Prividium, Paladin, Rayls sovereign chains). Outsiders have no explorer for them, by design.
