# # ClaimResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**claim_id** | **string** | UUID identifier of resource. |
**created_at** | **\DateTime** | Date Time value. |
**claimant** | [**\NetSeven\InpostBuyModel\Claimant**](Claimant.md) |  |
**expires_at** | **\DateTime** | Date Time value. |
**order_lines** | [**\NetSeven\InpostBuyModel\LineItem[]**](LineItem.md) |  |
**related_order** | [**\NetSeven\InpostBuyModel\ClaimOrderDetails**](ClaimOrderDetails.md) |  |
**resolution** | [**\NetSeven\InpostBuyModel\ClaimResolution**](ClaimResolution.md) |  | [optional]
**specification** | [**\NetSeven\InpostBuyModel\ClaimSpecification**](ClaimSpecification.md) |  |
**state** | [**\NetSeven\InpostBuyModel\ClaimState**](ClaimState.md) |  |
**updated_at** | **\DateTime** | Date Time value. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
