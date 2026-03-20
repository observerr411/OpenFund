# Open Fund

Open Fund is grant execution infrastructure for open-source ecosystems. It helps programs move from funding announcements to transparent, rules-based, and automated contributor payouts.

## 1. Problem

Open-source grant programs often struggle during execution, even when funding exists.

Common issues include:

- Funds managed off-chain with limited visibility
- Manual reward distribution by maintainers or platform operators
- Delayed or inconsistent contributor payments
- Weak proof that grants produced measurable development outcomes
- Heavy trust requirements between ecosystems, platforms, maintainers, and contributors

Many platforms support discovery and coordination, but payout execution is still too manual.

## 2. Core Idea

Open Fund converts ecosystem grants into automated, auditable payouts tied to real open-source work.

## 3. High-Level Model

Open Fund sits between funders and contributors:

- Ecosystems fund programs
- Programs fund projects
- Projects reward contributors

Payouts are designed to be:

- Escrow-backed
- Rule-driven
- Triggered by verified GitHub contribution data
- Traceable on-chain

## 4. Execution Modes

Open Fund supports two funding patterns:

- Time-boxed programs (for hackathons and grant rounds)
- Continuous contribution funding (for always-on OSS work)

This enables ongoing support for projects beyond one-time events.

## 5. Roles in the System

### Ecosystem Sponsor (example: Stellar)

- Provides grant capital
- Defines program scope and timeline
- Receives transparent impact reporting

### Open Fund Platform

- Operates programs and hackathons
- Tracks and scores contributions
- Enforces payout logic
- Automates distribution
- Handles compliance checks off-chain

### Project Maintainers

- Register repositories
- Define issues and bounties
- Assign point values or reward rules
- Commit funds to escrow

### Contributors

- Contribute through normal GitHub workflows
- Earn rewards based on validated work
- Receive payouts after eligibility checks

## 6. Architecture: What Is Stored Where

### Off-Chain (Backend)

Handled off-chain:

- Project and repository metadata
- GitHub issues and pull requests (via API/webhooks)
- Scoring and point assignment
- Rankings and payout computation
- KYC verification status

Why off-chain:

- Better flexibility for evolving scoring logic
- Lower cost and better performance
- Stronger privacy for user identity and compliance data

### On-Chain (Smart Contracts)

Stored on-chain:

- Program escrow state
- Total locked funds and remaining balances
- Authorized payout execution key(s)
- Final wallet payouts

Not stored on-chain:

- Contributor identity data
- GitHub activity details
- Off-chain scoring records

## 7. End-to-End Program Flow

### Step 1: Funding Setup

An ecosystem locks capital in a program escrow contract.

Example: 50,000 XLM allocated for a quarterly OSS program.

### Step 2: Contribution Window

- Projects participate
- Contributors submit GitHub work
- Contributions are tracked and scored off-chain

### Step 3: Eligibility and Final Scoring

- Backend computes final outcomes
- Only KYC-approved participants are eligible for payout

### Step 4: Automated Distribution

- Backend requests contract execution
- Escrow pays contributor wallets directly
- Platform never takes custody of grant funds

## 8. KYC and Compliance

Compliance is managed fully off-chain.

- Identity records and KYC state are kept out of the blockchain
- Only approved wallet mappings are included in payout batches

This design supports privacy, regulatory adaptability, and lean contract logic.

## 9. Why This Works

### For Ecosystems

- Capital is locked before work starts
- Grant utilization is verifiable
- Misuse risk is reduced

### For Maintainers

- Less manual payout administration
- Clear budget visibility
- Lower operational overhead

### For Contributors

- Clear reward expectations
- Merit-based outcomes
- Reliable payout execution

## 10. Differentiation

Compared with typical grant coordination platforms, Open Fund emphasizes execution quality:

- On-chain escrow
- Point-based allocation and ranking
- Automated payout workflows
- Non-custodial payment design
- Support for both event-based and ongoing funding

## 11. Design Principles

- Escrow first: funds are committed before work begins
- Automation over trust: payouts follow defined logic
- Minimal contract scope: smart contracts handle custody and release
- Off-chain intelligence: scoring and verification remain adaptable
- Ecosystem agnostic: reusable model across communities

## 12. What Open Fund Is (and Is Not)

Open Fund is:

- Grant execution infrastructure
- A payout automation layer
- A coordination framework for OSS funding programs

Open Fund is not:

- A DAO
- A marketplace
- A GitHub alternative
- A custodial payments provider

## 13. Vision

Open Fund aims to become the default execution layer for open-source grants, helping ecosystems move from:

"We funded projects"

to:

"We can prove we paid for meaningful, completed work."

## 14. Smart Contract Manifests

This repository includes machine-readable manifests for key contracts. These files provide structured metadata for tooling, audits, and documentation generation.

### Manifest Files

- `bounty-escrow-manifest.json`: Bounty escrow logic, multi-token support, capability-based authorization, and security controls
- `grainlify-core-manifest.json`: Core upgrade pathway with versioning, migration metadata, and multisig governance assumptions
- `program-escrow-manifest.json`: Program prize pool operations, batch payout support, dependency references, and circuit-breaker behavior

### Manifest Schema Includes

- Contract metadata (name, purpose, version)
- Entrypoints (public, view, and admin functions)
- Configuration and storage defaults
- Security and behavior documentation
- Dependency mapping
- Deployment and upgrade notes
- Testing and docs references

### Validation

Manifest validation can be run locally and in CI/CD.

```bash
# Install AJV CLI
npm install -g ajv-cli

# Validate all manifests with the project script
./scripts/validate-manifests.sh

# Validate one manifest manually
ajv validate -s contracts/contract-manifest-schema.json -d contracts/bounty-escrow-manifest.json
```

### Example Queries

```bash
# Show contract name + current version
jq '.contract_name, .version.current' contracts/bounty-escrow-manifest.json

# List public entrypoints
jq '.entrypoints.public[].name' contracts/grainlify-core-manifest.json
```

### Example Tooling Use

```javascript
const manifest = require('./bounty-escrow-manifest.json');

const publicFunctions = manifest.entrypoints.public.map((fn) => ({
	name: fn.name,
	description: fn.description,
	parameters: fn.parameters,
	authorization: fn.authorization,
}));
```

### Contributing Manifest Updates

When contract interfaces change:

- Update the relevant manifest
- Keep required fields complete
- Bump versions where appropriate
- Re-run schema validation

## 15. One-Line Summary

Open Fund turns ecosystem grants into automated, verifiable payouts for open-source contributors.