# BugZap v3

Protocol-aware, profit-driven smart contract audit generator.

BugZap can:
- Analyze an on-chain target contract and generate smart tests (fuzz, invariants, exploits) and a markdown report.
- Inspect a GitHub repository to understand layout, frameworks, and patterns, and optionally run the repo’s own tests.

## Prerequisites

- Node.js >= 18
- git (for repo analysis)
- Optional (recommended for executing generated or native tests):
  - Foundry (forge/cast) — https://book.getfoundry.sh/getting-started/installation

## Install

Local development (recommended):
- npm install
- npm link

This makes the bugzap CLI available globally on your machine.

Alternatively, run locally without linking:
- npx bugzap analyze --help
- or: npx ./BugZap/index.js analyze --help

Uninstall/unlink:
- npm unlink -g bugzap

## Environment

- ETHERSCAN_API_KEY — used to fetch verified ABIs for on-chain analysis.
- ETH_RPC_URL — used for executing tests with a fork (or pass --rpc-url directly).

## Usage

BugZap has one primary command: analyze. It supports two modes.

1) On-chain target analysis
- Fetch contract ABI/bytecode (Etherscan, local ABI file, or RPC)
- Fingerprint the contract (patterns, type)
- Generate tests (fuzz, invariants, exploits)
- Optionally run tests and output a security report

Command:
- bugzap analyze --target 0x... [--chain ethereum|bsc|polygon|arbitrum|optimism|base] [--rpc-url <URL>] [--etherscan-key <KEY>] [--out <dir>] [--run] [--verbose]

Common flags:
- --target 0x...           Contract address to analyze
- --chain <name>           Chain to use (default: auto-detect from --rpc-url or ethereum)
- --rpc-url <URL>          RPC endpoint to fetch bytecode or run tests (fallback to ETH_RPC_URL)
- --etherscan-key <KEY>    Etherscan-like API key for ABI fetching
- --out <dir>              Directory to write generated tests/report (default: .)
- --run                    Execute the generated tests (requires Foundry)
- --verbose                More logs

Outputs:
- Generated tests in test/fuzz, test/invariant, test/exploit, test/integration
- security-report.md in the chosen --out directory

Examples:
- bugzap analyze --target 0x1234... --chain ethereum --rpc-url $RPC_URL --etherscan-key $ETHERSCAN_API_KEY --run
- bugzap analyze --target 0x1234... --rpc-url https://mainnet.infura.io/v3/<KEY>

2) GitHub repository analysis
- Clone the repo (with optional ref/subdir)
- Detect frameworks (Foundry/Hardhat/Truffle), solidity pragmas, and common patterns
- Optionally run native tests
- Produce a repo analysis report

Command:
- bugzap analyze --repo <url|owner/repo> [--ref <branch|tag>] [--subdir <path>] [--run-tests] [--out <dir>] [--verbose]

Common flags:
- --repo <url|owner/repo>  GitHub repo to analyze (e.g., myorg/my-protocol or https://github.com/myorg/my-protocol)
- --ref <branch|tag>       Checkout a specific ref (branch or tag)
- --subdir <path>          Analyze a subdirectory (monorepos)
- --run-tests              Attempt to run native repo tests (forge, hardhat, or npm)
- --out <dir>              Where to write the report (default: .)
- --verbose                More logs

Outputs:
- bugzap-repo-report.md in the chosen --out directory

Examples:
- bugzap analyze --repo myorg/my-protocol --ref v1.2.3 --run-tests --out ./reports
- bugzap analyze --repo https://github.com/myorg/my-protocol --subdir packages/core

## Tips

- If Etherscan fetch fails or the contract is unverified, provide --rpc-url so BugZap can pull bytecode and attempt a best-effort ABI guess.
- Use --run to immediately execute generated tests on a fork. Ensure forge is installed and ETH_RPC_URL or --rpc-url is set.
- For repo mode with --run-tests, ensure the repo’s dependencies are installed and its toolchain is available in your PATH.

## Troubleshooting

- git not found: Install git and ensure it’s on your PATH.
- Foundry not found when using --run or --run-tests (forge): Install Foundry and restart your shell.
- RPC/auth errors: Verify --rpc-url and any required provider credentials; ETH_RPC_URL is used if --rpc-url is omitted.
- ABI/verification issues: Set ETHERSCAN_API_KEY or use --etherscan-key.

## License

MIT