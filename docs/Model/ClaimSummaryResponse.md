# # ClaimSummaryResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**claim_id** | **string** | UUID identifier of resource. |
**created_at** | **\DateTime** | Date Time value. |
**expires_at** | **\DateTime** | Date Time value. |
**related_order** | [**\NetSeven\InpostBuyModel\ClaimOrderDetails**](ClaimOrderDetails.md) |  |
**state** | [**\NetSeven\InpostBuyModel\ClaimState**](ClaimState.md) |  |
**claimant** | [**\NetSeven\InpostBuyModel\ClaimantSummary**](ClaimantSummary.md) |  | [optional]
**resolution** | [**\NetSeven\InpostBuyModel\ClaimResolution**](ClaimResolution.md) |  | [optional]
**specification** | [**\NetSeven\InpostBuyModel\ClaimSpecificationSummary**](ClaimSpecificationSummary.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
