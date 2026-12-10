# # ListOrchestrationBatches200ResponseBatchesInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **int** | Batch index; the value used for &#x60;startAfter&#x60;/&#x60;nextToken&#x60; | [optional]
**batch_id** | **string** |  | [optional]
**orchestration_id** | **string** |  | [optional]
**iteration** | **int** |  | [optional]
**item_count** | **int** |  | [optional]
**completed_count** | **int** |  | [optional]
**failed_count** | **int** |  | [optional]
**status** | **string** |  | [optional]
**started_at** | **\DateTime** |  | [optional]
**completed_at** | **\DateTime** |  | [optional]
**error** | **string** |  | [optional]
**results** | [**\QuantClient\Model\ListOrchestrationBatches200ResponseBatchesInnerResultsInner[]**](ListOrchestrationBatches200ResponseBatchesInnerResultsInner.md) | Per-item results | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
