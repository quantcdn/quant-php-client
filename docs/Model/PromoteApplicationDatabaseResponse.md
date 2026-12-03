# # PromoteApplicationDatabaseResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** |  | [optional]
**org_name** | **string** |  | [optional]
**app_name** | **string** |  | [optional]
**active** | **string** | The database now in use. | [optional]
**previous** | **string** | The database kept for rollback. Absent when there was none. | [optional]
**environments** | **string[]** | Every environment that uses the database. | [optional]
**redeployed** | **string[]** | Environments whose service was updated onto a new task definition revision with a forced new deployment. | [optional]
**redeploy_queued** | **string[]** | Environments whose redeploy did not fit the request&#39;s time budget and was queued. Not done yet; a failure is only logged. | [optional]
**redeploy_failed** | [**\QuantClient\Model\PromoteApplicationDatabaseResponseRedeployFailedInner[]**](PromoteApplicationDatabaseResponseRedeployFailedInner.md) | Environments whose redeploy could not be started. The switch is done; they still run the previous revision, which still works. | [optional]
**up_to_date** | **string[]** | Environments that needed no redeploy: already on the new revision, or without a running service. | [optional]
**redeploy_required** | **string[]** | redeployFailed plus redeployQueued: the environments that still run the previous task definition. | [optional]
**warnings** | **string[]** | Environments whose variables could not be updated. Repeat the request. | [optional]
**note** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
