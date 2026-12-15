# HelloAssoApiV5CommonModelsStatisticsItemDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsStatisticsOrderLight**](HelloAssoApiV5CommonModelsStatisticsOrderLight.md) |  | [optional]
**payer** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsStatisticsPayer**](HelloAssoApiV5CommonModelsStatisticsPayer.md) |  | [optional]
**payments** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsStatisticsItemPayment[]**](HelloAssoApiV5CommonModelsStatisticsItemPayment.md) | Payments linked to this item | [optional]
**name** | **string** |  | [optional]
**user** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsStatisticsUser**](HelloAssoApiV5CommonModelsStatisticsUser.md) |  | [optional]
**price_category** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsEnumsPriceCategory**](HelloAssoApiV5CommonModelsEnumsPriceCategory.md) |  | [optional]
**min_amount** | **int** | Minimum amount that was specified on the tier (in cents) | [optional]
**discount** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsStatisticsItemDiscount**](HelloAssoApiV5CommonModelsStatisticsItemDiscount.md) |  | [optional]
**custom_fields** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsStatisticsItemCustomField[]**](HelloAssoApiV5CommonModelsStatisticsItemCustomField.md) | Custom fields related to this item | [optional]
**options** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsStatisticsItemOption[]**](HelloAssoApiV5CommonModelsStatisticsItemOption.md) | Extra options taken with this item | [optional]
**ticket_url** | **string** | The Ticket Url | [optional]
**qr_code** | **string** | The item QrCode (for ticket scanning only) | [optional]
**membership_card_url** | **string** | The Membership Card Url | [optional]
**is_scanned** | **bool** | Whether the ticket has already been scanned/validated (only relevant when GenerateTicket is true) | [optional]
**ticket_validation_date** | **\DateTime** | The date the ticket was scanned/validated | [optional]
**day_of_levy** | **int** | The day of levy for monthly donation only | [optional]
**tier_description** | **string** | Tier description | [optional]
**activity_label** | **string** | Label of the activity associated with the tier. | [optional]
**activity_id** | **int** | Identifier of the activity associated with the tier. | [optional]
**activity_category_label** | **string** | Label of the category of the activity associated with the tier. | [optional]
**activity_category_id** | **int** | Identifier of the category of the activity associated with the tier. | [optional]
**tier_id** | **int** |  | [optional]
**comment** | **string** |  | [optional]
**id** | **int** | ID of the Item | [optional]
**amount** | **int** | Total item Price in cents (after discount without extra options) | [optional]
**type** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsEnumsTierType**](HelloAssoApiV5CommonModelsEnumsTierType.md) |  | [optional]
**initial_amount** | **int** | The raw amount (without reduction) | [optional]
**state** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsEnumsItemState**](HelloAssoApiV5CommonModelsEnumsItemState.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
