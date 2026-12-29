# GMX Synthetics Audit

Automated security audit and compliance auditing tool for GMX Synthetics contracts.

## Purpose

This repository contains tools and frameworks for auditing GMX Synthetics — the synthetic perpetual exchange on Arbitrum. Includes:

- Smart contract audit scripts
- DeFi vulnerability detection
- Token economics analysis
- Compliance reporting

## What's Included

### Audit Tools

- Contract diff analysis against official GMX repos
- State transition validation
- Economic model stress-testing
- Sybil resistance checks

### Monitoring

- On-chain activity tracking
- Anomaly detection for vault balances
- Flash loan attack surface analysis
- Oracle manipulation detection

## Usage

```bash
# Clone and run audit
git clone https://github.com/machinelearning-llc/nextrus-audit
cd nextrus-audit

# Run full audit against a vault
python3 audit.py --vault <vault-address> --network arbitrum

# Generate compliance report
python3 audit.py --report --format pdf --output report.pdf
```

## Integration

This repo integrates with:
- GitHub Actions (automatic audits on PRs)
- Google Sheets (compliance reporting)
- Gmail (alert notifications)

## Contributing

PRs welcome. See the [contribution guide](./CONTRIBUTING.md) for guidelines.

## License

MIT
