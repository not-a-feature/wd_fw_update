# Changelog
## Version 2.4.0
- Use `--nvme-cli-binary PATH` to run a different version of nvme-cli without replacing the system copy (#24).

**Full Changelog**: [v2.3.1...v2.4.0](https://github.com/not-a-feature/wd_fw_update/compare/v2.3.1...v2.4.0)

## Version 2.3.1
- Use controller devices for firmware commands and report firmware-log errors clearly (#16).
- Fix automatic firmware version checks for alphanumeric revisions such as SN7100 H/M firmware (#21).
- Find and use `nvme` from `/usr/sbin` or `/sbin` when those directories are absent from `PATH` (#5).

**Full Changelog**: [v2.3.0...v2.3.1](https://github.com/not-a-feature/wd_fw_update/compare/v2.3.0...v2.3.1)

## Version 2.3.0
- Update backend location (Thanks to [@jclds139 / Jesse](https://github.com/jclds139))
- Uptate warning message on startup
**Full Changelog**: [v2.2.0...v2.3.0](https://github.com/not-a-feature/wd_fw_update/compare/v2.2.0...v2.3.0)

## Version 2.2.0
- Add `--ignore_ssl_errors` to disable ssh certificate check.
- Add warning message on startup
**Full Changelog**: [v2.1.0...v2.2.0](https://github.com/not-a-feature/wd_fw_update/compare/v2.1.0...v2.2.0)

## Version 2.1.0
- Improve userflow by promting the device, model, ... even when there is only one selection available.
- Add manual mode to bypass version and dependency checks.
- Improve handling of malformed xml files.

**Full Changelog**: [v2.0.0...v2.1.0](https://github.com/not-a-feature/wd_fw_update/compare/v2.0.0...v2.1.0)

## Version 2.0.0
- Improve properties reading using `nvme id-ctrl` instead of relying on `nvme fw-log`
- Rewrite using a properties object.
- Add -i flag to print information about the available drives.

**Full Changelog**: [v1.2.2...v2.0.0](https://github.com/not-a-feature/wd_fw_update/compare/v1.2.2...v2.0.0)

## Version 1.2.2
- Fix download url.
- Add http status code test.

**Full Changelog**: [v1.2.1...v1.2.2](https://github.com/not-a-feature/wd_fw_update/compare/v1.2.1...v1.2.2)

## Version 1.2.1
- Remove debug value

**Full Changelog**: [v1.1.1...v1.2.1](https://github.com/not-a-feature/wd_fw_update/compare/v1.2.0...v1.2.1)

## Version 1.2.0
- Perform version dependency check earlier s.t. it fails early.
- Improved error messages.
- Improved docstrings.

**Full Changelog**: [v1.1.1...v1.2.0](https://github.com/not-a-feature/wd_fw_update/compare/v1.1.1...v1.2.0)

## Version 1.1.1
- Improve nvme slot detection.
- Improve Readme and Output.
**Full Changelog**: [v1.1.0...v1.1.1](https://github.com/not-a-feature/wd_fw_update/compare/v1.1.0...v1.1.1)

## Version 1.1.0
- Improve nvme slot detection.
- Remove python 3.12 exclusive feature.
- Fix whitespace issue in logo.

**Full Changelog**: [v1.0.1...v1.1.0](https://github.com/not-a-feature/wd_fw_update/compare/v1.0.1...v1.1.0)

## Version 1.0.1
- Add message and improve docs.

**Full Changelog**: [v1.0.0...v1.0.1](https://github.com/not-a-feature/wd_fw_update/compare/v1.0.0...v1.0.1)

## Version 1.0.0 (initial release)

- Initial release
