# # ApplicationEnvironmentsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**env_name** | **string** | Environment name | [optional]
**status** | **string** | Service status, or CREATING or FAILED while the environment is created | [optional]
**deployment_status** | **string** | COMPLETED, IN_PROGRESS, FAILED or CREATING | [optional]
**desired_count** | **int** | Desired task count | [optional]
**running_count** | **int** | Running task count | [optional]
**creation_status** | **string** | Present while the environment is created, and after a failed create | [optional]
**current_step** | **string** | The create step in progress | [optional]
**error_message** | **string** | Why the create failed | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
