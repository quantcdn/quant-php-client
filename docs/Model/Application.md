# # Application

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**app_name** | **string** | Application name |
**organisation** | **string** | Organisation machine name |
**database** | [**\QuantClient\Model\ApplicationDatabase**](ApplicationDatabase.md) |  | [optional]
**database_endpoint** | **string** | Single read: the endpoint address of the active database instance. Absent when the application has no database. | [optional] [readonly]
**filesystem** | [**\QuantClient\Model\ApplicationFilesystem**](ApplicationFilesystem.md) |  | [optional]
**filesystem_id** | **string** | Single read: the shared filesystem ID. Absent or null when the application has no filesystem. | [optional] [readonly]
**cache** | [**\QuantClient\Model\ApplicationCache**](ApplicationCache.md) |  | [optional]
**compose_definition** | [**\QuantClient\Model\Compose**](Compose.md) |  | [optional]
**metadata** | **array<string,string>** | Free-form key/value metadata. Maximum 50 pairs. Keys are 1-128 characters, values 0-256 characters. Letters, digits, space and + - &#x3D; . _ : / @ only. Keys starting with &#39;quant:&#39; are reserved. | [optional]
**metadata_available** | **bool** | Present on the detail response; false when metadata could not be read | [optional] [readonly]
**status** | **string** | Single read: the status of the production service (for example ACTIVE), or CREATING or FAILED while the application is created. | [optional] [readonly]
**deployment_status** | **string** | Single read: the state of the latest production deployment. | [optional] [readonly]
**creation_status** | **string** | Single read: present while the application is created, and after a failed create. | [optional] [readonly]
**current_step** | **string** | Single read: the create step in progress, while creationStatus is creating. | [optional] [readonly]
**completed_steps** | **string[]** | Single read: the create steps that are complete. | [optional] [readonly]
**error_message** | **string** | Single read: why the create failed, when creationStatus is failed. | [optional] [readonly]
**deployment_information** | [**\QuantClient\Model\ApplicationDeploymentInformationInner[]**](ApplicationDeploymentInformationInner.md) | Single read: the deployments of the production service, newest first | [optional] [readonly]
**image_reference** | [**\QuantClient\Model\ApplicationImageReference**](ApplicationImageReference.md) |  | [optional]
**spot_configuration** | [**\QuantClient\Model\SpotConfiguration**](SpotConfiguration.md) |  | [optional]
**container_names** | **string[]** | List of container names | [optional] [readonly]
**min_capacity** | **int** | Deprecated: the API does not return this value here. Read minCapacity on the environment. | [optional]
**max_capacity** | **int** | Deprecated: the API does not return this value here. Read maxCapacity on the environment. | [optional]
**desired_count** | **int** | Single read: desired task count of the production service | [optional]
**running_count** | **int** | Single read: running task count of the production service | [optional]
**environment_names** | **string[]** | Deprecated: the API does not return this list. Read environments on the list response. | [optional] [readonly]
**environments** | [**\QuantClient\Model\ApplicationEnvironmentsInner[]**](ApplicationEnvironmentsInner.md) | List response: a summary of each environment | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
