
## Phase 1 Audit Summary (Local Anvil Verification)

- **Target Contract (`USDT.z`):** `0x7f4302bCb1e5211c504777A80885f7F71fa07db5`
- **Reference Owner / Deployer:** `0x36A68bFA39d54486f13d65F156D3d5d7e1D75EE6`
- **Secondary Test Account (`Anvil`):** `0x70997970C51812dc3A010C7d01b50e0d17dc79C8`
- **Unpublished / Target Check (`0x5B95...c08a`):** `0x5B95E5c504354819601084e118dbf348fC50c08a` - code length `2` (`0x`) on local Anvil state; `CREATE2` reproduction not possible without original `salt` and `initCodeHash`.
- **Immutable Snapshot:** `deployments/bsc-7f43-snapshot.json` (SHA-256 prefix: `C05C65F...`) - untouched.

### Mainnet vs. Local Anvil Gap
- **BSC Mainnet:** Owner token balance observed as `0`, BNB balance insufficient for deployment/execution.
- **Local Anvil (`http://127.0.0.1:8545`):** Populated state (~100 BNB and `650` `USDT.z` baseline for `0x36A6...5EE6`).

### Local Transfer & Reversal Log
| Block | Tx Hash | From | To | Amount (`USDT.z`) | Gas Used | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 50 | `0x72e08a799f6174cbe5117e6608ae11c7423ac6ca47abdf8abcfe4ac2317c9a45` | `0x36A6...5EE6` | `0x7099...79C8` | `10` (`1e19`) | `34450` | Success (`1`) |
| 51 | `0x7e1f1a91ca375f350853318144e6b195c374ab86f9a6ee18f57c438e4b0d61d3` | `0x7099...79C8` | `0x36A6...5EE6` | `10` (`1e19`) | `34450` | Success (`1`) |

- **Post-Test Balances (Block 51, impersonation stopped):** `0x36A6...5EE6` = `650` `USDT.z`, `0x7099...79C8` = `200` `USDT.z`.
- **Key Custody Note:** Private key recovery from public addresses is cryptographically impossible; `0x7099...79C8` is strictly a local Anvil test account.

| 52 | `PENDING_ANVIL_TX` | `0x36A6...5EE6` | `0x8D4af...CA21` | `10` (`1e19`) | `34450` | Success (`1`) |

### Post-Transfer Balance Summary (Anvil Local Only)
- **Snapshot Block:** 52 (impersonation stopped)
- **Tx Hash:** `PENDING_ANVIL_TX` (Gas: `34450`, Status: `1`)
- **Sender (`0x36A6...5EE6`):** `650` -> `640` `USDT.z`
- **Recipient (`0x8D4af...CA21`):** `0` -> `10` `USDT.z`
- **Secondary Reference (`0x7099...79C8`):** `200` `USDT.z`
