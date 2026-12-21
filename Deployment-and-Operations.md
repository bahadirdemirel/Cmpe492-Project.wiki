# Deployment and Operations

**Baseline:** main `180b0a4`. The first diagram is the implemented local development topology. The second is a proposal for operational planning, not infrastructure already deployed or accepted.

## D01 — Current Local Demo Topology

```mermaid
flowchart TB
  subgraph Host[Developer machine]
    Browser[Browser and MetaMask]
    Web[Vite web server]
    API[Django development API]
    DB[(SQLite demo database)]
    RPC[Loopback Hardhat RPC, chain 31337]
    Global[CommunityJukebox and JUKE]
    Local[LocalJukebox]
    Keeper[Local keeper, test signer 19]
    Bots[Optional demo users, signers 1 to 5]
    Admission[Test admission signer 18]
    Browser --> Web
    Browser --> API
    Browser --> RPC
    API --> DB
    API --> RPC
    API --> Admission
    RPC --> Global
    RPC --> Local
    Keeper --> RPC
    Bots --> RPC
  end
  Browser --> Source[Public external audio]
```

| Service | Default demo | Optional parallel feature demo |
| --- | --- | --- |
| Web | `http://localhost:5173` | `http://localhost:15184` |
| API | `http://localhost:8000/api` | `http://localhost:18013/api` |
| RPC | `http://127.0.0.1:8545` | `http://127.0.0.1:18556` |

These are configuration examples, not a claim that a server is currently running. Use the exact matching RPC in MetaMask: independent chains can share chain ID and deployment address. Public Hardhat accounts have no production use. Treasury is test account 17, distinct from admission signer 18 and keeper 19; both contracts send platform income (registration fees, Golden Vote platform shares, room fees) there.

## Reproducible Local Setup

Follow the maintained [repository setup](https://github.com/bahadirdemirel/Cmpe492-Project#setup) for backend environment/dependencies and `npm ci` in frontend/contracts. From the repository root run:

```powershell
npm.cmd run demo
```

The launcher compiles/deploys both contracts, resets the demo database, applies migrations, creates demo accounts, registers ten songs (10 JUKE each to the treasury, so the treasury starts with 100 JUKE), starts API/web/keeper, and sends the scripted round-2 votes. Bots begin from target round 3; every third target round may include Golden Vote. Staff can pause them for manual testing. **Every launcher start creates a fresh chain/database.** Preserve needed evidence before restarting. Clearing obsolete activity/nonce data is scoped to the test wallet/network, not resetting wallet recovery credentials.

Alternative ports:

```powershell
$env:DEMO_WEB_URL='http://localhost:15184'
$env:DEMO_API_URL='http://localhost:18013/api'
$env:DEMO_RPC_URL='http://127.0.0.1:18556'
npm.cmd run demo
```

## Configuration and Upgrade Order

1. Deploy the updated `CommunityJukebox` registry/token with the platform treasury address as its constructor argument (Ignition parameter `treasuryAddress`; see `contracts/ignition/parameters.local.example.json`). Golden Vote, atomic batches and the whole-JUKE fee model require the supporting contract; immutable old deployments keep their old prices and do not acquire new methods, and the web client refuses paid actions on them.
2. Deploy `LocalJukebox` with that registry, treasury and admission signer. Use the existing [Ignition module](https://github.com/bahadirdemirel/Cmpe492-Project/blob/180b0a4df36add7c86630008b1a6ee354a3e157b/contracts/ignition/modules/LocalJukebox.ts).
3. Apply backend migrations, including local room/membership migrations through `0008_local_membership_status` and the staff demo migration where applicable.
4. Align `CHAIN_RPC_URL`, `CHAIN_ID`, `JUKECOIN_ADDRESS`, `LOCAL_JUKEBOX_ADDRESS`, wallet-login domain, CORS and browser `VITE_*` values. The frontend gets local room configuration from the API.
5. Configure the dedicated admission signer only on the backend. Never expose its key through `VITE_*`, wiki, logs or browser code.
6. Start a suitable keeper and verify it advances rounds and settles both contracts. The supplied script supports the local demo only.
7. Run [acceptance scenarios](User-Scenarios-and-Acceptance), verify current epoch scoping, and retain receipts/results.

Use development defaults only in the loopback demo. Production staff users must be provisioned explicitly; known demo credentials are not installed by normal configuration. See [Security](Security-and-Limitations).

## D02 — Proposed Production Topology

```mermaid
flowchart LR
  User[Browser and member wallet] --> HTTPS[HTTPS web delivery, proposed]
  User --> API[HTTPS API service, proposed]
  API --> DB[(Durable database and backups, to select)]
  User --> RPC[Selected EVM RPC, to select]
  API --> RPC
  Keeper[Funded production keeper, not yet provided] --> RPC
  API --> Signer[Protected admission signing configuration, to select]
  Monitor[Monitoring and alerts, to implement] -.-> API
  Monitor -.-> Keeper
  RPC --> Chain[Updated contracts on chosen network]
  User --> Audio[Supported public audio sources]
```

Open decisions include network/token acquisition, hosting/database, secret storage, keeper implementation/funding, observability, backup restoration, incident handling and operational owners. No mainnet deployment, durable chain backup, public SLA or 24-hour soak result is asserted. [Roadmap](Milestones-Roadmap) identifies the remaining release gates.
