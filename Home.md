Welcome to the sigsum-rs wiki!

# Release checklist


- [ ] Select the new X.Y.Z version following [semantic versioning](https://semver.org/)
- [ ] Bump version in Cargo.toml
- [ ] Add a new CHANGELOG heading `## [X.Y.Z] - YYYY-MM-DD` just under `## [Unreleased]`
- [ ] Make sure no notable changes are missing
- [ ] Commit with a message like "Prepare vX.Y.Z release" (don't forget to push to main!)
- [ ] Create git signed tag `git tag --sign vX.Y.Z` 
- [ ] Upload to crates.io: `cargo publish`

Tips:
- [cargo-public-api](https://github.com/cargo-public-api/cargo-public-api) is nice to check for API changes