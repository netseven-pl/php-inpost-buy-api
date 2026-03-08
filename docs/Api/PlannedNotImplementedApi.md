# NetSeven\PlannedNotImplementedApi

All URIs are relative to https://stage-api.inpost-group.com/inpsa, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**patchUpdateOfferPricesBatchV1()**](PlannedNotImplementedApi.md#patchUpdateOfferPricesBatchV1) | **PATCH** /v1/organizations/{organizationId}/offers/prices | Batch Update Offer Price |


## `patchUpdateOfferPricesBatchV1()`

```php
patchUpdateOfferPricesBatchV1($organization_id, $offer_price_patch_item, $accept_language): \NetSeven\InpostBuyModel\OfferCommandDetails[]
```

Batch Update Offer Price

Updates price for multiple Offers in a single request.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: bearerAuth
$config = NetSeven\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new NetSeven\Api\PlannedNotImplementedApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$organization_id = 0cd818aa-bd74-4094-bc91-14c520cfed62; // string | Organization (shop/brand, org level 2) identifier, which defines context on platform.
$offer_price_patch_item = array(new \NetSeven\InpostBuyModel\OfferPricePatchItem()); // \NetSeven\InpostBuyModel\OfferPricePatchItem[] | List of price updates. Each item contains offerId and price payload.
$accept_language = en; // string | A two-letter code of the user's preferred language compliant with ISO 639.

try {
    $result = $apiInstance->patchUpdateOfferPricesBatchV1($organization_id, $offer_price_patch_item, $accept_language);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PlannedNotImplementedApi->patchUpdateOfferPricesBatchV1: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **organization_id** | **string**| Organization (shop/brand, org level 2) identifier, which defines context on platform. | |
| **offer_price_patch_item** | [**\NetSeven\InpostBuyModel\OfferPricePatchItem[]**](../Model/OfferPricePatchItem.md)| List of price updates. Each item contains offerId and price payload. | |
| **accept_language** | **string**| A two-letter code of the user&#39;s preferred language compliant with ISO 639. | [optional] |

### Return type

[**\NetSeven\InpostBuyModel\OfferCommandDetails[]**](../Model/OfferCommandDetails.md)

### Authorization

[bearerAuth](../../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`, `application/problem+json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
