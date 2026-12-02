# # TokensCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name for the token |
**preset** | **string** | Preset scope bundle | [optional]
**scopes** | **string[]** | Individual scopes (mutually exclusive with preset) | [optional]
**projects** | **int[]** | Project IDs to restrict this token to | [optional]
**applications** | **string[]** | Quant Cloud application names to restrict this token to. The token can then reach only these applications and their environments. Each application must exist in the organization. | [optional]
**expires_in** | **string** | Token expiration period | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
