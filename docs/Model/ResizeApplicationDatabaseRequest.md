# # ResizeApplicationDatabaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_class** | **string** |  | [optional]
**storage_gb** | **int** | Grows only, by at least 10 %. | [optional]
**multi_az** | **bool** |  | [optional]
**apply_immediately** | **bool** | false: in the next maintenance window. Ignored for aurora-serverless (always now). | [optional] [default to true]
**min_acu** | **float** | aurora-serverless only. Steps of 0.5; 0 lets the cluster pause. | [optional]
**max_acu** | **float** | aurora-serverless only. Steps of 0.5. | [optional]
**seconds_until_auto_pause** | **int** | aurora-serverless only: idle time before a 0-ACU cluster pauses. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
