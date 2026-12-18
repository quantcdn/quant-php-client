# # CreateApplicationRequestDatabase

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**class** | **string** | The database class. | [optional] [default to 'rds-instance']
**max_acu** | **float** | aurora-serverless only: the capacity ceiling in ACUs, in steps of 0.5. | [optional] [default to 4]
**engine** | **string** | Database engine type (MySQL 8.4, Postgres) | [optional] [default to 'mysql']
**instance_class** | **string** | Database instance class. Burstable db.t4g.micro to db.t4g.2xlarge, or dedicated-CPU db.m7g.large, db.m7g.xlarge, db.m7g.2xlarge. | [optional] [default to 'db.t4g.micro']
**storage_gb** | **int** | Allocated storage in GiB. Storage autoscaling is on, up to 1000. | [optional] [default to 20]
**multi_az** | **bool** | Enable Multi-AZ deployment (higher availability and cost) | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
