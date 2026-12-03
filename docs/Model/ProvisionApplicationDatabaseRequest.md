# # ProvisionApplicationDatabaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**engine** | **string** |  |
**instance_class** | **string** |  | [optional] [default to 'db.t4g.micro']
**storage_gb** | **int** | Allocated storage in GiB. Storage autoscaling is on, up to 1000. | [optional] [default to 20]
**multi_az** | **bool** |  | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
