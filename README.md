# Honeycomb Collector Distro

Honeycomb's OpenTelemetry collector distribution built with [OCB](https://github.com/open-telemetry/opentelemetry-collector/tree/main/cmd/builder).

## Run the collector

```sh
docker pull honeycombio/honeycomb-opentelemetry-collector:latest
```

```sh
docker run \
  -p 14268:14268 \
  -p 4317-4318:4317-4318 \
  honeycombio/honeycomb-opentelemetry-collector:latest
```

## Components

| Type | Name | Link |
|------|------|------|
| Exporter       | debugexporter  | [debugexporter](https://pkg.go.dev/go.opentelemetry.io/collector/exporter/debugexporter) |
| Exporter       | otlpexporter   | [otlpexporter](https://pkg.go.dev/go.opentelemetry.io/collector/exporter/otlpexporter) |
| Exporter       | nopexporter    | [nopexporter](https://pkg.go.dev/go.opentelemetry.io/collector/exporter/nopexporter) |
| Exporter       | otlphttpexporter | [otlphttpexporter](https://pkg.go.dev/go.opentelemetry.io/collector/exporter/otlphttpexporter) |
| Exporter       | fileexporter   | [fileexporter](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/exporter/fileexporter) |
| Exporter       | kafkaexporter  | [kafkaexporter](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/exporter/kafkaexporter) |
| Exporter       | enhanceindexings3exporter | [enhanceindexings3exporter](https://pkg.go.dev/github.com/honeycombio/enhance-indexing-s3-exporter/enhanceindexings3exporter) |
| Connector      | routingconnector | [routingconnector](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/connector/routingconnector) |
| Connector      | forwardconnector | [forwardconnector](https://pkg.go.dev/go.opentelemetry.io/collector/connector/forwardconnector) |
| Processor      | batchprocessor | [batchprocessor](https://pkg.go.dev/go.opentelemetry.io/collector/processor/batchprocessor) |
| Processor      | memorylimiterprocessor | [memorylimiterprocessor](https://pkg.go.dev/go.opentelemetry.io/collector/processor/memorylimiterprocessor) |
| Processor      | filterprocessor | [filterprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/filterprocessor) |
| Processor      | attributesprocessor | [attributesprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/attributesprocessor) |
| Processor      | metricstransformprocessor | [metricstransformprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/metricstransformprocessor) |
| Processor      | transformprocessor | [transformprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/transformprocessor) |
| Processor      | redactionprocessor | [redactionprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/redactionprocessor) |
| Processor      | resourcedetectionprocessor | [resourcedetectionprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/resourcedetectionprocessor) |
| Processor      | resourceprocessor | [resourceprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/resourceprocessor) |
| Processor      | drainprocessor | [drainprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/drainprocessor) |
| Processor      | adaptivetailsamplingprocessor (experimental) | [adaptivetailsamplingprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/adaptivetailsamplingprocessor) |
| Processor      | cumulativetodeltaprocessor | [cumulativetodeltaprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/cumulativetodeltaprocessor) |
| Processor      | geoipprocessor | [geoipprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/geoipprocessor) |
| Processor      | groupbyattrsprocessor | [groupbyattrsprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/groupbyattrsprocessor) |
| Processor      | probabilisticsamplerprocessor | [probabilisticsamplerprocessor](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/probabilisticsamplerprocessor) |
| Processor      | sourcemapprocessor | [sourcemapprocessor](https://pkg.go.dev/github.com/honeycombio/opentelemetry-collector-symbolicator/sourcemapprocessor) |
| Processor      | dsymprocessor | [dsymprocessor](https://pkg.go.dev/github.com/honeycombio/opentelemetry-collector-symbolicator/dsymprocessor) |
| Processor      | proguardprocessor | [proguardprocessor](https://pkg.go.dev/github.com/honeycombio/opentelemetry-collector-symbolicator/proguardprocessor) |
| Receiver       | otlpreceiver   | [otlpreceiver](https://pkg.go.dev/go.opentelemetry.io/collector/receiver/otlpreceiver) |
| Receiver       | nopreceiver    | [nopreceiver](https://pkg.go.dev/go.opentelemetry.io/collector/receiver/nopreceiver) |
| Receiver       | awsfirehosereceiver | [awsfirehosereceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/awsfirehosereceiver) |
| Receiver       | filelogreceiver | [filelogreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/filelogreceiver) |
| Receiver       | hostmetricsreceiver | [hostmetricsreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/hostmetricsreceiver) |
| Receiver       | jaegerreceiver | [jaegerreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/jaegerreceiver) |
| Receiver       | k8sclusterreceiver | [k8sclusterreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/k8sclusterreceiver) |
| Receiver       | k8sobjectsreceiver | [k8sobjectsreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/k8sobjectsreceiver) |
| Receiver       | kafkareceiver  | [kafkareceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/kafkareceiver) |
| Receiver       | kubeletstatsreceiver | [kubeletstatsreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/kubeletstatsreceiver) |
| Receiver       | libhoneyreceiver | [libhoneyreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/libhoneyreceiver) |
| Receiver       | prometheusreceiver | [prometheusreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/prometheusreceiver) |
| Receiver       | webhookeventreceiver | [webhookeventreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/webhookeventreceiver) |
| Receiver       | zipkinreceiver | [zipkinreceiver](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/receiver/zipkinreceiver) |
| Provider       | envprovider    | [envprovider](https://pkg.go.dev/go.opentelemetry.io/collector/confmap/provider/envprovider) |
| Provider       | fileprovider   | [fileprovider](https://pkg.go.dev/go.opentelemetry.io/collector/confmap/provider/fileprovider) |
| Provider       | httpprovider   | [httpprovider](https://pkg.go.dev/go.opentelemetry.io/collector/confmap/provider/httpprovider) |
| Provider       | httpsprovider  | [httpsprovider](https://pkg.go.dev/go.opentelemetry.io/collector/confmap/provider/httpsprovider) |
| Provider       | yamlprovider   | [yamlprovider](https://pkg.go.dev/go.opentelemetry.io/collector/confmap/provider/yamlprovider) |
| Provider       | s3provider | [s3provider](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/confmap/provider/s3provider) |
| Extension      | basicauthextension | [basicauthextension](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/extension/basicauthextension) |
| Extension      | zpagesextension | [zpagesextension](https://pkg.go.dev/go.opentelemetry.io/collector/extension/zpagesextension) |
| Extension      | bearertokenauthextension | [bearertokenauthextension](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/extension/bearertokenauthextension) |
| Extension      | headerssetterextension | [headerssetterextension](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/extension/headerssetterextension) |
| Extension      | healthcheckextension | [healthcheckextension](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/extension/healthcheckextension) |
| Extension      | pprofextension | [pprofextension](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/extension/pprofextension) |
| Extension      | filestorageextension | [filestorageextension](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/extension/storage/filestorage) |
| Extension      | honeycombauthextension | [honeycombauthextension](https://pkg.go.dev/github.com/honeycombio/honeycomb-auth-extension/honeycombauthextension) |

> [!WARNING]
> The `adaptive_tail_sampling` processor is upstream `development` stability and is included here as an experimental preview. Configuration, metrics, and attributes may change without notice between distro versions. Do not rely on it for critical workloads yet.

## Dependency updates

[Renovate](https://docs.renovatebot.com) opens the pull requests that keep this distro current.
It runs every day from [`.github/workflows/renovate.yml`](.github/workflows/renovate.yml), and
[`renovate.json5`](renovate.json5) says what it updates and how it groups the updates:

| Pull request | What it updates |
|---|---|
| OpenTelemetry Collector | Core and contrib components in `builder-config.yaml`, and the builder version in the `Makefile` |
| Honeycomb components | The `github.com/honeycombio/...` components in `builder-config.yaml` |
| Go | The `golang` build image in the `Dockerfile`, `.tool-versions`, and Go in CI |
| GitHub Actions, CircleCI orbs | Actions in `.github/workflows` and orbs in `.circleci/config.yml` |

Core and contrib release the same version, but contrib can release up to a day after core.
Renovate moves core only after contrib has released the matching version, so a collector pull
request never has core ahead of contrib. Renovate also waits 3 days after any release before it
proposes it, so a bad release has time to be yanked.

Renovate does not change `dist.version` or `CHANGELOG.md`; do that when you release (see
[RELEASING.md](RELEASING.md)).

The **Dependency Dashboard** issue lists every pending update. To get an update now, tick its box
on the dashboard, then run the Renovate workflow manually. A new component needs no Renovate
change: add its `gomod` line to `builder-config.yaml` and Renovate updates it from then on.
