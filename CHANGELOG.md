# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2027-01-01

### Changed
- Moved all instance files from the family folders into `Instances/`.
- Renamed files to `{Family}_{tasks}_{stations}_{index}.txt`, for example `Heskia_28_4_1.txt`.
- Removed the empty `Instances_Roszieg/`, `Instances_Heskia/`, `Instances_Tonge/`, and `Instances_Wee_Mag/` folders.

## [1.0.0] - 2027-01-01

### Added
- Reorganized the ALWABP-2 benchmark set into `Instances_Roszieg/`, `Instances_Heskia/`, `Instances_Tonge/`, and `Instances_Wee_Mag/`.
- Unified instance files to the tagged assembly-line format used by the other instance repositories: lowercase `<tag>` headers, task-indexed worker-dependent processing times, comma-separated precedence pairs, and a closing `<end>` tag.
- Added README, LICENSE, VERSION, and this changelog.

### Changed
- Converted the original compact layout (`n`, `m`, precedence count, precedence list, then worker-dependent times) into labeled sections.
- Standardized infeasible worker-task times to `10000`. Two source files, `roszieg/65.txt` and `heskia/16.txt`, had used `1000` for the same infeasible pairs.
- Dropped the duplicate source files `roszieg/61a.txt` and `tonge/36_restricted.txt`, which were identical to `roszieg/61.txt` and `tonge/36.txt`.
