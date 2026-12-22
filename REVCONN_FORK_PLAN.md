# RDS UI: fork work plan

## Baseline and upstream

- Repository: Revconn-ltd/rds-ui
- Upstream: https://github.com/glincker/glinui
- Baseline commit: `306987c47ffebf8aa6a939037cdc1de75c32ed13`
- Development branch: `revconn/develop`
- Preserve `main` as the original code reference until a reviewed synchronization or release changes it.
- GitHub fork metadata supplies the upstream link. In local clones, add a remote named `upstream` for `glincker/glinui`.

## License and asset review

- Code license: MIT.
- Keep LICENSE, root and package THIRD_PARTY_NOTICES.md files, component provenance data and license snapshots. Audit Inter and JetBrains Mono font licenses, logos, images and all package dependencies before redistributing assets. Rename package scopes and registry endpoints only as a coordinated breaking API change. Map design tokens, authentication, and component consumption to the RDS contracts once their source is identified.
- Inventory direct and transitive dependencies from lockfiles and manifests. Record license, provenance and notices for redistributable assets. This review is incomplete until each shipped asset and dependency is checked.

## Rebrand and RDS integration

1. Inventory source names, package names, URLs, environment variables, UI copy, graphics and generated artifacts. Record compatibility and migration impact before edits.
2. Define product identity and RDS interfaces against the actual RDS architecture and API contracts. Keep source attribution visible where required.
3. Implement product changes in small reviews on `revconn/develop`; test affected packages and the public interfaces they expose.
4. Review configuration, credentials, domains and publisher ownership before changing deployment or release settings.

## Release gate

- prerelease.yml can publish on a labeled pull request; release.yml can publish on a main push. Review GitHub environments, npm trusted publishers, package scopes and credentials before either event.
- Do not deploy, publish packages, push release tags or modify production infrastructure before the configuration, license and asset audit is approved.

## Upstream synchronization

1. Fetch upstream and compare its default branch with baseline `306987c47ffebf8aa6a939037cdc1de75c32ed13` and the current fork `main`.
2. Review upstream changes for security, licenses, assets, APIs, migrations and workflow changes.
3. Merge or cherry-pick approved changes into a temporary branch from `revconn/develop`; resolve conflicts and run relevant checks.
4. Review and merge into `revconn/develop`. Update this baseline record only after the synchronization is verified.
