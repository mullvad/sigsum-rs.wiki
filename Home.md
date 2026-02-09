Welcome to the sigsum-rs wiki!

# Release checklist


- [ ] Select the new X.Y.Z version following [semantic versioning](https://semver.org/)
- [ ] Bump version in Cargo.toml
- [ ] Add a new CHANGELOG heading `## [X.Y.Z] - YYYY-MM-DD` just under `## [Unreleased]`
- [ ] Make sure no notable changes are missing
- [ ] Create git signed tag `git tag -S vX.Y.Z`
- [ ] Upload to crates.io: `cargo publish`