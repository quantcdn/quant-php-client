# # ApplicationDatabaseInstance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_id** | **string** |  | [optional]
**role** | **string** |  | [optional]
**status** | **string** | Poll this for a database being added. | [optional]
**status_message** | **string** | Why a database failed. | [optional]
**engine** | **string** |  | [optional]
**class** | **string** | Present for an Aurora Serverless cluster only. Absent: an RDS instance. A serverless database has minAcu, maxAcu and secondsUntilAutoPause and no instanceClass, storageGb, multiAz or pendingModifications; rdsStatus is the cluster status. | [optional]
**min_acu** | **float** | aurora-serverless only. | [optional]
**max_acu** | **float** | aurora-serverless only. | [optional]
**seconds_until_auto_pause** | **int** | aurora-serverless only. | [optional]
**rds_status** | **string** | The live instance status. Absent when it could not be read. | [optional]
**endpoint** | **string** |  | [optional]
**port** | **int** |  | [optional]
**instance_class** | **string** |  | [optional]
**storage_gb** | **int** |  | [optional]
**multi_az** | **bool** |  | [optional]
**pending_modifications** | [**\QuantClient\Model\ApplicationDatabaseInstancePendingModifications**](ApplicationDatabaseInstancePendingModifications.md) |  | [optional]
**created_at** | **int** | Unix epoch milliseconds. | [optional]
**retired_at** | **int** | previous only: when it stopped being the active database. | [optional]
**environments** | **string[]** | next only: the environments that have a user on this instance. | [optional]
**environment_credentials_secrets** | [**\QuantClient\Model\ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner[]**](ApplicationDatabaseInstanceEnvironmentCredentialsSecretsInner.md) | next only: the names of the secrets that hold each environment&#39;s credentials for this instance. Names, never values. | [optional]
**environment_variables** | **string[]** | next only: DB_NEXT_HOST, DB_NEXT_PORT, DB_NEXT_DATABASE, DB_NEXT_ENGINE. | [optional]
**environment_secret_references** | **string[]** | next only: DB_NEXT_USERNAME and DB_NEXT_PASSWORD, secret references to the per-environment secrets above. Never values. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
