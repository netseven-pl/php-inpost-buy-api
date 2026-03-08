# # Order

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | String identifier of resource. |
**organization_id** | **string** | UUID identifier of resource. |
**created_at** | **\DateTime** | Date Time value. |
**updated_at** | **\DateTime** | Date Time value. | [optional]
**status** | [**\NetSeven\InpostBuyModel\OrderStatus**](OrderStatus.md) |  |
**customer** | [**\NetSeven\InpostBuyModel\Customer**](Customer.md) |  | [optional]
**invoice** | [**\NetSeven\InpostBuyModel\InvoiceDetails**](InvoiceDetails.md) |  | [optional]
**delivery** | [**\NetSeven\InpostBuyModel\Delivery**](Delivery.md) |  |
**order_lines** | [**\NetSeven\InpostBuyModel\OrderLineItem[]**](OrderLineItem.md) |  |
**final_price** | [**\NetSeven\InpostBuyModel\Money**](Money.md) |  |
**payment_details** | [**\NetSeven\InpostBuyModel\PaymentDetails**](PaymentDetails.md) |  |
**comment** | **string** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
