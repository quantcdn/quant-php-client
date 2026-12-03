# # ApplicationDatabaseError

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** |  | [optional]
**operation** | **string** | 409 only: the operation that holds the application&#39;s lock. | [optional]
**requested** | **string** | 409 only: the operation that was refused. | [optional]
**instance_id** | **string** | 409 only: the pending or previous database that blocks the request, or the provision in flight. | [optional]
**status_url** | **string** | 409 only: for a provision in flight, the path to poll on the platform (this API serves it at the database route). | [optional]
**environments** | **string[]** | Promote 409 only: the environments that have no user, or unreadable credentials, on the instance. | [optional]
**errors** | **string[]** | Delete 500 only: what could not be cleaned up. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
