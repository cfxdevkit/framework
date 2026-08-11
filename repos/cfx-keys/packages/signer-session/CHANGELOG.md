# @cfxdevkit/signer-session

## 2.1.11

### Patch Changes

- chore(deps): bulk dependency update — security patches and latest versions
  
  - Updated security-critical packages: @noble/ciphers, @noble/hashes, @scure/bip32, @scure/bip39, @ledgerhq/hw-app-eth
  - Updated dev tooling: @biomejs/biome, @changesets/cli, @moonrepo/cli, knip, vite
  - Updated framework dependencies: react, react-dom, next, tailwindcss, postcss, viem, wagmi, hono
  - Updated type definitions: @types/node, @types/react, @types/react-dom, @types/supertest
  - Updated other dependencies: lucide-react, happy-dom, tsx, mermaid, typebox
- Updated dependencies
  - @cfxdevkit/cdk@2.0.13
  - @cfxdevkit/services@2.0.11
  - @cfxdevkit/wallet@2.1.11

## 2.1.10

### Patch Changes

- chore(release): version packages after merging dev, release-versions, and cli-redesign

  Merged branches:

  - dev (actions/checkout PR #55 and dev work)
  - release-versions (dependency updates and version bumps)
  - cli-redesign (CLI redesign feature branch, 32 commits)

- Updated dependencies
  - @cfxdevkit/cdk@2.0.12
  - @cfxdevkit/wallet@2.1.10
  - @cfxdevkit/services@2.0.10

## 2.1.10

### Patch Changes

- chore(release): version packages after merging dev, release-versions, and cli-redesign

  Merged branches:

  - dev (actions/checkout PR #55 and dev work)
  - release-versions (dependency updates and version bumps)
  - cli-redesign (CLI redesign feature branch, 32 commits)

- Updated dependencies
  - @cfxdevkit/cdk@2.0.12
  - @cfxdevkit/wallet@2.1.10
  - @cfxdevkit/services@2.0.10

## 2.1.9

### Patch Changes

- chore(deps): bump all dependencies to latest versions
- Updated dependencies
  - @cfxdevkit/cdk@2.0.11
  - @cfxdevkit/wallet@2.1.9
  - @cfxdevkit/services@2.0.9

## 2.1.9

### Patch Changes

- 0e194b8: chore(deps): bump all dependencies to latest versions

  - typescript 6 → 7, @typescript/typescript6 added (TS 7 fallback)
  - @types/node, vite, vitest, biome, knip, moonrepo, gitnexus
  - viem, wagmi, @tanstack/react-query
  - next, hono, mermaid, tsx, typebox
  - @noble/ciphers, @noble/hashes (major bump 1→2)
  - - more: postcss, tailwindcss, lucide-react, commander, ledger, happy-dom

- Updated dependencies [0e194b8]
  - @cfxdevkit/cdk@2.0.11
  - @cfxdevkit/wallet@2.1.9
  - @cfxdevkit/services@2.0.9

## 2.1.0

### Minor Changes

- e9cf877: Added standard ERC-2612, ERC-20, ERC-721, ERC-1155, ERC-4626, and Multicall3 ABIs with SWAPPI contract bindings
  Updated package documentation
  Updated package documentation
  Added node health check functionality to client API
  Updated package documentation
  Updated package documentation
  Expanded DeFi React hooks and UI components for portfolio, pools, and swap functionality
  Added command-line argument options for devnode configuration
  Expanded devnode core API with network configuration, mining, and account management routes
  Expanded devnode server API with node profile management and CLI support
  Changed RetryPolicy interface from maxAttempts/initialDelayMs to maxRetries/baseDelayMs
  Expanded keystore server API with wallet management and secret reveal functionality
  Updated package documentation
  Expanded React hooks for account, balance, contract, and transaction management
  Updated package documentation
  Expanded signer session API with support for file keystore, Ledger, memory, and OneKey backends
  Updated package documentation
  Expanded theme API with design tokens and React theme provider
  Added Metric, StatusGrid, and SegmentedControl UI components
  Updated package documentation
  Expanded wallet API with transaction batching, session keys, and hardware wallet support
  Expanded wallet-connect API with Wagmi integration and SIWE message support

### Patch Changes

- 74e8c76: Internal test suite improvements for signer session.
- e44000a: Internal build system configuration updates.
  Internal build system configuration updates.
  Internal build system configuration updates.
  Internal build system configuration updates.
  Internal build system configuration updates.
- Updated dependencies [e9cf877]
- Updated dependencies [e44000a]
  - @cfxdevkit/cdk@2.0.1
  - @cfxdevkit/services@3.0.1
  - @cfxdevkit/wallet@2.1.0

## 2.0.1

### Patch Changes

- e7b1183: Added @noble/hashes as an optional dependency.
- Updated dependencies [f0cb9a2]
- Updated dependencies [c03977e]
  - @cfxdevkit/services@3.0.0
  - @cfxdevkit/wallet@2.0.1
