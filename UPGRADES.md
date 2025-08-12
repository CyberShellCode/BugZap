const UPGRADES_MD = `# BugZap Upgrade Guide

## v3.2.0 (Current)
- Added intelligent protocol detection
- Adaptive invariant generation
- Enhanced exploit testing
- Multi-chain support
- Static analysis integration

## Upgrading from v2.x
\`\`\`bash
npm uninstall -g vulnforge
npm install -g bugzap
\`\`\`

## Upgrading from v1.x
1. Backup your existing configurations
2. Uninstall old version
3. Install BugZap v3
4. Migrate config files to new format

## Breaking Changes
- CLI renamed from vulnforge to bugzap
- Config format changed from YAML to JSON
- New template structure

## Migration Script
\`\`\`bash
# Migrate old vulnforge configs
bugzap migrate --from-vulnforge
\`\`\`
`;

// ============================================
// CHANGELOG.md
// ============================================
const CHANGELOG_MD = `# Changelog

## [3.2.0] - 2024-01-15
### Added
- Protocol fingerprinting engine
- Adaptive test generation
- Enhanced invariant library
- Wombat protocol support
- Curve gauge/minter integration
- Report generation with repro scripts

### Changed
- Renamed from vulnforge to bugzap
- Improved gas profiling
- Better error messages

### Fixed
- Compilation warnings in test templates
- ABI caching race conditions
- Slither integration issues

## [3.1.0] - 2024-01-01
### Added
- Flash loan testing
- MEV attack simulation
- First depositor attack detection

## [3.0.0] - 2023-12-15
### Added
- Complete rewrite with adaptive fuzzing
- Multi-chain support
- Static analysis integration
`;
