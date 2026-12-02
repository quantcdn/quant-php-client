# # CiRunnerPoolConfigAlertsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | pool_error: runner VMs failed to start, VMs reported themselves unhealthy, or a job never reached this pool&#39;s runners (detail says which). labels_unfit: a job asked for labels or an architecture this pool&#39;s runners do not have, so the pool did not take it. vm_hours_included: the pool used 80% (then 100%) of its included VM-hours this month; jobs keep running and VM-hours over the allowance are billed. | [optional]
**since** | **string** |  | [optional]
**detail** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
