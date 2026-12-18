# # ApplicationDeploymentInformationInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deployment_id** | **string** | Deprecated: not returned | [optional]
**task_definition_arn** | **string** | Deprecated: not returned | [optional]
**created_at** | **\DateTime** | Deployment creation timestamp | [optional]
**updated_at** | **\DateTime** | Last change to the deployment | [optional]
**status** | **string** | Deployment status: PRIMARY, ACTIVE or INACTIVE | [optional]
**rollout_state** | **string** | IN_PROGRESS, COMPLETED or FAILED | [optional]
**rollout_state_reason** | **string** | Why the rollout is in its state | [optional]
**desired_count** | **int** | Tasks the deployment wants | [optional]
**pending_count** | **int** | Tasks that are starting | [optional]
**running_count** | **int** | Tasks that run | [optional]
**failed_tasks** | **int** | Tasks that failed to start | [optional]
**image_tag** | **string** | Deprecated: not returned | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
