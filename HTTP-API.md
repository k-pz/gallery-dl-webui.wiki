# HTTP API

Generated from the live FastAPI app — **OpenAPI 3.1.0**, `gallery-dl-webui` v0.1.0.

Raw spec: [`api-spec.json`](api-spec.json) (commit it to your API client of choice).

## Endpoints

### config

#### `GET /api/config`

_Get Config_

**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`AppConfigOut`](#schema-appconfigout) | Successful Response |


#### `PUT /api/config`

_Put Config_

**Request body** (required): [`AppConfigIn`](#schema-appconfigin)


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`AppConfigOut`](#schema-appconfigout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


### downloads

#### `GET /api/downloads`

_List Downloads_

**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`DownloadOut`](#schema-downloadout)[] | Successful Response |


#### `POST /api/downloads`

_Create Download_

**Request body** (required): [`DownloadCreate`](#schema-downloadcreate)


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`DownloadOut`](#schema-downloadout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `GET /api/downloads/{download_id}`

_Get Download_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `download_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`DownloadOut`](#schema-downloadout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `POST /api/downloads/{download_id}/cancel`

_Cancel Download_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `download_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`DownloadOut`](#schema-downloadout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `GET /api/downloads/{download_id}/progress`

_Get Progress_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `download_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`ProgressOut`](#schema-progressout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `POST /api/downloads/{download_id}/requeue`

_Requeue Download_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `download_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`DownloadOut`](#schema-downloadout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


### health

#### `GET /api/health`

_Health_

**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | object | Successful Response |


### library

#### `GET /api/library/export`

_Export Library_

**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | — | Successful Response |


#### `POST /api/library/import`

_Import Library_

**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`LibraryImportResult`](#schema-libraryimportresult) | Successful Response |


### logs

#### `GET /api/logs/tail`

_Tail Logs_

SSE stream of the running service's journal entries.

The response is `text/event-stream`. Two event types are emitted:
`ready` once at the start carrying `{unit, lines}`, then `log` per entry
carrying `{ts_ms, priority, level, message, unit, ident, pid}`. A single
`error` event is sent if the host doesn't have journalctl available.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `lines` | query | integer | no |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | any | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


### maintenance

#### `GET /api/maintenance/jobs`

_List Maintenance Jobs_

**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`MaintenanceJobOut`](#schema-maintenancejobout)[] | Successful Response |


#### `POST /api/maintenance/jobs`

_Schedule Maintenance Job_

**Request body** (required): [`MaintenanceScheduleIn`](#schema-maintenanceschedulein)


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`MaintenanceJobOut`](#schema-maintenancejobout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `POST /api/maintenance/jobs/{job_id}/cancel`

_Cancel Maintenance Job_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `job_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`MaintenanceJobOut`](#schema-maintenancejobout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `GET /api/maintenance/jobs/{job_id}/progress`

_Get Maintenance Job Progress_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `job_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`MaintenanceProgressOut`](#schema-maintenanceprogressout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `GET /api/maintenance/update-check`

_Check For Updates Endpoint_

Compare the installed checkout to upstream main on GitHub.

`force=true` bypasses the 60 s in-process cache for an explicit refresh
button; default polling reuses the cached result so the UI can refetch
aggressively without burning GitHub's anon rate limit.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `force` | query | boolean | no |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`UpdateCheckOut`](#schema-updatecheckout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


### output_dirs

#### `GET /api/output-dirs`

_List Output Dirs_

**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`DirEntry`](#schema-direntry)[] | Successful Response |


#### `POST /api/output-dirs`

_Create Output Dir_

**Request body** (required): [`DirCreate`](#schema-dircreate)


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`DirEntry`](#schema-direntry) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


### targets

#### `GET /api/targets`

_List Targets_

**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`TargetOut`](#schema-targetout)[] | Successful Response |


#### `GET /api/targets/{target_id}`

_Get Target_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `target_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`TargetOut`](#schema-targetout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `PATCH /api/targets/{target_id}`

_Update Target_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `target_id` | path | integer | yes |  |


**Request body** (required): [`TargetUpdate`](#schema-targetupdate)


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`TargetOut`](#schema-targetout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `DELETE /api/targets/{target_id}`

_Delete Target_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `target_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | object | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


#### `POST /api/targets/{target_id}/poll`

_Poll Target_

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `target_id` | path | integer | yes |  |


**Responses**

| Status | Body | Description |
|---|---|---|
| `200` | [`TargetOut`](#schema-targetout) | Successful Response |
| `422` | [`HTTPValidationError`](#schema-httpvalidationerror) | Validation Error |


## Schemas

### <a id="schema-appconfigin"></a>`AppConfigIn`

| Property | Type | Required | Description |
|---|---|---|---|
| `postprocess_root` | string \| null | yes |  |
| `postprocess_default_output_dir` | string \| null | yes |  |
| `delete_raw_after_pack` | boolean | yes |  |
| `default_watch_period` | string \| null | no |  |
| `chapter_naming_template` | string \| null | no |  |
| `default_reading_direction` | string \| null | no |  |
| `postprocess_excluded_dir_names` | string[] \| null | no |  |
| `max_concurrent_downloads` | integer \| null | no |  |
| `max_parallel_postprocess` | integer \| null | no |  |


### <a id="schema-appconfigout"></a>`AppConfigOut`

| Property | Type | Required | Description |
|---|---|---|---|
| `postprocess_root` | string \| null | yes |  |
| `postprocess_default_output_dir` | string \| null | yes |  |
| `postprocess_known_output_dirs` | string[] | yes |  |
| `postprocess_excluded_dir_names` | string[] | yes |  |
| `delete_raw_after_pack` | boolean | yes |  |
| `default_watch_period` | string | yes |  |
| `chapter_naming_template` | string | yes |  |
| `default_reading_direction` | string | yes |  |
| `max_concurrent_downloads` | integer | yes |  |
| `max_parallel_postprocess` | integer | yes |  |


### <a id="schema-chapterprogress"></a>`ChapterProgress`

| Property | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes |  |
| `files_total` | integer | yes |  |
| `files_present` | integer | yes |  |
| `stage` | string | yes |  |


### <a id="schema-dircreate"></a>`DirCreate`

| Property | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes |  |


### <a id="schema-direntry"></a>`DirEntry`

| Property | Type | Required | Description |
|---|---|---|---|
| `path` | string | yes |  |
| `name` | string | yes |  |
| `depth` | integer | yes |  |


### <a id="schema-downloadcreate"></a>`DownloadCreate`

| Property | Type | Required | Description |
|---|---|---|---|
| `url` | string | yes |  |
| `output_dir` | string \| null | no |  |
| `watched` | boolean | no |  |
| `tags` | string[] \| null | no |  |
| `reading_direction` | string \| null | no |  |


### <a id="schema-downloadout"></a>`DownloadOut`

| Property | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `url` | string | yes |  |
| `name` | string \| null | yes |  |
| `extractor` | string \| null | yes |  |
| `status` | string | yes |  |
| `created_at` | string | yes |  |
| `started_at` | string \| null | yes |  |
| `finished_at` | string \| null | yes |  |
| `exit_code` | integer \| null | yes |  |
| `files_downloaded` | integer | yes |  |
| `files_expected` | integer \| null | yes |  |
| `chapters_total` | integer \| null | yes |  |
| `error` | string \| null | yes |  |
| `postprocess_status` | string \| null | yes |  |
| `postprocess_chapters_packed` | integer \| null | yes |  |
| `postprocess_error` | string \| null | yes |  |
| `output_dir` | string \| null | yes |  |
| `target_id` | integer \| null | yes |  |


### <a id="schema-httpvalidationerror"></a>`HTTPValidationError`

| Property | Type | Required | Description |
|---|---|---|---|
| `detail` | [`ValidationError`](#schema-validationerror)[] | no |  |


### <a id="schema-libraryimportresult"></a>`LibraryImportResult`

| Property | Type | Required | Description |
|---|---|---|---|
| `imported` | integer | yes |  |
| `updated` | integer | yes |  |
| `errors` | string[] | yes |  |


### <a id="schema-maintenancejobout"></a>`MaintenanceJobOut`

| Property | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `kind` | string | yes |  |
| `status` | string | yes |  |
| `created_at` | string | yes |  |
| `started_at` | string \| null | yes |  |
| `finished_at` | string \| null | yes |  |
| `result` | object \| null | yes |  |
| `error` | string \| null | yes |  |


### <a id="schema-maintenanceprogressout"></a>`MaintenanceProgressOut`

| Property | Type | Required | Description |
|---|---|---|---|
| `status` | string | yes |  |
| `total` | integer | yes |  |
| `done` | integer | yes |  |
| `lines` | string[] | yes |  |


### <a id="schema-maintenanceschedulein"></a>`MaintenanceScheduleIn`

| Property | Type | Required | Description |
|---|---|---|---|
| `kind` | string | yes |  |
| `params` | object \| null | no |  |


### <a id="schema-progressout"></a>`ProgressOut`

| Property | Type | Required | Description |
|---|---|---|---|
| `status` | string | yes |  |
| `files_expected` | integer \| null | yes |  |
| `files_present` | integer | yes |  |
| `chapters` | [`ChapterProgress`](#schema-chapterprogress)[] | yes |  |


### <a id="schema-targetout"></a>`TargetOut`

| Property | Type | Required | Description |
|---|---|---|---|
| `id` | integer | yes |  |
| `url` | string | yes |  |
| `name` | string \| null | yes |  |
| `extractor` | string \| null | yes |  |
| `output_dir` | string \| null | yes |  |
| `watched` | boolean | yes |  |
| `watch_period` | string \| null | yes |  |
| `last_polled_at` | string \| null | yes |  |
| `created_at` | string | yes |  |
| `last_download_id` | integer \| null | yes |  |
| `last_status` | string \| null | yes |  |
| `last_finished_at` | string \| null | yes |  |
| `last_created_at` | string \| null | yes |  |
| `download_count` | integer | yes |  |
| `tags` | string[] | yes |  |
| `reading_direction` | string \| null | yes |  |
| `series_status` | string \| null | yes |  |


### <a id="schema-targetupdate"></a>`TargetUpdate`

| Property | Type | Required | Description |
|---|---|---|---|
| `watched` | boolean \| null | no |  |
| `watch_period` | string \| null | no |  |
| `output_dir` | string \| null | no |  |
| `tags` | string[] \| null | no |  |
| `reading_direction` | string \| null | no |  |
| `series_status` | string \| null | no |  |


### <a id="schema-updatecheckout"></a>`UpdateCheckOut`

Snapshot returned by `/api/maintenance/update-check`.

All fields are nullable because the underlying check has several
inert outcomes (no git metadata, network unreachable, non-GitHub
origin); `reason` carries the machine-readable label for those.

| Property | Type | Required | Description |
|---|---|---|---|
| `branch` | string \| null | yes |  |
| `current_sha` | string \| null | yes |  |
| `latest_sha` | string \| null | yes |  |
| `latest_message` | string \| null | yes |  |
| `latest_committed_at` | string \| null | yes |  |
| `behind` | boolean \| null | yes |  |
| `reason` | string \| null | yes |  |


### <a id="schema-validationerror"></a>`ValidationError`

| Property | Type | Required | Description |
|---|---|---|---|
| `loc` | string \| integer[] | yes |  |
| `msg` | string | yes |  |
| `type` | string | yes |  |
| `input` | any | no |  |
| `ctx` | object | no |  |

