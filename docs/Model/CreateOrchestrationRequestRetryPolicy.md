# # CreateOrchestrationRequestRetryPolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_retries** | **int** | Maximum retry attempts per item for agent and tool items (retries 408, 429, 5xx and timeouts) | [optional] [default to 3]
**backoff_ms** | **int** | Base backoff in milliseconds; doubles per retry with jitter, capped at 30 seconds | [optional] [default to 1000]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
