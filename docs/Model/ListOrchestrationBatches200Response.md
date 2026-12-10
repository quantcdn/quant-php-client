# # ListOrchestrationBatches200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orchestration_id** | **string** |  | [optional]
**status** | **string** | Current orchestration status | [optional]
**progress** | **object** | Orchestration progress counters | [optional]
**batches** | [**\QuantClient\Model\ListOrchestrationBatches200ResponseBatchesInner[]**](ListOrchestrationBatches200ResponseBatchesInner.md) |  | [optional]
**next_token** | **int** | Batch index to pass as &#x60;startAfter&#x60; to fetch the next page. Absent on the last page. | [optional]
**next_cursor** | **string** | Deprecated alias of &#x60;nextToken&#x60; as a string, for clients written before &#x60;startAfter&#x60;. Pass it as &#x60;cursor&#x60; or &#x60;startAfter&#x60;. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
