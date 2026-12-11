# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- docs-add CLAUDE.md agent guidance(pr [#62])
- ci-toolkit 8.1.1, verify commit signatures(pr [#63])
- chore-add verify-signatures policy(pr [#64])
- chore-fail verify job on external contributors(pr [#65])

### Security

- Dependencies: update dependency toolkit to v8(pr [#58])
- Dependencies: update dependency gen-orb-mcp to v0.2.5(pr [#57])
- Dependencies: update dependency gen-orb-mcp to v0.2.6(pr [#59])
- Dependencies: update dependency toolkit to v8.1.1(pr [#61])
- Dependencies: update dependency shellcheck to v3.5.1(pr [#60])

## [1.3.2] - 2026-09-05

### Changed

- ci-add generate-mcp-server job to release pipeline(pr [#48])
- ci-migrate MCP build to gen-orb-mcp orb(pr [#51])

### Security

- Dependencies: update dependency toolkit to v6.2.0(pr [#49])
- Dependencies: update dependency toolkit to v6.6.1(pr [#50])
- Dependencies: update dependency toolkit to v7(pr [#53])
- Dependencies: update dependency gen-orb-mcp to v0.2.2(pr [#52])
- Dependencies: update dependency orb-tools to v12.5.0(pr [#55])
- Dependencies: update dependency gen-orb-mcp to v0.2.3(pr [#54])
- Dependencies: update dependency toolkit to v7.4.0(pr [#56])

## [1.3.1] - 2026-03-30

### Changed

- chore-migrate to 3-file CI model with toolkit 6.0.0(pr [#47])

### Security

- Dependencies: update dependency toolkit to v4.7.2(pr [#46])

## [1.3.0] - 2026-02-08

### Added

- add config parameter to build job(pr [#44])

### Fixed

- 🐛 ci: correct parameter name in CircleCI config(pr [#45])

### Security

- Dependencies: update dependency toolkit to v2.0.7(pr [#24])
- Dependencies: update dependency toolkit to v2.0.8(pr [#25])
- Dependencies: update dependency orb-tools to v12.3.1(pr [#26])
- Dependencies: update dependency toolkit to v2.0.13(pr [#27])
- Dependencies: update dependency shellcheck to v3.4.0(pr [#29])
- Dependencies: update dependency toolkit to v2.12.1 - abandoned(pr [#30])
- Dependencies: update dependency toolkit to v2.13.0(pr [#31])
- Dependencies: update dependency toolkit to v2.13.2(pr [#32])
- Dependencies: update dependency toolkit to v2.13.4(pr [#35])
- Dependencies: update dependency toolkit to v2.13.5(pr [#36])
- Dependencies: update dependency toolkit to v2.15.0(pr [#37])
- Dependencies: update dependency toolkit to v2.15.1(pr [#38])
- Dependencies: update dependency toolkit to v2.16.0(pr [#39])
- Dependencies: update dependency toolkit to v4(pr [#42])
- Dependencies: update dependency orb-tools to v12.4.0(pr [#40])

## [1.2.3] - 2025-02-12

### Changed

- 👷 ci(build): add conditional link checking to build process(pr [#23])

## [1.2.2] - 2025-01-27

### Changed

- 👷 ci(build): add git submodule support(pr [#22])

### Security

- Dependencies: update dependency toolkit to v2.0.1(pr [#20])
- Dependencies: update dependency toolkit to v2.0.4(pr [#21])

## [1.2.1] - 2025-01-16

### Changed

- chore(ci)-enhance build process with link checking(pr [#19])

## [1.2.0] - 2025-01-14

### Added

- add output_directory parameter to specify build output directory(pr [#18])

### Security

- Dependencies: update dependency shellcheck to v3.3.0(pr [#17])

## [1.1.0] - 2025-01-13

### Added

- add option to list directory contents after submodule update(pr [#15])

### Changed

- chore(ci)-remove hardcoded version from CircleCI config(pr [#16])

## [1.0.0] - 2025-01-12

### Added

- add zola executor configuration file(pr [#5])
- add build job configuration using zola(pr [#6])

### Changed

- chore-Configure Renovate(pr [#1])
- chore-update example.yml to use zola orb and configure workspace steps(pr [#7])
- ci(circleci)-set version to 1.0.0 for save_next_version job in workflows(pr [#8])
- chore(ci)-remove hardcoded version from CircleCI config(pr [#9])
- ci(circleci)-set version 1.0.0 for save_next_version job in config file(pr [#11])
- chore-update orb name and version in config and example files(pr [#13])

### Fixed

- circleci: update vcs_type to github in config and test-deploy files(pr [#2])
- examples: update zola orb version in example.yml(pr [#10])
- circleci: update orb_name in test-deploy.yml for publishing(pr [#14])
- update changelog and example config for upcoming release(pr [#12])

### Security

- Dependencies: pin dependencies(pr [#3])

[#2]: https://github.com/jerus-org/zola-orb/pull/2
[#1]: https://github.com/jerus-org/zola-orb/pull/1
[#3]: https://github.com/jerus-org/zola-orb/pull/3
[#5]: https://github.com/jerus-org/zola-orb/pull/5
[#6]: https://github.com/jerus-org/zola-orb/pull/6
[#7]: https://github.com/jerus-org/zola-orb/pull/7
[#8]: https://github.com/jerus-org/zola-orb/pull/8
[#9]: https://github.com/jerus-org/zola-orb/pull/9
[#10]: https://github.com/jerus-org/zola-orb/pull/10
[#11]: https://github.com/jerus-org/zola-orb/pull/11
[#12]: https://github.com/jerus-org/zola-orb/pull/12
[#13]: https://github.com/jerus-org/zola-orb/pull/13
[#14]: https://github.com/jerus-org/zola-orb/pull/14
[#15]: https://github.com/jerus-org/zola-orb/pull/15
[#16]: https://github.com/jerus-org/zola-orb/pull/16
[#17]: https://github.com/jerus-org/zola-orb/pull/17
[#18]: https://github.com/jerus-org/zola-orb/pull/18
[#19]: https://github.com/jerus-org/zola-orb/pull/19
[#20]: https://github.com/jerus-org/zola-orb/pull/20
[#21]: https://github.com/jerus-org/zola-orb/pull/21
[#22]: https://github.com/jerus-org/zola-orb/pull/22
[#23]: https://github.com/jerus-org/zola-orb/pull/23
[#24]: https://github.com/jerus-org/zola-orb/pull/24
[#25]: https://github.com/jerus-org/zola-orb/pull/25
[#26]: https://github.com/jerus-org/zola-orb/pull/26
[#27]: https://github.com/jerus-org/zola-orb/pull/27
[#29]: https://github.com/jerus-org/zola-orb/pull/29
[#30]: https://github.com/jerus-org/zola-orb/pull/30
[#31]: https://github.com/jerus-org/zola-orb/pull/31
[#32]: https://github.com/jerus-org/zola-orb/pull/32
[#35]: https://github.com/jerus-org/zola-orb/pull/35
[#36]: https://github.com/jerus-org/zola-orb/pull/36
[#37]: https://github.com/jerus-org/zola-orb/pull/37
[#38]: https://github.com/jerus-org/zola-orb/pull/38
[#39]: https://github.com/jerus-org/zola-orb/pull/39
[#42]: https://github.com/jerus-org/zola-orb/pull/42
[#40]: https://github.com/jerus-org/zola-orb/pull/40
[#44]: https://github.com/jerus-org/zola-orb/pull/44
[#45]: https://github.com/jerus-org/zola-orb/pull/45
[#46]: https://github.com/jerus-org/zola-orb/pull/46
[#47]: https://github.com/jerus-org/zola-orb/pull/47
[#48]: https://github.com/jerus-org/zola-orb/pull/48
[#49]: https://github.com/jerus-org/zola-orb/pull/49
[#50]: https://github.com/jerus-org/zola-orb/pull/50
[#51]: https://github.com/jerus-org/zola-orb/pull/51
[#53]: https://github.com/jerus-org/zola-orb/pull/53
[#52]: https://github.com/jerus-org/zola-orb/pull/52
[#55]: https://github.com/jerus-org/zola-orb/pull/55
[#54]: https://github.com/jerus-org/zola-orb/pull/54
[#56]: https://github.com/jerus-org/zola-orb/pull/56
[#58]: https://github.com/jerus-org/zola-orb/pull/58
[#57]: https://github.com/jerus-org/zola-orb/pull/57
[#59]: https://github.com/jerus-org/zola-orb/pull/59
[#62]: https://github.com/jerus-org/zola-orb/pull/62
[#63]: https://github.com/jerus-org/zola-orb/pull/63
[#64]: https://github.com/jerus-org/zola-orb/pull/64
[#61]: https://github.com/jerus-org/zola-orb/pull/61
[#60]: https://github.com/jerus-org/zola-orb/pull/60
[#65]: https://github.com/jerus-org/zola-orb/pull/65
[Unreleased]: https://github.com/jerus-org/zola-orb/compare/v1.3.2...HEAD
[1.3.2]: https://github.com/jerus-org/zola-orb/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/jerus-org/zola-orb/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/jerus-org/zola-orb/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/jerus-org/zola-orb/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/jerus-org/zola-orb/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/jerus-org/zola-orb/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/jerus-org/zola-orb/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/jerus-org/zola-orb/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/jerus-org/zola-orb/releases/tag/v1.0.0
