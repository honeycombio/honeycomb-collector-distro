# Honeycomb OpenTelemetry Collector Distro changelog

## Unreleased

## v0.0.50 [beta] - 2026-12-16

Adds the `kafka` exporter, so the distro can publish to Kafka as well as read from it. The symbolicator processors move to builds with `symbolic-go` v0.0.9, which drops the replace that v0.0.49 needed. The collector libs are unchanged at core v1.72.0/v0.166.0 and contrib v0.166.0.

### ✨ Features

- feat: add kafkaexporter (#182) | @MikeGoldsmith

### 🛠️ Maintenance

- maint: bump the symbolicator processors and drop the symbolic-go replace (#177) | @tdarwin
- maint: update `enhanceindexings3exporter` to v0.0.34 (#176) | @houndtravisci
- maint: update dependency aws-cli to v5.5.0 (#178) | @houndtravisci

## v0.0.49 [beta] - 2026-12-02

Builds with Go 1.27.4. `symbolic-go` moves to v0.0.9, because Go 1.27.4 rejects a cgo flag in v0.0.8. Dependency updates now come from Renovate instead of a custom workflow. The collector libs are unchanged: core v1.72.0/v0.166.0 and contrib v0.166.0 are still the latest upstream releases.

### 🐛 Fixes

- fix: build with Go 1.27.4 using symbolic-go v0.0.9 (#173) | @tdarwin

### 🛠️ Maintenance

- maint: update circleci orbs (#166, #170) | @houndtravisci
- maint: update github actions (#169, #171) | @houndtravisci

### 🤖 CI

- maint: replace the dependency update script with Renovate (#157) | @tdarwin
- maint: use maint: titles and the houndtravisci author for Renovate PRs (#168) | @tdarwin
- ci: use the parameter names of the new CircleCI orb majors (#174) | @tdarwin

## v0.0.48 [beta] - 2026-11-26

Adds the `forward` connector and the `cumulative_to_delta`, `geoip`, `groupbyattrs` and `probabilistic_sampler` processors. `geoip` is alpha upstream and needs a MaxMind database file at runtime, which the distro doesn't ship.

### ✨ Features

- feat: add geoip, sampling, and metric reshaping components (#163) | @MikeGoldsmith

## v0.0.47 [beta] - 2026-11-24

A rebuild on OpenTelemetry Collector core v1.72.0/v0.166.0 and contrib v0.166.0, with `k8sattributesprocessor` moved to v1.5.0 to match. Adds the `file_storage` extension, so exporter sending queues can persist to disk.

### ✨ Features

- feat: add file_storage extension (#159) | @tdarwin

### 🛠️ Maintenance

- maint: bump collector libs to v1.72.0/v0.166.0 (#161) | @tdarwin
- maint: bump collector libs to v1.71.0/v0.165.0 (#155, #156) | @tdarwin
- maint: bump `enhanceindexings3exporter` to v0.0.33 (#154) | @tdarwin

### 🤖 CI

- perf: cross-compile the collector image instead of building under QEMU (#158) | @tdarwin
- maint: only bump collector libs when core and contrib are aligned (#153) | @tdarwin
- fix: match the Dockerfile's golang version when checking for updates (#160) | @tdarwin

## v0.0.46 [beta] - 2026-10-30

A rebuild on OpenTelemetry Collector core v1.70.0/v0.164.0 and contrib v0.164.1, with `k8sattributesprocessor` moved to v1.3.1 to match.

### 🛠️ Maintenance

- maint: bump collector libs to v1.70.0/v0.164.0 (#148) | @tdarwin
- maint: bump `enhanceindexings3exporter` to v0.0.32 (#150) | @tdarwin
- maint: bump `k8sattributesprocessor` to v1.3.1 to pair with contrib v0.164.1 | @tdarwin

## v0.0.45 [beta] - 2026-10-27

A rebuild on the latest `gcr.io/distroless/cc` base image, which carries `ca-certificates 20250419+deb13u1` (DSA-6572-1) and removes the revoked eMudhra intermediate certificates from the OS trust bundle.

### 🛠️ Maintenance

- maint: release prep for v0.0.45 (rebuild for OS `ca-certificates` fix) | @lizthegrey

## v0.0.44 [beta] - 2026-10-20

A rebuild with Go 1.27.3, which fixes CVE-2026-111943 (revoked eMudhra intermediate certificates in `crypto/x509`).

### ✨ Features

- feat: add k8sattributesprocessor and logdedupprocessor (#144) | @lizthegrey

### 🛠️ Maintenance

- maint: build with Go 1.27.3 (#144) | @lizthegrey
- maint: bump collector libs to v1.69.0/v0.163.0 (#143) | @lizthegrey

## v0.0.43 [beta] - 2026-10-07

A rebuild that addresses currently fixable CVEs in the container image.

### 🛠️ Maintenance

- maint: bump Honeycomb dependencies (#138) | @tdarwin
- maint: bump collector libs to v1.68.0/v0.162.0 (#137, #140) | @tdarwin

## v0.0.42 [beta] - 2026-09-21

### 🛠️ Maintenance

- maint: bump enhance-indexing-s3-exporter/v0.0.28 dsymprocessor/v1.0.3 (#134) | @tdarwin

## v0.0.41 [beta] - 2026-09-17

### 🛠️ Maintenance

- maint: bump collector libs to v1.66.0/v0.160.0 (#128) | @tdarwin
- maint: bump collector libs to v1.67.0/v0.161.0 (#132) | @tdarwin
- maint: bump Honeycomb dependencies (#126, #130) | @tdarwin

## v0.0.40 [beta] - 2026-08-26

### ✨ Features

- feat: replace dynamic_sampling processsor with adapative_tail_sampling processor (#124) | @MikeGoldsmith

### 🛠️ Maintenance

- maint: bump go to 1.26 (#123) | @tdarwin

## v0.0.39 [beta] - 2026-08-18

### 🛠️ Maintenance

- maint: bump collector libs to v1.65.0/v0.159.0 (#120) | @tdarwin

## v0.0.38 [beta] - 2026-08-17

### ✨ Features

- feat: add dynamic_sampling processor [OTEL-453] (#117) | @MikeGoldsmith

### 🛠️ Maintenance

- maint: bump collector libs to v1.64.0/v0.158.0 (#113, #114) | @tdarwin
- maint: bump Honeycomb dependencies (#115, #116) | @tdarwin

## v0.0.37 [beta] - 2026-08-04

### ✨ Features

- feat: add honeycomb_auth extension (#107) | @MikeGoldsmith
- feat: request add routing connector (#111) | @stratospal

### 🛠️ Maintenance

- maint: bump honeycombauthextension to v0.2.0 (#109) | @MikeGoldsmith
- maint: bump Honeycomb dependencies (#108) | @tdarwin
- maint: bump Honeycomb dependencies (#110) | @tdarwin

## v0.0.36 [beta] - 2026-07-21

### 🛠️ Maintenance

- maint: bump Honeycomb dependencies (#104) | @tdarwin
- maint: bump collector libs to v1.63.0/v0.157.0 (#105) | @tdarwin

## v0.0.35 [beta] - 2026-07-08

### 🛠️ Maintenance

- maint: bump collector libs to v1.62.0/v0.156.0 (#101) | @tdarwin
- maint: bump sourcemapprocessor to v1.0.4 (#103) | @robbkidd

## v0.0.34 [beta] - 2026-07-02

### ✨ Features

- feat: add basicauthextension, redactionprocessor, and resourceprocessor components (#99) | @invlol

### 🛠️ Maintenance

- maint: bump Honeycomb dependencies (#95) | @tdarwin
- maint: bump collector libs to v1.61.0/v0.155.0 (#97) | @tdarwin
- maint: bump Honeycomb dependencies (#98) | @tdarwin

## v0.0.33 [beta] - 2026-06-09

### 🛠️ Maintenance

- maint: bump Honeycomb dependencies (#91) | @tdarwin
- maint: bump collector libs to v1.60.0/v0.154.0 (#92) | @tdarwin

## v0.0.32 [beta] - 2026-05-27

### 🛠️ Maintenance

- maint: bump collector libs to v1.59.0/v0.153.0 (#88) | @tdarwin
- maint: bump Honeycomb dependencies (#89) | @tdarwin

## v0.0.31 [beta] - 2026-05-12

### ✨ Features

- feat: add drain processor (#85) | @tdarwin

### 🛠️ Maintenance

- maint: bump collector libs to v1.58.0/v0.152.0 (#84) | @tdarwin

## v0.0.30 [beta] - 2026-05-07

### 🛠️ Maintenance

- maint: bump collector libs to v1.57.0/v0.151.0 (#80) | @tdarwin
- maint: bump enhance-indexing-s3-exporter to v0.0.17 (#79) | @tdarwin
- maint: update CODEOWNERS to field-reliability-engineering (#82) | @tdarwin

## v0.0.29 [beta] - 2026-04-20

### 🛠️ Maintenance

- maint: bump collector libs to v1.56.0/v0.150.0 (#76) | @tdarwin

### 🤖 CI

- ci: add automated dependency update workflow (#75) | @tdarwin

## v0.0.28 [beta] - 2026-04-07

### 🛠️ Maintenance

- maint: bump collector libs to v1.55.0/v0.149.0 (#72) | @TylerHelmuth

## v0.0.27 [beta] - 2026-03-05

### ✨ Features

- feat: Add Enhance Indexing S3 Exporter (#68) | @tdarwin

### 🛠️ Maintenance

- maint: bump collector versions to v1.53.0/v0.147.0 (#68) | @tdarwin


## v0.0.26 [beta] - 2026-01-14

### 🛠️ Maintenance

- maint: bump dsymprocessor to v1.0.2

## v0.0.25 [beta] - 2026-01-12

- maint: bump collector versions to v1.49.0/v0.143.0 (#60) | @TylerHelmuth

## v0.0.24 [beta] - 2025/12/17

- rel: prep v0.0.24 release of the distro and bump symbolicator processors (#64) | @jairo-mendoza

## v0.0.23 [beta] - 2025/11/19

### 🛠️ Maintenance

- maint: bump symbolicator processors to the latest versions (#62) | @jairo-mendoza

## v0.0.22 [beta] - 2025/11/10

### 🛠️ Maintenance

- maint: bump collector versions to v0.145.0/v0.139.0 (#60) | @TylerHelmuth

## v0.0.21 [beta] - 2025/10/23

### 🛠️ Maintenance

- maint: Update symbolicator components to latest versions (#58) | @beekhc

## v0.0.20 [beta] - 2025/09/29

### 🛠️ Maintenance

- maint: Update collector components to v1.42.0 / v0.136.0 (#56) | @MikeGoldsmith

## v0.0.19 [beta] - 2025/09/03

### 🛠️ Maintenance

- fix(ci): add AWS OIDC authentication before ECR login (#55) | @lizthegrey

## v0.0.18 [beta] - 2025/09/03

### ✨ Features

- feat(receivers): add awsfirehose receiver and metricstransformprocessor to enable Kinesis stream processing (#52) | @lizthegrey
- feat: add public ECR registry distribution for improved availability (#51) | @lizthegrey

### 🛠️ Maintenance

- maint: update collector v0.134.0/v1.40.0 (#54) | @lizthegrey

## v0.0.17 [beta] - 2025/08/21

- chore: Add a `tmp` volume to the docker file so that we can cache the proguard mapper since it expects to be passed a cached file.

## v0.0.16 [beta] - 2025/08/20

- maint: update proguardprocessor to v0.0.4 (#47) | @jairo-mendoza

## v0.0.15 [beta] - 2025/07/24

### 🚨 Breaking Changes

- maint: update sourcemapprocessor/v0.0.10 dsymprocessor/v0.0.6 proguardprocessor/v0.0.3 (#45) | @mustafahaddara
  - Processors `symbolicator` and `dsymprocessor` renamed to `source_map_symbolicator` and `dsym_symbolicator` respectively
  - Internal `symbolicatorprocessor` plugin renamed to `sourcemapprocessor`

## v0.0.14 [beta] - 2025/07/02

### ✨ Features

- maint: update symbolicatorprocessor/v0.0.9 dsymprocessor/v0.0.5 proguardprocessor/v0.0.2 (#43) | @martin308

### 🛠️ Maintenance

- maint: collector v0.129.0/v1.35.0 (#42)

## v0.0.13 [beta] - 2025/06/27

### ✨ Features

- feat: update symbolicator and dsymprocessor versions so error messages are included (#41) | @mustafahaddara

## v0.0.12 [beta] - 2025/06/26

### 🛠️ Maintenance

- maint: update dsymprocessor version (#40) | @mustafahaddara

## v0.0.11 [beta] - 2025/06/25

### 🛠️ Maintenance

- maint: update dsymprocessor version (#39) | @mustafahaddara

## v0.0.10 [beta] - 2025/06/16

### ✨ Features

- feat: add dSYM processor (#37) | @mustafahaddara

### 🛠️ Maintenance

- maint: Update collector and collector contrib dependencies to latest version (#35) | @martin308

## v0.0.9 [beta] - 2025/04/29

### ✨ Features

- feat: webhookeventreceiver (#33) | @martin308

### 🛠️ Maintenance

- maint: Update base and contrib versions (#32) | @martin308

## v0.0.8 [beta] - 2025/04/18

### ✨ Features

- feat: Add headerssetterextension (#30) | @martin308

## v0.0.7 [beta] - 2025/04/14

### ✨ Features

- feat: Add k8sclusterreceiver (#24) | @martin308
- feat: Add k8sobjectsreceiver (#23) | @martin308
- feat: Add S3 Provider (#25) | @martin308
- feat: Add bearer token auth extension (#26) | @martin308

### 🛠️ Maintenance

- maint: Update v0.122.1/v1.28.1 (#20) | @martin308
- maint: Update v0.123.0/v1.29.0 versions (#28) | @martin308

### 📚 Docs

- docs: Add new receivers to readme (#27) | @martin308

## v0.0.6 [beta] - 2025/03/18

### ✨ Features

- feat: Add resource detection processor (#17) | @mterhar

### 🛠️ Maintenance

- feat: Update go and collector versions (#16) | @martin308

## v0.0.5 [beta] - 2025/02/28

### ✨ Features

- feat: Update symbolicator processor v0.0.6 (#14) | @martin308

## v0.0.4 [beta] - 2025/02/21

### ✨ Features

- feat: Update symbolicator processor (#10) | @martin308

## v0.0.3 [beta] - 2025/02/21

### 🛠️ Maintenance

- feat: Include attestation flags (#6) | @martin308

## v0.0.1 [beta] - 2025/02/19

### ✨ Features

- feat(ci): Publish distro to Dockerhub (#2) | @pkanal
- Use nonroot user (#3) | @martin308
- feat: Honeycomb OTel collector distro built with OCB (#1) | @pkanal
