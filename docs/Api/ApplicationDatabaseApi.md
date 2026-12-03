# QuantClient\ApplicationDatabaseApi

All URIs are relative to https://dashboard.quantcdn.io, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteApplicationDatabase()**](ApplicationDatabaseApi.md#deleteApplicationDatabase) | **DELETE** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Delete a database of an application |
| [**getApplicationDatabase()**](ApplicationDatabaseApi.md#getApplicationDatabase) | **GET** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Get one database of an application |
| [**getApplicationDatabases()**](ApplicationDatabaseApi.md#getApplicationDatabases) | **GET** /api/v3/organizations/{organisation}/applications/{application}/database | Get the databases of an application |
| [**promoteApplicationDatabase()**](ApplicationDatabaseApi.md#promoteApplicationDatabase) | **POST** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId}/promote | Make a database the database of an application |
| [**provisionApplicationDatabase()**](ApplicationDatabaseApi.md#provisionApplicationDatabase) | **POST** /api/v3/organizations/{organisation}/applications/{application}/database | Add a database to an application |
| [**resizeApplicationDatabase()**](ApplicationDatabaseApi.md#resizeApplicationDatabase) | **PATCH** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Resize a database of an application |


## `deleteApplicationDatabase()`

```php
deleteApplicationDatabase($organisation, $application, $instance_id, $delete_application_database_request): \QuantClient\Model\DeleteApplicationDatabaseResponse
```

Delete a database of an application

Deletes the pending or previous database. No final snapshot is taken and its automated backups are deleted with it, so the body must set acknowledgeDataloss to true (422 otherwise, nothing is deleted). Take a backup before promoting: a retired database is not reachable through the backups API after the promote. The active database cannot be deleted (409), nor can one while another database operation (including its own provision) holds the application's lock. Needs the delete_applications permission and the cloud:delete scope.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: BearerAuth
$config = QuantClient\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new QuantClient\Api\ApplicationDatabaseApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$organisation = 'organisation_example'; // string | The organisation ID
$application = 'application_example'; // string | The application ID
$instance_id = 'instance_id_example'; // string | The database instance identifier
$delete_application_database_request = new \QuantClient\Model\DeleteApplicationDatabaseRequest(); // \QuantClient\Model\DeleteApplicationDatabaseRequest

try {
    $result = $apiInstance->deleteApplicationDatabase($organisation, $application, $instance_id, $delete_application_database_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApplicationDatabaseApi->deleteApplicationDatabase: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **organisation** | **string**| The organisation ID | |
| **application** | **string**| The application ID | |
| **instance_id** | **string**| The database instance identifier | |
| **delete_application_database_request** | [**\QuantClient\Model\DeleteApplicationDatabaseRequest**](../Model/DeleteApplicationDatabaseRequest.md)|  | |

### Return type

[**\QuantClient\Model\DeleteApplicationDatabaseResponse**](../Model/DeleteApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getApplicationDatabase()`

```php
getApplicationDatabase($organisation, $application, $instance_id): \QuantClient\Model\ApplicationDatabaseInstance
```

Get one database of an application

Poll this for a database being added: status is provisioning, ready or failed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: BearerAuth
$config = QuantClient\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new QuantClient\Api\ApplicationDatabaseApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$organisation = 'organisation_example'; // string | The organisation ID
$application = 'application_example'; // string | The application ID
$instance_id = 'instance_id_example'; // string | The database instance identifier, as returned by the list

try {
    $result = $apiInstance->getApplicationDatabase($organisation, $application, $instance_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApplicationDatabaseApi->getApplicationDatabase: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **organisation** | **string**| The organisation ID | |
| **application** | **string**| The application ID | |
| **instance_id** | **string**| The database instance identifier, as returned by the list | |

### Return type

[**\QuantClient\Model\ApplicationDatabaseInstance**](../Model/ApplicationDatabaseInstance.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getApplicationDatabases()`

```php
getApplicationDatabases($organisation, $application): \QuantClient\Model\ApplicationDatabases
```

Get the databases of an application

The active database, the one being added next to it (next) and the one the last promote replaced (previous). Each is null when there is none. No credential value is returned. The application must exist (404 otherwise).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: BearerAuth
$config = QuantClient\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new QuantClient\Api\ApplicationDatabaseApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$organisation = 'organisation_example'; // string | The organisation ID
$application = 'application_example'; // string | The application ID

try {
    $result = $apiInstance->getApplicationDatabases($organisation, $application);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApplicationDatabaseApi->getApplicationDatabases: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **organisation** | **string**| The organisation ID | |
| **application** | **string**| The application ID | |

### Return type

[**\QuantClient\Model\ApplicationDatabases**](../Model/ApplicationDatabases.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `promoteApplicationDatabase()`

```php
promoteApplicationDatabase($organisation, $application, $instance_id): \QuantClient\Model\PromoteApplicationDatabaseResponse
```

Make a database the database of an application

Makes the ready database the one every environment, backup, restore and new environment uses, and redeploys each environment onto it (a brief interruption per environment). The previous database is kept, so promoting it again is the rollback. Take a backup before promoting: the retired database is not reachable through the backups API afterwards. Environments are redeployed within about 15 seconds of the call: redeployed, redeployQueued (not done yet), redeployFailed (with a reason) and upToDate list the outcome, and redeployRequired is failed plus queued. Repeating the request only touches environments not yet on the new revision. Refused with 409, changing nothing, when another database operation holds the application's lock, when the database is not ready, when a previous database is still kept (delete it first), when an environment has no user on it or its credentials cannot be read (environments lists them), or when it has no endpoint yet. Needs the delete_applications permission and the cloud:delete scope.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: BearerAuth
$config = QuantClient\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new QuantClient\Api\ApplicationDatabaseApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$organisation = 'organisation_example'; // string | The organisation ID
$application = 'application_example'; // string | The application ID
$instance_id = 'instance_id_example'; // string | The database instance identifier

try {
    $result = $apiInstance->promoteApplicationDatabase($organisation, $application, $instance_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApplicationDatabaseApi->promoteApplicationDatabase: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **organisation** | **string**| The organisation ID | |
| **application** | **string**| The application ID | |
| **instance_id** | **string**| The database instance identifier | |

### Return type

[**\QuantClient\Model\PromoteApplicationDatabaseResponse**](../Model/PromoteApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `provisionApplicationDatabase()`

```php
provisionApplicationDatabase($organisation, $application, $provision_application_database_request): \QuantClient\Model\ProvisionApplicationDatabaseAccepted
```

Add a database to an application

Provisions a second database next to the one the application has and sets up every environment on it. Nothing the running environments use changes: DB_NEXT_HOST, DB_NEXT_PORT, DB_NEXT_DATABASE and DB_NEXT_ENGINE are added, and the existing DB_USERNAME and DB_PASSWORD are valid on both. It answers 202 at once; poll the status URL until status is ready or failed. The new database has its own user and password per environment: the application connects to the old one with DB_* and to the new one with DB_NEXT_* (DB_NEXT_USERNAME and DB_NEXT_PASSWORD are secret references). Take a backup before promoting. Repeating the request after the worker has finished resumes it, or adds an environment created since. Only one database operation runs per application at a time: a second provision, promote or delete answers 409 while one holds the lock, including a repeat of the same provision while its worker is still running. Needs the write_applications permission and the cloud:write scope.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: BearerAuth
$config = QuantClient\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new QuantClient\Api\ApplicationDatabaseApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$organisation = 'organisation_example'; // string | The organisation ID
$application = 'application_example'; // string | The application ID
$provision_application_database_request = new \QuantClient\Model\ProvisionApplicationDatabaseRequest(); // \QuantClient\Model\ProvisionApplicationDatabaseRequest

try {
    $result = $apiInstance->provisionApplicationDatabase($organisation, $application, $provision_application_database_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApplicationDatabaseApi->provisionApplicationDatabase: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **organisation** | **string**| The organisation ID | |
| **application** | **string**| The application ID | |
| **provision_application_database_request** | [**\QuantClient\Model\ProvisionApplicationDatabaseRequest**](../Model/ProvisionApplicationDatabaseRequest.md)|  | |

### Return type

[**\QuantClient\Model\ProvisionApplicationDatabaseAccepted**](../Model/ProvisionApplicationDatabaseAccepted.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `resizeApplicationDatabase()`

```php
resizeApplicationDatabase($organisation, $application, $instance_id, $resize_application_database_request): \QuantClient\Model\ResizeApplicationDatabaseResponse
```

Resize a database of an application

Changes the instance class, the storage or Multi-AZ of the active, pending (once ready) or previous database. Only fields that differ change; the class and Multi-AZ compare with the value the instance will have (live, or pending for the maintenance window), so the live value withdraws a pending change. A class change restarts the instance (a few minutes without the database, about a minute of failover with Multi-AZ). Storage only grows, by at least 10 %, and can change again only after 6 hours; to make a database smaller, provision a smaller one and promote it. applyImmediately false leaves the change for the maintenance window. RDS applies every pending change with an immediate one, so an immediate request is a 409 while a pending change it does not name exists. Needs the write_applications permission and the cloud:write scope.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: BearerAuth
$config = QuantClient\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new QuantClient\Api\ApplicationDatabaseApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$organisation = 'organisation_example'; // string | The organisation ID
$application = 'application_example'; // string | The application ID
$instance_id = 'instance_id_example'; // string | The database instance identifier
$resize_application_database_request = new \QuantClient\Model\ResizeApplicationDatabaseRequest(); // \QuantClient\Model\ResizeApplicationDatabaseRequest

try {
    $result = $apiInstance->resizeApplicationDatabase($organisation, $application, $instance_id, $resize_application_database_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ApplicationDatabaseApi->resizeApplicationDatabase: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **organisation** | **string**| The organisation ID | |
| **application** | **string**| The application ID | |
| **instance_id** | **string**| The database instance identifier | |
| **resize_application_database_request** | [**\QuantClient\Model\ResizeApplicationDatabaseRequest**](../Model/ResizeApplicationDatabaseRequest.md)|  | |

### Return type

[**\QuantClient\Model\ResizeApplicationDatabaseResponse**](../Model/ResizeApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
