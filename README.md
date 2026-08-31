# ovh-exporter

Prometheus exporter for the OVH API.

## Configuration

To generate a unique link on the [OVH Api Portal](https://www.ovh.com/auth/api/createToken) with the correct OVH permissions needed for this project, run:

```bash
ovh-exporter credentials
```

Alternatively, you can use Go:

```go
go run cmd/ovh-exporter/main.go credentials
```

Once you have the credentials, create a `ovh-exporter.env` file containing the following variables:

```bash
export OVH_ENDPOINT="ovh-eu"
export OVH_APP_KEY=""
export OVH_APP_SECRET=""
export OVH_CONSUMER_KEY=""
export OVH_CLOUD_PROJECT_INSTANCE_BILLING_PROJECT_IDS=""
export OVH_CLOUD_PROJECT_INVENTORY_PROJECT_IDS=""
export OVH_DEDICATED_SERVER_SUBSCRIPTION_ENABLED="true"
export OVH_CACHE_UPDATE_INTERVAL="300"
export SERVER_PORT="8080"
```

To use the compose, add a `ovh-exporter.env` file at the root of your project with the variables filled in:

```bash
OVH_ENDPOINT="ovh-eu"
OVH_APP_KEY=""
OVH_APP_SECRET=""
OVH_CONSUMER_KEY=""
OVH_CLOUD_PROJECT_INSTANCE_BILLING_PROJECT_IDS=""
OVH_CLOUD_PROJECT_INVENTORY_PROJECT_IDS=""
OVH_DEDICATED_SERVER_SUBSCRIPTION_ENABLED="true"
OVH_CACHE_UPDATE_INTERVAL="300"
SERVER_PORT="8080"
```

The projects' id can be found in the `Public Cloud` tab of OVH console.

### Object Storage metrics

For every project listed in `OVH_CLOUD_PROJECT_INVENTORY_PROJECT_IDS`, the exporter walks the
project's regions and reports the aggregate usage of each S3-compatible Object Storage bucket:

| Metric | Description |
| --- | --- |
| `ovh_exporter_cloud_project_object_storage_objects` | Number of objects stored in an OVHcloud Object Storage bucket. |
| `ovh_exporter_cloud_project_object_storage_bytes` | Number of bytes stored in an OVHcloud Object Storage bucket. |

Both are labelled `project_id`, `region` and `bucket`:

```text
ovh_exporter_cloud_project_object_storage_objects{project_id="...",region="EU-WEST-PAR",bucket="backups"} 42
ovh_exporter_cloud_project_object_storage_bytes{project_id="...",region="EU-WEST-PAR",bucket="backups"} 1337
```

The values come from the `objectsCount` and `objectsSize` aggregates of
`GET /cloud/project/{serviceName}/region/{regionName}/storage`, which requires the OVH IAM
permission `publicCloudProject:apiovh:region/storage/get` (covered by the
`GET /cloud/project/*/region/*/storage` right emitted by `ovh-exporter credentials`). No S3
credentials are needed and no object is ever enumerated.

> **Note:** OVHcloud documents `objectsSize` as the container's total object size, but it is not
> specified whether non-current versions are included when S3 versioning is enabled. The exporter
> reports whatever the control-plane returns; on versioned buckets this figure may therefore differ
> from the sum of the current objects' sizes.

## Running

### Running the Binary

To run the exporter, execute the following command:

```bash
ovh-exporter serve
```

### Running with Compose

If you prefer using the compose, use:

```bash
nerdctl compose up
```

## Developer Guide

### Adding New Metrics

Follow these steps to add new metrics:

1. **Add the required routes** in `pkg/credentials/generate` for the OVH API Token.
2. **Add the API calls** in `ovhsdk/api`. Create a new file for each route.
3. **Define the models** in `ovhsdk/models` based on the schema from the API responses.
4. **Create the metric** in `pkg/networks` and write the necessary custom code.
5. **Update the initialization functions** in `pkg/network/serve.go` by adding your functions to `initializeMetrics()` and `updateMetrics()`.

Once you've added the metric, test it by running the Compose file. If needed, set up port forwarding, and then run the following command:

```bash
curl -s 0.0.0.0:<port>/metrics | grep "your_metric"
```

Example
```bash
curl -s 0.0.0.0:8080/metrics | grep "ovh_exporter_services_savingsplans_subscribed"
```