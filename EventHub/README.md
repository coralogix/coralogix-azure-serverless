# Azure EventHub Trigger Function for Coralogix

Coralogix provides a seamless integration with ``Azure`` cloud so you can send your logs from anywhere and parse them according to your needs.

The Azure EventHub integration allows parsing of queue messages in JSON format. Other format messages will not be processed and submitted to the Coralogix platform.

## Prerequisites

* An Azure account with an active subscription.

* A configured EventHub Instance to monitor.

* A Coralogix account with a Send Your Data API Key.

## Azure Resource Manager Template Deployment

### Deploy via Azure Portal

Deploy the EventHub integration by clicking the button below and signing into your Azure account:

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fcoralogix%2Fcoralogix-azure-serverless%2Fmaster%2FEventHub%2FARM%2FEventHubV2.json)

## Fields

**Subscription** - The Azure Subscription into which you wish to deploy the integration (Must be the same as the monitored Event Hub Namespace).

**Resource Group** - The Resource Group into which you wish to deploy the integration.

**Coralogix Region** - The region of the Coralogix account (EU1, EU2, US1, US2, AP1, AP2, AP3, or Custom). For more details see [Account Settings / Coralogix Domains](https://coralogix.com/docs/user-guides/account-management/account-settings/coralogix-domain/).

**Custom URL** - Your Custom URL for the Coralogix account. Only required if you selected 'Custom' as the Coralogix Region.

**Coralogix Private Key** – Can be found in your Coralogix account under Settings -> Send your logs. It is located in the upper left corner.

**Coralogix Application** – A mandatory metadata field that is sent with each log and helps to classify it.

**Coralogix Subsystem** – A mandatory metadata field that is sent with each log and helps to classify it.

**Coralogix Application Selector** (Optional) - Dynamic application name selector. Supports template syntax `{{$.field}}` for JSON logs or regex syntax `/pattern/` for plain text. Supports fallback expressions with `||` (e.g., `{{$.category || $.metricName}}`). Falls back to static `CoralogixApplication` when selector doesn't match.

**Coralogix Subsystem Selector** (Optional) - Dynamic subsystem name selector. Supports template syntax `{{$.field}}` for JSON logs or regex syntax `/pattern/` for plain text. Supports fallback expressions with `||` (e.g., `{{$.operationName || $.ApiName}}`). Falls back to static `CoralogixSubsystem` when selector doesn't match.

**Eventhub Resource Group** - The name of the Resource Group that contains the EventHub.

**EventHub Namespace** - The name of the EventHub Namespace.

**EventHub Instance Name** - The name of the EventHub Instance to be monitored.

**EventHub Shared Access Key Name** - The name of the EventHub Shared Access Key (e.g., RootManageSharedAccessKey).

**EventHub Consumer Group** - The name of the EventHub Consumer Group (defaults to $Default if not specified).

**EventHub Start Position** (Optional) - Where to start reading a partition that has no checkpoint: `earliest` (default) sends all retained events, `latest` sends only new events. Partitions with a checkpoint always resume from it. See [Start position and redeploying](#start-position-and-redeploying).

**Function App Service Plan Type** - The type of the Function App Service Plan. Choose Premium if you need vNet Support.

**Function App Name** (Optional) - Custom name for the Azure Function to be used in Coralogix logs. Defaults to 'coralogix-eventhub-func-{uniqueId}' if not specified.

**Newline Pattern** (Optional) - Regex pattern to split multi-line text logs into separate entries. Example: `\n` to split on newlines. Leave empty to treat text as a single log entry.

**Blocking Pattern** (Optional) - Regex pattern to filter/block logs. Logs matching this pattern will not be sent to Coralogix. Example: `healthcheck|heartbeat` to filter health check logs, or `secret` to block logs containing sensitive data.

**Max In Flight Exports** (Optional) - Maximum number of export requests to Coralogix in flight at once, per Node worker process (default `64`, from 1 to 1024; app setting `MAX_IN_FLIGHT_EXPORTS`). The default keeps memory within the Consumption plan limit: each in-flight 2 MB request uses about 8 MB. If `FUNCTIONS_WORKER_PROCESS_COUNT` is above 1, each worker process has its own limit, so total usage on an instance multiplies. Raise it only with enough memory (for example on Premium) and after load testing; higher values can also increase ingress throttling, network (SNAT) pressure and duplicates after retries.

**Otel Log Level** (Optional) - Level of OpenTelemetry diagnostic messages written to the function logs: `none`, `error`, `warn` (default), `info`, `debug` or `verbose`. The default includes warnings for records that Coralogix rejects in a partial-success response. Failed exports are always logged as errors regardless of this setting.

## Configuration Examples for Application and Subsystem Selectors

### JSON Logs (Template Syntax)

For JSON-formatted logs, use the template syntax with `{{ }}` in the selector parameters:

```bash
# Simple field extraction from JSON body
CORALOGIX_APPLICATION_SELECTOR="{{ $.category }}"
CORALOGIX_SUBSYSTEM_SELECTOR="{{ $.operationName }}"

# Multiple fallbacks - tries each field until one matches
CORALOGIX_APPLICATION_SELECTOR="{{ $.category || $.metricName }}"
CORALOGIX_SUBSYSTEM_SELECTOR="{{ $.operationName || $.ApiName }}"

# Use enriched Azure metadata from attributes
CORALOGIX_SUBSYSTEM_SELECTOR="{{ attributes.azure.resource_group }}"

# Extract with regex pipe operator
CORALOGIX_SUBSYSTEM_SELECTOR="{{ $.resourceId | r'/resourcegroups/([^/]+)/i' }}"

# Combine fallbacks with regex
CORALOGIX_SUBSYSTEM_SELECTOR="{{ $.properties.appName || $.resourceId | r'/resourcegroups/([^/]+)/i' }}"
```

### Plain Text Logs (Regex Syntax)

For plain text logs, use the regex-only syntax with `/pattern/`:

```bash
# Extract from plain text like: "APP=payment-service ENV=production STATUS=ok"
CORALOGIX_APPLICATION_SELECTOR="/APP=([^\s]+)/"
CORALOGIX_SUBSYSTEM_SELECTOR="/ENV=([^\s]+)/"

# Extract hostname from syslog-style logs
CORALOGIX_SUBSYSTEM_SELECTOR="/^[A-Za-z]{3}\s+\d+\s+[\d:]+\s+([^\s]+)/"
```

### Static Values (No Dynamic Extraction)

For static values without dynamic extraction, use the base parameters:

```bash
CORALOGIX_APPLICATION="Azure"
CORALOGIX_SUBSYSTEM="Production"
```

### Fallback Behavior for dynamic Application and Subsystem name

When a selector template or regex pattern doesn't match, the function follows this fallback chain:

1. **Selector** (`CoralogixApplicationSelector` / `CoralogixSubsystemSelector`) - Dynamic extraction from log body
2. **Static value** (`CoralogixApplication` / `CoralogixSubsystem`) - ARM template parameters
3. **Default** (`coralogix-azure-eventhub` / `azure`) - Built-in defaults

| Scenario | Result |
|----------|--------|
| Selector matches | Extracted value is used |
| Selector doesn't match | Falls back to static `CoralogixApplication`/`CoralogixSubsystem` |
| Field doesn't exist | Falls back to static `CoralogixApplication`/`CoralogixSubsystem` |
| No selector configured | Uses static `CoralogixApplication`/`CoralogixSubsystem` |
| No static value configured | Falls back to built-in defaults |

## Blocking Pattern

Use the `BLOCKING_PATTERN` environment variable to filter out logs that match a regex pattern. Blocked logs are not sent to Coralogix.

```bash
# Block logs containing sensitive data
BLOCKING_PATTERN="password|secret|token"

# Block specific log levels
BLOCKING_PATTERN="\\[DEBUG\\]|\\[TRACE\\]"
```

## Start Position and Redeploying

### Checkpoints

The function records its position in each Event Hub partition as a checkpoint. Checkpoints are stored in the function's storage account and are specific to the Event Hub and consumer group. When a checkpoint exists, the function always resumes from it, regardless of `EventhubStartPosition`.

A deployment has no checkpoints when:

* It is deployed into a new resource group. The storage account name is derived from the resource group. Every integration created from the Coralogix UI uses a new resource group.
* Its storage account (`azfunctions...`) was deleted.
* It uses a different consumer group.

Redeploying into the same resource group keeps the checkpoints, even if the function app was deleted first.

### Choosing a Start Position

`EventhubStartPosition` applies only to partitions without a checkpoint.

| Value | Behavior | Use when |
|---|---|---|
| `earliest` (default) | Sends all events still retained in the Event Hub. | Setting up for the first time, when existing events should be sent. |
| `latest` | Sends only events that arrive after the partition starts reading. | Replacing an existing deployment, to avoid resending events it already sent. |

> **Note:** With `latest`, events can be skipped until a partition receives its first event and has a checkpoint. This can take some time on a partition with little traffic.

### Replacing a Deployment

Two deployments that use separate storage accounts do not coordinate, so while both run, every event is sent twice. To replace a deployment without resending retained events:

1. Deploy the new function with `EventhubStartPosition` set to `latest`.
2. Keep the old function running until the new one has a checkpoint for every partition. Checkpoints are blobs in the `azure-webjobs-eventhub` container of the new function's storage account, under `<namespace>.servicebus.windows.net/<event-hub>/<consumer-group>/checkpoint/`.
3. Remove the old function.

Events sent to both functions during step 2 are duplicated. Events skipped by the new function are sent by the old one.

### Setting the Start Position on an Existing Function App

Set the app setting `AzureFunctionsJobHost__extensions__eventHubs__initialOffsetOptions__type` to `fromStart` (`earliest`) or `fromEnd` (`latest`). Redeploying the ARM template overwrites app settings, so also pass `EventhubStartPosition` when redeploying.

## Delivery and Retries

Each invocation exports its logs to Coralogix and waits for the result. If an export fails (for example a timeout or a lost connection), the invocation fails and the Event Hub retry policy in `function.json` re-delivers the batch with exponential backoff (5s up to 5 minutes, retrying indefinitely), so the checkpoint only advances once the export succeeded. The exporter connection is recreated after a transport failure; it is kept when the failure only means the exporter or Coralogix is busy.

Delivery uses at-least-once retries: after a failed export, the whole Event Hub batch is replayed, so records already accepted by Coralogix may be duplicated. Permanent rejections follow the drop behavior described below. Retries pause partition progress but do not extend Event Hub retention; monitor failed invocations and consumer lag.

Records that Coralogix rejects as invalid, or that are too large to send even on their own, are logged as an error and not retried, so they cannot block the partition. Each export request holds up to 512 records and about 2 MB (Coralogix accepts OTLP requests of up to 10 MB and recommends 2 MB). A request rejected as invalid or too large is split to isolate the offending record. Splitting is limited to 64 extra requests per 512-record batch so a badly rejected batch still finishes within the function timeout: a single bad record is always isolated, but when a batch contains several scattered bad records the budget can run out, and a still-rejected chunk is then dropped as a whole, including valid records in it. Dropped records are counted in the error log. Likewise, if Coralogix accepts a request but reports some of its records as rejected (an OTLP partial success), the export counts as successful: the rejection is logged as a warning and those records are not retried.

Failed exports are always written to the function logs as errors. OpenTelemetry's own diagnostic messages, including partial-success warnings, are logged at `warn` by default; set the `Otel Log Level` parameter (app setting `OTEL_LOG_LEVEL`) to `none` or `error` to silence them.
