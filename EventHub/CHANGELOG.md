### 3.9.1 / 30 Dec 2026
[FIX] fix(deps): Bump @grpc/grpc-js to ^1.14.7 to resolve CVE-2026-101915

### 3.9.0 / 14 Dec 2026
[FEATURE] Choose where a new deployment starts reading the Event Hub:
* New optional `EventhubStartPosition` ARM parameter: `earliest` (default, unchanged behavior) or `latest`. It sets the `AzureFunctionsJobHost__extensions__eventHubs__initialOffsetOptions__type` app setting to `fromStart` or `fromEnd`
* It only applies to a partition with no checkpoint: a new deployment, a new storage account or a new consumer group. Existing checkpoints are always used, so changing it on a running deployment has no effect
* With `earliest`, a deployment without checkpoints sends everything still retained in the Event Hub, which duplicates data when it replaces an existing deployment. `latest` skips that backlog
* README: new "Start position and redeploying" section on when a deployment replays retained data and the trade-off of `latest` (events can be skipped until each partition has its first checkpoint, which can take a while on a partition that receives few events)

### 3.8.6 / 04 Nov 2026
[FIX] Stop dropping logs silently when the export to Coralogix fails:
* Each invocation now exports its own logs and checks the result, instead of a background batch processor whose errors were swallowed (the invocation reported success and the checkpoint advanced while logs were lost)
* A failed export fails the invocation; a new Event Hub retry policy (`exponentialBackoff`, unlimited retries, 5s to 5 min) re-delivers the batch, so the checkpoint only advances once the export succeeded
* The exporter and its gRPC connection are recreated after a transport failure (not when the exporter or Coralogix is only busy), so a broken connection no longer persists until the instance is replaced; the old exporter is shut down once no invocation is using it
* A cap on exports in flight per Node worker process, across all application/subsystem exporters (default 64, configurable with the new `MaxInFlightExports` ARM parameter / `MAX_IN_FLIGHT_EXPORTS` app setting, 1 to 1024), bounds memory within the Consumption plan limit; each exporter allows the same number of concurrent exports (OTel default: 30). Exports over the cap wait for capacity (up to 60s, then fail as retryable), so invocations with many application/subsystem pairs still complete
* Delivery uses at-least-once retries: after a failed export the whole Event Hub batch is replayed, so records already accepted by Coralogix may be duplicated
* A request rejected as invalid (`INVALID_ARGUMENT`) is split to isolate the offending record (logged, not retried), with a budget of 64 extra requests per batch; with several scattered bad records in one batch, a still-rejected chunk can be dropped as a whole. Records reported as rejected in an OTLP partial-success response are logged as warnings and not retried
* Export requests are bounded by size (2 MB, Coralogix's recommended request size) as well as record count; a request still rejected as too large is split until the offending record is isolated, and a record that is too large on its own is logged and dropped instead of blocking the partition
* Removed the fixed 2s wait per invocation and the 2048-record queue limit that could drop records silently
* OpenTelemetry diagnostic messages, including partial-success warnings, are written to the function logs at `warn` by default; new optional `OtelLogLevel` ARM parameter (`OTEL_LOG_LEVEL` app setting) to change or silence them

### 3.8.5 / 07 Oct 2026
[FIX] Apply in-place security hardening defaults to the ARM templates:
* `httpsOnly` enabled on the function app
* Storage account `minimumTlsVersion` set to `TLS1_2`
* System-assigned managed identity enabled on the function app
* Storage account `kind` changed from `Storage` (GPv1) to `StorageV2`: Azure no longer allows creating GPv1 accounts, so fresh deployments failed with `AccountKindNotSupported`. Existing GPv1 accounts are upgraded in place on redeploy

### 3.8.4 / 08 Sep 2026
[FIX] Deploy on Linux Consumption in regions that reject redirecting package URLs:
* `WEBSITE_RUN_FROM_PACKAGE` is now applied via a `Microsoft.Web/sites/config` resource after the function app exists, instead of inline in the create-time `siteConfig`
* Azure refuses to *create* a Linux Consumption app when that setting points at a URL that redirects, and GitHub release assets 302 to a signed host; the runtime fetch follows the redirect normally
* Enforcement is regional, so the same template deployed successfully in some regions and failed in others

### 3.8.3 / 20 Jul 2026
[FIX] Upgrade OpenTelemetry dependencies for CVE-2026-54285

### 3.8.0 / 01 Apr 2026
[FEATURE] Optional metadata attributes via `IncludeMetadata` parameter:
* Added `IncludeMetadata` ARM template parameter (default: `false`) to opt-in to additional OTel attributes per log record
* When enabled, attaches `threadId`, `message.index`, `azure.subscription_id`, `azure.resource_group`, and `azure.provider` to each log
* `function.name` is always included regardless of the setting

### 3.7.1
[CI] E2E test pipeline improvements

### 3.7.0
[TEST] Initial E2E test setup

### 3.6.1 / 16 Dec 2024
[REFACTOR]
* Remove `handleEventHubMessage` wrapper function
* Inline `writeLog` calls directly in the EventHub trigger

### 3.6.0 / 15 Dec 2024
[FEATURE] Dynamic Application/Subsystem Selector ARM Template Parameters:
* Added `CoralogixApplicationSelector` ARM template parameter for dynamic application name resolution
* Added `CoralogixSubsystemSelector` ARM template parameter for dynamic subsystem name resolution

### 3.5.0 / 08 Dec 2024
[FEATURE] Log blocking pattern support:
* Added `BLOCKING_PATTERN` environment variable to filter/block logs matching a regex pattern
* Blocking is applied early in `handleLogEntries` for efficient filtering

### 3.4.0 / 08 Dec 2024
[UPDATE] Runtime upgrades:
* Updated Node.js runtime to version 22 (Azure Functions max supported)
* Updated Azure Functions extension bundle to v4.x

### 3.3.0 / 05 Dec 2024
[FEATURE] Newline pattern splitting and empty capture handling:
* Added `NEWLINE_PATTERN` environment variable to split multi-line text logs into separate entries
* Added `NewlinePattern` parameter to ARM template V2
* Fixed bug for empty regex capture handling
* Improved test coverage for edge cases

### 3.2.0 / 04 Dec 2024
[FEATURE] Dynamic application and subsystem name resolution:
* Added template-based name resolution with `{{ $.field }}` syntax for JSON logs
* Added regex-based name resolution with `/pattern/` syntax for plain text logs
* Added support for multiple fallback expressions with `||` operator (e.g., `{{ $.appName || $.location }}`)
* Added support for regex extraction within templates (e.g., `{{ $.resourceId | r'/resourceGroups/([^/]+)/i' }}`)
* Added `attributes.azure.*` access in templates for enriched Azure metadata
* Graceful fallback to default values when patterns don't match
* Added unit tests for name resolution logic
* Reorganized tests into dedicated `tests/` folder

### 3.1.0 / 02 Dec 2024
[FEATURE] Multi-format log support and testing improvements:
* Added automatic log format detection (plain text, JSON string, JSON object, JSON array)
* Added support for JSON array payloads - automatically splits arrays into individual log records
* Added Azure metadata enrichment (subscription ID, resource group, provider extraction from resourceId)
* Added logger caching for improved performance with multiple app/subsystem combinations
* Added Prettier code formatting support
* Updated GitHub Actions workflow to include test execution
* Updated consumer group configuration to use environment variable (`%EVENTHUB_CONSUMER_GROUP%`)

### 3.0.0 / 20 Nov 2024
[BREAKING CHANGE] Major update with the following changes:
* Updated Node.js runtime to 22
* Migrated from REST API to OpenTelemetry (OTLP) protocol for log ingestion
* Updated Coralogix region endpoints to new OTLP format with port 443
* Updated region naming convention (Europe → EU1, Europe2 → EU2, India → AP1, Singapore → AP2, US → US1)
* Added new regions: US2 (Oregon) and AP3 (Jakarta)
* Added EventHub Consumer Group support via `EventhubConsumerGroup` ARM template parameter (defaults to `$Default`)
* Added Function App Name customization via `FunctionAppName` ARM template parameter
* Changed default function name pattern to `coralogix-eventhub-func-{uniqueId}`
* Updated environment variables to use OTEL format (OTEL_EXPORTER_OTLP_ENDPOINT, OTEL_EXPORTER_OTLP_HEADERS)

**BREAKING CHANGES:** This is a MAJOR version update. Existing deployments will need to update their region parameters to use the new naming convention (e.g., "Europe" - "EU1"). The function now uses OpenTelemetry endpoints instead of REST API endpoints. 

### 2.0.2 / 08 Sep 2025
[UPDATE] Modify threadID to use thread parameter instead of text

### 2.0.1 / 25 Apr 2025
[Update] Bump Node.js runtime to version 20

### 2.0.0 / 21 Feb 2023
[Update/Breaking] Replacing "Classic" Application Insights with Workspace-Based Application Insights.
