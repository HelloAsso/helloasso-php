# HelloAssoApiV5CommonModelsFormsActivitiesActivityPublicModel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**category_id** | **int** | Id of the category of the activity, null when the activity has no exposed category | [optional]
**tiers** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsFormsTierPublicModel[]**](HelloAssoApiV5CommonModelsFormsTierPublicModel.md) | Tiers attached to the activity | [optional]
**id** | **int** | Id of the activity | [optional]
**label** | **string** | Label of the activity | [optional]
**description** | **string** | Description of the activity | [optional]
**picture** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsCommonDocumentModel**](HelloAssoApiV5CommonModelsCommonDocumentModel.md) |  | [optional]
**state** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsEnumsOptionActionState**](HelloAssoApiV5CommonModelsEnumsOptionActionState.md) |  | [optional]
**validity_type** | [**\OpenAPI\Client\Model\HelloAssoApiV5CommonModelsEnumsActivityValidityType**](HelloAssoApiV5CommonModelsEnumsActivityValidityType.md) |  | [optional]
**validity_start_date** | **\DateTime** | Validity start date of the activity | [optional]
**validity_end_date** | **\DateTime** | Validity end date of the activity | [optional]
**max_entries** | **int** | Maximum number of entries of the activity | [optional]
**max_entries_per_cart** | **int** | Maximum number of entries per cart of the activity | [optional]
**show_max_entries** | **bool** | Display the max number of entries of the activity | [optional]
**use_price_grid** | **bool** | Whether the activity uses a price grid | [optional]
**is_eligible_tax_receipt** | **bool** | Whether the activity is eligible to a tax receipt | [optional]
**allow_installment_payment** | **bool** | Whether the activity allows installment payment | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
